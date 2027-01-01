# 本地 CLI 操作与回执

先用可信的 `runwove --help` 或 `node /绝对路径/packages/cli/bin/runwove.mjs --help` 核对可用命令。下文省略可执行文件。路径和正文按独立参数传递，不拼接可执行的 shell 文本。对项目操作显式传 `--project <项目目录> --json`，避免在 CLI 源码目录误建项目。

## 找回或开始

- 如果用户只记得名称，用 `project list <名称或项目ID> --json` 精确匹配。多个可用项目时展示路径和 ID 供选择。目录已移动时，对用户指定的新路径运行 `project index <目录> --json`，不要扫描其他目录。
- 继续现有项目先对选定路径调用 `status --verify`，核对 `projectId`、`runId`、包版本和待办。暂停时调用 `resume`。已完成或已取消的任务保留历史，开始新一轮前确认用户意图。
- 新项目用 `list --json` 查找本地包，已安装的版本用 `local:名称@版本`。用 `install <目录或 ZIP> --json` 预览新包。展示本地来源、版本、作者声明、大小、权限增减、工具和环境缺项。用户确认对应范围后追加 `--allow <planId>`。本地导入不会自动安装依赖或执行脚本，不代表允许使用账号。
- 用 `doctor <来源> --input topic=主题 --json` 预检样例。退出码 2 表示有当前阻塞项，1 表示操作失败。后续阶段的缺项可以延后。只传清单声明的普通字段，禁止传递密钥。
- 用 `project create <项目目录>` 建立新项目，再用 `run <来源> --input topic=主题` 创建运行。仅当用户要求关闭示例配音时追加 `--config voiceMode=none`。不重复执行 `run` 恢复项目。

## 推进一轮

对每次运行变更都附带 `--revision <revision> --request <requestId>`，值来自最近一次返回的同一项目和运行。回执里的 `receipt.requestId` 属于上一次操作。调用失败后核对状态，已有新修订时先对比差异。相同请求只重交相同结果，不能换一个请求 ID 强行重放旧审批。

| 观察到的状态 | 下一步 |
| --- | --- |
| `waiting_host` | 读取 `task.instructions`，按需用 `skill <别名>` 取技能。按 `expectedArtifacts` 生成文件，调用 `submit <产物ID> <项目内相对路径>`，用可重复的 `--from <上游ID>` 指明已确认的依赖 |
| `waiting_user` 且有 `pending` | 展示文件或预览，等用户针对该修订明确审阅。通过后调用 `approve`，返工调用 `reject <反馈>`。未获确认不自动批准 |
| `modified` 非空 | 文件与原登记不一致，核实用户意图。待审版本先退回，再重新登记。旧审批不能沿用 |
| `findings` 有 `blocking` | 只追问当前缺项，普通值用 `configure --input 名称=值` 或 `configure --config 名称=值` 补充。能力缺失时告知限制 |
| 当前阶段任务已完成 | 根据工作流和用户意图调用 `stage <阶段ID>`。全部必需产物确认后用 `finish`。如果仅要求写稿，到相应阶段就停下 |

明显的返工只处理受影响的修订，识别 `artifacts` 中的 `stale`。用户要求暂停或取消时分别使用 `pause`、`cancel`。结束时报告文件位置、待办和未执行的外部操作。

## 返工与对照

- 修改已确认的产物前，用 `artifact impact <产物ID>` 查看影响。结合 `via` 解释哪些下游需要复核，保留无关成果。预览不改变运行状态。
- 用 `history` 取得运行 ID。`artifact list` 列出指定运行的修订，`artifact show <产物ID> --at <产物修订号>` 读取已校验的历史文本。两者默认当前运行，查看归档时追加 `--run <运行ID>`。不要用当前工作文件冒充旧版。
- 用户需要取回媒体或大文件时，给 `show` 追加 `--output <同扩展名的新文件名>`，放在项目根目录。复用旧稿仍要重新登记和审阅，历史结果不授权新操作。

## 归档与卸载

- 工作流声明归档能力时，先调用 `bundle <产物ID> --from <上游ID>`，按需重复 `--from`。展示实际文件、总大小和输出路径。用户同意后在原命令追加 `--allow <planId>`，并带上本次预览的修订号和请求 ID。待审 ZIP 仍要展示给用户，归档授权不包含对外发送。
- 仅在用户要求卸载时，调用 `uninstall local:名称@版本 --json`，说明关联项目仅来自已登记的本机索引。确认范围后追加 `--allow <planId>`，无需运行修订号，保存并告知用户回执中的 `restoreFrom`。后续可用 `install <restoreFrom>` 预览并按同样的确认流程恢复原包，再核验项目。不会删除项目或释放保留包的磁盘空间。
- 计划变化时重新预览并征得同意。计划 ID 不能代表用户授权。

## 用户偏好

按需用 `memory list` 读取项目经验。获得跨范围读取授权后才用 `memory resolve`，可显式指定 `--group 名称`。明确的长期偏好用 `memory set 名称 内容 --scope 范围`，范围为 `project`、`group`、`workflow` 或 `user`。项目组操作须带 `--group`。这些命令单独管理记忆，不使用运行的修订号或请求 ID。
