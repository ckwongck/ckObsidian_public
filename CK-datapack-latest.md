---
title: CK 投資組合最新數據包 (自動每日更新)
updated: 2026-12-10 07:00:21 HKT
source: portfolio_datapack.py (cron 06:00)
auto: true
note: 此檔由腳本自動生成，策略筆記請改 CK.md
---

=== [CK PORTFOLIO MAX DATA PACK v4.1] ===
* 數據提取時間 (HKT): 2026-12-10 07:00:03

## 一、 賬戶資金與流動性全景 (Liquidity & Buying Power) *v4.1 修復版*
* Futu 賬戶 (HKD/USD) — OpenD 即時:
  * 總資產估值: HKD 0 / USD 66,159
  * **實時現金結餘: USD 0 / HKD 0**
  * 剩餘購買力: 667,057 HKD+USD
* IB 賬戶 (HKD/USD) — Flex Web Service (每日 02:10 HKT snapshot):
  * 總資產估值: USD 294,954 (約 HKD 2,300,642) [報表日 2026-12-08, 落後 2 日 ⚠️ 資料落後; 同步於 2026-12-10T07:00]
  * 現金結餘: HKD -0 / USD 7,304
  * 剩餘購買力 / 可用保證金: [Flex 無此欄位 - 不適用]
  * 註: IB 使用 Flex Web Service (每日 02:10 HKT snapshot), 非即時. 即時需另起 IB Gateway.

* Firstrade 賬戶 (USD) — Apex Clearing 月結單 (manual copy, 無 API):
  * 總資產估值: USD 41,450 (約 HKD 323,309) [報表日 20260731, 落後 132 日 ⚠️ 資料落後]
  * 現金結餘: USD 455
  * 剩餘購買力 / 可用保證金: [月結單無此欄位 - 不適用]
  * 註: Firstrade 無公開 API, 月結單人手抄入 holdings_firstrade.json.

## 二、 實時持倉深度透視 + 微觀結構 X 光 (Full Positions + Micro-Structure) *v4.1*
| 賬戶 | 代號 | 股數 | 平均成本 | 最新市價 | 市值 | 佔總資產% | 累計P&L | 累計P&L% | IV Rank | Vol/30dAvg | 下次財報 | 數據來源 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Futu | US.SCHD | 588.0 | 30.206 USD | 35.18 USD | 20686 USD | 5.2% | 2925 USD | 16.5% | 24.9 | 1.07 | - | live-OpenD |
| Futu | US.QQQM | 35.0 | 240.873 USD | 269.17 USD | 9421 USD | 2.4% | 990 USD | 11.7% | 30.0 | 1.38 | - | live-OpenD |
| Futu | US.AVGO | 51.0 | 370.35 USD | 316.37 USD | 16135 USD | 4.1% | -2753 USD | -14.6% | 122.4 | 1.31 | - | live-OpenD |
| Futu | US.AAPL | 56.0 | 305.56 USD | 352.27 USD | 19727 USD | 5.0% | 2616 USD | 15.3% | 3.8 | 0.71 | - | live-OpenD |
| IB | GRID | 218.0 | 196.402405573 USD | 158.12 USD | 34470 USD | 8.7% | -8346 USD | -19.5% | 40.5 | 0.59 | - | Futu live |
| IB | PLTR | 227.0 | 131.423413062 USD | 188.41 USD | 42769 USD | 10.8% | 12936 USD | 43.4% | 54.9 | 0.73 | - | Futu live |
| IB | QQQM | 434.0 | 249.066141779 USD | 269.17 USD | 116820 USD | 29.6% | 8725 USD | 8.1% | 30.0 | 1.38 | - | Futu live |
| IB | SGOV | 387.0 | 100.683505574 USD | 100.49 USD | 38890 USD | 9.8% | -75 USD | -0.2% | 5.1 | 0.8 | - | Futu live |
| IB | SPCX | 122.0 | 140.002405574 USD | 137.98 USD | 16834 USD | 4.3% | -247 USD | -1.4% | 16.7 | 1.17 | - | Futu live |
| IB | URA | 840.0 | 50.432105573 USD | 30.07 USD | 25259 USD | 6.4% | -17104 USD | -40.4% | 67.8 | 0.88 | - | Futu live |
| IB | VRT | 85.0 | 289.688176106 USD | 185.03 USD | 15728 USD | 4.0% | -8896 USD | -36.1% | 90.1 | 0.62 | - | Futu live |
| Firstrade | CEG | 29.0 | 272.2 USD | 242.32 USD | 7027 USD | 1.8% | -867 USD | -11.0% | 56.7 | 0.69 | - | Futu live |
| Firstrade | GEV | 9.0 | 945.0 USD | 741.49 USD | 6673 USD | 1.7% | -1832 USD | -21.5% | 64.9 | 0.9 | - | Futu live |
| Firstrade | QQQM | 86.3518 | 299.4 USD | 269.17 USD | 23243 USD | 5.9% | -2610 USD | -10.1% | 30.0 | 1.38 | - | Futu live |

