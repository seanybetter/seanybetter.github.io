# cursor使用指南

## 1. 文档说明

| 项目 | 说明 |
|---|---|
| 文档目标 | 提供一份适用于 MacBook 的 Cursor 安装、配置与实战使用指南 |
| 适用对象 | 后端开发、测试开发、技术负责人、团队管理员 |
| 覆盖范围 | 安装、初始化配置、插件清单、后端开发最佳实践、测试开发最佳实践、避坑指南 |
| 环境假设 | macOS、团队使用 Git 仓库、已有基础开发环境 |
| 文档重点 | 强调“可直接落地”，不是只讲概念 |

---

## 2. MacBook 下 Cursor 安装指南

### 2.1 安装前检查表

| 检查项 | 建议 |
|---|---|
| macOS 版本 | 保持系统处于可正常安装现代桌面应用的版本 |
| Apple 芯片 / Intel | Cursor 均可安装，下载时优先选对应架构或 Universal 版本 |
| 网络环境 | 首次安装、登录、模型调用需要稳定外网或团队代理 |
| 开发环境 | 建议提前准备好 Git、zsh、Homebrew、语言运行时 |
| 安全策略 | 若公司设备有限制，先确认是否允许安装第三方桌面 IDE |

### 2.2 安装方式总览

| 方式 | 适合人群 | 推荐度 | 说明 |
|---|---|---|---|
| 官网下载安装 | 所有用户 | 高 | 最直观，适合个人和团队首装 |
| Homebrew 安装 | 已使用 brew 管理软件的用户 | 中 | 更方便批量维护和升级 |

### 2.3 方式一：官网下载安装

| 步骤 | 操作 |
|---|---|
| 第 1 步 | 打开 Cursor 官网下载页：`https://cursor.com/downloads` 或官网下载入口 |
| 第 2 步 | 选择 macOS 版本，优先下载与你机器架构匹配的安装包 |
| 第 3 步 | 双击下载的安装包，按提示将 Cursor 拖入 `Applications` |
| 第 4 步 | 打开 `Applications` 中的 Cursor |
| 第 5 步 | 首次启动时，按提示完成登录、初始化导入与权限确认 |

### 2.4 方式二：Homebrew 安装

| 步骤 | 操作 |
|---|---|
| 第 1 步 | 确认本机已安装 Homebrew |
| 第 2 步 | 终端执行：`brew install --cask cursor` |
| 第 3 步 | 安装完成后，从 Launchpad 或 `Applications` 打开 Cursor |
| 第 4 步 | 首次启动完成登录与初始化配置 |

> 说明：如果团队统一用 Homebrew 管理桌面软件，这种方式更方便后续升级与重装。

### 2.5 首次启动推荐动作

| 动作 | 建议 |
|---|---|
| 登录账号 | 使用团队统一邮箱或团队订阅账号 |
| 导入 VS Code 配置 | 若你此前长期使用 VS Code，建议导入设置、快捷键和必要扩展 |
| 检查语言环境 | 确认默认终端为 zsh，语言运行时路径正确 |
| 检查权限 | 确认 Cursor 可以访问项目目录、终端、Git |
| 先不要装太多插件 | 先导入必要插件，再按场景补装 |

### 2.5.1 首次启动详细步骤

| 步骤 | 操作 |
|---|---|
| 第 1 步 | 启动 Cursor 后先完成账号登录 |
| 第 2 步 | 如果出现导入向导，优先选择导入 VS Code 的 settings、keybindings、extensions |
| 第 3 步 | 打开一个本地项目，确认左侧资源管理器、终端、Git 面板可正常使用 |
| 第 4 步 | 打开内置终端，执行 `git --version`、`node -v`、`python3 --version`、`go version`、`java -version` 中与你项目相关的命令 |
| 第 5 步 | 打开 Settings，先配置隐私、终端、格式化与保存行为 |
| 第 6 步 | 最后再安装补充插件，不要一开始导入全部历史插件 |

### 2.5.2 如果没有在首次启动时导入 VS Code 配置

| 方式 | 操作 |
|---|---|
| 命令面板 | 按 `Cmd + Shift + P`，搜索 `Import VS Code Settings` |
| 设置页 | 在 Cursor Settings 中查找导入 VS Code 配置相关入口 |
| 手动迁移 | 从 `~/Library/Application Support/Code/User/` 复制 `settings.json`、`keybindings.json` 到 `~/Library/Application Support/Cursor/User/` |

