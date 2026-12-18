# GeneralRouter 安装与使用

当前版本 **v0.1.19 experimental**。Router 只负责根据任务向量选出模型与推理模式，并解释评分。主 agent 使用自己已有的原生、Codex 或 Antigravity 插件工具执行。Router 不再绑定 ECPA、不签票据、不拦截调用，也不管理任务顺序和修复流程。

## 安装

通过 DSH App 内 **Add plugin** 添加本机完整路径 `E:/GeneralRouter/dsh-generalrouter-0.1.19.tgz`，安装并启用。旧版通过 App 插件管理更新后新建会话，避免旧会话仍带着原生派发要求。无需运行安装脚本或复制源码仓库。

包采用官方 npm tarball 格式，自带 JavaScript 入口、Python 匹配代码、数据与 skill；本机需有 Python 3，Windows 默认 `py -3`。插件不限制 DSH 版本，实际兼容性取决于宿主接口。v0.1.15 已按 rc.5 的 subagent 名称目录解析委派子会话，并在 Desktop profile（0.2.2-rc.5）验证安装与加载。该记录仅适用于当时的版本。

## 配置

`projectRoot` 与 `hostConfig` 默认留空。项目根目录跟随 DSH 主会话工作区；配置按内置默认、`$DSH_HOME/generalrouter/host.local.json`、项目根目录 `host.local.json` 顺序读取。未设置 DSH_HOME 时使用 `~/.dsh`。切换工作区后新建会话即可。

模型调用工具的登录、模型 ID 和权限由现有 DSH/插件配置提供，GeneralRouter 不修改它们。旧 routes 映射保留用于识别已观测用量的价格，已不决定选模、调用工具或 provider。项目/个人同名 skill 优先于包内版本，旧覆盖需同步新版内容。

GPT 走 OpenAI API Platform 的 Responses API，Gemini 走 Vertex AI 的 generateContent。API Key 只在宿主调用工具中配置。Router 不读取密钥或查询订阅额度，旧 quota 和 quota_file 字段会被忽略。用量归属默认使用 `openai` 和 `vertex`，宿主名称不同可在 `host.local.json` 的 `routes` 中覆盖 provider。

主 agent 读取 `selected_model.api_model` 和 `request_options`，另行提供任务输入和凭据。固定档使用 OpenAI 的 `reasoning.effort` 或 Vertex AI 的 `generationConfig.thinkingConfig.thinkingLevel`。Astra 的 [Persistent 模式](https://developers.openai.com/api/docs/guides/persistent-reasoning) 单独参与评分，最长 24 小时，可能增加用量。该模式要求单独的 Responses 请求，设置 `reasoning.experimental.persistent.deadline="24h"`，工具列表包含 `{"type":"clock"}`，省略 effort 和 truncation。续接时保留上下文、原截止时间、推理设置和 clock。不兼容 Conversations 或 Responses 内置多代理。工具不支持时报告原因，不自动降档。

## 使用

1. 主 agent 用 `generalrouter-task-profile` 准备四维任务权重，调用 `generalrouter_match`。
2. Router 返回模型、推理模式、匹配分数和理由；`detail: true` 可看所有候选。主 agent 自己选择对应调用工具。仅固定档允许在不支持时使用 default 并说明。
3. 失败由主 agent 处理；修复沿用同模型、新开 subagent，并交接简短 memento。无需经过 Router 授权、准备或再次匹配。

首次可提交完整 profile，后续可用 `profile_id` 复用；也可以直接提交新计划。`selection_id` 只是可选记录关联，不是票据，不用放进 worker 提示词。

`generalrouter_record_result` 可保存主 agent 报告的执行与验收结果；`generalrouter_status`、`generalrouter_report` 均为可选。记录不是测试。自动用量仅覆盖插件收到的 DSH 会话事件，外部插件若不提供 token 事件则保持 unknown；报告是已观测小计，不保证全流程完整。价格按保存的 API 单价换算，不是订阅账单。

## 构建与边界

在项目根目录运行 `py -3 scripts/package_dsh_plugin.py` 仅生成安装包与说明。v0.1.19 将 Hydrogen 换为 Gemini Helium，覆盖 minimal、low、medium、high、xhigh 五档，候选池共 20 组。v0.1.18 移除 DSH 宿主和两个 DSH peer 依赖的版本限制。v0.1.17 新增 Astra Persistent，共 19 组配置，移除 ECPA 额度连接。v0.1.16 将 GPT-6.2 Astra 替换为 GPT-6.3 Astra，按 low、medium、high、xhigh、max 五档分别更新 AA 分项、能力向量和价格记录。其余 13 组配置与评分公式不变。v0.1.15 将宿主范围提升到 0.2.2-rc.5，委派子会话改按 rc.5 的 `subagent/catalog` 名称目录解析（委派结果自 0.2.2 起返回名称而非 `subagentId`），并纳入 Cursor / Grok / OpenCode 委派工具的被动观察；匹配公式不变。v0.1.14 默认仅含 GPT-6.2 Astra、GPT-6.2 Sol、Gemini 4 Hydrogen 和 Gemini 4 Neon（共 18 个模型/effort 配置）；更新 AA 分项但保留四维匹配公式。v0.1.13 删除执行管控。随后一次[真实演示](../docs/demos/2026-10-30.md)记录了推荐、Antigravity worker 调用、HTML 交付和用户固定样例验收；实际 worker 模型/effort 与完整用量仍未确认，修复分支未验证。历史实验记录未改写，也没有新的性能对照结论。
