# 核酸與遺傳 · 光的記憶卡

一個以天空畫作為主視覺的閃卡網站，幫助背誦「核酸與遺傳」單元（DNA 構造、複製、轉錄、轉譯、PCR、電泳等共 81 張卡）。

## 功能
- **主視覺**：以附圖天空畫作為 hero 背景。
- **閃卡背誦**：點卡片翻面看答案，左右鍵 / 按鈕換卡，可洗牌。
- **限時闖關挑戰**：10 題四選一，每題 15 秒，3 條命，連勝加分。
  - 答對 / 答錯 / 過關 / 出局皆有即時合成音效（可右上角開關）。

## 部署到 GitHub Pages
1. 建立一個新的 repository（例如 `dna-flashcards`）。
2. 把這個資料夾的全部檔案上傳（`index.html`、`hero.jpg`、`.nojekyll`、`README.md`）。
   ```bash
   git init
   git add .
   git commit -m "DNA flashcards site"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/dna-flashcards.git
   git push -u origin main
   ```
3. 到 repo 的 **Settings → Pages**，Source 選 `main` branch、`/ (root)`，存檔。
4. 約一分鐘後即可由 `https://<你的帳號>.github.io/dna-flashcards/` 開啟。

## 檔案
- `index.html` — 整個網站（HTML / CSS / JS 與閃卡資料皆內嵌）
- `hero.jpg` — 主視覺圖
- `.nojekyll` — 讓 GitHub Pages 直接服務檔案
