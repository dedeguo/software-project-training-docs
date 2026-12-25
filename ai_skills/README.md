# 软件开发综合项目实训 AI Skills

面向软件工程项目实践的 AI Agent Skills 技能包

本技能包将课程中的项目选题、需求分析、系统设计、开发测试、文档评审等方法整理为可复用的 AI 技能，帮助学生在 TRAE、Claude Code、Codex 等 AI 编程工具中按照规范的软件工程流程完成课程项目。

未指定工具时，Skills 会被复制到当前项目的：

```text
.agents/skills/
```

通过 `--tool` 参数可以安装到指定工具的项目内目录，例如 `--tool trae` 安装到：

```text
.trae/skills/
```

并同时生成课程技能调用规则（仅 TRAE 生成）：

```text
.trae/rules/software-project-training-skills.md
```

---

## 一、主要功能

本技能包目前包含以下 Skills：

| Skill                   | 主要用途                                 |
| ----------------------- | ------------------------------------ |
| `topic-selection`       | 辅助学生选择、比较、优化和审核课程项目选题                |
| `requirements-analysis` | 梳理用户角色、业务场景、功能需求、业务规则和验收条件           |
| `requirements-review`   | 对照检查《项目选题立项书》和《需求分析说明书》中的矛盾、遗漏和超范围内容 |
| `system-design`         | 完成技术选型、架构、模块、页面、数据、接口、权限和状态设计并编制设计说明书 |
| `system-design-review`  | 评审系统设计的需求覆盖、可行性、一致性、安全风险和进入开发条件 |
| `system-development`    | 划分开发里程碑，按单个里程碑完成编码与单元、接口、浏览器界面测试并留痕 |
| `course-report` | 根据项目成果和测试证据整理课程设计任务书与报告 |

后续可继续增加：

* 系统测试
* 项目部署

---

## 二、适用对象

本技能包主要面向：

* 《软件开发综合项目实训》课程学生
* 使用 TRAE、Claude Code 等 AI 编程工具完成课程项目的学生
* 使用 AI 辅助进行需求分析、系统设计和项目开发的学习者
* 希望规范 AI 编程流程的教师和项目指导人员

本技能包强调：

1. AI 辅助学生完成项目，但不替学生承担项目责任。
2. AI 不得虚构用户调研、教师意见、业务数据或项目事实。
3. 需求、设计和代码必须保持一致。
4. 项目应优先保证小而完整、可运行、可测试、可展示。
5. 默认推荐学生独立完成项目，确有必要时再申请组队。

---

## 三、环境要求

使用前需要安装：

* Node.js 18 或更高版本
* npm 或兼容的 Node.js 包管理工具
* 任一支持的 AI 编程工具（TRAE、Claude Code、Codex 等，按需选择）

检查 Node.js 和 npm 版本：

```bash
node -v
npm -v
```

---

## 四、安装方法

### 1. 进入项目目录

请先进入需要安装 Skills 的具体项目根目录。

例如：

```bash
cd /path/to/student-project
```

不要直接在用户主目录中运行安装命令。

### 2. 使用 npx 安装

```bash
# 安装到 TRAE（课程在 TRAE 中使用时应指定 --tool trae）
npx @dedeguo/software-project-training-skills --tool trae

# 默认安装到当前项目的 .agents/skills/（不指定 --tool 时）
npx @dedeguo/software-project-training-skills

# 安装到其他指定工具的项目内目录
npx @dedeguo/software-project-training-skills --tool claude
```

`--tool` 支持的工具：

| 工具 | `--tool` 参数值 | 项目内安装目录 |
| --- | --- | --- |
| TRAE | `trae` | `.trae/skills/` |
| Claude Code | `claude`（也可用 `claude-code`） | `.claude/skills/` |
| WorkBuddy | `workbuddy` | `.workbuddy/skills/` |
| CodeBuddy | `codebuddy` | `.codebuddy/skills/` |
| Codex | `codex` | `.agents/skills/` |
| OpenCode | `opencode` | `.opencode/skills/` |

安装器会自动完成以下操作：

