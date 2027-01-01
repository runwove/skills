# Runwove Skills

本仓库独立维护 AI 工作台使用的 Runwove 入口技能。用户在当前会话中选择工作流、补充资料、审阅产物，并能从已保存的项目进度继续。

| 技能 | 用途 |
| --- | --- |
| [runwove](skills/runwove/SKILL.md) | 查找订阅或本地工作流，协调 Runwove Local 和当前工作台完成任务 |

目标交互示例：`$runwove 继续制作 Flash Share 视频，先给我听第一段配音。`

当前提供技能指引草案。订阅、安装、配置、执行和进度保存依赖 [Runwove Local](https://github.com/runwove/runwove) 的 CLI 或 MCP 实现。仅安装技能无法获得这些能力。

写稿、分镜等领域技能由工作流作者随包分发，后续也可引用独立发布的版本。入口技能按当前阶段读取 Runwove Local 已解析并获准使用的技能，无需把每个领域技能全局安装到工作台。

此仓库不收集用户项目、模型凭据或工作流运行产物。
