# Quantimes · AI 交接說明

> 俾任何 AI（Claude、ChatGPT、Gemini、Grok…）讀嘅總說明。讀完呢份 + `STATUS.md` 就識跟進，唔使 Ben 由頭解釋。
> 網站：https://traderben2084.github.io/daily-briefing/
> Repo：`TraderBen2084/daily-briefing`（公開，唔好放任何 token / 密碼）

## 1. 係咩
Ben（獨立交易員，多倫多，美東時間）嘅每日市場報告網站。全部自動產生，喺一部 Mac mini 上跑，發佈去 GitHub Pages。
交易風格：短線 1–5 日，回調入場為主、突破為次（1D / 4H / 15M）。

## 2. 頁面

| 頁 | 網址 | 產生方式 | 主要數據 |
|---|---|---|---|
| 總頁 | `/` | `scripts/build_portal.py` 自動砌 | 讀各頁最新數據 |
| 美股簡報 | `/us/` | Cowork 18:15（Deepvue + WebSearch），只寫美股；順手寫 Crypto 新聞 | `briefing.txt`、`modules/web-news/crypto/` |
| 恒指收市 | `/hsi/` | `hsi-analysis/main.py`（10:00 ET）；港股新聞由 Cowork 04:07 寫 | `hsi-analysis/data/日期.json`、`modules/web-news/hk/` |
| 黃金 XAUUSD | `/gold/` | `gold-analysis/main.py` | `site/gold/history/日期.json` |
| Crypto | `/crypto/` | `crypto-analysis/main.py` | `site/crypto/state/日期.json` |
| AI Cycle | `/ai-cycle/` | `ai_cycle/main.py` + Cowork 讀 Deepvue | `ai_cycle/deepvue_data.json` |
| X 新聞 | `/news/` | Grok 讀 X → `modules/x-news/inbox/日期.md`（測試中） | markdown |
| 總括評論 | `/summary/` | Cowork 20:15 綜合各頁 → `scripts/build_summary.py` | `modules/summary/日期.md` |
| 歷史存檔 | `/archive/` | 自動 | `site/us/archive/`、`site/ai-cycle/日期.html` |

各模組詳細設計：`hsi-analysis/README.md`、`gold-analysis/HANDOFF.md`、`crypto-analysis/HANDOFF.md`（喺 Ben 部 Mac，唔喺 repo）。

### Earnings Gap 候選（美股頁入面嘅區塊）
- `scripts/earnings_gap.py`（17:30 ET 一至五）：TradingView 篩選器股票池（美國普通股、市值 > $2B、唔要 REIT/SPAC、業績喺 2026-09-15 後）+ yfinance 日線 → 業績反應日 gap up ≥ 5% → 旗形四組（已突破 / 近旗頂 / 旗形下半 / 已破位）→ `modules/earnings-gap/latest.json`
- Gap 原因：美股 Cowork 排程用 WebSearch 寫入 `modules/earnings-gap/reasons.json`（key = `代號|gap日期`，查過唔再查）
- `scripts/build_earnings_gap.py`：發佈時插入 `site/us/index.html`（`<!-- EG-START -->` 至 `<!-- EG-END -->`）

## 3. 本機 folder（`~/Documents/dailyreport/`）
```
site/              ← GitHub repo 本身（GitHub Pages 直接 serve）
  assets/theme.css ← 全站共用風格（由 shared/ 抄過嚟）
  STATUS.md        ← 每次發佈自動更新嘅進度表
scripts/           ← publish.sh、build_portal.py、send_telegram.py
shared/theme.css   ← 風格嘅「正本」，改呢個
modules/           ← 新模組：x-news、summary
hsi-analysis/ gold-analysis/ crypto-analysis/ ai_cycle/   ← 各分析模組
logs/              ← 所有 log
_to_delete/        ← 待 Ben 自己刪嘅舊檔
```

## 4. 發佈時間
固定兩次（美東）：**10:15**（恒指出完）同 **20:30**（其餘全部出完）。
`scripts/publish.sh`：整理美股檔案 → 砌總頁 → `git add/commit/push`。各模組自己**唔好** push。

## 5. 規矩（改 code 前一定要睇）
- Mac 嘅 `python3` 係 **3.9**：唔准用 3.10+ 語法，每個 `.py` 頂加 `from __future__ import annotations`。
- **綠升紅跌**，全站一致（包括港股）。
- 風格 = 「D · Heatmap」：黑底、熱力格，顏色深淺代表訊號強度。新頁一律 link `assets/theme.css`，唔好自己再定一套顏色。
- 唔用手動輸入：拎唔到數就標「略過」，唔准用舊數頂替。
- 唔用付費 API（Anthropic API 等）；研究部分用 Claude Cowork / Claude Code 訂閱。
- Ben 唔熟開發術語，解釋要用淺白廣東話。

