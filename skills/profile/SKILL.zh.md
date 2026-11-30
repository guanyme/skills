---
name: profile
description: 适用于新建或维护前后端项目、选择库、配置 JavaScript、TypeScript 或 Python 工具链、安装依赖、运行脚本、格式化、静态检查、测试、管理运行时版本、编写提交信息或代码注释和安装代理技能。包含 React、Next.js、TanStack Start、Vite SPA、uni-app、Hono 和 NestJS 等技术栈偏好，以及常用库、Git 语言约定、mise、ni、nr、npx、na、uv、uvx、oxlint、oxfmt、npx skills 与编码风格。避免使用全局 pip 安装。
---

# 个人开发规范

项目搭建、依赖管理和工具链选择的默认约定。

## 技术栈

| 类别     | 偏好                                                           |
| -------- | -------------------------------------------------------------- |
| 语言     | TypeScript                                                     |
| 前端框架 | React（Next.js、TanStack Start、Vite SPA），小程序使用 uni-app |
| UI 库    | shadcn/ui                                                      |
| 样式     | Tailwind CSS（含 uni-app）                                     |
| 桌面端   | Electron、Tauri                                                |
| 后端     | Hono、NestJS、Better Auth、Drizzle、Bun                        |
| 部署     | Docker（Compose）、Vercel、Cloudflare                          |

## UI 设计

浅色和深色模式都使用 `#3498db` 作为默认品牌色。

## 库选型

遇到相应场景时优先考虑下表中的库。如果项目已经为同一用途选用了其他库，沿用项目现有选型。

| 场景                                                  | 偏好                            |
| ----------------------------------------------------- | ------------------------------- |
| 全栈、SSR、内容站点和 SEO 站点                        | Next.js                         |
| 基于 TanStack Router 的全栈应用                       | TanStack Start                  |
| SPA（管理后台、桌面应用外壳）                         | Vite + TanStack Router          |
| UI 组件                                               | 基于 Base UI 的 shadcn/ui       |
| Next.js App Router、TanStack Start 和 Vite SPA 国际化 | Paraglide JS                    |
| 客户端状态                                            | Zustand                         |
| 异步数据获取和缓存                                    | TanStack Query                  |
| 无样式表格与数据网格                                  | TanStack Table                  |
| 类型安全的路由                                        | TanStack Router                 |
| 无样式表单                                            | TanStack Form                   |
| 长列表虚拟滚动                                        | TanStack Virtual                |
| 数据结构校验                                          | Zod                             |
| 日期处理                                              | date-fns                        |
| 拖放                                                  | dnd-kit                         |
| 流程图和节点编辑器                                    | React Flow（`@xyflow/react`）   |
| 图表                                                  | Recharts（通过 shadcn/ui 图表） |
| 动画                                                  | GSAP（`@gsap/react`）           |
| 大语言模型调用与流式输出                              | Vercel AI SDK                   |
| Markdown 和 AI 流式内容渲染                           | Streamdown                      |
| 性能优化                                              | React Compiler                  |
| 单元测试                                              | Vitest                          |
| 端到端测试                                            | Playwright                      |

## 工具链

| 类别           | 偏好                                                                                                             |
| -------------- | ---------------------------------------------------------------------------------------------------------------- |
| 安装依赖       | `ni`，希望优先使用本地缓存时用 `ni --prefer-offline`                                                             |
| 运行包脚本     | `nr <script>`，个人别名用于交互式操作                                                                            |
| 临时 Node 工具 | `npx <tool>`                                                                                                     |
| 创建脚手架     | 优先使用 tlyboy 模板（`starter` 技能）。使用通用脚手架时，手动用 `na create <name>`，代理用 `pnpm create <name>` |
| 检查和格式化   | oxlint、oxfmt                                                                                                    |
| Python 工具    | uv、uvx（避免全局 pip 安装）                                                                                     |
| 运行时版本     | mise（node、pnpm、yarn、java、ni）                                                                               |
| Windows 包管理 | Scoop。避免使用会向用户 PATH 添加较多条目的 winget                                                               |
| 编辑器         | VS Code + Vitesse Dark 主题                                                                                      |
| Shell          | Oh My Zsh + Starship                                                                                             |
| 字体           | FiraCode Nerd Font                                                                                               |
| Git            | 禁用 CRLF 自动转换，SSH 使用 Ed25519                                                                             |

## 命令习惯

macOS、Linux 和 Windows 上的个人交互式 shell 可以为常用 `nr` 脚本和项目导航定义短别名或函数。项目文档和自动化应使用明确的命令，避免依赖某个 shell 的别名语法。代理默认也使用明确的非交互式命令，用户指定使用别名时按其要求操作。

