---
title: CK 投資組合最新數據包 (自動每日更新)
updated: 2026-12-08 07:00:39 HKT
source: portfolio_datapack.py (cron 06:00)
auto: true
note: 此檔由腳本自動生成，策略筆記請改 CK.md
---

=== [CK PORTFOLIO MAX DATA PACK v4.1] ===
* 數據提取時間 (HKT): 2026-12-08 07:00:21

## 一、 賬戶資金與流動性全景 (Liquidity & Buying Power) *v4.1 修復版*
* Futu 賬戶 (HKD/USD) — OpenD 即時:
  * 總資產估值: HKD 0 / USD 65,520
  * **實時現金結餘: USD 0 / HKD 0**
  * 剩餘購買力: 658,455 HKD+USD
* IB 賬戶 (HKD/USD) — Flex Web Service (每日 02:10 HKT snapshot):
  * 總資產估值: USD 296,256 (約 HKD 2,310,794) [報表日 2026-12-04, 落後 4 日 ⚠️ 資料落後; 同步於 2026-12-08T07:00]
  * 現金結餘: HKD -0 / USD 7,304
  * 剩餘購買力 / 可用保證金: [Flex 無此欄位 - 不適用]
  * 註: IB 使用 Flex Web Service (每日 02:10 HKT snapshot), 非即時. 即時需另起 IB Gateway.

* Firstrade 賬戶 (USD) — Apex Clearing 月結單 (manual copy, 無 API):
  * 總資產估值: USD 41,450 (約 HKD 323,309) [報表日 20260731, 落後 130 日 ⚠️ 資料落後]
  * 現金結餘: USD 455
  * 剩餘購買力 / 可用保證金: [月結單無此欄位 - 不適用]
  * 註: Firstrade 無公開 API, 月結單人手抄入 holdings_firstrade.json.

## 二、 實時持倉深度透視 + 微觀結構 X 光 (Full Positions + Micro-Structure) *v4.1*
| 賬戶 | 代號 | 股數 | 平均成本 | 最新市價 | 市值 | 佔總資產% | 累計P&L | 累計P&L% | IV Rank | Vol/30dAvg | 下次財報 | 數據來源 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Futu | US.SCHD | 588.0 | 30.206 USD | 35.47 USD | 20856 USD | 5.3% | 3095 USD | 17.4% | 19.6 | 1.1 | - | live-OpenD |
| Futu | US.QQQM | 35.0 | 240.873 USD | 265.27 USD | 9284 USD | 2.3% | 854 USD | 10.1% | 33.4 | 0.89 | - | live-OpenD |
| Futu | US.AVGO | 51.0 | 370.35 USD | 310.22 USD | 15821 USD | 4.0% | -3067 USD | -16.2% | 10.4 | 0.85 | - | live-OpenD |
| Futu | US.AAPL | 56.0 | 305.56 USD | 349.46 USD | 19570 USD | 4.9% | 2458 USD | 14.4% | 5.0 | 0.7 | - | live-OpenD |
| IB | GRID | 218.0 | 196.402405573 USD | 156.76 USD | 34174 USD | 8.6% | -8642 USD | -20.2% | 44.4 | 0.69 | - | Futu live |
| IB | PLTR | 227.0 | 131.423413062 USD | 177.56 USD | 40306 USD | 10.2% | 10473 USD | 35.1% | 61.7 | 0.59 | - | Futu live |
| IB | QQQM | 434.0 | 249.066141779 USD | 265.27 USD | 115127 USD | 29.1% | 7032 USD | 6.5% | 33.4 | 0.89 | - | Futu live |
| IB | SGOV | 387.0 | 100.683505574 USD | 100.47 USD | 38882 USD | 9.8% | -83 USD | -0.2% | 3.6 | 1.13 | - | Futu live |
| IB | SPCX | 122.0 | 140.002405574 USD | 128.2 USD | 15640 USD | 4.0% | -1440 USD | -8.4% | 11.6 | 0.84 | - | Futu live |
| IB | URA | 840.0 | 50.432105573 USD | 29.58 USD | 24847 USD | 6.3% | -17516 USD | -41.3% | 68.0 | 0.7 | - | Futu live |
| IB | VRT | 85.0 | 289.688176106 USD | 174.77 USD | 14855 USD | 3.8% | -9768 USD | -39.7% | 86.8 | 1.18 | - | Futu live |
| Firstrade | CEG | 29.0 | 272.2 USD | 243.23 USD | 7054 USD | 1.8% | -840 USD | -10.6% | 55.1 | 0.75 | - | Futu live |
| Firstrade | GEV | 9.0 | 945.0 USD | 731.42 USD | 6583 USD | 1.7% | -1922 USD | -22.6% | 70.4 | 1.24 | - | Futu live |
| Firstrade | QQQM | 86.3518 | 299.4 USD | 265.27 USD | 22907 USD | 5.8% | -2947 USD | -11.4% | 33.4 | 0.89 | - | Futu live |

