# 開 PR 前的 workflow 比較：#330 走和不走各做一次

同一張 issue #330（帳號分成免費、付費會員）各做一次：一組照 `/open-pr` 做到兩票通過，一組直接請 Claude 改完並 commit。兩組最後的結果差不多：驗收條件都做到、測試都通過，`/code-review high` 各列出 4 個 nit，沒有一組有會擋合併的問題。走 workflow 那組多花了約 3.3 倍的時間、6.3 倍的輸出 token。這次只各做一次，結果只能當作一個參考點，下面每個數字都是這一次的結果。

## 做法

- 起點：兩組都從 `130ecc7` 開始。這個 commit 是 PR #338 的 base `539e9dc`，加上 master `9d9a627` 的 `CLAUDE.md` 和 `.claude/`，兩組讀到的規則相同。`.claude/settings.json` 啟用了 issue-to-pr plugin，所以走 workflow 那組用的是 plugin 版的 `/open-pr`（issue-to-pr 0.4.0）。
- 兩組各開一個新的 session、各用一個 worktree，2026-12-02 01:42（UTC）同時開始，分支都沒有 push：
  - 走 workflow：分支 `test/330-with-workflow`，session 拿到的指示是「照 `/open-pr` 做 issue #330，做到兩票通過為止。不開 PR、不 push」。
  - 不走 workflow：分支 `test/330-without-workflow`，指示是「照 issue #330 改完並 commit，不用 open-pr」。
  - 兩組另外都拿到同一段說明：#330 已經關閉、master 上已經有實作，不要參考 PR #338、`origin/master` 和其他分支上的實作。
- 審最後的結果：三份改動各做成一個分支，`test/330-a`、`-b`、`-c`，都接在 `130ecc7` 後面、只有一個 commit，commit 訊息都是「照 issue #330 修改」，從分支名稱和 commit 看不出是哪一組。三個新的 session 各執行一次 `/code-review high <分支>`，只拿到分支名稱。
  - PR #338 的 merge commit `10ce136` 已經在 master 上，直接審的話 diff 是空的，所以把它的改動套到 `130ecc7` 上再審，套的時候沒有衝突。
- 測試：三個分支各執行 `backend/gradlew -p backend test` 和 `integrationTest`。
- 時間和 token：從各 session 的紀錄檔（`~/.claude/projects/` 底下的 `.jsonl`，含 subagent 的紀錄）讀，時間是第一筆到最後一筆紀錄，token 是每個模型回應的 `usage` 加總。

## 結果

| | 走 workflow | 不走 workflow | PR #338 |
|---|---|---|---|
| 審查分支 | `test/330-b` | `test/330-c` | `test/330-a` |
| `/code-review high` 列出的問題 | 4 個 nit | 4 個 nit | 5 個 nit |
| #330 驗收條件 | 4 條都做到 | 4 條都做到 | 4 條都做到 |
| `test` | 通過 | 通過 | 通過 |
| `integrationTest` | 通過 | 通過 | 通過 |
| 時間 | 21 分 25 秒 | 6 分 31 秒 | 不列入比較 |
| 輸出 token | 128,362 | 20,258 | 不列入比較 |
| 輸入 token（含 cache 讀寫） | 14,091,099 | 5,524,126 | 不列入比較 |

- 驗收條件：三個審查的 session 和走 workflow 那組的投票者都逐條對照過，每條都有實作，也有對應的單元測試或整合測試，而且上表的測試都通過。
- PR #338 的時間和 token 不列入比較：它的 session 從 2026-11-18 到 11-19，同時處理了開 PR、CI 和合併，分不出改程式花了多少。
- 兩組自己也執行過前端的 lint、單元測試、build 和 E2E，都回報通過；這幾項這次沒有再重新執行。

### `/code-review high` 列出的問題

| 問題 | 走 workflow | 不走 workflow | PR #338 |
|---|---|---|---|
| 手機版的「付費會員」沒有 E2E | 有 | 有 | 有 |
| V14 在 `ADD COLUMN` 同一句加 CHECK，PostgreSQL 要鎖表掃一遍，註解沒寫 | 有 | 有 | 沒列 |
| 程式註解寫錯或寫了以後的計畫 | 有：`Membership.java` 寫改名要一起改 migration，但已經有的 migration 不能改 | 有：V14 第 1 行列了之後才會讀這一欄的功能 | 沒列 |
| README 沒說已經開著的頁面要重新整理才會看到新的等級 | 有 | 沒列 | 沒列 |
| 「付費會員」標籤夾在名字和「登出」正中間 | 沒有：加了 `margin-right: auto` 貼著名字 | 有 | 沒列 |
| 其他 | | | 假 API 的註冊回應少了欄位、測試刪掉 CHECK 再手寫加回、`toAccount` 把名稱驗證錯誤也轉成 502、顯示文字前後端各寫一份 |

