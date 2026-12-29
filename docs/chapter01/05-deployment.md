# 1.5 测试和部署

开发时你已经边做边试过一遍，这一节做一次完整的：接口用 Postman 或 IDEA 测，页面用浏览器测，结果写进测试报告，最后打成 WAR 包部署到 Tomcat。

## 用 Postman 测接口

模板自带一套测试集合。打开 Postman，点 Import，选 `doc/A-校园图书管理系统.postman_collection.json`。然后新建一个环境，填三个变量，并在右上角选中它：

| 变量 | 值 |
| --- | --- |
| `ip` | `localhost` |
| `port` | `8080`，改过端口就填改后的 |
| `context` | `/book` |

集合按模块分好了组：认证、用户、图书、借阅、管理员。从上往下测，先调 2.1 登录，后面的请求才有登录状态。从普通用户换成管理员时，重新调一次登录接口，否则用的还是上一个人的 Session。

看结果时要看响应体里的 `code`。这个项目不管成功失败，HTTP 状态码都是 200，借书被拒绝时 Postman 上照样显示绿色的 200 OK，响应体却是：

```json
{"code": 400, "message": "已达到借阅上限，最多同时借阅 5 本，请先归还部分图书", "data": null}
```

写操作还要多看一步：借书成功后，再查一次图书详情或者直接查表，确认库存真的减了。

## 用 IDEA 测接口

不想切来切去的话，可以把请求写在 `.http` 文件里，在 IDEA 里点左边的 ▶ 直接运行。让 AI 来写：

```text
在 API-Test.http 里写登录接口的测试：正确登录、密码错误、登录后查当前用户。
baseUrl 是 http://localhost:8080/book。断言看 response.body.code，不要看 HTTP 状态码。
```

生成的内容大致是这样：

```http
@baseUrl = http://localhost:8080/book

### 密码错误
POST {{baseUrl}}/api/auth?action=login
Content-Type: application/json

{"username": "admin", "password": "wrong-password"}

> {%
    client.test("密码错误应登录失败", function () {
        client.assert(response.body.code === 400, "实际：" + response.body.code);
    });
%}
```

这种文件能提交到 Git，改完代码点一次 Run All，就知道有没有把以前的功能改坏。

## 用浏览器测页面

接口对了，页面不一定对。图书项目里就出过这样的问题：接口返回正常，但封面全部显示不出来，因为图片地址是 `/images/book01.png`，少了前面的 `/book`；还有一次是成功提示框正好盖住了导航栏的退出按钮。这些只能打开页面才看得到。

可以自己点，也可以让 AI 点。Trae 有内置浏览器，另一个选择是 [agent-browser](https://github.com/vercel-labs/agent-browser)，课堂上试下来速度更快：

```bash
npm install -g agent-browser --registry=https://registry.npmmirror.com
```

它还需要一个 Chrome。`agent-browser install` 会自动下载，但国内网络经常失败，可以用课程准备好的[离线包](https://pan.baidu.com/s/1S5X-xGLSDRDpkQSNwBmZOw?pwd=xw8a)（提取码 xw8a），解压后把路径告诉它：

```powershell
[Environment]::SetEnvironmentVariable(
  "AGENT_BROWSER_EXECUTABLE_PATH",
  "D:\Tools\chrome-win64\chrome.exe",
  "User"
)
```

重新打开终端，试一下能不能用：

```bash
agent-browser --headed open https://www.baidu.com
agent-browser screenshot baidu.png
agent-browser close
```

然后在 `AGENTS.md` 里加上两条，之后 AI 做完一个阶段就会自己打开页面检查并截图：

```markdown
## 测试
- 页面改动后用 agent-browser 打开真实页面测试，至少走一遍正常流程和一个异常情况。
- 每个阶段在 doc/test 下建一个文件夹存截图，例如 doc/test/M6-借阅/01-借阅成功.png。
```

AI 测完，挑几张截图打开看看，再自己把借书、还书走一遍。

## 写测试报告

模板在 `doc/测试报告.md`，用例已经列好，你要填的是实际结果。“借阅功能正常”这种写法看不出到底测没测，要把看到的现象写下来，比如“借《人类简史》后提示应还日期 2026-11-11，可借复本从 5 变成 4”。

没通过的也照实写，说明怎么复现、后来改了没有。报告里有几条修好的缺陷，比整页“通过”可信得多。

## 部署到 Tomcat

在项目根目录打包：

```bash
mvn clean package
```

成功后 `target/` 下会有 `book.war`。停掉 IDEA 里正在运行的 Tomcat（不然端口冲突），把 `book.war` 复制到 Tomcat 的 `webapps/` 目录，再运行 `bin/startup.bat`。Tomcat 会自动解压，访问 <http://localhost:8080/book/user/login.html>。

WAR 包的文件名就是访问路径，`book.war` 对应 `/book`。要改名的话，`pom.xml` 里的 `finalName`、`common.js` 里的接口地址和 Postman 的 `context` 都要跟着改。

打不开时按这个顺序查：

| 现象 | 先看 |
| --- | --- |
| 连接被拒绝 | Tomcat 没启动，或端口不是 8080 |
| 404 | `webapps/` 下有没有解压出 `book` 目录，路径大小写对不对 |
| 页面能开，登录报 500 | `logs/` 下的日志，多半是数据库地址或密码不对 |
| 中文乱码 | 库的字符集是不是 `utf8mb4`，连接地址里有没有 `characterEncoding=utf8` |
| 找不到 `javax/servlet` | 代码里的 `javax.servlet` 要换成 `jakarta.servlet` |

部署后重新登录、借一本书、还掉，再用管理员登录看一眼后台。

## 带练做完了

到这里，你手里应该有一个能运行的图书系统（至少做到 M6）、一份填了真实结果的测试报告，和一串按里程碑提交的 Git 记录。整个流程走过一遍，接下来就用它做自己的项目，第一件事是选题。

[进入第二篇：选题与需求分析](../chapter02/index.md){ .md-button .md-button--primary }