* 📊 總資產估值 (FX→USD, 已 exclude 媽媽資產): **$395,537**
* 🎯 90/10 陣型評估 (CK auth 2026-07-14):
  - 增長 (growth): $356,655 = **90.2%** | 目標 90% | drift +0.2% ✅
  - 防禦 (defense: SGOV+現金): $46,641 = **11.8%** | 目標 10% | drift +1.8% ⚠️ 超配
  - 戶口現金: $7,759

## 三、 觀察名單與掛單深度 (Watchlist & Order Book) + 微觀結構 v4.1
* 活動掛單 (Active Orders):
  1. [IB 掛單需 IB Gateway 先讀到; Flex read-only 讀唔到掛單. CK 喺 IB 落單]

* 觀察名單技術快照 + 微觀結構 X 光 (報價: Futu OpenD → yfinance fallback):

| 代號 | 最新價 | IV Rank | Vol/30dAvg | 下次財報 |
| :--- | ---: | ---: | ---: | :--- |
| SPCX | $128.20 | 11.6 | 0.84 | - |
| P | $108.20 | 81.9 | 0.32 | - |
| AVGO | $310.22 | 10.4 | 0.85 | - |
| QQQM | $265.27 | 33.4 | 0.89 | - |
| URA | $29.58 | 68.0 | 0.70 | - |

## 四、 宏觀與風險雷達 (Macro Risk Radar) *v4.1 升級*
* MOVE Index: 94.25 (債市恐慌指標, >100=緊張)
* VIX (標普恐慌指數): 23.26 | VIX9D (9日短期): 25.38 | VIX9D/VIX Ratio: 1.09 (Ratio>1=短期恐慌升溫)
* PCC (Put/Call Ratio 全市場): None ( >1.2=極端恐慌/超賣反彈機會; <0.7=極端貪婪/頂部風險 )
* Sahm Rule: -0.03% (衰退指標, >0.5%=衰退信號)
* High-Yield Spread: 3.55% (信用違約風險, >6%=壓力)
* FOMC 倒數: 1 天 (下次 2026-12-09)

## 五、 Alpha 獵物名單 (Quant Screener) v4.1 動態 AI 生態圈版

* 掃描 [納斯達克 100 / 標普 500] 成份股 — 第0層硬門檻(市值>100億/30日均量>200萬/價>EMA200) + 第1層多因子計分(滿分100) — 僅列 總分>=65 前 3-5 隻
* 計分方法: 估值現金流 (ROIC>15% +15分, FCF>2% +15分, EV/EBITDA<35 +10分) + 錯殺支撐 (RSI 30-52 +15分, 價入EMA50±3% +10分, 12-1動能>0 +10分) + 微觀 (Vol比>1.2 +15分, IV Rank<50 +10分)

| 代號 | 最新價 | 總分 | EV/EBITDA | FCF% | RSI | Vol比 | 距離EMA50% |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | $349.46 | 75 | 29.5 | 2.08% | 46.2 | 0.63x | +1.57% |

* 數據更新: 2026-12-08 05:34:03 HKT

## 六、建議行動 (Actionable Insights)
1. ✅ **陣型健康** — 90/10 drift 在 ±3% 內，保持現狀
2. 🎯 **Alpha 機會**: AAPL (總分 75) — 考慮研究後分批建倉
3. 📅 **FOMC 倒數 1 天** → 議息前市場波動加劇，避免重倉操作

=== [END OF MAX DATA PACK v4.1] ===
