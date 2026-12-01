# 傻瓜安裝指南（Windows）：10 分鐘在自己電腦跑起來

如果你已經在 [3 分鐘體驗](01-3min-tour.md) 看完運作方式，現在想在自己電腦上親手按按鈕體驗，只要照著下面 4 個大步驟做就好。

> 目前這套一鍵啟動腳本（`start-wiki-web.bat`）是針對 **Windows** 設計的。

---

## 步驟 1：先裝好 4 個免費工具（只需要裝一次）

你不用懂怎麼寫程式，只要知道它們各自在幹嘛，點連結下載安裝即可（全部用預設選項按「下一步」就好）：

1. **[Git for Windows](https://git-scm.com/downloads/win)** — 用來把這份範例和工作台程式一次下載到電腦裡。
2. **[Node.js（選 22 以上版本，建議 LTS）](https://nodejs.org/en/download)** — 讓本機網頁工作台能在你電腦跑起來的引擎。
3. **[Obsidian](https://obsidian.md/download)** — 用來看你個人維基百科的漂亮筆記軟體。
4. **[Codex CLI](https://developers.openai.com/codex/cli)** — 讓本機工作台能呼叫 AI 的小工具（需要登入 ChatGPT / OpenAI 帳號，**不需要另外申請 API Key**）。

### 裝完怎麼確認有成功？
按鍵盤 `Win` 鍵，搜尋並打開 **PowerShell**（藍色或黑色視窗），貼上以下三行並按 Enter，只要都有出現版本數字就過關了：

```powershell
git --version
node --version
codex --version
```

---

## 步驟 2：登入你的 AI 帳號（Codex CLI）

在同一個 PowerShell 視窗輸入：

```powershell
codex login
```

這會打開瀏覽器請你登入帳號，看到成功訊息就可以關掉分頁。

---

## 步驟 3：下載工作台與租屋範例，並建立「練習副本」

建議先在桌面或文件夾裡找一個空位置（例如 `C:\llm-wiki-lab`），在 PowerShell 裡依序複製貼上以下指令：

```powershell
mkdir C:\llm-wiki-lab
Set-Location C:\llm-wiki-lab

# 1. 下載這份小白教學與租屋範例
git clone https://github.com/TaylorShiehUSI/llm-wiki-for-everyone.git

# 2. 複製一份「練習用副本」（改壞了隨時重複製一份就好，不怕弄髒原本範例）
Copy-Item -Recurse .\llm-wiki-for-everyone\example-vault .\my-rental-demo

# 3. 下載本機網頁工作台並切換到本教學驗證過的穩定版本
git clone https://github.com/TaylorShiehUSI/llm-wiki-local-web.git
Set-Location .\llm-wiki-local-web
git switch --detach f29b76c905b36d68a5f0588f1dcdfbb01188ccbc

# 4. 安裝必要元件並建置（第一次大約需要 1～2 分鐘）
npm.cmd ci
npm.cmd run build
```

> **為什麼要切到固定版本（`f29b76c9...`）？**
> 為了確保你看到的畫面、按鈕名稱跟本指南一模一樣，不會因為工作台改版而對不上。

*(註：如果你還沒將本 repo 推上 GitHub、目前是直接在本機資料夾打開這份指南，請略過第 1 步 `git clone`，直接把你本機的 `example-vault` 複製成 `C:\llm-wiki-lab\my-rental-demo` 即可。)*

---

## 步驟 4：打開 Obsidian 與本機工作台，確認「三顆綠燈」

### A. 在 Obsidian 打開你的練習副本
1. 打開 **Obsidian**，選 **「開啟資料夾作為 Vault」**。
2. 選擇剛剛複製出來的 `C:\llm-wiki-lab\my-rental-demo`。
3. 點開左側的 `wiki/index.md`，你現在就能像逛維基百科一樣，點進「候選物件總比較表」和「避雷清單」看看原本長什麼樣子！

### B. 啟動本機工作台
回到 `C:\llm-wiki-lab\llm-wiki-local-web` 資料夾，直接**雙擊 `start-wiki-web.bat`**（或在 PowerShell 執行 `.\start-wiki-web.bat`）。

幾秒後瀏覽器會自動打開 `http://127.0.0.1:4310/`：
1. 點右上角的 **「Vault 設定」**（第一次開啟時會自動展開）。
2. 貼上你的練習資料夾完整路徑：`C:\llm-wiki-lab\my-rental-demo`，按儲存。
3. 確認畫面上方出現**三顆正常狀態燈號**：
   - **Vault：已連線**
   - **AGENTS.md：已偵測**
   - **Codex：已登入**

### C. 做一個 5 秒小測試
在「查找」分頁的搜尋欄輸入 `RENT-B02`，點選跳出來的結果，右側抽屜會立刻秀出《捷運閣樓》的手機看屋備忘錄原文！看到這個畫面，代表你已經 100% 準備好了。

---

## 常見卡關速查表

| 遇到的狀況 | 怎麼解決 |
| --- | --- |
| 畫面頂部顯示 **Codex：未登入** | 在 PowerShell 再跑一次 `codex login`，登入完成後回到網頁重新整理即可。 |
| 雙擊 `start-wiki-web.bat` 沒開起來，或提示 4310 埠被佔用 | 在工作台資料夾的 PowerShell 執行 `.\start-wiki-web.bat --check-only` 看錯誤原因；若 4310 已被其他程式佔用，先輸入 `$env:PORT = '4311'` 再執行 `.\start-wiki-web.bat`。 |
| 想關掉工作台怎麼辦？ | 直接關掉剛剛跳出來的黑色終端機視窗，或在視窗裡按 `Ctrl + C`。 |
| 練習過程中改亂了，想全部重來？ | 刪掉 `C:\llm-wiki-lab\my-rental-demo`，重新從 `example-vault` 複製一份乾淨副本即可！ |

---

👉 **恭喜完成準備！** 接著進入最有趣的 [實戰一：把剛看完的 B 案補進比較表](04-hands-on-mission-1.md)。