1. 检查 npm 包中的所有 Skill。
2. 校验每个 `SKILL.md` 的 `name` 和 `description`。
3. 将 Skills 复制到目标工具对应的项目内目录（默认 `.agents/skills/`），并逐个核对目标文件数量与大小，确保文件真实写入；校验失败会报错并以非零状态退出。
4. 仅当目标工具为 TRAE 时，生成 `.trae/rules/software-project-training-skills.md`；其他工具通过 Skills 目录原生发现 Skill，不需要额外的规则文件。
5. 保留用户已经创建的其他 Skills 和 Rules。

默认安装完成后的目录结构如下：

```text
student-project/
└── .agents/
    └── skills/
        ├── topic-selection/
        │   ├── SKILL.md
        │   ├── agents/
        │   └── references/
        │
        ├── requirements-analysis/
        │   └── …
        ├── requirements-review/
        │   └── …
        ├── system-design/
        │   └── …
        ├── system-design-review/
        │   └── …
        ├── system-development/
        │   └── …
        └── course-report/
            └── …
```

指定 `--tool trae` 时，Skills 安装到 `.trae/skills/`，并额外生成规则文件：

```text
student-project/
└── .trae/
    ├── skills/
    │   └── …
    └── rules/
        └── software-project-training-skills.md
```

安装后建议重新打开项目，或者新建一个对话会话。

---

## 五、使用方法

TRAE、Claude Code 等工具会根据 Skill 的 `description` 自动判断何时调用对应技能。

也可以在对话中明确指定 Skill。

### 1. 项目选题

```text
使用 topic-selection Skill，帮我比较以下三个项目选题，并推荐一个适合独立完成的题目。
```

```text
使用 topic-selection Skill，检查我的项目题目是否范围过大。
```

```text
使用 topic-selection Skill，帮我填写《项目选题立项书》。
```

### 2. 需求分析

```text
使用 requirements-analysis Skill，根据我的《项目选题立项书》梳理项目需求。
```

```text
使用 requirements-analysis Skill，帮我整理用户角色、核心场景、功能需求和业务规则。
```

```text
使用 requirements-analysis Skill，生成《需求分析说明书》初稿。
```

### 3. 需求文档评审

```text
使用 requirements-review Skill，评审我的《项目选题立项书》和《需求分析说明书》。
```

```text
使用 requirements-review Skill，列出提交前必须修改的问题。
```

```text
使用 requirements-review Skill，检查需求文档中是否存在范围冲突、流程断裂和无法验收的问题。
```

### 4. 系统设计

```text
使用 system-design Skill，根据《需求分析说明书》完成系统架构、模块、页面、数据库和接口设计。
```

```text
使用 system-design Skill，比较适合当前课程项目的技术方案，并说明推荐依据和风险。
```

```text
使用 system-design Skill，检查现有设计的一致性并生成《系统设计说明书》初稿。
```

### 5. 系统设计评审

```text
使用 system-design-review Skill，评审《系统设计说明书》和相关设计材料，列出进入开发前必须解决的问题。
```

```text
使用 system-design-review Skill，沿核心业务流程检查页面、接口、权限、状态和数据库是否一致。
```

```text
使用 system-design-review Skill，复核评审问题的修改结果并判断能否形成设计基线。
```

---

### 6. 系统开发

```text
使用 system-development Skill，根据《需求分析说明书》《系统设计说明书》和 HTML UI 原型划分项目开发里程碑。
```

```text
使用 system-development Skill，根据里程碑文档完成 M1 的开发和测试。
```

---

### 7. 课程报告

```text
使用 course-report Skill，根据项目代码、设计文档和测试记录整理课程设计报告，并标出缺少的证据。
```

---

## 六、命令参数

### 指定安装工具（--tool）

```bash
npx @dedeguo/software-project-training-skills --tool trae
```

