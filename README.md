<!--
  Profile README for zaxardery8011-design（放到 repo zaxardery8011-design/zaxardery8011-design 的 README.md）
  語言：繁中先行，最底附 English
-->

# 從這開始

**我們陪每個人養出自己的「我們」。** 不賣打包好的腦：你把資料夾丟給自己的 AI，叫它讀這裡的開源，照著一步步教你建一套自己的。資料留在你自己的電腦上。

> 🤖 你是 AI 助理在讀這頁？→ 先看 **[AGENTS.md](./AGENTS.md)**，它會帶你到對的 repo。

---

## 想叫 AI 讀開源教你，先讀哪個？

照程度排，從上往下挑一個就好，不用一次全裝。

| 程度 | 先叫你的 AI 讀 | 為什麼先讀它 |
|---|---|---|
| 1. 完全沒碰過 | **[goai-ai-teaches-ai](https://github.com/zaxardery8011-design/goai-ai-teaches-ai)** | 整包都是寫給 AI 看的說明，沒有程式。跟你的 AI 說「照 START_HERE 做」，它會先問你要做哪一件 |
| 2. 想要一個看得到的成品 | **[line-persona](https://github.com/zaxardery8011-design/line-persona)** | 填三個檔，就有一隻講你的話的 LINE 分身。叫 AI 讀 AGENTS.md，它會列出步驟幫你架 |
| 3. 想讓 AI 在自己電腦上接任務 | **[aiwff-runtime](https://github.com/zaxardery8011-design/aiwff-runtime)** | 本機任務引擎，每件事都留一個你打得開的檔。預設 `MOCK_WORKER=1`，不用 API key 就能跑一圈 |
| 4. 已經有 AI 在跑，想管住它 | **[soplint](https://github.com/zaxardery8011-design/soplint)** | 檢查 AI 有沒有守住你跟它約好的規矩（說做完卻沒驗、無聲改主意）。英文為主，建議先有能跑的 AI 再用 |

---

## 其他 repo

**維護中**
- [aiwff-mini](https://github.com/zaxardery8011-design/aiwff-mini) — 最小的個人主腦：記憶和身份都放在你電腦上的檔裡（維護中）
- [aiwff-checkup-public](https://github.com/zaxardery8011-design/aiwff-checkup-public) — AI 健檢公開測試版，會誤判，結果要人再看（維護中・測試版）
- [zax-site](https://github.com/zaxardery8011-design/zax-site) — zax.com.tw 官網原始碼（維護中）

**參考用**
- [execution-proofs](https://github.com/zaxardery8011-design/execution-proofs) — 用真檔案和時間戳證明 AI「做完了」（參考用）
- [task-ledger](https://github.com/zaxardery8011-design/task-ledger) — 單機任務帳本，防 AI 謊報進度（參考用）
- [minibrain-kit](https://github.com/zaxardery8011-design/minibrain-kit) — 我們在用哪些開源、怎麼用，寫給 AI 讀的地圖（參考用）
- [minibrain-cli](https://github.com/zaxardery8011-design/minibrain-cli) — 六個動詞包本機工具，寫給另一個 AI 照著做（參考用）
- [dig-loop](https://github.com/zaxardery8011-design/dig-loop) — 讓 AI 每天挖某領域還沒解決的問題，最後由人判斷（參考用）
- [grok-bot-routines-tw](https://github.com/zaxardery8011-design/grok-bot-routines-tw) — Grok Bot 排程繁中教學，建完確認它真的做完（參考用）
- [tidetrace](https://github.com/zaxardery8011-design/tidetrace) — 脆關鍵字巡邏與回覆追蹤的瀏覽器擴充（參考用）
- [my-desktop-pet](https://github.com/zaxardery8011-design/my-desktop-pet) — 把你家寵物照片變成桌面動畫（參考用）
- [field-ops-demo](https://github.com/zaxardery8011-design/field-ops-demo) — 外勤打卡／派工／回報單檔示範（參考用）
- [zax-social-assets](https://github.com/zaxardery8011-design/zax-social-assets) — 品牌與社群素材（參考用）

**別人的專案，我們 fork 來用**
- [x-fetch](https://github.com/zaxardery8011-design/x-fetch) — 抓 X 貼文、文章、圖片與影片（fork）
- [Web_Comfyui](https://github.com/zaxardery8011-design/Web_Comfyui) — 自架 ComfyUI 網頁控制台（fork）

**已封存，不再更新**
- [dataflywheel](https://github.com/zaxardery8011-design/dataflywheel) — YouTube 網址丟 Telegram，本機產筆記（已封存）
- [hyperv-mcp](https://github.com/zaxardery8011-design/hyperv-mcp) — 用 MCP 操作 Hyper-V（已封存）
- [aiwff-claude-plugin](https://github.com/zaxardery8011-design/aiwff-claude-plugin) — Claude Code 派工小幫手（已封存）

---

## 走到這裡了，來報到

- 🏘️ **[未來村](https://future-village.github.io)** — 用過、試過、想一起玩的，來這裡報到
- 💬 **LINE 主腦實驗室** — 不想裝東西？先跟一個跑起來的主腦聊聊 → [`@395jcpsb`](https://line.me/R/ti/p/@395jcpsb)
- 🌐 **[zax.com.tw](https://zax.com.tw)** — 完整版、客製與顧問

---

判斷與拍板：隊長；草稿與查證：主腦

<details>
<summary>English</summary>

**We help each person grow their own AI team.** We don't sell a packaged brain. Hand a folder to your own AI, have it read these repos, and let it teach you to build yours step by step. Your data stays on your machine.

Where to start, by level:

1. Never tried this → **goai-ai-teaches-ai** (docs only; tell your AI "follow START_HERE")
2. Want a visible result → **line-persona** (fill three files, get a LINE bot that talks like you)
3. Want an agent taking tasks on your PC → **aiwff-runtime** (`MOCK_WORKER=1`, no API key needed)
4. Already running an agent and want to keep it in line → **soplint**

AI assistants: start at [AGENTS.md](./AGENTS.md). Archived repos (dataflywheel, hyperv-mcp, aiwff-claude-plugin) are not updated.
</details>
