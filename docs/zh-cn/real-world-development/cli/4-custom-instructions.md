---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "查看存储库指令、添加文档标准，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果某项任务需要以特定方式完成，就要确保 Copilot 能获取相应指导。[指令文件][instruction-files]不仅描述你希望生成什么代码，还会说明代码应该如何组织。现在你已经构建了筛选功能，接下来将查看 Copilot 使用的指令、添加文档标准并将其应用于代码。

本课将：

- 了解存储库指令和按路径限定的指令文件如何传递给智能体。
- 更新指令文件，确保遵循编码标准。
- 了解指令文件如何影响代码。

## 场景

Tailspin Toys 有一套开发实践准则和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 记录用途、参数和返回值（如有可注入的 `db` 参数也应说明）。
- 可重复使用的 Astro 组件应记录 `Props` 接口约定；相关代码更改时，注释也应同步更新。
- 保留现有格式和 lint 指南。

使用指令文件，可以确保 Copilot 获取正确的信息，并按照这些实践要求完成任务。

## 指令文件

自定义指令可以向 Copilot 提供上下文和偏好设置，帮助它更好地理解你的编码风格和要求。它可以引导 Copilot 提供更符合需求的建议和代码片段。你可以指定偏好的编码约定、库，甚至希望添加的注释类型。指令可以应用于整个存储库，也可以针对特定文件类型或任务。

指令文件分为两种：

- `.github/copilot-instructions.md` 是单个指令文件，会随该存储库的**每个**请求一起发送给 Copilot。此文件应包含对大多数请求都适用的项目级信息。
- `.github/instructions/*.instructions.md` 文件用于针对特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他指令格式及其支持情况会因环境而异。依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览本项目中的自定义指令文件

入门项目已附带一组指令文件。在更改之前，先浏览现有文件并了解它们的作用。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，注意其中对项目的简要介绍和编码指导。这些指令适用于 Copilot 在此存储库中的每次交互。
4. 打开 `.github/instructions` 文件夹并查看其中的文件。注意其中有 Astro、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它通过 glob 模式确定指令适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它指向其他指令文件和项目现有文件的链接。这样可以将较大的指令集拆分成更小、可重复使用的文件，并为 Copilot 提供生成代码时可参考的示例。

## 更新指令以符合团队准则

现有文件已经提供了不错的指导，但还缺少一项内容。现在修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 章节，应该接近第 35 行。
2. 在该章节最后一条后面添加以下内容：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 应用更新后的指导

Copilot CLI 会在对话启动时读取存储库指令。更新指令后，退出并恢复筛选功能对话，让 Copilot 在不丢失功能上下文的情况下读取新指导。

1. 如果筛选功能对话仍处于打开状态，输入 `/exit` 关闭。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选功能对话，并确认检出的是 `game-filters-cli` 分支。
3. 请求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`，检查更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确说明代码行为。

## 总结和后续步骤

你了解了 Copilot 如何读取指令文件，并将新标准应用于功能代码。具体来说，你：

- 浏览了存储库指令和按路径限定的指令文件如何传递给智能体。
- 更新了指令文件，确保遵循编码标准。
- 了解了指令文件如何影响代码。

接下来，[自定义并运行可重复使用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
