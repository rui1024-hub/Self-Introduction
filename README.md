# Self-Introduction
# 個人簡歷網站 (Single Page Portfolio)

本專案為前端開發與 Git/GitHub 版本控制實作作業，呈現個人資訊、核心技能、成長經歷時間軸與互動式作品集燈箱，並支援響應式網頁設計（RWD）。

## 網站預覽與專案連結
- **GitHub Pages 公開網址：** https://rui1024-hub.github.io/Self-Introduction/
- **GitHub Repository：** https://github.com/rui1024-hub/Self-Introduction

## A/B 版本實驗說明
針對「核心技能」區塊，我分別建立了兩個功能分支進行 A/B 測試：
- **版本 A（`feature/skills-bars` - 進度條版）**：以百分比進度條呈現技能熟練度（PR 保留未合併）。
- **版本 B（`feature/skills-tags` - 標籤雲版）**：以單橫排膠囊標籤呈現技能關鍵字，並搭配 hover 放大互動效果（已合併至 `main`）。

**採用與未採用原因：**
最終我選擇將 **版本 B（標籤雲版）** 合併至 `main`，並保留版本 A 未合併。原因在於現階段作為大學生，跨領域能力（如口語表達、程式分析與網頁切版）較難用精確的「百分比」客觀量化，單橫排標籤雲能避免主觀打分的尷尬，且在手機版窄螢幕下的自動換行排版也更輕快自然。

## Git Revert 版本回復說明
我在這次作業中使用 `git revert` 回復某個 commit，原因是在 `main` 分支開發時不小心提交了一筆包含測試除錯文字的 commit（`test: add accidental debug text`）。為了不破壞既有的 commit 歷史紀錄並確保版本追蹤的完整性，我使用 `git revert HEAD` 產生一筆新的反向提交來安全還原網頁內容，而非使用會改寫歷史的 `git reset`。