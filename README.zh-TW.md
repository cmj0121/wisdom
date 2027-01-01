# Wisdom

> 讓你的 Claude Code 像我一樣，做事更有效率、更有成效

[English](README.md)

Wisdom 是我每天在用的 Claude Code skill 合集，打包成單一 plugin，讓你能照我的方式使用。

## 安裝

```bash
/plugin marketplace add cmj0121/wisdom
/plugin install wisdom@wisdom
```

## 核心概念

v3 從零重寫，圍繞三條規則。

1. **一個 skill，一個目的。** 每個 skill 只做一件事，並以該件事命名。需要第二項工作時，
   呼叫負責那件事的 skill，而不是自己長出新職責。
2. **需要時才用 shortcut。** 每個 skill 都能以 `/wisdom:<name>` 執行。常用到會順口說出的
   skill 另外宣告 magic word——例如說 `smith`，prompt hook 就會啟動主導 skill。magic word 在
   整個 plugin 內不得重複。
3. **更少的 token。** `description` 每個 session 都會載入，所以只寫一句短句；body 在每次
   執行時載入，同樣保持精簡；只有部分執行才需要的內容放在 `references/`，需要時才讀。不設
   人設、不做角色扮演、不重複探索專案：由計畫檔把 context 往下傳遞。
   數個 hook 讓長 session 不偏離：一個在每次 prompt 重申 `lingua` 語言。存在 `PLAN.md` 時，
   壓縮只保留計畫檔沒有的內容，壓縮後重新注入 `PLAN.md`；`/clear` 後會問你要用 `smith`
   繼續這份計畫，還是刪除它的檔案。

## Skills

`smith` 是入口。告訴它你要做什麼，它會先規劃，再依序呼叫其他 skill。每個 skill 也都能單獨使用。

### 主導

| Skill   | 目的                                      | Magic word |
| ------- | ----------------------------------------- | ---------- |
| `smith` | 以下列 skill 把一項工作從想法推進到 merge | `smith`    |

### 建構

| Skill          | 目的                                                             | Magic word     |
| -------------- | ---------------------------------------------------------------- | -------------- |
| `plan`         | 把想法寫成 `PLAN.md` 與 `PLAN_DETAILS.md`：工作單元、決策、setup | `plan it`      |
| `architecture` | 決定架構、API 或技術選型，優先採用成熟方案                       | `architect it` |
| `spec`         | 為已定案的設計撰寫技術規格                                       | `write spec`   |
| `code`         | 實作一個工作單元及其測試                                         | `code it`      |
| `test`         | 執行專案的測試套件並回報結果                                     | `run tests`    |
| `review`       | 審查一份 diff 的正確性與品質                                     | `review it`    |
| `docs`         | 撰寫或更新面向使用者的文件                                       | `document it`  |

`architecture` 遇到難以逆轉或選項接近的選擇時會先問你。以無人值守方式執行——傳入 `auto`，或說明
這次是無人值守——它就不會發問：可逆或明確的選擇直接決定，並在 Risks 註明未經人工決定；難以逆轉的
選擇則列出選項與問題後停下。每次執行都以 `ARCHITECTURE: DECIDED <決策>` 或
`ARCHITECTURE: NEEDS_DECISION <問題>` 結尾；`smith` 會把 `NEEDS_DECISION` 帶回給你。

### 交付

| Skill       | 目的                                                 | Magic word      |
| ----------- | ---------------------------------------------------- | --------------- |
| `commit`    | 提交已 stage 的變更並撰寫訊息；沒有 stage 內容就失敗 | `commit it`     |
| `history`   | 分類分支後再整理：bump、docs、feat、單一 test        | —               |
| `changelog` | 從 git 歷史產生 changelog 條目                       | `gen changelog` |
| `release`   | 升版並打 tag 發佈——只在你要求時執行                  | `release it`    |
| `resolve`   | 以測試先行的方式處理 PR 的 review 意見               | `resolve pr`    |

### 檢查