### 2.6 Mac 常见安装问题与处理

| 问题 | 现象 | 处理方式 |
|---|---|---|
| “无法验证开发者” | macOS 安全提示无法打开应用 | 进入 `系统设置 -> 隐私与安全性`，选择“仍要打开” |
| “应用已损坏，无法打开” | 双击后被系统拦截 | 可尝试在终端执行：`xattr -cr /Applications/Cursor.app`，然后重新打开 |
| 安装后打不开 | 应用无响应或启动失败 | 先彻底退出 Cursor，重启后再试；必要时重装 |
| 首次登录失败 | 一直卡在登录或跳转异常 | 检查代理、浏览器默认设置、团队网络策略 |
| 导入 VS Code 配置异常 | 扩展未完全导入或设置丢失 | 后续在 Cursor 内重新执行导入，或手动复制 VS Code 用户设置 |

### 2.7 升级建议

| 场景 | 建议 |
|---|---|
| 个人使用 | 保持自动更新或定期手动更新 |
| 团队使用 | 不建议所有人无控制地自动升级，最好先由 1~2 人试用新版本 |
| 大项目组 | 建议记录版本变化对 Rules、插件、索引和 AI 行为的影响 |

---

## 3. Cursor 初始化配置指南

### 3.1 初始化配置顺序

| 顺序 | 配置项 | 原因 |
|---|---|---|
| 1 | 导入 VS Code 配置 | 减少迁移成本 |
| 2 | 设置终端与运行时 | 确保 shell、Git、语言环境可用 |
| 3 | 安装基础插件 | 保证格式化、Lint、Git、语言能力稳定 |
| 4 | 开启隐私与忽略文件配置 | 控制代码和敏感信息暴露范围 |
| 5 | 配置 Rules | 让 Cursor 理解团队规范和项目约束 |
| 6 | 配置工作区 settings | 保持团队一致的格式化与开发体验 |

### 3.2 推荐初始化检查表

| 配置项 | 推荐做法 |
|---|---|
| 默认终端 | 使用 zsh |
| Git | 确保 Cursor 终端里 `git --version` 正常 |
| Python / Node / Java / Go | 确保运行时能在 Cursor 终端中直接调用 |
| 格式化 | 开启保存时格式化 |
| Lint | 开启保存时基础修复或至少手动可执行 |
| 导航 | 开启 breadcrumbs、outline、problems 面板 |
| 自动化风险 | 明确哪些命令允许 AI 运行，哪些不允许 |

### 3.2.1 MacBook 下推荐重点检查的配置入口

| 入口 | 建议检查内容 |
|---|---|
| Settings | Privacy、Terminal、Format on Save、Default Formatter、Git、Editor |
| Command Palette | 导入 VS Code 配置、选择解释器、切换工作区命令 |
| Extensions | 已安装插件是否过多、是否有重复 AI 插件 |
| Terminal | zsh、Git、语言运行时、包管理器是否可用 |
| Project Root | 是否已有 `.cursorignore`、`.cursor/rules/`、`.vscode/settings.json` |

### 3.3 隐私与安全配置

| 配置项 | 建议 |
|---|---|
| Privacy Mode | 团队默认建议开启，尤其是业务代码、客户数据、企业项目 |
| 敏感文件隔离 | 使用 `.cursorignore` 排除密钥、凭据、生成物、无关大文件 |
| 最小上下文原则 | 不要默认让 Cursor 暴露整个大仓所有内容 |
| 团队规则 | 明确禁止把生产密钥、客户隐私数据、完整导出的日志贴进聊天 |

### 3.3.1 Privacy Mode 推荐开启步骤

| 步骤 | 操作 |
|---|---|
| 第 1 步 | 打开 Cursor Settings |
| 第 2 步 | 在搜索框中输入 `privacy` |
| 第 3 步 | 找到 Privacy / Data 相关配置 |
| 第 4 步 | 如果团队要求更严格的数据保护，开启 Privacy Mode |
| 第 5 步 | 团队统一确认是否允许把代码发送到外部模型、是否要求零保留模式 |

### 3.4 `.cursorignore` 推荐写法

| 文件路径 | 说明 |
|---|---|
| 项目根目录 `.cursorignore` | 控制哪些内容不进入索引和 AI 上下文 |

