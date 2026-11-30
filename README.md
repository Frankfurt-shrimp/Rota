<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Rota 圖示">
</p>

<h1 align="center">Rota</h1>

<p align="center">
  <b>以規格驅動開發（SDD）流程為核心的多 Agent 協作看板</b><br>
  讓 Claude Code 和 Codex 依「規格 → 實作 → 驗收」分工協作。誰在做哪件事、做到哪裡、下一步該交給誰，都在同一個畫面上。
</p>

<p align="center">
  <b>繁體中文</b> ｜ <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/Frankfurt-shrimp/Rota?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC"></a>
  <img alt="macOS 15 以上" src="https://img.shields.io/badge/macOS-15%2B-blue">
  <img alt="已經過 Apple 公證" src="https://img.shields.io/badge/Apple-%E5%B7%B2%E5%85%AC%E8%AD%89-success">
</p>

https://github.com/user-attachments/assets/f956e675-ba0a-4541-baae-687fc1f472bd

<p align="center">
  <a href="../../releases/download/v1.5.0/Rota-1.5.0.dmg"><b>下載 Rota 1.5.0（.dmg）</b></a><br>
  <sub><a href="../../releases">所有版本與更新紀錄</a></sub>
</p>

**安裝**：打開下載的 `.dmg` → 把 Rota 拖進「應用程式」→ 從「應用程式」開啟 Rota。

---

## Rota 能做什麼

### 依規格驅動開發（SDD）的流程分工

<p align="center">
  <img src="assets/flow.png" width="720" alt="你建立卡片 → 規格（Claude Code 或 Codex）→ 實作（Claude Code 或 Codex）→ 我（你驗收）">
</p>

規格驅動開發（Spec-Driven Development，SDD）的做法是先把規格寫清楚，再照規格實作，最後對照規格驗收。Rota 把這三個階段做成看板上的三條河道：規格、實作、我。每件工作是一張卡片，依序往下走。

- **規格**與**實作**由 Agent 負責。Claude Code 和 Codex 都可以接任何一棒，例如讓 Codex 寫規格、Claude Code 實作，也可以反過來。
- **我**這一欄留給你：對照規格驗收結果，決定要交回去修改，還是完成封存。
- 規格和程式還是由 Claude Code、Codex 自己寫。Rota 負責分工與追蹤，讓你隨時知道每一棒在誰手上、進行到哪裡。

### 卡片跟著 Claude Code 和 Codex 的進度移動

<p align="center">
  <img src="assets/board.png" width="820" alt="Rota 看板：規格、實作、我三條河道，卡片上顯示執行中、已完成與本輪時間">
</p>

- 連結好之後，Claude Code 或 Codex 開始工作，卡片就移到它負責的那條河道；做完一輪，卡片會標示完成。你不需要手動拖曳。
- 卡片底部記錄這一輪花了多少時間、幾點完成。還有背景工作在跑、或正在監看外部事件時，卡片上也會標出來。

### 完成時，螢幕邊緣會亮起光暈

<p align="center">
  <img src="assets/glow.gif" width="820" alt="完成一輪時，螢幕四周亮起橘色光暈，往內逐漸變淡">
</p>

- 完成一輪時，所有螢幕的邊緣會亮起光暈，持續幾秒後收回。規格完成是藍色，實作完成是橘色。
- 光暈不會搶走鍵盤焦點，也點不到，所以不會打斷你正在做的事。開啟「減少動態效果」時，光暈只會淡入淡出。
- 光暈的時間長短和觸發範圍都可以在設定中調整，也可以關閉。

### 內建終端機，開啟時就把 Session 連到卡片

https://github.com/user-attachments/assets/d0ed8a3a-80de-4278-ac65-53a6f51336de