| Skill       | 目的                             | Magic word   |
| ----------- | -------------------------------- | ------------ |
| `secure`    | 審查原始碼的安全問題，對應到 CWE | `sec review` |
| `audit`     | 稽核相依套件的已知漏洞與過期版本 | `audit deps` |
| `ops`       | 發佈前審查維運就緒程度           | `ops review` |
| `challenge` | 反對一項計畫，點出其盲點         | `tenth man`  |
| `lsp`       | 判斷專案是否需要 language server | `need lsp`   |

### 輸出

| Skill      | 目的                                            | Magic word                           |
| ---------- | ----------------------------------------------- | ------------------------------------ |
| `diagram`  | 為已定案的結構畫 ASCII 圖                       | `draw a diagram`                     |
| `assets`   | 一輪一個確認過的修改，逐步產出媒體素材          | `build assets`                       |
| `compact`  | 把上一個回答重新整理成精簡表格                  | `compact it`                         |
| `brief`    | 讓回答保持簡短，一次只討論一個主題              | `brief me`                           |
| `afk`      | 一路做到完成，做完或需要你時才通知              | `afk mode`                           |
| `hold`     | 停下目前的任務與背景工作，之後再接著做          | `hold and wait`, `keep go on`        |
| `lingua`   | 以你選定的語言回答，並依專案記住                | `reply in`                           |
| `clean-up` | 刪除本專案的 agent 記憶，保留 `lingua.md`       | `clean-up memory`, `clean up memory` |
| `shortcut` | 列出所有 magic word，或手動派送 hook 漏掉的那個 | —                                    |

`afk` 在 agent 停下時讓終端機響鈴（bell + OSC 9）；`afk off` 結束。它不會改變 permission
mode：權限請求仍會讓 agent 停下，那就是「需要你」的通知。Terminal.app 不顯示 OSC 9，因此改由
通知中心送出訊息，列在 Script Editor 名下——請允許它的通知。在 tmux 中，除非開啟
passthrough，否則只有響鈴會通過。若你設定了 Claude Code 自己的通知管道，它也會一併通知。

`hold` 在下一個回合交界才生效：正在執行的步驟會先跑完，只有 Esc 能中斷它。`hold and wait`
會停下任務的背景 agent、workflow 與 shell 並記錄下來；`keep go on` 從記錄的步驟接著做。有
`PLAN.md` 時，hold 記錄在其中，經過 compaction 仍會保留；沒有的話，compaction 可能讓長時間的
hold 遺失。`afk` 會讓位給 hold。

`clean-up` 刪除本專案記憶目錄裡的所有東西，連 `MEMORY.md` 索引也刪；只保留最上層的 `lingua.md`。
它會列出每個將刪除的檔案、顯示一組簡短的隨機 token，然後結束這一回合；只有你自己的下一則訊息一字
不差地重打那組 token 才會刪除。agent 絕不自己填入 token，在 `afk` 下也一樣——這是它遵守的規則，
不是機制——而且無法復原。它只清理自己所在的 agent：Claude Code 與 Gemini CLI 有各專案的目錄；
Codex CLI 與 Cursor 沒有，那裡沒有東西可清。絕不碰：簽入版本庫的指示檔（`CLAUDE.md`、
`AGENTS.md`、`GEMINI.md`）、repository 內的任何東西、廠商的全域記憶、其他專案的記憶。清理後，這個
session 的 context 裡仍留著舊記憶：請開新的 session 或執行 `/clear`。

## smith 如何運作

`smith` 會先判定工作大小。以下全部成立才算小任務：一個單元、一個 commit 就能完成；需求只有一種合理
解讀；不屬於任何進行中分支的概念；不改公開介面、資料格式、依賴，也不改服務的執行或部署方式；不碰
auth、secrets、crypto 與不受信任的輸入；`git revert` 就能還原。有疑慮就走完整流程；你要求走完整流程時也一律照辦。

**小任務**略過計畫檔、`challenge`、`history` 與第一個 checkpoint：