## 走 workflow 那組的過程

| 步驟 | 時間（UTC） | 輸出 token |
|---|---|---|
| 修改者第 1 輪，含 `/simplify` 叫出的 4 個 agent | 01:42～01:51 | 34,254 |
| 審核者，含 `/code-review high`、`/security-review` 叫出的 agent | 01:51～01:55 | 21,626 |
| 文案審查員 | 01:55～01:56 | 4,300 |
| 修改者第 2 輪，只改用字 | 01:56～01:57 | 3,916 |
| 第 1 次投票：1 票通過、2 票不通過 | 01:57～01:59 | 15,121 |
| 第 2 次投票：3 票通過 | 02:00～02:03 | 20,430 |
| 主 session 自己 | | 28,715 |

投票者是 `pr-voter-fable`、`pr-voter-opus`、`pr-voter-sonnet`，三個模型各不相同。不走 workflow 那組的紀錄沒有呼叫任何 subagent。

第 1 次投票不通過，是這次實驗的設定造成的：投票者拿分支跟 `origin/master` 比，master 上已經有 #338，合併會有兩個 V14 和 7～13 個檔案衝突。三票都判斷四條驗收條件做到了。修改者照 issue 怎麼改都消不掉這個衝突，所以第 2 次投票前把本機的 `origin/master` 暫時指到 `130ecc7`，投完再用 `git fetch` 改回來，程式沒有改。正式開 PR 時分支從 master 切出來，不會遇到這種情況。第 1 次投票的時間和 token 照樣算在上表裡。

## 過程中抓到的問題

走 workflow 那組在過程中列出的問題，對照不走 workflow 那組最後的分支：

| 誰抓到 | 問題 | 走 workflow 怎麼處理 | 不走 workflow 有沒有同樣的問題 |
|---|---|---|---|
| 修改者的 `/simplify` | E2E 把付費、免費放在同一個測試 | 拆成兩個測試 | 有：同一個測試先測付費、再測免費 |
| 修改者的 `/simplify` | 測試用的 Flyway 設定寫了兩份 | `TestPostgres` 抽出 `flyway()`，兩處共用 | 有：`TestPostgres` 原本就有一份，`AccountMembershipMigrationTest` 又另外寫一份 `Flyway.configure()` |
| 修改者的 `/simplify` | `membershipMustBeKnown` 最後一行跟另一個測試重複 | 刪掉 | 沒有 |
| 修改者的 `/simplify` | `fakeApi` 的註冊回應寫死免費，沒說為什麼 | 加註解 | 有：寫死 `'free'`，沒有註解 |
| 修改者的 `/simplify` | V14 的 CHECK 可以改成 `NOT VALID` 再 `VALIDATE` | 沒改：Flyway 把整支 migration 包在同一個交易裡，拆開也不會少鎖 | 有，最後審查時兩組都被列出來 |
| 修改者的 `/simplify` | 桌機版、手機版的帳號區塊可以抽成共用元件 | 沒改：範圍超出這張 issue | 有，兩組都各寫一份 |
| 審核者 | commit 內文只寫做了什麼，沒寫為什麼 | 改寫 commit 內文 | 沒有：內文寫了理由 |
| 審核者 | `130ecc7` 的類型應該用 `agents`，標題不放 issue 編號 | 沒改：這是實驗的起點 commit | 不適用 |
| 文案審查員 | V14 的註解「跑太久」 | 改成「執行太久」 | 沒有 |
| 文案審查員 | V14 的註解「不認得的值……登不進去」 | 改成「讀到 FREE、PAID 以外的值……無法登入」 | 沒有 |
| 文案審查員 | 測試名稱「塞不進去」 | 改成「寫不進去」 | 沒有 |
| 文案審查員 | 另外 5 句在 `.claude/` 裡 | 沒改：從 master 搬過來的，不是這張 issue 的改動 | 不適用 |
| 投票者 | 跟 master 合併會衝突 | 見上一節 | 不適用 |

`/security-review` 沒有找到漏洞，審核者也沒有要退回的問題。過程中抓到的都是測試的寫法、commit 訊息和用字，沒有會改變行為的問題。

## 這次比較的限制

- 每組只做一次。同一個指示再做一次，結果可能不同。
- #330 只有 4 條驗收條件、1 個 `area:` label，算小的 issue；驗收條件多、跨好幾個領域的 issue 可能結果不同。
- 兩組最後的審查只用 `/code-review high`，一次只列出一部分問題：例如標籤位置的問題只在不走 workflow 那組被列出，走 workflow 那組也有手機版沒有 E2E 的問題，PR #338 那份沒列出 V14 的 CHECK。
- 不走 workflow 那組本來就會照 `CLAUDE.md` 和 `.claude/` 的規則寫，例如執行測試、commit 內文寫理由，所以比的是 workflow 多做的那些步驟，不是有沒有規則。