- 用 `ni` 安装依赖。
- 手动安装且希望优先使用本地缓存时，用 `ni --prefer-offline`。
- 不使用别名时，用 `nr <script>` 运行包脚本，脚本名称以项目为准。
- 如果新机器、服务器或 CI 环境未安装 `ni` 或 `nr`，直接使用项目在 `packageManager` 字段或锁文件中声明的包管理器，例如 `pnpm install` 和 `pnpm <script>`。
- 个人别名可能对应 `start`、`dev`、`build`、`build --watch`、`test`、`test -u`、`test --watch`、`watch`、`play`、`typecheck`、`lint`、`lint --fix` 和 `release` 等脚本。
- 项目导航可以使用 `~/i/<namespace>/<project>` 下的个人辅助命令，例如个人项目位于 `~/i/guanyme/`。
- 用 `npx <tool>` 临时运行 Node 工具。
- 新项目先查看 `starter` 技能，通过 giget 拉取 tlyboy 模板。Docker Compose 服务使用 `compose` 技能。
- 对支持的 `create-*` 脚手架，手动操作优先用 `na create <name>`。
- 代理以非交互方式搭建脚手架时用 `pnpm create <name>`，用户指定其他命令时按其要求操作。
- 使用 `uv` 管理 Python 依赖，用 `uvx` 临时运行 Python 工具。
- 通过 mise 安装全局 CLI，例如 `ni` 和 `npm:<package>` 条目，避免使用 `npm i -g`。
- 用 mise 管理运行时版本。全局默认值在 `~/.config/mise/config.toml`，项目可通过 `mise.toml`、`.node-version` 或 `package.json` 中的 `packageManager` 字段固定版本。
- mise 读取 `packageManager` 和 `devEngines`。依赖传统 `engines.node` 字段的项目应额外提供 `mise.toml` 或 `.node-version`。
- 脚本、systemd 单元、CI 等非交互环境使用 shim 的绝对路径（`~/.local/share/mise/shims/<tool>`）。`mise activate` 只在交互式 shell 中运行。
- **可执行文件路径应通过 shim 解析版本。** `.../node-versions/v24.15.0/installation/bin/node` 这类写死版本的路径会在运行时升级后失效。

## Git 提交与注释

- 使用 Conventional Commits 格式 `type(scope): subject`。`type` 始终使用英文，例如 `feat`、`fix`、`docs`、`chore`、`refactor`、`test` 和 `style`。
- 仓库的首个提交使用 `feat: initial`。
- 运行 `git remote get-url origin`，根据远程地址选择提交主题和代码注释的语言。

| 远程地址                 | 提交主题             | 代码注释             |
| ------------------------ | -------------------- | -------------------- |
| `github.com`（开源项目） | 英文                 | 英文                 |
| `codeup.aliyun.com`      | 中文                 | 中文                 |
| 其他或无远程地址         | 沿用提交历史中的语言 | 沿用现有代码中的语言 |

- 项目内的代理说明（`AGENTS.md`、`CLAUDE.md`）优先于这些默认约定。

## 代理技能

用 `npx skills` 管理技能。项目依赖的技术栈技能应随项目提供，方便克隆后直接使用。

| 范围         | 内容                                                   |
| ------------ | ------------------------------------------------------ |
| 全局（`-g`） | 个人规范（本仓库）、技能发现，以及本机所用工具的技能   |
| 项目         | 项目依赖的库和框架的技能，仅在使用对应依赖的项目中安装 |

- 为 Claude Code 和 Codex 安装项目技能：`npx skills add <source> -s '*' -a claude-code -a codex -y`。指定多个值时分别重复 `-s` 或 `-a`，逗号分隔的值无法解析。
- 技能的主副本放在 `.agents/skills/`，由 Codex 等通用代理读取。`.claude/skills/` 中的符号链接指向主副本。一起提交 `.agents/skills/`、`.claude/skills/` 和 `skills-lock.json`。
- 如果同一个来源为某个产品提供多份技能，安装该产品的全套技能。跳过仅供上游仓库维护者使用的技能（说明里提到 “this repository” 或内部工具）、针对项目已跨过版本的迁移技能，以及 `vercel-labs/agent-skills` 或 `stripe/ai` 等集合中项目用不到的技能。
- 完整移除技能时运行 `npx skills remove -s <name> -y`，省略 `-a`。加上 `-a` 只会移除指定代理的链接，技能副本和锁文件条目仍会保留。
- 升级依赖时，用 `npx skills update -p -y` 更新相关项目技能，并将技能更新与代码改动分开提交。

## 代码风格

| 类别   | 偏好     |
| ------ | -------- |
| 缩进   | 2 个空格 |
| 换行符 | LF       |
| 分号   | 省略     |
| 引号   | 单引号   |