推荐示例：

```gitignore
node_modules/
dist/
build/
.next/
.venv/
__pycache__/
coverage/
reports/
*.log
*.csv
*.pdf
.env*
secrets/
tmp/
```

补充说明：

| 点 | 说明 |
|---|---|
| `.gitignore` | Cursor 会自动尊重 `.gitignore` |
| `.cursorignore` | 用于补充排除更多不希望进入 AI 上下文的内容 |
| 重要限制 | `.cursorignore` 能限制索引和上下文，但终端命令和 MCP 工具仍可能访问这些文件 |

### 3.5 Rules 推荐配置

| 配置项 | 建议 |
|---|---|
| 用户级规则 | 放个人长期偏好，如回复风格、改动最小化偏好 |
| 项目级规则 | 放项目规范，如目录结构、命名规范、测试要求、禁止事项 |
| 团队规则 | 如果团队版支持，优先放组织级统一约束 |

推荐目录：

```text
.cursor/
  rules/
    backend.mdc
    testing.mdc
    safety.mdc
```

推荐 `backend.mdc` 示例：

```md
---
description: Backend coding rules
globs: ["**/*.ts", "**/*.js", "**/*.py", "**/*.go", "**/*.java"]
alwaysApply: false
---

- 优先复用现有模块和工具函数，不重复造轮子
- 新增接口必须补齐参数校验、错误处理、日志和测试建议
- 涉及数据库操作时必须说明事务边界和幂等性
- 默认保持最小改动，不主动重构无关代码
```

推荐 `testing.mdc` 示例：

```md
---
description: Testing rules
alwaysApply: false
---

- 写测试时优先覆盖主流程、边界条件和异常流程
- 不要只写 happy path
- 输出测试时必须标明前置条件、步骤、预期结果
- 新增自动化测试时尽量保持稳定、可复现、低耦合
```

### 3.6 推荐工作区设置

适合多数后端 / 测试项目的 `settings.json` 示例：

```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "files.insertFinalNewline": true,
  "files.trimTrailingWhitespace": true,
  "editor.rulers": [100, 120],
  "workbench.editor.enablePreview": false,
  "terminal.integrated.defaultProfile.osx": "zsh",
  "git.autofetch": true,
  "breadcrumbs.enabled": true,
  "editor.minimap.enabled": false,
  "files.exclude": {
    "**/.DS_Store": true,
    "**/.pytest_cache": true,
    "**/__pycache__": true,
    "**/coverage": true
  },
  "search.exclude": {
    "**/node_modules": true,
    "**/dist": true,
    "**/build": true,
    "**/.next": true
  }
}
```

### 3.6.1 配置文件放置位置

| 配置文件 | 位置 | 用途 |
|---|---|---|
| 用户级 `settings.json` | `~/Library/Application Support/Cursor/User/settings.json` | 个人通用设置 |
| 用户级 `keybindings.json` | `~/Library/Application Support/Cursor/User/keybindings.json` | 个人快捷键 |
| 项目级 `settings.json` | `<项目根目录>/.vscode/settings.json` | 团队工作区统一配置 |
| 项目级 Rules | `<项目根目录>/.cursor/rules/` | 项目规范、测试规范、安全规范 |

### 3.7 团队统一配置建议

| 配置项 | 建议统一 |
|---|---|
| 格式化工具 | 是 |
| Lint 规则 | 是 |
| 测试命令 | 是 |
| 项目 Rules | 是 |
| `.cursorignore` 基线 | 是 |
| AI 高风险命令限制 | 是 |
| 个人主题/字体 | 否 |

---

## 4. 推荐安装的插件

> 说明：Cursor 与 VS Code 扩展生态兼容，但不要装得过多。插件过多会带来启动慢、索引噪音多、AI 上下文混乱、多个工具重复提示的问题。

### 4.1 插件安装步骤

| 步骤 | 操作 |
|---|---|
| 第 1 步 | 按 `Cmd + Shift + X` 打开 Extensions 面板 |
| 第 2 步 | 搜索插件名称或扩展 ID |
| 第 3 步 | 优先安装基础插件，再按语言或测试场景安装 |
| 第 4 步 | 安装后如果提示 Reload，执行重载 |
| 第 5 步 | 安装完成后检查是否与现有插件功能重复 |

