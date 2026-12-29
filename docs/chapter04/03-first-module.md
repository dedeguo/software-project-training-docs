# 4.3 第一个业务模块：照着 DemoItem 纵着写通

第一个业务模块挑一个范围小的单表功能（如图书查询、报修类型管理、活动列表），从数据库一路打通到页面，做完就能点、能查、能刷新验证。

## 两种登录状态怎么往下传

两套脚手架已经把登录做好了，新模块直接复用登录态就行：

Spring Boot 路线用 JWT。登录成功后后端签发一串 token 返回给前端，前端放进请求头 `Authorization: Bearer <token>`，每次请求经 `JwtInterceptor` 验签并把用户信息放进 `request` 属性，控制器用 `@CurrentUser` 拿到当前用户。

Servlet 路线用 Session。登录成功后后端把 `User` 对象放进 `HttpSession`，浏览器自动保存 `JSESSIONID` Cookie，后续请求经 `LoginFilter` 检查 `session.getAttribute("user")`，业务代码从 Session 里取出当前用户。

不管哪套路线，当前用户 `userId` 和角色都由后端从登录态里拿，不接受前端传来的参数。

## 照着 DemoItem 看清分层

=== "Spring Boot + Vue"

    后端在 `backend/src/main/java/com/course/scaffold/`：`JwtInterceptor` 拦 `/api/**`（放行登录、注册），校验 `@RequireRole`；`WebConfig` 注册拦截器、CORS 和 `@CurrentUser`；`module/demo/` 按 `entity / mapper / service / service.impl / controller / dto` 分包。

    节选自 `DemoItemController.java`：

    ```java
    @RestController
    @RequestMapping("/api/demo-items")
    @RequiredArgsConstructor
    public class DemoItemController {
        private final DemoItemService demoItemService;

        @PostMapping
        @RequireRole("admin")
        public ApiResponse<DemoItemVO> create(@Valid @RequestBody DemoItemDTO dto, @CurrentUser User currentUser) {
            return ApiResponse.success(demoItemService.create(dto, currentUser.getId()));
        }
    }
    ```

    `DemoItemServiceImpl` 继承 `ServiceImpl<DemoItemMapper, DemoItem>`，查不到数据抛 `new BusinessException("数据不存在")`，`GlobalExceptionHandler` 转成 `{code: 400, message: "..."}`。

    前端在 `frontend/src/`：`api/request.js` 统一带 token、解包响应和处理 401，`api/demoItem.js` 封装请求，`views/demo/DemoItemList.vue` 和 `DemoItemForm.vue` 写页面，`router/index.js` 配路由守卫：

    ```javascript
    import request from './request'
    export function list(params) { return request.get('/demo-items', { params }) }
    export function create(data) { return request.post('/demo-items', data) }
    ```

=== "Servlet + 原生前端"

    后端在 `src/main/java/edu/course/scaffold/`：`BaseServlet` 按 `method` 参数或路径最后一段反射调用子类方法；`AuthServlet` 登录成功把 `user` 放进 Session；`LoginFilter` 拦 `/admin/*`、`/user/*`、`/api/*`；`AdminFilter` 只拦 `/admin/*`；`DemoItemDao` / `DemoItemService` / `DemoItemServlet` 演示三层调用。

    节选自 `DemoItemServlet.java`：

    ```java
    @WebServlet("/api/demo-items/*")
    public class DemoItemServlet extends BaseServlet {
        private final DemoItemService demoItemService = new DemoItemService();

        public void list(HttpServletRequest req, HttpServletResponse resp) throws IOException {
            int page = parseInt(req.getParameter("page"), 1);
            int size = parseInt(req.getParameter("size"), 10);
            JsonUtils.write(resp, ApiResponse.success(demoItemService.findPage(page, size)));
        }
    }
    ```

    DAO 层一律用 `PreparedStatement` 传参（节选自 `DemoItemDao.java`）：

    ```java
    stmt = conn.prepareStatement("SELECT * FROM demo_item ORDER BY id DESC LIMIT ?, ?");
    stmt.setInt(1, offset);
    stmt.setInt(2, size);
    ```

    前端在 `src/main/webapp/`：`js/common.js` 封装了 `API.request()`（自动带 Cookie 和 `BASE_URL = '/scaffold-servlet'`，遇 401 跳登录页），示例页是 `admin/demo-items.html` 和 `admin/demo-item-form.html`。

!!! warning "Servlet 脚手架的两处权限遗漏"
    `AdminFilter` 当前只映射了 `@WebFilter("/admin/*")`，**没拦 `/api/demo-items/*`**，普通用户直调接口能增删改示例；另外 `DemoItemServlet.create` 没有从 Session 取 `userId`。写自己的管理接口时，统一放到 `/api/admin/*` 并让 `AdminFilter` 拦住，当前用户一律从 Session 里取。

## 开发顺序

新开对话交给 AI，先要方案再写代码：

```text
先看项目里的 DemoItem 示例（实体、DAO/Mapper、Service、Controller/Servlet 和前端页面），
按同样分层实现“报修类型”模块（对应 doc/开发里程碑.md 的 M1）。
只有 admin 能增删改，普通用户只能查；已被报修单引用的类型不能删。
先列要新建/修改的文件和接口路径，我确认后再写代码。
```

按五步落地，每步立刻验证：

1. 建表：4.2 节的脚本里已经建好的就直接用。要补表时，Spring Boot 新增一个迁移文件，版本号接着往下排（如 `V3__...sql`），Servlet 新建独立脚本。插 2～3 条测试数据。
2. 后端：Entity / DTO / VO → Mapper 或 DAO → Service（校验与异常）→ Controller 或 Servlet（参数与角色校验）。
3. 接口测试：用 Postman 或 IDEA 里的 `API-Test.http`（让 AI 写登录和增删改查请求，点左侧 ▶ 运行）。
4. 前端页面：复用 `request.js` 或 `common.js`，加上加载态、空列表提示和失败提示。
5. 浏览器实测与截图：打开页面走一遍，截图存进 `doc/test/<里程碑>/`。

## 必须测的四类用例

| 类型 | 测什么 | 预期 |
| --- | --- | --- |
| 正常操作 | 列表、详情、新增、编辑、刷新 | 页面与数据库一致，刷新不丢 |
| 输入异常 | 必填为空、查不存在的 ID、重复值 | 返回 400/404 与具体提示，无脏数据 |
| 未登录 | 退出或清凭证后直调接口 | 返回 `401` |
| 权限越界 | 普通用户直调管理员接口 | 返回 `403` |

确认没误改 `AGENTS.md` 里的禁区文件后提交并打标签：

```bash
git status
git add .
git commit -m "feat(m1): 完成第一个业务模块"
git tag M1-done
```

[下一节：4.4 业务主流程与异常](04-core-workflow.md){ .md-button .md-button--primary }
