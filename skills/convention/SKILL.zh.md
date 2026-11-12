---
name: convention
description: 项目约定与文档规范。适用于创建、编写或审查 README、文档结构或项目级约定，也适用于用户询问如何编写 README 或需要中英文双语文档的情况。
---

# 项目规范

项目约定与文档规范。

## README

项目 README 必须同时提供英文版（`README.md`）和中文版（`README.zh.md`），并遵循以下结构。

- 一个 `#`（H1）标题，内容为项目名称。
- 在 H1 下方紧接一行 `{{emoji}} {{description}}`。
- 如需列出技术栈，在简介下方紧接技术栈表格。
- 主体包含三个 `##`（H2）小节。英文版使用 Install、Usage、License，中文版使用安装、使用说明、使用许可。
- 如需补充内容，在对应的 H2 小节下使用 `###`（H3）标题。
- 其余内容使用 H3 或更低级别的标题。

### 示例

```md
# my-app

🚀 一个 React 应用

| 类别 | 技术栈    |
| ---- | --------- |
| 框架 | React     |
| UI   | shadcn/ui |
| 部署 | Vercel    |

## 安装

...

## 使用说明

### 开发

...

### 构建

...

## 使用许可

[MIT](https://opensource.org/licenses/MIT) © {{author}}
```