也可使用 `--tool=trae` 形式。支持的工具与安装目录见[安装方法](#四安装方法)；不指定 `--tool` 时，默认安装到 `.agents/skills/`。

### 查看帮助

```bash
npx @dedeguo/software-project-training-skills --help
```

也可以使用：

```bash
npx @dedeguo/software-project-training-skills -h
```

### 查看技能列表

```bash
npx @dedeguo/software-project-training-skills --list
```

该命令只显示当前 npm 包中包含的 Skills，不会修改项目文件。

### 模拟安装

```bash
npx @dedeguo/software-project-training-skills --dry-run
```

该命令会显示将要创建、删除和复制的文件，但不会真正修改项目。

### 更新技能包

```bash
npx @dedeguo/software-project-training-skills@latest
```

重新安装时，只会覆盖当前技能包中的同名 Skill，不会删除用户自己创建的其他 Skill。

也可以指定版本安装：

```bash
npx @dedeguo/software-project-training-skills@0.2.0
```

如果镜像源上还没有该版本，可参考[十一、发布到 npm](#十一发布到-npm)中的"同步到 npmmirror 镜像站"手动触发一次同步。

### 卸载技能包

```bash
npx @dedeguo/software-project-training-skills --uninstall
```

卸载时 `--tool` 参数需与安装时一致，例如卸载安装到 Claude Code 目录的 Skills：

```bash
npx @dedeguo/software-project-training-skills --uninstall --tool claude
```

卸载器只会删除：

* 本技能包中包含的同名 Skill
* 本安装器生成的课程 Rule 文件（仅 TRAE 安装时生成）

不会删除用户自己创建的其他 Skills 和 Rules。

### 强制在当前目录安装

安装器默认不允许直接安装到用户主目录。

确认需要在当前目录安装时，可以运行：

```bash
npx @dedeguo/software-project-training-skills --force
```

不建议学生使用该参数，除非已经确认当前目录就是项目目录。

---

## 七、目录结构

本 npm 包的推荐结构如下：

```text
course_design/
├── package.json
├── README.md
├── LICENSE
│
├── bin/
│   └── install.js
│
└── skills/
    ├── topic-selection/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/
    │       └── project-topics.md
    │
    ├── requirements-analysis/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/
    │       └── requirements-spec-template.md
    │
    ├── requirements-review/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/
    │       └── review-checklist.md
    │
    ├── system-design/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/
    │       ├── system-design-spec-template.md
    │       └── design-consistency-checklist.md
    │
    ├── system-design-review/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── system-design-review-checklist.md
            └── design-review-record-template.md
    └── course-report/
        ├── SKILL.md
        └── references/
            ├── task-sheet-template.md
            ├── course-report-template.md
            └── report-checklist.md
```

---

## 八、Skill 编写规范

每个 Skill 必须放在独立目录中：

```text
skills/<skill-name>/
```

并至少包含：

```text
SKILL.md
```

### SKILL.md 示例

```markdown
---
name: system-design
description: "Guide students through system architecture, technical selection, functional modules, UI prototypes, database design, interfaces, permissions, and business-state design. Use when a student needs to design or review a course software project before implementation."
---

# 系统设计助手

## 使用场景

当学生需要完成以下任务时使用：

- 系统架构设计
- 技术选型
- 功能模块设计
- UI 原型和页面流程设计
- 数据库 E-R 图和数据表设计
- 接口、权限和业务状态设计
- 系统设计说明书编写

## 工作流程

1. 阅读需求分析说明书。
2. 建立需求与设计之间的对应关系。
3. 设计系统架构和技术方案。
4. 划分功能模块。
5. 设计页面原型和页面流程。
6. 设计数据库。
7. 设计接口、权限和业务状态。
8. 检查设计是否覆盖全部必做需求。

## 约束

- 不得脱离需求文档随意扩展功能。
- 未确认的信息必须标记为待确认。
- 技术方案应符合学生现有基础和课程周期。
```

### name 要求

`name` 应满足：

* 使用小写英文字母
* 单词之间使用连字符
* 与技能目录名保持一致
* 不使用空格和中文

正确示例：

```yaml
name: system-design
```

对应目录：

```text
skills/system-design/
```

### description 要求

`description` 应说明：

1. 这个 Skill 能做什么。
2. 在什么任务中使用。
3. 哪些典型场景会触发该 Skill。
4. 必要时说明不适用的任务。

不要只写：

```yaml
description: 系统设计技能
```

推荐写法：

```yaml
description: "Guide students through system architecture, technical selection, functional modules, UI prototypes, database design, interfaces, permissions, and business-state design. Use when a student needs to design or review a course software project before implementation."
```

---

## 九、添加新的 Skill

### 1. 创建技能目录

```bash
mkdir -p skills/system-design
```

### 2. 创建 SKILL.md

```bash
touch skills/system-design/SKILL.md
```

### 3. 添加参考资料

```bash
mkdir -p skills/system-design/references
```

可以添加：

```text
references/
├── system-design-spec-template.md
└── design-consistency-checklist.md
```

### 4. 添加脚本

Skill 需要自动检查或处理文件时，可以创建：

```bash
mkdir -p skills/system-design/scripts
```

例如：

```text
scripts/
└── validate-design.js
```

### 5. 本地检查

```bash
node bin/install.js --list
```

如果 `name`、`description` 或目录结构存在问题，安装器会给出错误提示。

---

## 十、本地开发与测试

### 1. 安装依赖

当前安装器只使用 Node.js 内置模块，一般不需要安装第三方依赖。

### 2. 检查 npm 打包内容

在 `ai_skills` 目录中执行：

```bash
npm pack --dry-run
```

需要确认打包内容至少包括：

```text
package.json
README.md
bin/install.js
skills/
```

不要把整个电子教材和无关文件发布到 npm。

### 3. 测试技能列表

```bash
node bin/install.js --list
```

### 4. 模拟安装

进入一个测试项目：

```bash
cd /path/to/test-project
```

运行（默认安装到 `.agents/skills/`）：

```bash
node /path/to/software-project-training-docs/ai_skills/bin/install.js --dry-run
```

也可以模拟安装到指定工具：

```bash
node /path/to/software-project-training-docs/ai_skills/bin/install.js --tool trae --dry-run
```

### 5. 执行本地安装

```bash
node /path/to/software-project-training-docs/ai_skills/bin/install.js

# 或安装到指定工具
node /path/to/software-project-training-docs/ai_skills/bin/install.js --tool trae
```

### 6. 检查安装结果

默认安装时检查：

```bash
find .agents/skills -name SKILL.md
```

指定 `--tool trae` 安装时检查：

```bash
find .trae/skills -name SKILL.md
```

还可以检查生成的规则（仅 `--tool trae` 时生成）：

```bash
cat .trae/rules/software-project-training-skills.md
```

### 7. 测试卸载

```bash
node /path/to/software-project-training-docs/ai_skills/bin/install.js --uninstall

# 卸载指定工具目录中的 Skills（--tool 与安装时一致）
node /path/to/software-project-training-docs/ai_skills/bin/install.js --uninstall --tool trae
```

---

## 十一、发布到 npm

### 1. 登录 npm

```bash
npm login
```

查看当前登录用户：

```bash
npm whoami
```

### 2. 检查 package.json

示例：

```json
{
  "name": "@dedeguo/software-project-training-skills",
  "version": "0.1.0",
  "description": "《软件开发综合项目实训》课程 AI 编程工具 Skills 技能包",
  "type": "module",
  "bin": {
    "software-project-training-skills": "bin/install.js"
  },
  "files": [
    "bin/",
    "skills/",
    "README.md",
    "LICENSE"
  ],
  "engines": {
    "node": ">=18"
  },
  "keywords": [
    "trae",
    "claude-code",
    "codex",
    "skills",
    "software-project-training",
    "ai-coding",
    "education"
  ],
  "license": "MIT",
  "publishConfig": {
    "access": "public"
  }
}
```

### 3. 增加脚本执行权限

在 macOS 或 Linux 中执行：

```bash
chmod +x bin/install.js
```

### 4. 检查发布内容

```bash
npm pack --dry-run
```

### 5. 发布

```bash
npm publish --access public
```

发布成功后，学生即可使用：

```bash
npx @dedeguo/software-project-training-skills
```

### 6. 同步到 npmmirror 镜像站（可选）

npmmirror 不是按固定周期对所有包做全量复制，而是“定时 + 按需”同步，所以无法给出确切同步时间：

* **热门包**：后台定时任务同步，通常几分钟到 1 小时内完成。
* **冷门包或个人 scope 包**（本包属于这种情况）：如果没人访问过新版本，可能一直停在旧版，直到有人请求或手动触发。

因此，源站发布新版本 ≠ 镜像立刻可见。可以手动触发一次同步：

```bash
# 触发同步（把包名中的 / 编码为 %2f）
curl -X PUT "https://registry.npmmirror.com/-/package/@dedeguo%2fsoftware-project-training-skills/syncs"
```

Windows PowerShell 写法：

```powershell
Invoke-RestMethod -Method Put -Uri "https://registry.npmmirror.com/-/package/@dedeguo%2fsoftware-project-training-skills/syncs"
```

也可以在网页上手动同步：

```text
https://npmmirror.com/sync/@dedeguo/software-project-training-skills
```

触发后可以查询镜像上的版本确认是否同步完成：

```bash
npm view @dedeguo/software-project-training-skills versions
```

实测一次手动同步的返回状态为 `state: success`，耗时约 20 秒，之后镜像上 `0.1.0`、`0.2.0` 均已存在，此时无需指定 registry 即可安装指定版本：

```bash
npx @dedeguo/software-project-training-skills@0.2.0
```

原理一句话：镜像站只在“有人要”的时候才去源站拉取最新元数据，所以要么等定时任务，要么自己推一下。

---

## 十二、版本更新

修改 Skill 后，需要升级 `package.json` 中的版本号。

### 修复错误

```bash
npm version patch
```

例如：

```text
0.1.0 → 0.1.1
```

### 增加兼容功能或新 Skill

```bash
npm version minor
```

例如：

```text
0.1.0 → 0.2.0
```

### 存在不兼容变更

```bash
npm version major
```

例如：

```text
0.1.0 → 1.0.0
```

然后重新发布：

```bash
npm publish --access public
```

---

## 十三、常见问题

### 1. 安装后工具没有识别 Skill

请检查（以默认安装为例）：

```text
.agents/skills/<skill-name>/SKILL.md
```

指定 `--tool` 安装时，检查对应工具的目录，例如 `.trae/skills/<skill-name>/SKILL.md`。

确认 `SKILL.md` 直接位于技能目录下，而不是多嵌套了一层。

正确结构：

```text
.agents/skills/topic-selection/SKILL.md
```

错误结构：

```text
.agents/skills/software-project-training-skills/topic-selection/SKILL.md
```

完成检查后，重新打开项目或创建新会话。

### 2. 提示 name 与目录名不一致

例如目录为：

```text
skills/requirements-analysis/
```

则 `SKILL.md` 中必须写：

```yaml
name: requirements-analysis
```

### 3. 重复安装会不会删除其他 Skill

不会。

安装器只会覆盖本 npm 包中同名的 Skill，例如：

```text
topic-selection
requirements-analysis
requirements-review
system-design
system-design-review
system-development
course-report
```

不会清空整个：

```text
目标工具的 Skills 目录（如 .agents/skills/）
```

### 4. 如何恢复某个被修改的课程 Skill

重新运行（TRAE 项目需带 `--tool trae`，其他工具替换为对应 `--tool` 参数）：

```bash
npx @dedeguo/software-project-training-skills@latest --tool trae
```

安装器会用 npm 包中的版本覆盖同名 Skill，并在安装后校验文件已完整写入。

### 5. 可以只安装一个 Skill 吗

当前版本默认安装技能包中的全部 Skills。

如后续需要，可以为安装器增加：

```bash
--skill topic-selection
```

或：

```bash
--only topic-selection,requirements-analysis
```

### 6. 可以安装到全局 Skills 目录吗

当前安装器定位为课程项目级安装，只安装到当前项目内的对应目录：

```text
当前项目/.agents/skills/    # 默认
当前项目/.trae/skills/      # --tool trae
```

这样可以保证：

* 不同课程项目之间互不影响
* 学生提交项目时可以保留项目规则
* 教师能够检查项目中使用了哪些 Skills
* 技能版本可以随项目保持一致

### 7. 镜像源上找不到刚发布的版本

国内使用 npmmirror 时可能出现"源站已发布新版本，但镜像上仍是旧版"的情况。

原因：npmmirror 采用“定时 + 按需”同步，冷门包和个人 scope 包如果没有被访问过，新版本不会被自动拉取。

处理方式：

1. 手动触发一次同步：

   ```bash
   curl -X PUT "https://registry.npmmirror.com/-/package/@dedeguo%2fsoftware-project-training-skills/syncs"
   ```

2. 或在网页同步：<https://npmmirror.com/sync/@dedeguo/software-project-training-skills>

3. 查询镜像上的版本确认：

   ```bash
   npm view @dedeguo/software-project-training-skills versions
   ```

4. 也可以直接指定 npm 官方源安装最新版本，绕过镜像：

   ```bash
   # TRAE 项目
   npx --registry=https://registry.npmjs.org @dedeguo/software-project-training-skills@latest --tool trae

   # 默认目录（.agents/skills/）
   npx --registry=https://registry.npmjs.org @dedeguo/software-project-training-skills@latest
   ```

### 8. v0.2.0 安装提示成功，但 skills 目录为空（中文路径）

旧版 `v0.2.0` 的安装器使用 `fs.cpSync` 复制目录、使用 `fs.rmSync` 删除旧目录。在部分 Windows + Node.js 24 环境下，当项目路径包含中文等非 ASCII 字符（例如 `...\A-述职\campus-library-lab`）时，这两个递归接口可能**不报错但实际不执行**，导致安装器打印“安装完成”，`.trae/skills` 下却没有技能文件。

新版安装器已改为使用 `mkdirSync`/`copyFileSync`/`unlinkSync`/`rmdirSync` 逐项处理，并在每次安装后校验所有文件已写入目标目录；校验不通过会直接报错退出，不再误报成功。

处理方法：

1. 升级到最新版本后重新安装（TRAE 项目务必带 `--tool trae`；镜像未同步时加 `--registry=https://registry.npmjs.org`）：

   ```bash
   npx --registry=https://registry.npmjs.org @dedeguo/software-project-training-skills@latest --tool trae
   ```

2. 如果暂时无法升级 npm 包，可在课程仓库中使用修复后的本地安装器安装：

   ```bash
   cd /path/to/student-project
   node /path/to/software-project-training-docs/ai_skills/bin/install.js --tool trae
   ```

安装完成后确认 `.trae/skills/<skill-name>/SKILL.md` 存在，并重新打开项目或新建会话。

---

## 十四、课程使用建议

教师可以要求学生在项目开始时执行：

```bash
# TRAE 项目（安装到 .trae/skills/ 并生成规则）
npx @dedeguo/software-project-training-skills --tool trae

# 其他支持 .agents/skills/ 的工具（不指定 --tool 时的默认目录）
npx @dedeguo/software-project-training-skills
```

之后按照课程阶段使用对应 Skill：

```text
项目选题
    ↓
topic-selection
    ↓
需求分析
    ↓
requirements-analysis
    ↓
提交前评审
    ↓
requirements-review
    ↓
系统设计
    ↓
system-design
    ↓
系统设计评审
    ↓
system-design-review
    ↓
项目开发
    ↓
system-development
    ↓
项目完成与测试
    ↓
course-report
```

建议学生在使用 AI 时遵循以下原则：

1. 先提供真实项目材料，再让 AI 分析。
2. AI 提出的新增内容需要学生确认。
3. 未确认的业务规则不得直接写入正式文档。
4. AI 生成文档后必须由学生理解、检查和修改。
5. 学生应能够说明需求、设计和代码之间的对应关系。
6. 最终提交成果由学生本人负责。

---

## 十五、项目地址

电子教材仓库：

```text
https://github.com/dedeguo/software-project-training-docs
```

Skills 源目录：

```text
ai_skills/skills/
```

---

## 十六、许可证

本项目建议使用 MIT License。

课程资料、模板和示例可以根据实际教学要求补充使用说明。学生在提交课程项目时，应遵守学校课程规范、学术诚信要求和第三方软件许可证。

---

## 十七、维护者

陈德

《软件开发综合项目实训》课程教学资源
