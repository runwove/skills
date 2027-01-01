# Runwove Skills

本仓库独立维护 AI 工作台使用的 Runwove 入口技能。用户在当前会话中选择工作流、补充资料、审阅产物，并能从已保存的项目进度继续。

| 技能 | 用途 |
| --- | --- |
| [runwove](skills/runwove/SKILL.md) | 查找订阅或本地工作流，协调 Runwove Local 和当前工作台完成任务 |

目标交互示例：`$runwove 继续制作 Flash Share 视频，先给我听第一段配音。`

日常操作优先使用 [Runwove Local](https://github.com/runwove/runwove) 的可信 CLI。无需常开网页或配置 MCP。将整个 `skills/runwove/` 目录交给工作台，保留 `references/`。根据本地安装方式，向工作台提供 CLI 脚本的绝对路径，由 Node.js 启动。

- [本机预览包](https://github.com/runwove/runwove/blob/main/scripts/preview.md)解压后在该目录执行 `pnpm install --ignore-scripts`，使用 `node_modules/runwove/bin/runwove.mjs`。
- 源码安装在主仓库执行 `pnpm install --frozen-lockfile` 和 `pnpm build`，使用 `packages/cli/bin/runwove.mjs`。
- 用 `node <脚本绝对路径> --version` 核对版本。无参数进入本机设置。可选的 MCP 和 CLI 使用同一版本和同一数据目录。

试用时可在会话中指定主仓库的 `examples/video-production` 目录和新项目位置，要求先写稿、关闭配音。工作台展示文稿，等你确认再进入后续阶段。已有项目按名称继续，进度来自本机项目记录。云端订阅仍在规划中。

本机 Web 用于服务连接、授权、付费确认和特殊交互。试用 [视频参数示例](https://github.com/runwove/runwove/tree/main/examples/video-settings) 时，工作台可按需打开参数表单或封面预览。页面提交或取消后，仍在原会话中继续。发布者只能声明平台提供的组件。新增 MiniMax 连接时，支持 `provider add minimax` 的 CLI 可直接打开平台内置的添加页，密钥只在本机填写。工作台还可用 `provider bind` 和 `provider sample` 分别打开项目授权和单次试音确认页。用户在浏览器作出决定后，回到原会话审阅结果。

支持 MCP 的工作台可按 [本地接入指南](https://github.com/runwove/runwove/blob/main/packages/mcp/README.md) 配置 stdio 命令。用与本地 Web 相同的数据目录连接，默认可找回 Web 新建的项目。需要指定其他位置的已有项目时，启动服务时传入 `--project` 和绝对路径。

写稿、分镜等领域技能由工作流作者随包分发，后续也可引用独立发布的版本。入口技能按当前阶段读取 Runwove Local 已解析并获准使用的技能，无需把每个领域技能全局安装到工作台。

此仓库不收集用户项目、模型凭据或工作流运行产物。
