---
title: CK 投資組合最新數據包 (自動每日更新)
updated: 2026-12-03 09:13:31 HKT
source: portfolio_datapack.py (cron 06:00)
auto: true
note: 此檔由腳本自動生成，策略筆記請改 CK.md
---

=== [CK PORTFOLIO MAX DATA PACK v4.1] ===
* 數據提取時間 (HKT): 2026-12-03 09:13:23

## 一、 賬戶資金與流動性全景 (Liquidity & Buying Power) *v4.1 修復版*
* Futu 賬戶 (HKD/USD) — OpenD 即時:
  * 總資產估值: HKD 0 / USD 67,386
  * **實時現金結餘: USD 0 / HKD 0**
  * 剩餘購買力: 673,980 HKD+USD
* IB 賬戶 (HKD/USD) — Flex Web Service (每日 02:10 HKT snapshot):
  * 總資產估值: USD 301,528 (約 HKD 2,351,919) [報表日 2026-12-01, 落後 2 日 ⚠️ 資料落後; 同步於 2026-12-03T09:10]
  * 現金結餘: HKD -0 / USD 7,216
  * 剩餘購買力 / 可用保證金: [Flex 無此欄位 - 不適用]
  * 註: IB 使用 Flex Web Service (每日 02:10 HKT snapshot), 非即時. 即時需另起 IB Gateway.

* Firstrade 賬戶 (USD) — Apex Clearing 月結單 (manual copy, 無 API):
  * 總資產估值: USD 41,450 (約 HKD 323,309) [報表日 20260731, 落後 125 日 ⚠️ 資料落後]
  * 現金結餘: USD 455
  * 剩餘購買力 / 可用保證金: [月結單無此欄位 - 不適用]
  * 註: Firstrade 無公開 API, 月結單人手抄入 holdings_firstrade.json.

## 二、 實時持倉深度透視 + 微觀結構 X 光 (Full Positions + Micro-Structure) *v4.1*
| 賬戶 | 代號 | 股數 | 平均成本 | 最新市價 | 市值 | 佔總資產% | 累計P&L | 累計P&L% | IV Rank | Vol/30dAvg | 下次財報 | 數據來源 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Futu | US.SCHD | 588.0 | 30.206 USD | 35.62 USD | 20945 USD | 5.2% | 3184 USD | 17.9% | 16.2 | 1.1 | - | live-OpenD |
| Futu | US.QQQM | 35.0 | 240.873 USD | 273.5 USD | 9572 USD | 2.4% | 1142 USD | 13.6% | 24.4 | 0.85 | - | live-OpenD |
| Futu | US.AVGO | 51.0 | 370.35 USD | 338.11 USD | 17244 USD | 4.3% | -1644 USD | -8.7% | 62.0 | 0.65 | - | live-OpenD |
| Futu | US.AAPL | 56.0 | 305.56 USD | 350.85 USD | 19648 USD | 4.9% | 2536 USD | 14.8% | 25.9 | 0.69 | - | live-OpenD |
| IB | GRID | 218.0 | 196.402405573 USD | 161.2 USD | 35142 USD | 8.7% | - | - | 35.7 | 3.86 | - | Flex(2026-12-01) |
| IB | PLTR | 227.0 | 131.423413062 USD | 180.55 USD | 40985 USD | 10.2% | - | - | 60.2 | 0.75 | - | Flex(2026-12-01) |
| IB | QQQM | 434.0 | 249.066141779 USD | 275.85 USD | 119719 USD | 29.7% | - | - | 24.4 | 0.85 | - | Flex(2026-12-01) |
| IB | SGOV | 387.0 | 100.683505574 USD | 100.4 USD | 38855 USD | 9.6% | - | - | 3.6 | 0.95 | - | Flex(2026-12-01) |
| IB | SPCX | 122.0 | 140.002405574 USD | 137.5 USD | 16775 USD | 4.2% | - | - | 60.1 | 0.56 | - | Flex(2026-12-01) |
| IB | URA | 840.0 | 50.432105573 USD | 30.49 USD | 25612 USD | 6.4% | - | - | 63.3 | 1.08 | - | Flex(2026-12-01) |
| IB | VRT | 85.0 | 289.688176106 USD | 202.65 USD | 17225 USD | 4.3% | - | - | 80.1 | 0.61 | - | Flex(2026-12-01) |
| Firstrade | CEG | 29.0 | 272.2 USD | 262.75 USD | 7620 USD | 1.9% | - | - | 62.0 | 0.77 | - | Stmt(20260731) |
| Firstrade | GEV | 9.0 | 945.0 USD | 990.29 USD | 8913 USD | 2.2% | - | - | 67.4 | 0.93 | - | Stmt(20260731) |
| Firstrade | QQQM | 86.3518 | 299.4 USD | 283.29 USD | 24463 USD | 6.1% | - | - | 24.4 | 0.85 | - | Stmt(20260731) |