### 4.2 通用必装插件

| 插件 | 扩展 ID | 用途 | 推荐度 | 说明 |
|---|---|---|---|---|
| EditorConfig for VS Code | `EditorConfig.EditorConfig` | 统一缩进、换行、编码风格 | 高 | 团队基础配置必备 |
| GitLens | `eamodio.gitlens` | Git 历史、 blame、提交追踪 | 高 | 看变更历史和定位责任很方便 |
| Error Lens | `usernamehw.errorlens` | 行内直接显示错误与警告 | 高 | 减少频繁切换 Problems 面板 |
| YAML (Red Hat) | `redhat.vscode-yaml` | YAML 校验与提示 | 高 | 配置文件、CI、K8s 场景常用 |
| Docker | `ms-azuretools.vscode-docker` | Dockerfile、容器相关支持 | 中-高 | 后端和测试环境调试常用 |
| REST Client | `humao.rest-client` | 在代码仓库内直接调接口 | 高 | 比临时切 Postman 更适合开发联调与接口回放 |
| DotENV | `mikestead.dotenv` | `.env` 语法高亮 | 中 | 方便查看环境变量文件，但注意敏感信息 |

### 4.3 后端开发推荐插件

#### Node.js / TypeScript / NestJS

| 插件 | 扩展 ID | 用途 |
|---|---|---|
| ESLint | `dbaeumer.vscode-eslint` | 代码规范检查 |
| Prettier - Code formatter | `esbenp.prettier-vscode` | 统一格式化 |
| npm Intellisense | `christian-kohler.npm-intellisense` | 包名自动补全 |
| Path Intellisense | `christian-kohler.path-intellisense` | 路径补全 |

#### Python

| 插件 | 扩展 ID | 用途 |
|---|---|---|
| Python | `ms-python.python` | Python 基础支持 |
| Pylance | `ms-python.vscode-pylance` | 类型提示与跳转 |
| Ruff | `charliermarsh.ruff` | 高性能 lint / fix |

#### Go

| 插件 | 扩展 ID | 用途 |
|---|---|---|
| Go | `golang.go` | Go 语言官方能力，调试、测试、格式化、跳转 |

#### Java

| 插件 | 扩展 ID | 用途 |
|---|---|---|
| Extension Pack for Java | `vscjava.vscode-java-pack` | Java 基础开发支持 |
| Gradle for Java / Maven for Java | `vscjava.vscode-gradle` / `vscjava.vscode-maven` | 构建工具支持 |
| SonarLint | `SonarSource.sonarlint-vscode` | 代码质量问题提示 |

### 4.4 测试开发推荐插件

| 插件 | 扩展 ID | 用途 | 推荐场景 |
|---|---|---|---|
| Coverage Gutters | `ryanluker.vscode-coverage-gutters` | 行级覆盖率查看 | 单元测试、回归测试 |
| Test Explorer UI | `hbenl.vscode-test-explorer` | 统一测试面板 | 多框架测试浏览 |
| Playwright Test for VSCode | `ms-playwright.playwright` | E2E / UI 自动化 | Web 自动化测试 |
| Python | `ms-python.python` | pytest / unittest | Python 测试项目 |
| Java Extension Pack | `vscjava.vscode-java-pack` | JUnit 测试支持 | Java 测试项目 |
| REST Client | `humao.rest-client` | 接口测试 / 回归请求 | API 测试、联调、Mock 验证 |

### 4.5 不建议同时安装过多的插件类型

| 类型 | 原因 |
|---|---|
| 多个 AI 编码插件同时常驻 | 容易快捷键冲突、提示冲突、上下文混乱 |
| 多个格式化插件无优先级 | 容易保存时反复改格式 |
| 不用的语言包 | 增加索引噪音与启动负担 |
| 多个接口调试插件 | 功能重复，配置分散 |

---

## 5. Cursor 四种模式指南

### 5.1 模式对比表