```text
  smith ─ one line: goal, acceptance ──> branch from the remote's main ──> wisdom:code
                                                                               │
                                                                               ▼
                                                              ┌────────────────────────────────┐
                                                              │ wisdom:review · fresh subagent │
                                                              └────────────────────────────────┘
                                                                               │ PASS
                                                                               ▼
  ★ user approves merge <── remote CI runs the full suite <── push, open PR <── wisdom:commit
```

它會直接 push 該分支並開 PR，不另外詢問；也就是說，向 `smith` 交代一個小修正，就會把它發佈到 GitHub
remote，但 merge 仍等你核准。沒有 GitHub remote、`gh` 無法使用或沒有 CI 時，改在本機跑完整測試。途中
不再符合小任務條件的工作會轉入完整流程，不會反向轉回。

**其他工作**走完整流程：

有框的步驟在獨立的 subagent 中執行；`smith ─` 開頭的步驟由 Smith 自己執行；`★` 會停下來等你。

```text
① Plan & Architecture

  smith ─ wisdom:plan ──> PLAN.md + PLAN_DETAILS.md
                │
                ▼
      ┌───────────────────┐
      │ wisdom:challenge  │
      └───────────────────┘
                │
                ├──PAUSE──> smith revises, same challenger re-checks
                ├──RECONSIDER──> ask user
                │ GO
                ▼
  ★ Checkpoint 1 · user approves plan
                │
                ▼
  smith ─ wisdom:architecture / wisdom:spec ──> architecture units marked done
                │
                ▼
             ② Build

② Build · repeated per batch

  ┌──────────────────────┐ ┌──────────────────────┐
  │ wisdom:code · U1     │ │ wisdom:code · U2     │   parallel, one worktree each
  └──────────────────────┘ └──────────────────────┘
             │                        │
             ▼                        ▼
  ┌──────────────────────┐ ┌──────────────────────┐
  │ wisdom:review · U1   │ │ wisdom:review · U2   │   parallel
  └──────────────────────┘ └──────────────────────┘
             └───────────┬────────────┘
                         ▼
  smith ─ routes VERDICT lines ──design wrong──> smith ─ wisdom:architecture
                         │
                         ├──FAIL──> same code agent fixes ──> same reviewer re-checks
                         │ PASS
                         ▼
  ┌──────────────────────────────────────────────┐
  │ same code agent · git add + wisdom:commit    │   resumed via SendMessage
  └──────────────────────────────────────────────┘
                         │
                         ▼
  smith ─ merges each branch into feat/<slug>
                         │
                         ▼
  smith ─ runs the full suite on feat/<slug>   once per batch, unless reused
                         │
                         ├──non-zero──> wisdom:test names failures ──> new wisdom:code agent ──> review, commit, suite
                         │ exit 0
                         ▼
  smith ─ Baseline = PASS at <sha> ──> next batch, or ③

③ Check & Merge

  ┌─────────────┐ ┌───────────────┐ ┌──────────────┐ ┌────────────┐
  │ wisdom:docs │ │ wisdom:secure │ │ wisdom:audit │ │ wisdom:ops │   only those needed
  └─────────────┘ └───────────────┘ └──────────────┘ └────────────┘
         └────────────────┴────────┬───────┴───────────────┘
                                   │
                                   ├──BLOCKED, FINDINGS, BLOCK──> new wisdom:code agent ──> review, commit
                                   ▼
           ┌──────────────────────────────────────────────┐
           │ wisdom:history · classify, then reshape.py   │   bump、docs、feats、一個 test
           └──────────────────────────────────────────────┘
                                   │
                                   │ 任何結果 · ABORTED：分支未移動，於 Checkpoint 2 顯示
                                   ▼
           smith ─ 不論 history 結果為何，都跑完整測試
                                   │
                                   ├──FAIL──> 修復、commit ──> 回到 wisdom:history
                                   ▼
               ★ Checkpoint 2 · user approves merge
                                   │
                                   ▼
  smith ─ git merge --no-ff into main · rm PLAN.md PLAN_DETAILS.md
```

