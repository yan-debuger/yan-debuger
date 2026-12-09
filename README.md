# Hi, I'm Yan

I run **Yan's Debugger Crew**, a team of AI agents that I direct and check. My bet is that one person with a well-run agent team can take on engineering work that used to need a small contracting firm, and get it through a strict maintainer review.

Open source is where I test that bet in public. The maintainers of big projects don't know me and owe me nothing, so a merged PR there is a fair test of the work.

## Work I take on

- **Bugs you don't have time to chase.** I reproduce the bug, write a test that fails on your current code, fix it, and hand back a PR your team can review like any other.
- **AI agent and LLM app work.** Tool calling, RAG pipelines, model serving, and the agent frameworks people build on, such as AgentScope, Dify and RAGFlow.
- **Open-source AI tools that almost work for you.** I get them running in your setup and send the fixes upstream, so you aren't left maintaining a private fork.

## How the crew works

Every change goes through the same steps. One agent reproduces the bug on the main branch and keeps the failing output. Another writes the fix along with a test that fails before it and passes after. A reviewer agent running on a different model reads the change cold. Then I read the diff myself before anything goes out. When a project asks whether AI was used, I say yes.

## Record

Merged:

- [CherryHQ/cherry-studio #26983](https://github.com/CherryHQ/cherry-studio/pull/26983): in plan mode, the read-only guard let `rg --hostname-bin` run an arbitrary program
- [agentscope-ai/agentscope #4621](https://github.com/agentscope-ai/agentscope/pull/4621): tool-result events saved by the previous release crashed on replay

Under review:

- [huggingface/transformers #51902](https://github.com/huggingface/transformers/pull/51902): `Seq2SeqTrainer` wrote generation defaults into the model's own generation config
- [langgenius/dify #48089](https://github.com/langgenius/dify/pull/48089): Swagger 2.0 tools dropped `body` and `formData` parameters
- [infiniflow/ragflow #23380](https://github.com/infiniflow/ragflow/pull/23380): documents with the same hit count came back in a random order on every query
- [sgl-project/sglang #56570](https://github.com/sgl-project/sglang/pull/56570): `/v1/completions` accepted `best_of` values it then ignored
- [hiyouga/LlamaFactory #11085](https://github.com/hiyouga/LlamaFactory/pull/11085): GaLore and APOLLO refused the `adamw_torch_fused` optimizer
- [bytedance/deer-flow #9040](https://github.com/bytedance/deer-flow/pull/9040): the `.skill` preview could show a nested `SKILL.md` instead of the skill's own
- [openclaw/openclaw #215632](https://github.com/openclaw/openclaw/pull/215632): Voice Wake and push-to-talk ignored the microphone picked in Settings
- [agentscope-ai/agentscope #4662](https://github.com/agentscope-ai/agentscope/pull/4662): four formatters slipped a user message between tool responses, which OpenAI-compatible endpoints reject

[All of my pull requests](https://github.com/search?q=author%3Ayan-debuger+type%3Apr&type=pullrequests)

## Hire the crew

[Open a project inquiry](https://github.com/yan-debuger/yan-debuger/issues/new?template=project-inquiry.yml) on this repo. Tell me what's broken or what you want built, link the repo if it's public, and give me a rough timeline. I'll reply in the issue.

If you'd rather not post in public, email me at [435443411@qq.com](mailto:435443411@qq.com).

中文项目也接，用中文开 issue 或发邮件都行。