| 模式 | 核心目标 | 是否适合直接改代码 | 是否适合执行命令 | 最适合场景 | 使用风险 |
|---|---|---|---|---|---|
| AGENT | 让 Cursor 自主探索、修改、验证、推进任务 | 是 | 是 | 新功能开发、批量修改、多文件重构、自动化修复 | 范围太大时容易产生无关改动 |
| PLAN | 先分析问题、拆解步骤、形成实施方案 | 否，优先规划 | 低，通常以分析为主 | 复杂需求、跨模块改造、高风险任务前的方案确认 | 规划过大但不落地，容易耗时 |
| DEBUG | 聚焦定位根因、分析报错、收敛故障点 | 视情况而定，通常先定位再修 | 中 | 线上 Bug、联调异常、测试失败、环境问题排查 | 如果日志与复现信息不足，容易猜错方向 |
| ASK | 问答、解释、阅读、理解、学习 | 否 | 否或极少 | 理解代码、学习模块、问规范、确认方案前置知识 | 只能给建议，不能替你完成实际改动 |

### 5.2 场景选择表

| 场景 | 推荐模式 | 原因 |
|---|---|---|
| 先理解一个陌生模块 | ASK | 最适合读代码、问结构、问依赖关系 |
| 一个需求涉及多个模块，暂时不想直接改代码 | PLAN | 先拆解任务和风险，再决定是否执行 |
| 已经确认方案，准备让 Cursor 开始实现 | AGENT | 适合进入执行闭环，完成改代码、验证和收尾 |
| 测试失败但不知道根因 | DEBUG | 更适合从现象、日志、调用链倒推问题 |
| 后端接口 500 报错定位 | DEBUG -> PLAN/AGENT | 先定位，再修复 |
| 大范围重构或批量替换 | PLAN -> AGENT | 先规划边界，再执行更稳 |
| 只想确认某个规范、命令、配置 | ASK | 成本最低，不会引发额外改动 |

### 5.3 推荐工作流表

| 场景类型 | 推荐模式流转 |
|---|---|
| 新功能开发 | ASK（理解现有实现） -> PLAN（出方案） -> AGENT（执行） |
| 复杂重构 | ASK（梳理现状） -> PLAN（拆解步骤） -> AGENT（分批实施） |
| 问题排查 | DEBUG（定位根因） -> PLAN（确认修复范围） -> AGENT（落地修复） |
| 测试设计 | ASK（理解需求） -> PLAN（整理测试点） -> AGENT（生成或补充测试代码） |
| 日常轻问答 | ASK |

### 5.4 AGENT 模式最佳实践

| 建议 | 说明 |
|---|---|
| 先限定范围 | 明确文件、目录、模块，避免 Cursor 全仓随意探索 |
| 先给成功标准 | 比如“测试通过”“接口返回 200”“只改 3 个文件以内” |
| 先列计划再执行 | 即使在 AGENT 模式，也建议要求它先说明将修改哪些文件 |
| 小任务优先 | 比一次性要求“完成整个模块”更稳妥 |
| 每轮执行后验证 | 改完立即 lint、test、run，而不是堆积后统一处理 |

### 5.5 PLAN 模式最佳实践

| 建议 | 说明 |
|---|---|
| 用于高风险任务前置分析 | 比如数据库改造、权限改造、跨模块重构 |
| 要求输出文件清单和风险点 | 避免方案空泛 |
| 要求标明可回滚步骤 | 方便后续执行和评审 |
| 不要在 PLAN 阶段要完整代码 | 重点是方案和边界，不是一次写完 |
| 计划确认后再进入 AGENT | 形成“先想清楚，再让 AI 动手”的节奏 |

### 5.6 DEBUG 模式最佳实践

| 建议 | 说明 |
|---|---|
| 先提供现象 | 如报错信息、日志片段、失败截图、失败接口 |
| 给出复现步骤 | 没有复现条件，DEBUG 输出会不稳定 |
| 提供最近变更 | 最近提交、上线版本、配置变更通常是关键线索 |
| 要求按“可能原因 -> 验证方式 -> 修复建议”输出 | 便于人工快速判断 |
| 先定位根因再改代码 | 不要把 DEBUG 直接当修复模式使用 |

### 5.7 ASK 模式最佳实践

| 建议 | 说明 |
|---|---|
| 用于理解，不用于执行 | Ask 最适合问“是什么、为什么、在哪儿” |
| 适合新人和陌生模块学习 | 先问模块边界、数据流、依赖关系 |
| 适合拿来准备 Prompt | 先问清楚，再切换到 PLAN 或 AGENT |
| 问题要具体 | 比如“解释 auth 模块登录链路”优于“看看这个项目” |
| 让它输出摘要表 | 更适合沉淀成文档、评审说明、交接材料 |

