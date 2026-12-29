# 當產出變便宜，誰來判斷它值得信任？｜微軟《7 Big Questions for 2027》深度導讀

本目錄收錄對微軟 Microsoft Source〈[7 Big Questions for 2027](https://news.microsoft.com/source/features/innovation/7-big-questions-for-2027/)〉（2026-12-11）的非官方繁體中文深度導讀與全文譯本。

> 本導讀的分析、翻譯、撰稿、查證、審稿與插圖皆由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

## 線上閱讀
- 深度導讀：<https://lushinshang.github.io/microsoft-7-big-questions-2027/>
- 全文繁中譯本（非官方）：<https://lushinshang.github.io/microsoft-7-big-questions-2027/translation-zh.html>

## 模型與工具分工
- **規劃**：`agy`（`gemini-4-hydrogen-high` 完整拆讀）＋ `claude code`（`opus` 決定 `editorial-graphite` 風格、`is-mentor` / `ai-mentor-agents` 雙透鏡與非模板大綱）
- **執行建置**：`codex exec`（高推理外部查證與媒體回應檢索、撰寫導讀、`imagegen` 生成 16:9／9:16 無文字 Hero 封面）、`agy`（完整繁中譯文）、主控製作雙版動態 SVG 與 12 組合互動探索器
- **審查與事實查核**：`claude code`（`opus` 依 `editor-in-chief` 準則執行雙軌審查並落實 6 項紅燈修訂）
- **驗收封存與發布**：Playwright 雙尺寸驗收、`seal_delivery.py` 封存、`stage_publish.sh` 推送 GitHub Pages

## 檔案清單
- `index.html` / `microsoft-7-big-questions-2027.md`：深度導讀
- `translation-zh.html` / `translation-zh.md`：非官方繁中全文譯本
- `images/`：自製 16:9／9:16 Hero 封面、`og-hero.jpg`、6 張最佳化官方原圖、2 組雙版動態 SVG
- `share_post.md`：5 則純文字 LINE 分享文
- `research/`：需求確認、Opus 規劃、查證帳本、總編審查、QA 報告與建置設定（僅留本機）