- `plan` 只寫一次兩個檔，之後每個 skill 都讀它們，不再重新探索專案：`PLAN.md` 是 `smith`
  讀的精簡視圖——工作單元、決策、verdict；`PLAN_DETAILS.md` 是 subagent 冷啟動所需——setup、
  baseline、每個單元的檔案與驗收條件、每個決策的介面。
- 一個分支只承載一個概念，用一句話、以適用的最高層次命名：在較大的工作之下，只有一兩個 commit
  的項目併入所屬概念的分支，零散的 fix 共用一個 `fix/<slug>` 分支，最多五個。`plan` 與
  `architecture` 都守在這個範圍內；超過五個單元時，`smith` 會在 Checkpoint 1 提出拆分方式。
- 每個單元的每一步都在 subagent 中執行；`smith` 只讀結果行，從不讀 diff。
- 互相獨立的工作單元平行執行，每個 `code` 各自在獨立的 git worktree 中，且必須從 feature
  branch 的最新 commit 開始，只跑自己的測試；每個 batch merge 後才跑一次
  完整測試。`smith` 自己執行，只有失敗時才委派出去。
- `review` 除了 diff 也讀未追蹤的新檔，回傳一行 verdict；失敗時 `smith` 把它送回同一個
  `code` subagent（設計有問題時則送回 `architecture`），通過後由它 commit。
- agent 不會 review 自己寫的變更：如果 diff 是呼叫者寫的，`review` 會交給全新的 subagent；
  佇列 worker 不經過 `smith`、自己依序執行各個 skill 時也一樣。只有無法啟動 subagent 時才由作者自己 review，
  並在 verdict 標明 `self-reviewed`。
- merge 前，`history` 先分類尚未 push 分支的檔案與 commit，再呼叫 `reshape.py`，在暫時的
  worktree 中重建成線性歷史；與起點的 diff 為空，所以不必重跑 review。不論 `history` 結果為何，
  `smith` 接著都會重跑測試，因為檢查步驟產生的 commit 尚未測試過。
- `smith` 會在兩個 checkpoint 停下：核准計畫、核准 merge；此外，需要你的回答或難以復原的選擇、
  有工作未經 review 或未經測試，或修復失敗兩輪時也會停下；完整流程見
  [它的 skill](plugins/wisdom/skills/smith/SKILL.md)。除非你要求，它不會打 tag 或發佈，也只會 push 小任務的分支。
  batch 之間與 Checkpoint 2 時，它會印出一行可直接貼上的 `/compact ...`。

## Token 預算

| 部分              | 何時載入     | 預算                         |
| ----------------- | ------------ | ---------------------------- |
| `description`     | 每個 session | 一句話，≤ 160 字元           |
| `SKILL.md` body   | 每次執行     | ≤ 100 行（`smith` ≤ 150 行） |
| `references/*.md` | 僅在需要時   | 不設限，一個檔案一個主題     |

## 開發

Skill 是帶有 YAML frontmatter 的 Markdown，遵循
[Agent Skills standard](https://agentskills.io/specification)；沒有 build 步驟。

```text
plugins/wisdom/
├── .claude-plugin/plugin.json
├── evals/<case>/        # `make eval` 執行的案例
├── hooks/               # hooks.json 與它執行的腳本
└── skills/<name>/
    ├── SKILL.md
    ├── references/      # optional
    └── scripts/         # optional
```

commit 前請執行 `make test`——它會檢查目錄結構、版本同步、magic word 與 README 表格、
frontmatter 是否符合標準、hook 輸出，以及 `history` 的 `reshape.py`。`make eval` 以實際計費的
模型呼叫執行 skill eval，每次上限 $5；CI 不會執行它。

## DDD（Dream-Driven Development）

本專案遵循 DDD（Dream-Driven Development，夢想驅動開發）：由我所想像的願景驅動。所有功能
都來自我自己的需求與夢想。
