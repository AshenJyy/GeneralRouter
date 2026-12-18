# DSH integration — v0.1.19

GeneralRouter is a selector. DSH and its main agent own execution.

1. Call `generalrouter_match(profile_json, original_request, task_id?, detail?)` with task-profile.v3. Alternatively reuse a saved `profile_id`.
2. Read `selected_model`, `selection` and `worker_request` for a single task; multiple tasks are returned under `tasks`.
3. Use the host's OpenAI API Platform credentials for GPT and Vertex AI credentials for Gemini. Keep API keys out of profiles, prompts, logs and Router configuration. Read `selected_model.api_model`, `reasoning_mode` and `request_options`. These settings do not include task input or authentication. For Vertex generateContent use the model in the endpoint and merge the supplied thinkingConfig into generationConfig. For fixed modes use the requested level when supported, otherwise disclose the provider default.

For GPT-6.3 Astra Persistent, use OpenAI Responses with `reasoning.experimental.persistent.deadline="24h"` and include the hosted `clock` tool alongside compatible tools. Omit all effort fields and truncation. Never send persistent as an effort. Do not use Conversations or Responses multi-agent. Repeat the settings and clock on continuations while retaining response history and the original deadline. If the tool lacks support, report incompatibility without silently switching modes. Record the actual mode as `reasoning_mode`, leaving effort unset for Persistent.

New/revised plans are accepted directly. Dependencies remain planning information for the main agent. Repairs use the same model in a fresh worker with a concise memento; they do not require another Router call.

Optional tools:
- `generalrouter_record_result`: link a saved selection to a parent-reported result and evidence. Optional identity fields are `tool_name`, `provider`, `model`, `effort`, `reasoning_mode`, `child_session_id`. Reports distinguish these assertions from observed provider usage.
- `generalrouter_status`: saved records, no execution gate.
- `generalrouter_report`: passive DSH usage and recorded results. An external plugin may not publish its request/token events, so unobserved worker usage remains unknown.

The old prepare-repair, append-task, release and record-acceptance tools have been removed. Historical run files remain readable. No tool guard or pre-execute handler is installed. Failed recording does not prevent the main agent from using another tool.

The package sets no DSH version bounds. Host interfaces must still be compatible. Provider execution is unverified.