* 📊 總資產估值 (FX→USD, 已 exclude 媽媽資產): **$402,715**
* 🎯 90/10 陣型評估 (CK auth 2026-07-14):
  - 增長 (growth): $363,860 = **90.4%** | 目標 90% | drift +0.4% ✅
  - 防禦 (defense: SGOV+現金): $46,526 = **11.6%** | 目標 10% | drift +1.6% ⚠️ 超配
  - 戶口現金: $7,671

## 三、 觀察名單與掛單深度 (Watchlist & Order Book) + 微觀結構 *v4.1*
* 活動掛單 (Active Orders):
  1. [IB 掛單需 IB Gateway 先讀到; Flex read-only 讀唔到掛單. CK 喺 IB 落單]
* 觀察名單技術快照 + 微觀結構 X 光 (報價: Futu OpenD → yfinance fallback):
  * SPCX: 最新價 $137.50 | IV Rank: 60.1 | Vol/30dAvg: 0.56 | 下次財報: -
  * P: 最新價 $111.49 | IV Rank: 76.2 | Vol/30dAvg: 0.58 | 下次財報: -
  * AVGO: 最新價 $341.86 | IV Rank: 62.0 | Vol/30dAvg: 0.65 | 下次財報: -
  * QQQM: 最新價 $275.85 | IV Rank: 24.4 | Vol/30dAvg: 0.85 | 下次財報: -
  * URA: 最新價 $30.49 | IV Rank: 63.3 | Vol/30dAvg: 1.08 | 下次財報: -

## 四、 宏觀與風險雷達 (Macro Risk Radar) *v4.1 升級*
* MOVE Index: 89.43 (債市恐慌指標, >100=緊張)
* VIX (標普恐慌指數): 18.38 | VIX9D (9日短期): 17.76 | VIX9D/VIX Ratio: 0.97 (Ratio>1=短期恐慌升溫)
* PCC (Put/Call Ratio 全市場): None ( >1.2=極端恐慌/超賣反彈機會; <0.7=極端貪婪/頂部風險 )
* Sahm Rule: 0.0% (衰退指標, >0.5%=衰退信號)
* High-Yield Spread: 3.51% (信用違約風險, >6%=壓力)
* FOMC 倒數: 5 天 (下次 2026-12-08)

## 五、 Alpha 獵物名單 (Quant Screener) *v4.1 動態 AI 生態圈版*
* 掃描 [納斯達克 100 / 標普 500] 成份股 — 第0層硬門檻(市值>100億/30日均量>200萬/價>EMA200) + 第1層多因子計分(滿分100) — 僅列 總分>=65 前 3-5 隻
* 計分: 估值現金流(ROIC>15%+15/FCF>2%+15/EV-EBITDA<35+10) | 錯殺支撐(RSI30-52+15/價入EMA50±3%+10/12-1動能>0+10) | 微觀(Vol比>1.2+15/IV Rank<50+10)
| 代號 | 最新價 | 總分 | EV/EBITDA | FCF% | RSI | Vol比 | 距離 EMA50 % |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AAPL | $350.95 | 75 | 30.0 | 2.07% | 44.5 | 0.64x | +2.13% |
| FOXA | $67.99 | 65 | 7.2 | 3.10% | 50.0 | 0.50x | +4.03% |
* 數據更新: 2026-12-03 05:33:35 HKT

## 六、建議行動 (Actionable Insights)
1. ✅ **陣型健康** — 90/10 drift 在 ±3% 內，保持現狀
2. 🎯 **Alpha 機會**: AAPL (總分 75) — 考慮研究後分批建倉
3. 📅 **FOMC 倒數 5 天** → 議息前市場波動加劇，避免重倉操作

=== [END OF MAX DATA PACK v4.1] ===