- 每張卡片最多可以開兩個終端機。新增卡片時選好的 Agent 會自動連結到這張卡片；在卡片的終端機裡自己輸入 `claude` 或 `codex`，上方會問要連結成這張卡片的規格還是實作。
- Codex 在送出第一個 prompt 之前就先預先連結，送出第一個 prompt 時自動完成。Rota 無法確定時，終端機上方會問你要連結到哪張卡片。
- 面板上方的「選擇卡片…」列出所有卡片，有終端機的排在前面；好幾張卡片同時開著終端機，也不會互相搞混。

### 在終端機下方的輸入框寫訊息

<p align="center">
  <img src="assets/composer.png" width="820" alt="Rota 卡片終端機下方的輸入框：上面有兩個附件小卡「設定頁草圖.png」和「規格筆記.md」，下面是訊息「/compact 保留設定頁的決定」，其中 /compact 是藍色">
</p>

- 每個卡片終端機下方有一個輸入框。終端機裡只能用方向鍵移動游標，在輸入框裡點一下就能改，注音等輸入法照常可用。
- Agent 正在執行時，訊息會排隊，這一輪結束後依序送出；排隊的訊息可以立即送出、編輯或取消。
- 打 `/` 會列出指令和 skill（句子中間也可以叫出 skill）。按 ↑／↓ 叫回之前送過的訊息、按 Tab 帶入 Claude Code 的建議，用法跟終端機一樣。
- 檔案和圖片可以拖進輸入框或用 ⌘V 貼上，跟著那則訊息一起送出；點一下附件就能用「快速查看」預覽。
- 不想打字時，可以按麥克風用說的（需自備 OpenAI API key，見下方[語音輸入](#不想打字用說的語音輸入)）。
- 不想用時，可以在「設定 → 終端機」關掉「顯示終端機輸入框」。

### 把圖片拖進終端機，送出前先預覽

<p align="center">
  <img src="assets/drop.png" width="820" alt="執行 Claude Code 的 Rota 終端機：輸入列是拖入的 [Image #1] [Image #2]，右上角托盤顯示「已拖入 2 個附件」和兩張縮圖">
</p>

- 把截圖或圖片拖進 Rota 的終端機，就會以附件的方式交給 Claude Code 或 Codex，就像在 Terminal.app 裡拖入檔案一樣。從瀏覽器拖來的圖片也可以。
- 終端機右上角會出現附件托盤，顯示縮圖。點一下縮圖，就能用「快速查看」看大圖，確認拖對了再送出。
- 送出後，Rota 從 Hook 確認這次送出，托盤上的附件會標示「已送出」。

### 在工具列直接執行 iOS 和 Android App

<p align="center">
  <img src="assets/run.png" width="820" alt="工具列的執行與停止按鈕、要執行的 App（iOS 版），以及選好的目的地（iPhone 17 Pro 模擬器）">
</p>

- 在專案設定中加入 App 之後，工具列會出現執行和停止按鈕。目的地可以選 iPhone、iOS 模擬器、Mac、Android 手機或 Android 模擬器。
- Android 手機只需要第一次用線接上並開啟「不接線使用」，之後透過手機熱點或同一個 Wi-Fi 就能執行。
- 執行 App 不會占用終端機。同一時間只執行一個 App，要換另一個時會先詢問。

### 在工具列查看 Claude Code 和 Codex 的用量

<p align="center">
  <img src="assets/quota.png" width="480" alt="工具列的用量面板：Claude Code 與 Codex 的 5 小時與每週剩餘用量">
</p>

- 工具列可以打開用量面板，查看 Claude Code 和 Codex 的 5 小時與每週剩餘用量，決定下一棒要交給誰。
- Claude Code 的用量需要在設定中另外開啟，做法見[使用指南](docs/guide.md#用量)。

### Agent 在工作，Mac 就不睡（保持清醒）

<p align="center">
  <img src="assets/keepawake.png" width="560" alt="工具列：執行與停止按鈕旁，咖啡杯冒著熱氣，旁邊顯示保持清醒還剩 1:00，右邊是箭頭選單和用量">
</p>

- 點工具列的咖啡杯，Agent 在工作時 Mac 就不會因為閒置睡著，Session 不會停在一半；全部做完，Mac 照系統設定睡眠。
- 點杯子旁的箭頭，可以改成「一直」（1 小時、2 小時或直到關閉），也可以讓螢幕一起保持亮著。
- 預設關閉。闔上蓋子（沒接電源和外接螢幕時）、電量太低時擋不住；結束 Rota 後，Mac 照系統設定睡眠。

### 鎖上螢幕，Agent 照跑（離開一下）

- 要離開座位時按 ⌃⌥⌘L（杯子的選單裡也有「離開一下」），螢幕馬上鎖定，Session 繼續在背景跑。
- 保持清醒關著也能用：鎖定的這段時間會暫時保持清醒，回來解鎖後恢復原本的設定。

### 不想打字？用說的（語音輸入）

<p align="center">
  <img src="assets/voice.png" width="820" alt="上：輸入框正在錄音，顯示「錄音中 0:12」和「取消」「完成」按鈕；下：轉好的文字「幫我開一個 PR，寫上這次改了什麼」放在輸入框裡等你送出">
</p>

- 按輸入框的麥克風開始說，按「完成」後轉成文字放進輸入框，看過、改過再送出，不會自動送出。最多錄 4 分鐘。
- 需自備 OpenAI API key（存在 macOS 鑰匙圈）。錄音只送到 OpenAI 轉成文字。
- 預設關閉，在「設定 → 終端機」打開，做法見[使用指南](docs/guide.md#語音輸入)。

### 結束 Rota 也不怕，下次直接開回（開回）

- 結束 Rota 時，卡片終端機裡正在跑的 Claude Code、Codex 會被記下來。下次打開 Rota，會問你要不要開回上次的 Agent session。
- 按「開回」，每個 session 會回到原本的卡片、原本的位置，接回同一個對話，並停在你上次看的那個分頁。
- 只記已連結卡片的 Agent。開不回的（例如卡片已封存）會跳過並說明原因；結束時還在進行的那一輪，接回後再送一次即可。

### 河道收起來，終端機整個變高（河道模式：收合）

- 從 1.5 起，預設是「河道模式：收合」：平常只把規格、實作、我三條河道的標題留在最上面，下面整塊都是終端機。
- 點任一河道標題，河道帶著卡片往下展開，蓋在終端機上面；點一張卡片就換到它的終端機，河道自己收回。按 Esc 或點旁邊也會收回。
- 有卡片的 Agent 在工作時，那條河道的標題會跟著呼吸，河道收著也看得出來。
- 想要原本的樣子（河道一直顯示卡片，和終端機上下分）：選「顯示方式 → 河道模式：經典」。詳見[河道模式](#河道模式)。

## 開始使用

1. **新增專案**：按側邊欄的「＋」，選擇專案資料夾。
2. **啟用整合**：第一次開啟時，主視窗上方會出現提示卡「連接 Claude Code 與 Codex」。勾選「我已停止所有執行中的 Codex 與 Claude Code 任務」，再按「同意並安裝」。使用 Codex 的話，還要在 Codex 裡執行一次 `/hooks` 核准。詳細步驟見[第一次設定](docs/setup.md)。
3. **新增卡片**：按工具列的 ＋（⌘N），寫下這件工作的內容。
4. **開啟 Claude Code 或 Codex**：在同一個表單的「規格由」「實作由」選 Claude Code 或 Codex，按「儲存」。Rota 會開好這張卡片的終端機、啟動 Agent，並自動連結到這張卡片。
5. **之後再開**：在卡片上按右鍵，選「一鍵開啟規格與實作…」，分別選規格和實作要用的 Agent，就會開好並自動連結。也可以選「開啟終端機」開一個純終端機，自己輸入 `claude` 或 `codex`，再在上方選「規格」或「實作」。

之後的操作，例如同時開好幾個終端機、處理沒有連結到的 Session、設定執行 App 與 Android 不接線，都寫在[使用指南](docs/guide.md)裡。

## 河道模式

Rota 中間那一欄，上面是三條河道（規格、實作、我），下面是卡片的終端機。「河道模式」決定兩者怎麼分空間，有兩種：

| | 收合（預設） | 經典 |
|---|---|---|
| 平常的樣子 | 只留三條河道的標題，下面整塊都是終端機 | 河道一直顯示卡片，終端機在下面 |
| 看卡片 | 點河道標題，河道往下展開，蓋在終端機上面 | 一直看得到 |
| 終端機的大小 | 展開、收回都不變 | 拖動中間的分隔線調整 |

### 收合模式怎麼用

- **展開**：點任一河道標題。拖著卡片（或從右側欄拖 Session）停在河道標題上約半秒，也會自動展開，放下後收回。
- **展開的時候**：三條河道帶著所有卡片往下延伸，蓋在終端機上面。這時終端機不能操作，但裡面的 Claude Code、Codex 照常執行，畫面也不會重排。
- **換卡片**：點一張卡片，河道收回，下面換成那張卡片的終端機。
- **收回**：按 Esc、再點一次河道標題，或點河道以外的地方。這時的 Esc 只用來收回，不會送進終端機，不會中斷 Agent。
- 點河道標題右邊的卡片數，是重新整理這條河道，不會展開。
- 還沒打開任何終端機時（例如剛開的新視窗），河道照常顯示卡片，和經典模式一樣。

### 切換模式

- 在「顯示方式」選單選「河道模式：收合」或「河道模式：經典」，或在「設定 → 外觀與版面 → 河道」選「收合模式」或「經典模式」。
- 所有視窗共用，切換後立即生效。

### 河道標題會呼吸

- 河道裡有卡片的 Agent 正在工作時，那條河道的標題會跟著呼吸。河道收著、或那張卡片被擠到看不到的地方，也看得出 Agent 還在做。兩種模式都有。
- 不想要的話，在「設定 → 外觀與版面 → 動態效果」關掉「當河道的 Agent 正在工作時，讓色條和河道標題呼吸」。

## 使用指南

| 主題 | 內容 |
|---|---|
| [第一次設定](docs/setup.md) | 啟用整合、Codex 的 `/hooks` 核准、確認設定成功 |
| [連結卡片](docs/guide.md#連結卡片) | Claude Code 與 Codex 的連結流程、稍後與不要、取代已連結的 Session、復原 |
| [待配對 Session](docs/guide.md#待配對-session) | 在其他終端機 App 啟動，或當下沒有連結的 Session，之後怎麼連結 |
| [同時開好幾個終端機](docs/guide.md#同時開好幾個終端機) | 同一個專案多個 Claude Code 或 Codex，以及 Codex 的獨立模式 |
| [看懂卡片](docs/guide.md#看懂卡片) | 執行中、已完成、背景工作、監看中、本輪時間、標記本輪已中斷、封存 |
| [完成光暈](docs/guide.md#完成光暈) | 開關、持續時間、只對已連結卡片顯示 |
| [用量](docs/guide.md#用量) | 開啟 Claude Code 帳號用量、看懂用量面板 |
| [執行 App](docs/guide.md#執行-app) | 在專案設定加入 App、選擇目的地、執行紀錄、iPhone 灰掉時怎麼辦 |
| [Android 不接線執行](docs/guide.md#android-不接線執行) | 熱點與 Wi-Fi、配對碼、手機重開機之後 |
| [整合需要更新](docs/guide.md#整合需要更新) | 更新 Rota 之後出現提示時怎麼處理 |


## 隱私與信任

> - **會改動的檔案**：只有 `~/.claude/settings.json` 與 `~/.codex/hooks.json`。Rota 只加入自己的條目，改之前會先備份，你自己的其他 hook 不會被動到。
> - **不讀取**：prompt、程式碼、對話內容、工具輸出。例外只有三種，都只在記憶體裡用，不保存也不上傳：終端機輸入框和附件會看輸入列附近的畫面（例如 `[Image #N]` 標記、Agent 是否回到輸入列）；輸入框的 `/` 清單會讀 skill 和指令檔開頭的名稱與說明；在輸入框按 ↑／↓ 時，會讀 Claude Code 和 Codex 自己的 prompt 紀錄。
> - **不上傳**：所有資料都留在你的 Mac 上，沒有使用統計，Rota 也沒有自己的伺服器。會連網的只有兩種：自動更新向 GitHub 讀取版本資訊，可以在設定中關閉；你自己打開語音輸入時，錄音用你的 OpenAI API key 送到 OpenAI 轉成文字。
> - **可以完全移除**：在 App 內按「解除安裝」，Rota 加入的條目會被移除，其他設定維持原樣。
>
> 完整說明：[隱私](docs/privacy.md)

## 系統需求

| 項目 | 需求 |
|---|---|
| macOS | 15 以上，Apple Silicon 與 Intel 都可以 |
| AI CLI | 至少一個：[Claude Code](https://docs.anthropic.com/claude-code) 或 [Codex CLI](https://github.com/openai/codex)，已安裝並登入 |
| 選用：執行 iOS App | Xcode |
| 選用：執行 Android App | Android Studio（或 Android SDK 與 JDK） |
| 選用：語音輸入 | 你自己的 OpenAI API key |

## 更新與移除

- **更新**：從 1.1.0 起，Rota 每次開啟時會檢查新版本，在背景下載，結束 Rota 時自動安裝；視窗標題右邊也會出現「新版已下載」，點開按「立即重新啟動」就能馬上更新。可以在「設定 → 進階與診斷 → 更新」關閉自動更新，或按「檢查更新…」。從 1.0.0 升級時，請手動到 [Releases](../../releases/latest) 下載一次新的 `.dmg`，覆蓋舊的 Rota，資料會保留。如果 Rota 顯示「整合需要更新」，按一次「更新…」就好。
- **移除**：先在「設定 → Agent 整合」解除安裝整合，再刪除 App。步驟見[完全移除](docs/uninstall.md)。

## 常見問題

<details>
<summary>終端機開了 <code>codex</code>，但沒有跳出連結卡片的提議</summary>

請先確認「設定 → Agent 整合」中的 Codex 已啟用，而且沒有「需要更新」。新的 Codex hook 需要在 Codex 中執行 `/hooks` 核准一次。更多說明見[常見問題](docs/faq.md)。
</details>

<details>
<summary>卡片一直顯示「等待背景工作」</summary>

代表 AI 還有在背景執行的工作，例如 subagent 或背景指令。等它們結束，卡片就會完成。只是在等外部事件的「監看」不會讓卡片卡住，卡片上會顯示「監看中」。
</details>

<details>
<summary>我的 iPhone 在目的地選單中是灰的</summary>

App 要求的最低 iOS 版本比手機的版本新。選單上會寫「需要 iOS xx」。請在 Xcode 調低 Minimum Deployments，或更新手機。
</details>

<details>
<summary>Android 手機想不接線執行</summary>

第一次要先用 USB 接上，在目的地選單選「不接線使用」。之後只要 Mac 連上手機的熱點或同一個 Wi-Fi 就能執行。手機重新開機後，需要再插一次線。
</details>

更多問題：[常見問題](docs/faq.md)

## 回報問題

請到 [Issues](../../issues/new/choose) 選擇「回報問題」，並附上 macOS 版本、Rota 版本（「Rota → 關於 Rota」），以及問題截圖。**請勿貼上 API key 或其他私密資訊。**

## 更新紀錄、授權與聲明

- [更新紀錄](CHANGELOG.md)
- [授權條款](LICENSE)：可以免費下載使用，不開放原始碼。
- Rota 是獨立開發的作品，與 OpenAI、Anthropic 沒有任何關係。Claude、Claude Code 是 Anthropic 的商標；Codex 是 OpenAI 的商標。

© 2026 Yung Fu Lin. 保留所有權利。