## 6. 進行中
見 `STATUS.md` 同下面清單：
- [x] 執 folder、共用風格、總頁、固定時間發佈
- [x] 各頁換成 D 風格 + 頂部導航（恒指、黃金、Crypto、AI Cycle 改程式；美股跟 `DESIGN-quantimes.md`）
- [x] X 新聞頁（`scripts/build_news.py`，讀 Grok 輸出）
- [x] 總括評論頁（`scripts/build_summary.py`；Cowork 20:15 跟 `modules/summary/PROMPT.md` 寫 markdown）
- [x] HSI 圖表改用 Vela 互動 K 線（試行，載入失敗退返 PNG）
- [ ] 美股 Cowork prompt 改用 `DESIGN-quantimes.md`（等 Ben 改）

## S2 pull back 候選（2026-11-25 起取代舊 Pullback 候選）
- 程式：scripts/s2_pullback.py（由 us_screener.py 調用），結果喺 modules/us-screener/latest.json 嘅 "s2"
- 週線形態：跌 ≥30%、最低位 ≥8 週前、橫行 ≥10 週、收市價區間頂突破（16 週內、量 ≥1.3x）、收復跌幅 ≤65%、
  回測框頂 −5%~+8% 或貼 10 週線、30 週線向上、橫行 U/D>1、回調縮量；有盈利 + EPS/收入 YoY>0
- 行業轉強只做參考（🔥 排前）；差一個條件嘅放「觀察名單」
- 單隻檢查：python3 scripts/s2_pullback.py TICKER

## 大市寬度 Market Monitor（2026-11-29 加入）
- scripts/breadth.py（us_screener.py 調用）→ modules/us-screener/breadth.csv（每日一行）+ latest.json "breadth"（最近 20 日）
- 參考 Stockbee：今日升/跌 4%、5/10 日比率、季/月升跌 25%、月升跌 50%、T2108（40 日線，冇就 50 日線）、S&P
- 未有：34 日升跌 13%；升 4% 未要求成交量大過上日

## X 新聞好淡指標（2026-11-30 加入）
- scripts/news_sentiment.py（build_news.py 自動調用）→ modules/x-news/sentiment.json；標普收市存 modules/x-news/spx.csv
- 分數 = Σ(利好+1/利淡−1/中性0 × 重要度)÷Σ重要度，只計 美股/宏觀/AI；周末新聞併入下一個交易日
- 3 日平均 vs 標普 3 日：新聞排喺之前 60 個交易日最淡 20% 而標普冇跌 = 壞消息唔跌（見底）；最好 20% 而標普冇升 = 好消息唔升（見頂）
- 唔用固定界線（Grok 標籤 / 帳戶 / 數量會變）；首 20 個交易日只顯示分數，唔出訊號
- 顯示：X 新聞頁頂（連圖）+ 美股頁（精簡版）

## News Intelligence v2（2026-12-02 開始，Ben 已批准）
- 決定：分類由 Grok 寫入時做（方案 A）；v2 剔價格新聞 + 【未證實】；方向以美股大市為準；舊 14 日之後補分類；Balanced composite / 板塊好淡等 60 個交易日數據後先做
- 第 1 步已完成：news_sentiment.py 並排計 legacy（頂層欄位，不變）+ v2（days[].v2）+ 覆蓋數字（days[].cov）；每次結果追加入 modules/x-news/sentiment_history.csv
- Grok 新欄位（每條新聞可選加寫）：類別 / 範圍 / 類型 / 大市方向 / 板塊；build_news.py FIELD 已識別，冇寫都照常運作
- 技術報告：https://claude.ai/artifact/1Hzk8LSXzfGudvqtzfX56B

## TradingView watchlist（2026-12-14 改用 TradingView MCP，唔再用 Chrome）
- 19:12 排程「TradingView watchlist 更新（Quantimes + S2 pullback）」：清空再加入
  - modules/earnings-gap/tv_watchlist.txt → 🤖Quantimes（id 359994723）
  - modules/us-screener/tv_s2.txt（us_screener.write_tv_s2 產生：###S2 PULLBACK + ###WATCH - 1 CONDITION SHORT）→ 🤖S2 pullback（id 360013267）
- 19:05「Earnings Gap 原因」只做 WebSearch 原因

## 新聞指標 v3：中長線 / 背離（2026-12-21，Ben 確認冇短線預測力，改睇趨勢同背離）
- news_sentiment.py `_trend()` → days[].v3：10 / 20 日好淡比例 = 利好權重 ÷（利好 + 利淡）權重，只用乾淨版新聞；宏觀線 = 類別 MAC/MON/FIS/GEO（舊格式用市場 = 宏觀）
- 趨勢：10 日比 20 日 ≥ +3 個百分點 = 轉好，≤ −3 = 轉差；背離用標普 20 日區間位置 + 有冇創 20 日新高 / 新低
- 狀態：bottom_div 壞消息唔跌 / bottom_warn 新聞先轉好（低位）/ top_div 好消息唔升 / top_warn 新聞先轉差（高位）/ sync / none
- 頁面：X 新聞頁頂新卡 + 圖；舊每日分數摺埋；美股頁精簡版只顯示狀態
- 未做：同 Market Monitor 寬度確認（強 / 弱背離），跑一兩星期後再加
