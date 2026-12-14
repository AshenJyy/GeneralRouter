# Portable integration

The main agent estimates task weights using SKILL.md and returns task-profile.v3. The host normalizes the profile and ranks recorded model/effort capability vectors. The caller resolves the selected model to an actual tool/model ID and owns execution, effort fallback, dependency order and failures. GeneralRouter has no dispatcher or execution-permission layer.

Use the host's OpenAI API Platform credentials for GPT and Vertex AI credentials for Gemini. Keep API keys out of profiles, prompts, logs and Router configuration. Read `selected_model.api_model`, `reasoning_mode` and `request_options`. These settings do not include task input or authentication. For Vertex generateContent use the model in the endpoint and merge the supplied thinkingConfig into generationConfig. For fixed modes use the requested level when supported, otherwise disclose the provider default.

For GPT-6.3 Astra Persistent, use OpenAI Responses with `reasoning.experimental.persistent.deadline="24h"` and include the hosted `clock` tool alongside compatible tools. Omit all effort fields and truncation. Never send persistent as an effort. Do not use Conversations or Responses multi-agent. Repeat the settings and clock on continuations while retaining response history and the original deadline. If the tool lacks support, report incompatibility without silently switching modes. Record the actual mode as `reasoning_mode`, leaving effort unset for Persistent.

For DSH, see [DSH integration](dsh-integration.md). The same semantic contract can be exported for other planners:

```text
python scripts/build_prompt.py --output planner-prompt.md
python scripts/build_prompt.py --include-references --include-examples --output expanded-planner-prompt.md
python scripts/build_prompt.py --provider-format openai-responses --output output-format.json
```

These are developer exports, not mandatory task-time steps. Provider fragments describe output formatting only, not verified endpoint compatibility. Available fragment names: schema, openai-responses, openai-chat, claude-messages, gemini-interactions. The last targets Interactions, not GenerateContent.

The 12 authored semantic anchors are heuristic examples. Four historical AA Briefcase fits describe small-sample statistical associations and do not provide general task-difficulty calibration. No new benchmark, model call, runtime test or resource-saving result was produced for v0.1.13.
