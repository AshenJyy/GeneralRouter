<p align="center"><strong>防止模型厂商针对测评集特化，测评集就要闭源。针对开源测评集，则必须参考多个然后计算模型排名的相对关系？当前所有router都缺一个完整公正闭源的测评集。</strong></p>

**Antigravity 应立刻开放反代，别再封号了。用的都是有上限的订阅额度，官方不应干涉用户选哪个 harness。**

我在通过反代使用 Antigravity 时遇到过三次封号，后来改用按量计费的 Vertex AI。**Gemini API 确实有免费层**。[Google 定价页](https://ai.google.dev/gemini-api/docs/pricing#gemini-helium)列明 Helium 的输入和输出都可免费使用。我之前在免费层调不了 Hydrogen，所以这次把它换成了 Helium。项目默认仍走 Vertex AI，费用以实际调用渠道为准。

**我认为订阅版 GPT-6.3 Astra 的性价比极高，尤其适合需要反复调试、持续迭代的开发工作。** 这是我对订阅价值的个人评价。项目中的 API 等效成本按 token 单价另算。

# GeneralRouter

[English](README.en.md) · 简体中文

GeneralRouter 是 DeepSeek Harness（DSH）的任务级模型选择插件，当前版本 **v0.1.19 experimental**。主 agent 提供任务向量，Router 返回模型、首选 effort 和评分理由；主 agent 使用已有工具执行。

[观看 43 秒实录](docs/demos/generalrouter-demo.mp4) · [演示记录](docs/demos/2026-10-30.md) · [核心算法](docs/CORE-ALGORITHM.md) · [架构决策](docs/DESIGN-DECISIONS.md) · [历史对照案例](docs/experiments/translation-ab-v2/README.md)

```mermaid
flowchart LR
    U[用户任务] --> P[主 agent + task-profile skill]
    P --> T[四维任务权重]
    T --> R[GeneralRouter 能力匹配]
    C[AA 模型能力快照] --> R
    R --> M[模型、effort、选择理由]
    M --> P
    P --> S[宿主工具调用 OpenAI / Vertex AI]
    S --> P
```

## 为什么做这个项目

不同模型的能力、可用额度和使用成本不同。项目尝试把子任务需求与模型能力进行明确的匹配，并保存真实交付结果供之后评估。目标是保质、缩短工期和减少受限模型用量；当前原型尚未证明这些目标已经实现。

**v0.1.13 按作者提出的边界收缩：Router 只选模。** 删除派发授权、原生入口限制、票据、任务状态锁和修复准备流程。调用工具、任务顺序与失败处理由主 agent 负责；失败后的修复沿用同模型并新开 subagent，不需要 Router 再次匹配。

## 数据与算法

- 模型分项成绩来自 **Artificial Analysis（AA）**，类别与综合比例参考其资料；不是本项目自行跑榜的结果。
- 从九维转为四维由项目作者提出，是核心架构调整。四维是 agentic、coding、knowledge/document、scientific reasoning；这不是 PCA 投影，也没有九维/四维效果对照。
- 默认候选池只保留 GPT-6.3 Astra、GPT-6.2 Sol、Gemini Helium 和 Gemini 4 Neon：Astra 5 档加 Persistent、Sol 5 档、Helium 5 档（minimal、low、medium、high、xhigh）、Neon 4 档，共 20 组。能力向量来自 AA v5.0.2 分项，匹配公式不变；20 组有评分不等于均已在 DSH 实机验证。模型向量见 [数据文件](data/model-vectors.v0.1.json)，来源见 [AA 分项快照](data/aa-components.v0.1.json) 与 [第三方署名](THIRD_PARTY_NOTICES.md)。
- 普通任务权重由主 agent 依据四维定义及 12 个人工语义锚点估计；非负、总和为 1。任务权重表达能力侧重，不代表难度或成功率。
- 匹配保留 0.4 综合先验，按加权点积及缺项覆盖规则排名；成本、时间和难度尚未加入评分。

详见 [核心算法](docs/CORE-ALGORITHM.md)、[架构决策](docs/DESIGN-DECISIONS.md)。四个历史 AA Briefcase 拟合锚点仅是小样本参考，不构成通用任务校准。

## 使用

主 agent 调用 `generalrouter_match(profile_json, original_request, task_id?, detail?)`。单任务返回 `selected_model`、`selection` 和 `worker_request`；多任务返回 `tasks`。`detail: true` 提供候选排名。保存成功时可用 `profile_id` 复用，也可直接提交新计划。

GPT 走 OpenAI API Platform 的 Responses API，Gemini 走 Vertex AI 的 generateContent。API Key 只在宿主调用工具中配置。Router 不读取密钥或查询订阅额度，旧 quota 和 quota_file 字段会被忽略。用量归属默认使用 `openai` 和 `vertex`，宿主名称不同可在 `host.local.json` 的 `routes` 中覆盖 provider。

主 agent 读取 `selected_model.api_model` 和 `request_options`，另行提供任务输入和凭据。固定档使用 OpenAI 的 `reasoning.effort` 或 Vertex AI 的 `generationConfig.thinkingConfig.thinkingLevel`。Astra 的 [Persistent 模式](https://developers.openai.com/api/docs/guides/persistent-reasoning) 单独参与评分，最长 24 小时，可能增加用量。该模式要求单独的 Responses 请求，设置 `reasoning.experimental.persistent.deadline="24h"`，工具列表包含 `{"type":"clock"}`，省略 effort 和 truncation。续接时保留上下文、原截止时间、推理设置和 clock。不兼容 Conversations 或 Responses 内置多代理。工具不支持时报告原因，不自动降档。

选中某模型不等于已经调用成功。

`generalrouter_record_result`、`generalrouter_status`、`generalrouter_report` 是可选记录工具。`selection_id` 是记录关联，不是票据。自动用量只覆盖收到的 DSH 会话事件；插件子 agent 不暴露的 token 数据保持 unknown，报告为观测小计而非保证完整的全流程账单。

## 已有证据

**历史演示（2026-10-30，v0.1.13）：** 一个 CSV 汇总网页任务获得四维权重 `(0, 1, 0, 0)`，Router 对 12 组配置评分并推荐 Argon/high。主 agent 通过现有 Antigravity 插件调用一个 worker，交付网页；用户实际点击 Load example 和 Calculate，确认结果为有效行 2、无效行 2、平均分 15。插件采用自身默认配置，实际 worker 型号与 effort 未确认，用量也不完整。这次验证了一个任务的推荐到交付流程，未验证修复分支，也没有产生新的性能对照结论。见 [演示与边界](docs/demos/2026-10-30.md)。

**历史对照（v0.1.7）：**

v0.1.7 做过一次浏览器翻译扩展的配对开发案例。B 组减少约 55.8% 的 GPT 路由 token，但总 token 增加、开发回合更长，目录翻译也未达标，因此没有达成保质和缩短工期目标。该次 12 组均被评分，11 组被旧原生允许列表预筛选排除，实际只执行了 Flash；不能描述为跨三个入口选出了最优模型。

见 [实验报告](docs/experiments/translation-ab-v2/README.md) 和 [原始汇总](docs/experiments/translation-ab-v2/results.json)。历史结果不因新版架构改变而改写；一次当前版本演示也不能证明普遍质量、速度或成本收益。

## 安装

使用 DSH App 的 **Add plugin** 添加 [dsh-generalrouter-0.1.19.tgz](https://github.com/AshenJyy/GeneralRouter/releases/download/v0.1.19/dsh-generalrouter-0.1.19.tgz) 的本机绝对路径。需要 Python 3，Windows 默认 `py -3`。源码目录内运行 `py -3 scripts/package_dsh_plugin.py` 可生成安装包；不会自动安装或运行模型。

插件不限制 DSH 版本。能否加载和运行仍取决于宿主提供的接口。[安装说明](dsh-generalrouter/README.zh-CN.md) · [兼容记录](docs/DSH-COMPATIBILITY.md) · [同模型修复交接](docs/REPAIR-HANDOFF.md)

模型调用使用现有 DSH/插件配置。工作区与共享配置自动定位，记录留在实际工作区；更新后新建会话，避免旧系统提示继续要求票据或原生派发。
