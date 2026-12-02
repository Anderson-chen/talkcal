# talkcal 的專案設定

開發流程由 plugin [issue-to-pr](https://github.com/Anderson-chen/issue-to-pr) 提供，安裝設定在 [settings.json](settings.json)。這份是 plugin 的 skill、agent 執行時讀的 talkcal 專屬值，段落標題照 plugin 的 README，改標題前先看 README。

## 第 3 級的路徑

改到這些路徑，開 PR 前的審核要執行 `/security-review`：

- `infra/`、`deploy/`、`ops/`、`web/nginx.conf`
- `backend/src/main/resources/db/migration/`
- 後端的 `auth/` 模組
- 各模組的 `adapter/in/web/`（對外 API）

## 照改到的地方驗證

指令都在 repo 根目錄下執行，每種測試要先準備什麼見 [docs/testing.md](../docs/testing.md)：

| 改到 | 執行 |
|---|---|
| 後端 Java | `backend/gradlew -p backend test`：單元測試、ArchUnit 分層規則，編譯時也會執行 Error Prone |
| 後端的 package、import | `backend/gradlew -p backend test --tests '*ArchitectureTest'`：只看依賴方向，最快 |
| 後端的資料庫、S3 adapter、整個 app 的組裝 | `backend/gradlew -p backend integrationTest`（要開 Docker） |
| DB migration | `ci/migrations.sh` |
| prompt、模型相關的程式 | `backend/gradlew -p backend eval`（要開模型） |
| 前端 `web/` | `pnpm --dir web run lint`、`pnpm --dir web test`、`pnpm --dir web run build`：`build` 會執行 `vue-tsc`，型別錯誤只有 `vue-tsc` 檢查得出來 |
| 前端畫面 | `pnpm --dir web run e2e` |
| `infra/`、`deploy/`、`ops/`、`web/nginx.conf`、`docs/architecture/` | `node docs/architecture/lines.mjs --check` |
| `ops/mimir/rules/` | `ci/rules.sh` |
| 跨好幾塊、準備 push | `ci/run.sh`（要開 Docker）：跟 CI 同一套檢查 |
| 演練還原資料庫，不碰線上資料庫 | `just restore-verify` |

前端指令要先裝好依賴：`corepack enable`、`pnpm --dir web install`。前端用 `pnpm`，不用 `npx`，理由見 [web/README.md](../web/README.md#測試)。`git push` 要先問使用者，見 [commands.md](rules/commands.md)。

## 測試種類

PR 描述列測試檔時，照 [docs/testing.md](../docs/testing.md) 的種類（單元測試、整合測試、E2E……）分區塊。

## 看板

`gh issue create --project` 用看板名稱 `talkcal-to-product`，不是 issue 模板寫的 `Anderson-chen/6`。

## label

每一種貼幾個：

| 種類 | label | 每張 issue | 怎麼選 |
|---|---|---|---|
| 放在哪 | `stage: …` 或 `product: …` | 剛好一個，兩種擇一 | 照 [docs/classification.md](../docs/classification.md) 的「分段的依據」「面向的依據」判斷；子 issue 跟它的 epic 用同一個 |
| 優先度 | `p0`、`p1` | 剛好一個 | `p0`：這一輪要做完；`p1`：先記下來，`p0` 做完再排 |
| 改到哪塊 | `area: …` | 零到多個 | 會動到的技術領域，可以疊；都沒有就不貼 |
| 特殊種類 | `epic`、`bug` | 是才貼 | Epic、Bug 模板會自動帶 |

- 「放在哪」選不出來，先回頭看 docs/classification.md 的「跟上線準備怎麼分」：要問工程才能決定的放 `stage:`，要問使用者才能決定的放 `product:`；兩邊都有的拆成兩張，互相連結。
- 表格以外的 label（GitHub 預設的 `enhancement`、`question`、`wontfix`…，和舊的 `product`）不要貼：決定不做的用 close as not planned，理由寫在 epic。
- 要新的 label 時，先確認現有的真的放不下；新增時說明（description）寫判斷用的問句或範圍，跟 docs/classification.md 用同一個名字。
- 做到一半發現放錯段，直接改 label，sub-issue 也搬到對的 epic 底下。

## 拆 issue 的門檻

開 issue 時，草稿有一項超過就拆成 sub-issue：

- 驗收條件超過 8 條。
- `area:` label 超過 2 個。

門檻取自兩張 issue 的對照：#330 有 4 條驗收條件、1 個 `area:`，開 PR 前審查 14 分鐘；#331 有 32 條、4 個，審核 4 輪，花了 9.2 小時。

## 文件和圖片的位置

- ADR 放 `docs/adr/`，寫法照 [docs/adr/README.md](../docs/adr/README.md)。
- 文件（README、`docs/`）要引用的圖放 `docs/images/`。
- 演練紀錄（runbook、腳本會連過去的 .md）算文件，放 `docs/drills/`，它引用的圖一樣放 `docs/images/`。
