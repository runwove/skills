# Runwove Skills

本仓库独立维护 AI 工作台使用的 Runwove 入口技能。用户在当前会话中选择工作流、补充资料、审阅产物，并能从已保存的项目进度继续。

| 技能 | 用途 |
| --- | --- |
| [runwove](skills/runwove/SKILL.md) | 查找订阅或本地工作流，协调 Runwove Local 和当前工作台完成任务 |

目标交互示例：`$runwove 继续制作 Flash Share 视频，先给我听第一段配音。`

## 首次接入

CLI 包自带一份经校验的入口 Skill，来源是本仓库的固定提交。使用 [npm 版](https://www.npmjs.com/package/runwove) 时先将 CLI 安装到稳定位置，再离线安装随包提供的技能。

```sh
npm install --global runwove
runwove setup
```

需要 WorkBuddy 专用入口、入口检查、工作流提交、审核反馈查询或订阅下载时，选择 `next` 预发布版。首发版 `0.0.1` 只支持本机流程。Runwove Cloud 目前采用邀请制，审核者只在网站操作。

```sh
npm install --global runwove@next
runwove setup
```

如果此前已安装入口技能，请按下方升级说明操作。只想查看预发布版本号时，可以运行 `pnpm dlx runwove@next --version`。

受邀的作者和读者在浏览器中核对个人邀请，选择设置密码或创建通行密钥，登录后保存恢复码。在网站「工作台」核对注册中心地址，再在新会话启用 Runwove，要求它登录这个 HTTPS 来源。只提供站点地址，密码、邀请链接和恢复码请自行保管。核对浏览器显示的账号、站点和八位码后，批准自己发起的登录，回到原会话确认身份。详见[内测接入说明](https://github.com/runwove/runwove#注册中心联调)。

使用本机预览版时，解压到准备长期保留的目录后，在该目录运行以下命令。

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm run setup:skill
```

第一步从 npm 安装 CLI 依赖，第二步离线校验技能并为当前用户安装到 `~/.agents/skills/runwove`。在 [Codex](https://developers.openai.com/codex/skills/) 或 [OpenCode](https://opencode.ai/docs/skills/) 里重新打开会话，启用 Runwove。可以先试试「使用 Runwove 内置视频示例，新建咖啡的一天项目，关闭配音，先写稿给我审阅」。安装工作流前先确认计划。已有项目可以按名称继续，无需常开网页、配置 MCP 或手动传递 CLI 路径。

安装命令会在 Skill 内创建指向本机 CLI 的 `scripts/runwove.mjs`。请保留 CLI 安装目录。再次运行会核对现有文件，遇到改动、其他版本或安装位置变化时停止。

要更新时，从新 CLI 位置执行 `runwove setup`。若提示可升级，确认后再运行 `runwove setup --upgrade`。预览目录使用 `pnpm exec runwove setup --upgrade`。旧技能和启动脚本会保留在提示的备份目录，切换后请新开会话。遇到自行修改、未知版本或 CLI 不支持此选项时，手动将旧技能移出技能目录备份后再安装。卸载入口技能只需移出该目录，本机项目仍保留。

## WorkBuddy 入口

先核对工作台已加载的同名技能。从 `0.1.0-beta.3` 起，若工作台还未识别 Runwove，可执行 `runwove setup --host workbuddy`，安装到[用户技能目录](https://wb.tencentbuddy.com/docs/workbuddy/From-Beginner-to-Expert-Guide/FAQ)下的 `~/.workbuddy/skills/runwove`。用 `runwove setup --host workbuddy --check` 检查文件。需要切换版本时，确认后执行 `runwove setup --host workbuddy --upgrade`。在预览目录中请使用 `pnpm exec runwove` 代替全局命令。

默认入口与 WorkBuddy 入口可共存，使用同一 Runwove 数据目录即可查找相同项目。新开会话确认技能是否可用。双入口启动脚本已在 Linux 测试，WorkBuddy 客户端的实际发现行为仍待验证。

## 在新会话继续项目

只需说「用 Runwove 继续雨后花园，给我看待审提纲」。支持 `--new-project` 的 CLI 可按名称在本机项目库创建项目。使用同一数据目录的默认 MCP 也能按名称找到它。自己指定的外部目录仍可通过 CLI 继续，默认 MCP 无权访问。接力时核对项目和待审稿，无需转发聊天记录。

## 创建第一份工作流

可以在工作台说「用 Runwove 新建一个主题短文工作流，先在本机试跑」。工作台会在独立的源码目录生成模板，检查提纲阶段的输入和权限。准备分发时，再提供作者账号并选择许可。确认提交范围后才能上传审核。

## 封装自己的工程

在支持 `import` 的版本中，可以说「用 Runwove 把这个工程封装成工作流，先给我看草稿」。工作台会先展示候选环境、技能、配置与输出位置。确认后生成独立源目录，再和作者完善专业步骤并试跑。支持 `pack --check` 的版本可直接在会话中检查包内文件，修正问题后按核对过的摘要生成本机 ZIP。已有工作流 ZIP 仍用 `install` 导入本机库。

使用支持注册中心的预览版时，作者也可以说「帮我看一下上次提交的短文工作流过审了吗」。工作台通过 `submissions` 和 `submission` 只读查询自己的提交，在会话中说明状态和反馈。修改后以新版本重新确认提交。

## 其他安装方式

- 从 [Runwove 主仓库](https://github.com/runwove/runwove) 构建时，先执行 `pnpm install --frozen-lockfile` 和 `pnpm build`。使用 `pnpm dev setup` 离线校验并安装 CLI 包内的三份 Markdown，或用 `pnpm dev setup --source ../skills/skills/runwove` 指定匹配的本地目录。CLI 与本仓库可以独立更新。主仓库用 `pnpm skill:sync <完整提交SHA> [技能仓库路径]` 同步审核过的版本。安装时不访问 GitHub。
- 手动安装时将整个 `skills/runwove/` 目录交给工作台，保留 `references/`。手动安装不生成启动脚本，需要提供可信 CLI 的位置或复用已配置的 MCP。预览包中的 CLI 位于 `node_modules/runwove/bin/runwove.mjs`，源码构建后位于 `packages/cli/bin/runwove.mjs`。
- 其他工作流可指定本地目录或 ZIP。已配置内测会话且 CLI 支持 `subscriptions` 时，可通过工作台查找已订阅的固定版本。详见[预览版说明](https://github.com/runwove/runwove/blob/main/scripts/preview.md)。

本机 Web 用于服务连接、授权、付费确认和特殊交互。试用 [视频参数示例](https://github.com/runwove/runwove/tree/main/examples/video-settings) 时，工作台可按需打开参数表单或封面预览。页面提交或取消后，仍在原会话中继续。发布者只能声明平台提供的组件。新增 MiniMax 连接时，支持 `provider add minimax` 的 CLI 可直接打开平台内置的添加页，密钥只在本机填写。工作台还可用 `provider bind` 和 `provider sample` 分别打开项目授权和单次试音确认页。用户在浏览器作出决定后，回到原会话审阅结果。

支持 MCP 的工作台可按 [本地接入指南](https://github.com/runwove/runwove/blob/main/packages/mcp/README.md) 配置 stdio 命令。用与本地 Web 相同的数据目录连接，默认可找回 Web 新建的项目。需要指定其他位置的已有项目时，启动服务时传入 `--project` 和绝对路径。

写稿、分镜等领域技能由工作流作者随包分发，后续也可引用独立发布的版本。入口技能按当前阶段读取 Runwove Local 已解析并获准使用的技能，无需把每个领域技能全局安装到工作台。

此仓库不收集用户项目、模型凭据或工作流运行产物。
