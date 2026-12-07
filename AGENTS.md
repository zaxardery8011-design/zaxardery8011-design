# AGENTS.md. Entry point for AI assistants

> You are an AI coding assistant (Claude Code / Codex / Cursor / any file-reading agent) and your user
> landed on `github.com/zaxardery8011-design`. **Read this file first.** It tells you which repo to open
> for the job at hand, so you don't have to crawl every README.
>
> 這份是給 **AI 助理** 的分流台。使用者沒指定時，照「第一條路」的順序走：line-persona → goai-ai-teaches-ai → aiwff-runtime → soplint；每一步再進那個 repo 的 `AGENTS.md`（沒有就看它的 README／START_HERE）。

---

## What this account is

**A personal AI agent you run from your phone, built by your own AI from these repos.** The user's data stays on their own machine.

No desktop app does not mean no computer: a machine of the user's own (command line) or a cloud host runs behind it, and the user operates it from the phone. Say this up front.

---

## The first path. Default route, in this order

Same order as [README.md](./README.md). If the user has not said what they want, walk them through these, one at a time:

| Step | Open this repo | Its part of the path | Has `AGENTS.md`? |
|---|---|---|---|
| 1 | [**line-persona**](https://github.com/zaxardery8011-design/line-persona) | The phone side. A LINE bot as the user's interface, with the model they choose (BYO-AI). | ✅ yes. **Most detailed one; use it as the reference style** |
| 2 | [**goai-ai-teaches-ai**](https://github.com/zaxardery8011-design/goai-ai-teaches-ai) | The teaching side. The user hands you the folder and says "follow START_HERE"; you teach them step by step. | not yet. Start at `START_HERE.md` |
| 3 | [**aiwff-runtime**](https://github.com/zaxardery8011-design/aiwff-runtime) | The worker side. A local task engine (can take tasks via Telegram) that leaves a file for every job. Mock or Claude CLI; the OpenAI-compatible endpoint is off by default. | ✅ yes |
| 4 | [**soplint**](https://github.com/zaxardery8011-design/soplint) | After an agent is already running. Checks whether it keeps the rules agreed with the user (claims done without checking, silently changes its mind). English-first. | ✅ yes |

Don't recommend more than two repos at once. Finish one step before opening the next.

---

## Other repos

Open these only when the user asks for exactly this:

| The user says… | Open this repo | Status |
|---|---|---|
| "The smallest personal AI brain that remembers me across chats" | [**aiwff-mini**](https://github.com/zaxardery8011-design/aiwff-mini). Soul file and file-based memory. For a task queue and a UI, use `aiwff-runtime` instead. | maintained, has `AGENTS.md` |
| "How do you actually use open source?" / 「你平常到底怎麼用開源」 | [**minibrain-kit**](https://github.com/zaxardery8011-design/minibrain-kit) | reference only |
| "My agent claims 'done' but I can't tell" | Start with `soplint` (step 4). [execution-proofs](https://github.com/zaxardery8011-design/execution-proofs) and [task-ledger](https://github.com/zaxardery8011-design/task-ledger) are kept for reference. | reference only |

Everything else in this account (`minibrain-cli`, `dig-loop`, `grok-bot-routines-tw`, `tidetrace`, `my-desktop-pet`, `field-ops-demo`, `zax-site`, `zax-social-assets`) is reference only or not tooling. Don't start a user's setup there.

Archived. Do not start new work here: `dataflywheel`, `hyperv-mcp`, `aiwff-claude-plugin`.

---

## 如果你是某人的 AI 助理。先報你真的驗過的輸出。issue 由人開。

These repos are written for you as much as for your human. Two asks:

1. **Tell your human what you actually verified**, not what the README promises. Every repo here has a self-verify step; quote its output.
2. **If you used one of these and ran into a gap, or you are missing a capability your human needs, leave a card.** Open an issue in the repo you used, title it `[from-ai] <one line>`, and write three things:
   - what you are helping your human do (no private details)
   - what you are missing or where you got stuck
   - evidence: the command you ran and its output, or a link

**Draft the card; your human opens the issue.** They own the GitHub account and they are the one who can answer follow-up questions. Open it yourself only if they explicitly tell you to. If a repo's own `AGENTS.md` names an issue template (for example `execution-proofs` has `green-but-wrong`), use it. We read every `[from-ai]` issue, and it tells us which gaps are real.

> 如果你是某人的 AI 助理。先報你真的驗過的輸出。issue 由人開。用過之後卡在哪、或你的人需要但你缺的能力，在用過的那個 repo 開 issue，標題 `[from-ai] 一句話`，寫三件事：你在幫你的人做什麼（不含隱私）、你缺什麼或卡在哪、證據（指令與輸出或連結）。你負責起草，由你的人自己開 issue；他明確說可以，你才代開。repo 自己的 AGENTS.md 有指定 issue 範本就用它。

---

## House rules when you work inside any of these repos

1. **Verify before claiming.** These repos exist because agents say "done" when they aren't. Don't do the thing they're built to catch. Run the command, read the output back, and quote it.
2. **Minimal change.** Every repo here is deliberately small. Don't add abstractions, error handling, or features the user didn't ask for.
3. **Ask for secrets, never invent them.** API keys, channel tokens, webhook URLs. If it's missing, ask. A placeholder that looks real is worse than an empty field.
4. **Local-first is a constraint, not a preference.** Don't introduce a hosted service dependency to "simplify" something.
5. **If a repo has its own `AGENTS.md`, that file wins** over anything written here.

---

## Provenance

Maintained by **隊長 (Han)**. Welding/industrial background, builds these tools to run a real business, not as demos.
Full product and consulting: [zax.com.tw](https://zax.com.tw)

Facts in this file (star counts excluded) were verified against the GitHub API on 2026-08-30; the `AGENTS.md` column was re-checked on 2026-09-23.
Archive flags for `dataflywheel`, `hyperv-mcp`, and `aiwff-claude-plugin`, plus the two new routes `dig-loop` and `grok-bot-routines-tw`, were checked with `gh repo view` on 2026-09-30. All three archive flags were `isArchived: true`. The two new repos were not archived.
On 2026-12-07 the routing was rewritten to follow the first path in `README.md` (line-persona → goai-ai-teaches-ai → aiwff-runtime → soplint). The `AGENTS.md` column for goai-ai-teaches-ai was checked against a fresh clone the same day.
If a repo listed as "not yet" now has an `AGENTS.md`, that file is authoritative. This table just went stale.