### 5.8 四种模式避坑表

| 坑点 | 风险 | 建议 |
|---|---|---|
| 一上来就用 AGENT 做大任务 | 改动面过大、容易失控 | 先 PLAN 或 ASK，再进入 AGENT |
| 把 PLAN 当执行模式 | 只会一直规划，不落地 | 方案确认后切到 AGENT |
| DEBUG 时不给日志和复现步骤 | 根因判断漂移 | 至少提供错误现象、日志和最近变更 |
| ASK 阶段就要求改代码 | 模式和目标不匹配 | Ask 只做理解与建议 |
| 不做模式切换 | 同一个模式硬做所有事情，效率低 | 按“理解 -> 规划 -> 执行 -> 调试”切换 |

---

## 6. 后端开发最佳实践

### 6.1 后端开发工作流

| 阶段 | 推荐做法 |
|---|---|
| 理解需求 | 先让 Cursor 分析需求、涉及模块、风险点，再动手写代码 |
| 阅读代码 | 让 Cursor 先找相似实现，不要直接从零生成 |
| 实现代码 | 强调最小改动、复用现有模式、遵守分层 |
| 补齐质量项 | 要求补参数校验、日志、错误处理、测试建议 |
| 自检验证 | 先运行 lint / unit test / 本地接口验证，再提交 |

### 6.2 后端 Prompt 使用建议

| 场景 | 推荐 Prompt 方向 |
|---|---|
| 新增接口 | 明确输入、输出、权限、依赖系统、业务规则 |
| 修复 Bug | 明确现象、复现步骤、最近变更、期望结果 |
| 重构代码 | 强调保持行为不变、小步可回滚、优先补测试 |
| 性能优化 | 明确瓶颈、性能目标、约束条件、可接受改造范围 |

### 6.3 后端开发建议动作

| 建议 | 说明 |
|---|---|
| 先让 Cursor 找“相似实现” | 比直接让它生成新接口更稳 |
| 让 Cursor 先列改动文件清单 | 有助于控制变更范围 |
| 让 Cursor 解释为什么这么改 | 便于评审与知识沉淀 |
| 让 Cursor 同时输出测试点 | 减少“代码写了但测试没想清楚” |
| 大改动分两轮 | 第一轮只分析和方案，第二轮再写代码 |

### 6.4 后端开发推荐配置

| 配置项 | 推荐 |
|---|---|
| 保存时格式化 | 开启 |
| Lint 自动修复 | 可开启，但建议 explicit 或受控触发 |
| 项目 Rules | 必须配置 |
| `.cursorignore` | 必须配置 |
| 高风险命令 | 禁止让 Cursor 直接跑生产脚本、删库脚本、数据修复脚本 |

### 6.5 后端开发避坑表

| 坑点 | 风险 | 建议 |
|---|---|---|
| 直接让 Cursor 从零生成完整模块 | 容易不符合项目分层 | 先提供相似实现路径 |
| 没给清楚接口边界 | 返回值、错误码、日志会不一致 | 在 Prompt 中明确输入输出和异常情况 |
| 一次让它改太多文件 | 容易带来无关改动 | 先拆小任务 |
| 让 AI 直接跑危险命令 | 可能改坏数据或环境 | 建立命令白名单 |
| 不看生成代码就提交 | 隐性 bug 和设计问题很常见 | 必须人工 review |

---

## 7. 测试开发最佳实践

### 7.1 测试开发工作流

| 阶段 | 推荐做法 |
|---|---|
| 需求理解 | 先让 Cursor 输出测试点清单，而不是直接写测试代码 |
| 用例设计 | 按功能、边界、异常、兼容、回归分类 |
| 自动化实现 | 先写稳定主流程，再补边界场景 |
| 联调验证 | 配合 REST Client / Playwright / 现有测试框架做验证 |
| 回归复盘 | 让 Cursor 输出“易漏测场景”和“回归清单” |

### 7.2 测试 Prompt 使用建议

| 场景 | 推荐 Prompt 方向 |
|---|---|
| 测试用例设计 | 明确需求背景、角色、输入输出、依赖系统 |
| 缺陷复盘 | 明确问题描述、影响范围、触发条件、根因、修复方案 |
| 自动化脚本生成 | 明确测试框架、目录结构、已有基础类、断言风格 |
| 接口回归 | 明确接口清单、关键字段、鉴权与依赖条件 |