* 📊 總資產估值 (FX→USD, 已 exclude 媽媽資產): **$395,241**
* 🎯 90/10 陣型評估 (CK auth 2026-07-14):
  - 增長 (growth): $356,351 = **90.2%** | 目標 90% | drift +0.2% ✅
  - 防禦 (defense: SGOV+現金): $46,648 = **11.8%** | 目標 10% | drift +1.8% ⚠️ 超配
  - 戶口現金: $7,759

## 三、 觀察名單與掛單深度 (Watchlist & Order Book) + 微觀結構 v4.1
* 活動掛單 (Active Orders):
  1. [IB 掛單需 IB Gateway 先讀到; Flex read-only 讀唔到掛單. CK 喺 IB 落單]

* 觀察名單技術快照 + 微觀結構 X 光 (報價: Futu OpenD → yfinance fallback):

| 代號 | 最新價 | IV Rank | Vol/30dAvg | 下次財報 |
| :--- | ---: | ---: | ---: | :--- |
| SPCX | $137.98 | 16.7 | 1.17 | - |
| P | $113.28 | 84.8 | 0.45 | - |
| AVGO | $316.37 | 122.4 | 1.31 | - |
| QQQM | $269.17 | 30.0 | 1.38 | - |
| URA | $30.07 | 67.8 | 0.88 | - |

## 四、 宏觀與風險雷達 (Macro Risk Radar) *v4.1 升級*
* MOVE Index: 88.74 (債市恐慌指標, >100=緊張)
* VIX (標普恐慌指數): 20.73 | VIX9D (9日短期): 21.69 | VIX9D/VIX Ratio: 1.05 (Ratio>1=短期恐慌升溫)
* PCC (Put/Call Ratio 全市場): None ( >1.2=極端恐慌/超賣反彈機會; <0.7=極端貪婪/頂部風險 )
* Sahm Rule: -0.03% (衰退指標, >0.5%=衰退信號)
* High-Yield Spread: 3.6% (信用違約風險, >6%=壓力)
* FOMC 倒數: None 天 (下次 None)

## 五、 Alpha 獵物名單 (Quant Screener) v4.1 動態 AI 生態圈版

* 掃描 [納斯達克 100 / 標普 500] 成份股 — 第0層硬門檻(市值>100億/30日均量>200萬/價>EMA200) + 第1層多因子計分(滿分100) — 僅列 總分>=65 前 3-5 隻
* 計分方法: 估值現金流 (ROIC>15% +15分, FCF>2% +15分, EV/EBITDA<35 +10分) + 錯殺支撐 (RSI 30-52 +15分, 價入EMA50±3% +10分, 12-1動能>0 +10分) + 微觀 (Vol比>1.2 +15分, IV Rank<50 +10分)

| 代號 | 最新價 | 總分 | EV/EBITDA | FCF% | RSI | Vol比 | 距離EMA50% |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | $352.27 | 75 | 30.2 | 2.06% | 49.8 | 0.65x | +2.18% |

* 數據更新: 2026-12-10 05:34:26 HKT

## 六、建議行動 (Actionable Insights)
1. ✅ **陣型健康** — 90/10 drift 在 ±3% 內，保持現狀
2. 🎯 **Alpha 機會**: AAPL (總分 75) — 考慮研究後分批建倉

=== [END OF MAX DATA PACK v4.1] ===
