---
title: CK 投資組合最新數據包 (自動每日更新)
updated: 2026-12-09 07:00:29 HKT
source: portfolio_datapack.py (cron 06:00)
auto: true
note: 此檔由腳本自動生成，策略筆記請改 CK.md
---

=== [CK PORTFOLIO MAX DATA PACK v4.1] ===
* 數據提取時間 (HKT): 2026-12-09 07:00:12

## 一、 賬戶資金與流動性全景 (Liquidity & Buying Power) *v4.1 修復版*
* Futu 賬戶 (HKD/USD) — OpenD 即時:
  * 總資產估值: HKD 0 / USD 65,953
  * **實時現金結餘: USD 0 / HKD 0**
  * 剩餘購買力: 661,165 HKD+USD
* IB 賬戶 (HKD/USD) — Flex Web Service (每日 02:10 HKT snapshot):
  * 總資產估值: USD 291,136 (約 HKD 2,270,859) [報表日 2026-12-07, 落後 2 日 ⚠️ 資料落後; 同步於 2026-12-09T07:00]
  * 現金結餘: HKD -0 / USD 7,304
  * 剩餘購買力 / 可用保證金: [Flex 無此欄位 - 不適用]
  * 註: IB 使用 Flex Web Service (每日 02:10 HKT snapshot), 非即時. 即時需另起 IB Gateway.

* Firstrade 賬戶 (USD) — Apex Clearing 月結單 (manual copy, 無 API):
  * 總資產估值: USD 41,450 (約 HKD 323,309) [報表日 20260731, 落後 131 日 ⚠️ 資料落後]
  * 現金結餘: USD 455
  * 剩餘購買力 / 可用保證金: [月結單無此欄位 - 不適用]
  * 註: Firstrade 無公開 API, 月結單人手抄入 holdings_firstrade.json.

## 二、 實時持倉深度透視 + 微觀結構 X 光 (Full Positions + Micro-Structure) *v4.1*
| 賬戶 | 代號 | 股數 | 平均成本 | 最新市價 | 市值 | 佔總資產% | 累計P&L | 累計P&L% | IV Rank | Vol/30dAvg | 下次財報 | 數據來源 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Futu | US.SCHD | 588.0 | 30.206 USD | 35.57 USD | 20915 USD | 5.4% | 3154 USD | 17.8% | 20.1 | 0.97 | - | live-OpenD |
| Futu | US.QQQM | 35.0 | 240.873 USD | 267.53 USD | 9364 USD | 2.4% | 933 USD | 11.1% | 29.9 | 0.9 | - | live-OpenD |
| Futu | US.AVGO | 51.0 | 370.35 USD | 312.04 USD | 15914 USD | 4.1% | -2974 USD | -15.7% | 126.6 | 0.89 | - | live-OpenD |
| Futu | US.AAPL | 56.0 | 305.56 USD | 354.05 USD | 19827 USD | 5.1% | 2715 USD | 15.9% | 18.6 | 0.87 | - | live-OpenD |
| IB | GRID | 218.0 | 196.402405573 USD | 156.63 USD | 34145 USD | 8.7% | -8670 USD | -20.3% | 43.6 | 0.51 | - | Futu live |
| IB | PLTR | 227.0 | 131.423413062 USD | 184.42 USD | 41863 USD | 10.7% | 12030 USD | 40.3% | 55.8 | 0.71 | - | Futu live |
| IB | QQQM | 434.0 | 249.066141779 USD | 267.53 USD | 116108 USD | 29.7% | 8013 USD | 7.4% | 29.9 | 0.9 | - | Futu live |
| IB | SGOV | 387.0 | 100.683505574 USD | 100.49 USD | 38890 USD | 10.0% | -75 USD | -0.2% | 4.9 | 0.84 | - | Futu live |
| IB | SPCX | 122.0 | 140.002405574 USD | 135.125 USD | 16485 USD | 4.2% | -595 USD | -3.5% | 51.3 | 0.8 | - | Futu live |
| IB | URA | 840.0 | 50.432105573 USD | 29.71 USD | 24956 USD | 6.4% | -17407 USD | -41.1% | 77.6 | 0.8 | - | Futu live |
| IB | VRT | 85.0 | 289.688176106 USD | 178.85 USD | 15202 USD | 3.9% | -9421 USD | -38.3% | 86.7 | 0.75 | - | Futu live |
| Firstrade | CEG | 29.0 | 272.2 USD | 240.12 USD | 6963 USD | 1.8% | -930 USD | -11.8% | 53.4 | 0.73 | - | Futu live |
| Firstrade | GEV | 9.0 | 945.0 USD | 739.55 USD | 6656 USD | 1.7% | -1849 USD | -21.7% | 73.7 | 0.92 | - | Futu live |
| Firstrade | QQQM | 86.3518 | 299.4 USD | 267.53 USD | 23102 USD | 5.9% | -2752 USD | -10.6% | 29.9 | 0.9 | - | Futu live |

