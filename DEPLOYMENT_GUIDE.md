# 部署指南 DEPLOYMENT GUIDE
# 教會宣傳品 Prompt 生成器 · Church Promo Prompt Generator

> 預計時間 Estimated time: **10 分鐘 10 mins**（如果你已有 GitHub 戶口）

---

## 📋 部署前準備 Before You Start

你需要 You need：

- [x] 一個 GitHub account（免費就得。A free one works.）
- [x] 呢 3 個檔案 These 3 files:
  - `spec.md`
  - `index.html`
  - `DEPLOYMENT_GUIDE.md`（呢份）

---

## 🚀 部署步驟 Deployment Steps

### Step 1 ｜ Create 新 repo on GitHub

1. 登入 [github.com](https://github.com)
2. 右上角 `+` → `New repository`
3. 填寫：
   - **Repository name**: `church-promo-prompt-generator`
     （或者你想要嘅其他名，短啲都得，例：`church-promo`）
   - **Description**: `AI prompt generator for church promo materials`
   - **Public**: ✅ 一定要 Public（GitHub Pages 免費版需要）
   - **Initialize**: ✅ 加 README.md
4. `Create repository`

---

### Step 2 ｜ Upload 檔案 Upload Files

1. 喺新 repo 頁面 click `Add file` → `Upload files`
2. 拖入或選擇以下 3 個檔案：
   - `spec.md`
   - `index.html`
   - `DEPLOYMENT_GUIDE.md`
3. 底下 commit message 寫 `Initial commit`
4. `Commit changes`

---

### Step 3 ｜ 啟用 GitHub Pages · Enable Pages

1. 喺 repo 頂部選 `Settings`
2. 左邊 side menu 選 `Pages`
3. **Source**: 選 `Deploy from a branch`
4. **Branch**: 選 `main`，folder 選 `/ (root)`
5. `Save`
6. 等約 1-3 分鐘，頁面會顯示：
   ```
   Your site is live at https://[你的 username].github.io/church-promo-prompt-generator/
   ```

---

### Step 4 ｜ 重要！更新 SPEC_URL

📌 **如果你用其他 GitHub account 或 repo 名**，必須改 `index.html` 裡面一行：

1. 喺 repo click `index.html`
2. Click 右上角鉛筆 icon `Edit this file`
3. 搜索（Ctrl+F / Cmd+F）：`SPEC_URL`
4. 你會見到呢行：
   ```javascript
   const SPEC_URL = "https://raw.githubusercontent.com/ivantheservant/church-promo-prompt-generator/main/spec.md";
   ```
5. 改成：
   ```javascript
   const SPEC_URL = "https://raw.githubusercontent.com/[你的 username]/[你的 repo 名]/main/spec.md";
   ```
6. 底下 `Commit changes`

🔗 **點樣搵到正確嘅 raw URL**：喺 repo 入面 click `spec.md`，再 click 右上角 `Raw` 按鈕，瀏覽器網址 bar 就係正確嘅 URL。

---

### Step 5 ｜ 測試 Test

1. 打開部署好嘅 URL：
   `https://[你的 username].github.io/church-promo-prompt-generator/`
2. 用以下 test case 填表：
   - 活動名稱：`母親節主日`
   - 活動類型：`母親節`
   - 日期：`10 May 2026`
   - 時間：`Sunday 10:30 AM`
   - 地點：`播道會聖道堂`
   - 語言：`中英雙語`
   - 主標題：`母親節主日`
   - 經文：`箴言 31:26`
   - 風格：`✨ 讓 AI 決定`
   - 版面：`✨ 讓 AI 決定`
   - 平台：`👑 Nano Banana Pro`
3. Click `✨ 生成 Prompt`
4. Click `複製 Copy`
5. 打開 Claude.ai / ChatGPT / Gemini，貼上，send
6. AI 應該：
   - ✅ 成功 fetch spec.md
   - ✅ 回覆用繁體中文
   - ✅ 推薦「水彩柔和」風格
   - ✅ 產出完整嘅 image generation prompt
   - ✅ 含和合本經文引用

如果 ✅ 以上都 work → **恭喜你部署成功！**

---

## 🔧 點測試唔同情境 Test Scenarios

建議用埋呢幾個 test case，確保 spec 喺唔同情境都 work：

| Test | 場景 Scenario | 預期結果 Expected |
|---|---|---|
| 1 | 母親節主日（如上） | 水彩柔和 / 上圖下文 |
| 2 | 青年佈道會 + 中英雙語 | 粗體字體 / 字體為王 |
| 3 | 聖誕平安夜 + 只中文 | 聖經古典 / 對稱居中 |
| 4 | 小組聚會 + 粵語 | 手寫親和 / 上圖下文 |
| 5 | 退修會 + 上傳舊海報作參考 | AI 會分析參考圖風格再建議 |

---

## 🛠️ 日後更新 Maintenance

### Spec 要改？Adjust the spec?

1. 去 repo click `spec.md` → 鉛筆 icon → 改文字 → Commit
2. **即時生效**（因為使用者每次用都係 fetch 最新版）
3. 唔需要重新 deploy，GitHub Pages 自動更新

### HTML UI 要改？Adjust the UI?

1. 同樣方式改 `index.html`
2. Commit 後等 1-3 分鐘，GitHub Pages 自動重建
3. 瀏覽器按 `Ctrl+Shift+R` / `Cmd+Shift+R` 強制 refresh cache

### 加 features？ Add features?

開新 branch、改完之後 merge 到 main 就得。建議有重大改動前先：
```
cp index.html index.html.backup
```
或者用 git branch 保存舊版。

---

## 🎨 自訂化 Customisation

### 改品牌名／tagline

喺 `index.html` 搜：
- `No-Nonsense Gospel` → 改成你嘅品牌
- `教會宣傳品 Prompt 生成器` → 改成你嘅產品名
- `工具為牧養服務。` → 改成你嘅 tagline

### 改配色

喺 `<style>` 頂部嘅 `:root` 改變數：
```css
--bg: #0F1419;        /* 背景色 */
--accent: #C73E3E;    /* 主 accent（紅色）*/
--accent-warm: #D4AF6A; /* 副 accent（金色）*/
```

### 加／減活動類型

喺 `<select id="eventType">` 區塊加減 `<option>`。
記得同時更新 `spec.md` 嘅「活動類型 → 風格推薦」對照表，
否則 AI 唔知新類型要配邊種風格。

### 加新風格

1. 喺 `spec.md` 嘅「風格庫」加新風格嘅完整描述（Keywords / 
   Palette / Fonts / Best for / Mood）
2. 喺 `index.html` 嘅 `<select id="style">` 加 `<option>`
3. Commit 就得

---

## 🆘 Troubleshooting

### ❌ AI 話 fetch 唔到 spec URL

- 檢查 `index.html` 入面嘅 `SPEC_URL` 係咪啱（見 Step 4）
- 喺瀏覽器直接打開 SPEC_URL，應該見到 `spec.md` 嘅純文字
- Repo 要係 `Public`，唔係 `Private`

### ❌ GitHub Pages 顯示 404

- Settings → Pages 睇下 source branch 揀啱咗未
- 等多 5-10 分鐘，首次部署有時會延遲
- URL 大小寫敏感，確認 repo 名稱串啱

### ❌ 貼完 prompt 俾 AI，佢只係當普通問題答

- 確認 AI 有 web fetch 能力（Claude 預設有；ChatGPT 要 GPT-4 / GPT-5；
  Gemini Advanced 有）
- 喺 AI 前面補一句：「請用你嘅 web fetch tool 取得 URL 內容」

### ❌ 中文字輸出錯咗

- 呢個係 AI 圖像平台嘅問題，唔係 spec 嘅問題
- 轉用 **Nano Banana Pro**（中文準確率 94%）
- 或者用 spec 入面嘅 Two-Step Method：先叫 AI 確認文字內容，
  再叫佢生成圖像

### ❌ 表單填完 click Generate 冇反應

- 打開瀏覽器 DevTools（F12）→ Console 睇有冇 error
- 通常係某個 field 個 id 打錯；對照 `index.html` script 區塊嘅
  `document.getElementById('...')` 名稱

---

## 📬 反饋 Feedback

發現 bug、想加 features、想分享你嘅 use case？

- GitHub Issues: `https://github.com/[你的 username]/church-promo-prompt-generator/issues`
- YouTube: [@nononsensegospel](https://www.youtube.com/@nononsensegospel)

---

## 📜 授權 Licence

呢個 project 係開源嘅（MIT licence 建議）。  
歡迎教會同工、ministry 同工 fork 嚟改造使用。  
如果你做咗好嘢，歡迎 share 返俾社群。

This project is open-source (MIT licence suggested).  
Churches and ministries welcome to fork and adapt.  
If you build something cool, please share back to the community.

---

**部署完可以開始用啦！🎉 Deploy done, start using!**

一條 URL 就可以俾教會全部同工用，不需要各人自己設定 AI。  
One URL for all church staff to use, no individual AI setup needed.
