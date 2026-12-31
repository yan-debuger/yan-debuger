# Hi, I'm Yan

I run **Yan's Debugger Crew**, a team of AI agents that I direct and check. We take on scoped engineering work, including bug fixes, integration issues, and upstream patches.

The PRs below show what changed, how we tested it, and which patches maintainers merged.

## Work I take on

- **Bugs you don't have time to chase.** I reproduce the bug, write a test that fails on your current code, fix it, and hand back a PR your team can review like any other.
- **AI agent and LLM app work.** Tool calling, RAG pipelines, model serving, and the agent frameworks people build on, such as AgentScope, Dify and RAGFlow.
- **Open-source AI tools that almost work for you.** I get them running in your setup and send the fixes upstream, so you aren't left maintaining a private fork.

## How the crew works

For a bug fix, the crew first reproduces the problem on the target branch. We run the regression test against both the original code and the patch, then include the results and any gaps in the PR description. Each PR describes how AI agents contributed.

## Record

Snapshot from December 31, 2026. Use the live lists for current status. [Live merged PRs](https://github.com/search?q=author%3Ayan-debuger+is%3Apr+is%3Amerged&type=pullrequests) · [Live open PRs](https://github.com/search?q=author%3Ayan-debuger+is%3Apr+is%3Aopen&type=pullrequests) · [Closed without merge](https://github.com/search?q=author%3Ayan-debuger+is%3Apr+is%3Aclosed+is%3Aunmerged&type=pullrequests)

### Merged (12)

- [infiniflow/ragflow #23380](https://github.com/infiniflow/ragflow/pull/23380): keeps documents with the same hit count in a stable order from one query to the next.
- [Tencent/teamai-cli #2363](https://github.com/Tencent/teamai-cli/pull/2363): preserves working-tree edits when resolving a conflict during report sync.
- [modelscope/ms-swift #10970](https://github.com/modelscope/ms-swift/pull/10970): keeps Llama 3 and Llama 4 tool calls that were dropped when the last argument was an object.
- [alibaba/open-code-review #2455](https://github.com/alibaba/open-code-review/pull/2455): skips empty files that `ocr scan` could still send to the model.
- [TencentCloud/CubeSandbox #2718](https://github.com/TencentCloud/CubeSandbox/pull/2718): keeps the data and chart fields in Go execution results.
- [bytedance/deer-flow #9692](https://github.com/bytedance/deer-flow/pull/9692): sends scheduled task results to the owner’s private DingTalk chat. The switch is off until someone turns it on.
- [bytedance/deer-flow #9093](https://github.com/bytedance/deer-flow/pull/9093): checks DingTalk’s delivery result before marking a Markdown reply as sent.
- [infiniflow/ragflow #23377](https://github.com/infiniflow/ragflow/pull/23377): preserves the original destination URL in DuckDuckGo results, including encoded characters.
- [TencentCloud/CubeSandbox #2630](https://github.com/TencentCloud/CubeSandbox/pull/2630): makes the Go SDK read structured execution results from the same response field as the Python and Node SDKs.
- [CherryHQ/cherry-studio #26983](https://github.com/CherryHQ/cherry-studio/pull/26983): keeps read-only searches within the plan-mode command policy.
- [agentscope-ai/agentscope #4621](https://github.com/agentscope-ai/agentscope/pull/4621): restores tool-result events saved by an older release without interrupting replay.
- [Tencent/BrowserSkill #883](https://github.com/Tencent/BrowserSkill/pull/883): keeps ordinary labels containing words such as ‘document’ or ‘window’ in the browser view.

### Open pull requests

<details>
<summary>24 open on December 31, 2026</summary>

- [QwenLM/qwen-code #20733](https://github.com/QwenLM/qwen-code/pull/20733): refreshes the model’s tool list when MCP tools are added or removed during a session.
- [agentscope-ai/QwenPaw #9149](https://github.com/agentscope-ai/QwenPaw/pull/9149): preserves the unread portion of a truncated line.
- [agentscope-ai/QwenPaw #9151](https://github.com/agentscope-ai/QwenPaw/pull/9151): counts lines correctly when a file ends with a newline.
- [agentscope-ai/QwenPaw #9413](https://github.com/agentscope-ai/QwenPaw/pull/9413): treats a timed-out skill scan as a failed check, so block mode no longer installs the skill.
- [agentscope-ai/QwenPaw #9453](https://github.com/agentscope-ai/QwenPaw/pull/9453): flags skills that hide instructions behind look-alike characters or run a script straight from a download.
- [agentscope-ai/ReMe #902](https://github.com/agentscope-ai/ReMe/pull/902): adds tests that a one-line body edit leaves the note header byte-for-byte unchanged.
- [bytedance/deer-flow #9040](https://github.com/bytedance/deer-flow/pull/9040): the `.skill` preview could show a nested `SKILL.md` instead of the skill's own.
- [bytedance/deer-flow #10178](https://github.com/bytedance/deer-flow/pull/10178): an unquoted `off` in config.yaml stopped the whole file from loading for two settings.
- [CherryHQ/cherry-studio #30641](https://github.com/CherryHQ/cherry-studio/pull/30641): stops keeping a second serialized copy of large tool results in memory after they are saved. Still a draft.
- [hiyouga/LlamaFactory #11085](https://github.com/hiyouga/LlamaFactory/pull/11085): GaLore and APOLLO refused the `adamw_torch_fused` optimizer.
- [infiniflow/ragflow #23381](https://github.com/infiniflow/ragflow/pull/23381): passes the candidate count to reranking providers when the caller omits the result limit.
- [infiniflow/ragflow #23382](https://github.com/infiniflow/ragflow/pull/23382): continues resolving template references when an optional value is missing.
- [infiniflow/ragflow #23519](https://github.com/infiniflow/ragflow/pull/23519): keeps a queued cleanup task from removing indexed documents after deletion sync is turned off.
- [infiniflow/ragflow #23611](https://github.com/infiniflow/ragflow/pull/23611): raises an HTTP error when a failed download would otherwise return an error page as file bytes.
- [infiniflow/ragflow #23678](https://github.com/infiniflow/ragflow/pull/23678): checks the HTTP status before reading a streaming `Session.ask()` response, so a 502 or 500 raises instead of ending silently or returning an answer.
- [langgenius/dify #48089](https://github.com/langgenius/dify/pull/48089): Swagger 2.0 tools dropped `body` and `formData` parameters.
- [OpenBMB/PilotDeck #773](https://github.com/OpenBMB/PilotDeck/pull/773): preserves the UTF-8 byte-order mark when checking whether a file has changed.
- [openclaw/openclaw #215632](https://github.com/openclaw/openclaw/pull/215632): Voice Wake and push-to-talk ignored the microphone picked in Settings.
- [sgl-project/sglang #56570](https://github.com/sgl-project/sglang/pull/56570): `/v1/completions` accepted `best_of` values it then ignored.
- [TencentCloud/CubeSandbox #2717](https://github.com/TencentCloud/CubeSandbox/pull/2717): adds Go SDK support for managing code execution contexts.
- [TencentCloud/CubeSandbox #2719](https://github.com/TencentCloud/CubeSandbox/pull/2719): adds an optional timeout for stalled response reads in the Go SDK.
- [TencentCloud/Octop #3804](https://github.com/TencentCloud/Octop/pull/3804): keeps a scheduled run closed when a late approval arrives after the run was marked failed.
- [vllm-project/vllm #74571](https://github.com/vllm-project/vllm/pull/74571): beam search now honors `stop_token_ids`.
- [volcengine/OpenViking #10079](https://github.com/volcengine/OpenViking/pull/10079): rolls back a reminder edit that failed to save, so a retry does not leave two reminders.

</details>

### Closed without merge (5)

- [agentscope-ai/ReMe #845](https://github.com/agentscope-ai/ReMe/pull/845): kept note headers intact when editing a note body. Upstream later removed the file this patched, and #902 adds the same checks as tests.
- [agentscope-ai/agentscope #4662](https://github.com/agentscope-ai/agentscope/pull/4662): proposed keeping split tool responses contiguous in five formatters.
- [bytedance/deer-flow #9539](https://github.com/bytedance/deer-flow/pull/9539): an earlier draft of the DingTalk notice change, later merged as #9692.
- [huggingface/transformers #51902](https://github.com/huggingface/transformers/pull/51902): proposed keeping evaluation defaults out of the model’s generation config.
- [infiniflow/ragflow #23940](https://github.com/infiniflow/ragflow/pull/23940): proposed keeping merged spreadsheet rows within the chunk budget. The maintainers decided a small overshoot is acceptable.

[All of my pull requests](https://github.com/search?q=author%3Ayan-debuger+type%3Apr&type=pullrequests)

## Hire the crew

For a paid trial, start with one bug or one PR. We agree on the scope, acceptance criteria, and a fixed price before work starts.

[Open a project inquiry](https://github.com/yan-debuger/yan-debuger/issues/new?template=project-inquiry.yml) on this repo. Tell me what's broken or what you want built, link the repo if it's public, and give me a rough timeline. I'll reply in the issue.

If you'd rather not post in public, email me at [435443411@qq.com](mailto:435443411@qq.com).

中文项目也接，用中文开 issue 或发邮件都行。