* 📊 總資產估值 (FX→USD, 已 exclude 媽媽資產): **$390,739**
* 🎯 90/10 陣型評估 (CK auth 2026-07-14):
  - 增長 (growth): $351,857 = **90.0%** | 目標 90% | drift +0.0% ✅
  - 防禦 (defense: SGOV+現金): $46,641 = **11.9%** | 目標 10% | drift +1.9% ⚠️ 超配
  - 戶口現金: $7,759

## 三、 觀察名單與掛單深度 (Watchlist & Order Book) + 微觀結構 v4.1
* 活動掛單 (Active Orders):
  1. [IB 掛單需 IB Gateway 先讀到; Flex read-only 讀唔到掛單. CK 喺 IB 落單]

* 觀察名單技術快照 + 微觀結構 X 光 (報價: Futu OpenD → yfinance fallback):

| 代號 | 最新價 | IV Rank | Vol/30dAvg | 下次財報 |
| :--- | ---: | ---: | ---: | :--- |
| SPCX | $135.12 | 51.3 | 0.80 | - |
| P | $112.43 | 80.9 | 0.38 | - |
| AVGO | $312.04 | 126.6 | 0.89 | - |
| QQQM | $267.53 | 29.9 | 0.90 | - |
| URA | $29.71 | 77.6 | 0.80 | - |

## 四、 宏觀與風險雷達 (Macro Risk Radar) *v4.1 升級*
* MOVE Index: 93.51 (債市恐慌指標, >100=緊張)
* VIX (標普恐慌指數): 21.83 | VIX9D (9日短期): 23.37 | VIX9D/VIX Ratio: 1.07 (Ratio>1=短期恐慌升溫)
* PCC (Put/Call Ratio 全市場): None ( >1.2=極端恐慌/超賣反彈機會; <0.7=極端貪婪/頂部風險 )
* Sahm Rule: -0.03% (衰退指標, >0.5%=衰退信號)
* High-Yield Spread: 3.63% (信用違約風險, >6%=壓力)
* FOMC 倒數: None 天 (下次 None)

## 五、 Alpha 獵物名單 (Quant Screener) v4.1 動態 AI 生態圈版

* 掃描 [納斯達克 100 / 標普 500] 成份股 — 第0層硬門檻(市值>100億/30日均量>200萬/價>EMA200) + 第1層多因子計分(滿分100) — 僅列 總分>=65 前 3-5 隻
* 計分方法: 估值現金流 (ROIC>15% +15分, FCF>2% +15分, EV/EBITDA<35 +10分) + 錯殺支撐 (RSI 30-52 +15分, 價入EMA50±3% +10分, 12-1動能>0 +10分) + 微觀 (Vol比>1.2 +15分, IV Rank<50 +10分)

*今日無標的達標，AI 陣營缺乏黃金坑，維持戰略靜默。*

## 六、建議行動 (Actionable Insights)
1. ✅ **陣型健康** — 90/10 drift 在 ±3% 內，保持現狀

=== [END OF MAX DATA PACK v4.1] ===