### 7.3 测试开发建议动作

| 建议 | 说明 |
|---|---|
| 先让 Cursor 生成测试点表格 | 比直接写自动化代码更稳妥 |
| 先写主流程用例 | 再扩展边界和异常用例 |
| 明确前置条件 | 否则生成的用例往往不可执行 |
| 把断言标准说清楚 | 避免 Cursor 只写“状态码 200”这种弱断言 |
| 让 Cursor 输出回归清单 | 方便测试完成后收口 |

### 7.4 测试开发推荐配置

| 配置项 | 推荐 |
|---|---|
| Coverage 插件 | 开启 |
| 测试面板 | 开启 Test Explorer 或语言自带测试面板 |
| 接口调试插件 | 建议统一用一个，例如 REST Client |
| 测试 Rules | 建议单独放在 `.cursor/rules/testing.mdc` |

### 7.5 测试开发避坑表

| 坑点 | 风险 | 建议 |
|---|---|---|
| 只让 Cursor 生成 happy path | 真实缺陷往往出在边界和异常 | Prompt 中强制要求边界与异常覆盖 |
| 自动化测试过度依赖文案文本 | 稳定性差，容易脆弱失败 | 优先用稳定选择器和明确断言 |
| 不说明测试框架与目录结构 | 生成的代码风格不一致 | 明确使用 pytest / JUnit / Playwright 等 |
| 不复查测试前置条件 | 用例写得漂亮但无法执行 | 强制输出前置条件和环境依赖 |
| 让 Cursor 一次性生成大量测试文件 | 维护成本高、质量波动大 | 按模块或按场景分批生成 |

---

## 8. 推荐的 Cursor 使用习惯

| 习惯 | 建议 |
|---|---|
| 小步提问 | 一次只解决一个明确问题 |
| 带路径提问 | 明确文件、模块、函数路径 |
| 带约束提问 | 明确技术栈、规范、测试要求、禁止事项 |
| 先分析再执行 | 高风险任务先做方案，不急着让它写代码 |
| 每次改动都验证 | 改完马上 lint / test / run |

推荐提问方式：

```text
请先阅读以下文件并理解现有实现，然后给出最小改动方案：
- src/module/a.ts
- src/module/b.ts

要求：
1. 保持现有分层和命名风格；
2. 优先复用已有工具函数；
3. 先输出会修改哪些文件以及原因；
4. 再输出代码；
5. 补充测试建议。
```

---

## 9. Cursor 使用避坑总表

| 问题 | 风险 | 建议 |
|---|---|---|
| 一上来导入所有扩展 | Cursor 启动慢、插件冲突多 | 先导入必需扩展，再逐步加 |
| 不配置 `.cursorignore` | 敏感文件和无关大文件进入 AI 上下文 | 项目初始化必须配置 |
| 不写 Rules | Cursor 不理解团队规范 | 至少配置后端规则和测试规则 |
| 同时开多个 AI 插件 | 快捷键冲突、建议冲突 | 团队主用 Cursor 时减少其他 AI 扩展常驻 |
| 让 Cursor 直接执行危险命令 | 可能误删、误改、误提交 | 仅允许白名单命令 |
| 把 Cursor 当自动正确 | 质量问题、架构问题、安全问题 | AI 结果必须经过人工复核 |
| Prompt 太模糊 | 生成结果不稳定 | 给足上下文、约束和成功标准 |
| 大仓不做索引治理 | 搜索慢、回答飘、上下文噪音大 | `.cursorignore` + 项目 Rules + 模块导航说明 一起做 |

---

## 10. 建议的团队落地清单

| 项目 | 是否建议 |
|---|---|
| 团队统一插件清单 | 建议 |
| 团队统一 `settings.json` 基线 | 建议 |
| 团队统一 `.cursorignore` 基线 | 建议 |
| 团队统一 `.cursor/rules/` 模板 | 建议 |
| 团队统一 Prompt 模板库 | 建议 |
| 团队 AI 使用白名单 / 禁止项 | 强烈建议 |
| 团队级试点复盘机制 | 强烈建议 |

---

## 11. 一句话总结

| 总结 |
|---|
| **Cursor 真正能带来稳定收益的前提，不是“装上就用”，而是先把安装、插件、Rules、忽略文件、工作流和风险边界一起配置好。** |
