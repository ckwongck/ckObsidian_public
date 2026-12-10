---
title: CK 投資組合最新數據包 (自動每日更新)
updated: 2026-12-11 07:01:44 HKT
source: portfolio_datapack.py (cron 06:00)
auto: true
note: 此檔由腳本自動生成，策略筆記請改 CK.md
---

=== [CK PORTFOLIO MAX DATA PACK v4.1] ===
* 數據提取時間 (HKT): 2026-12-11 07:00:55

## 一、 賬戶資金與流動性全景 (Liquidity & Buying Power) *v4.1 修復版*
* Futu 賬戶 (HKD/USD) — OpenD 即時:
  * 總資產估值: HKD 0 / USD 64,853
  * **實時現金結餘: USD 0 / HKD 0**
  * 剩餘購買力: 651,425 HKD+USD
* IB 賬戶 (HKD/USD) — Flex Web Service (每日 02:10 HKT snapshot):
  * 總資產估值: USD 298,072 (約 HKD 2,324,964) [報表日 2026-12-09, 落後 2 日 ⚠️ 資料落後; 同步於 2026-12-11T07:01]
  * 現金結餘: HKD -0 / USD 7,304
  * 剩餘購買力 / 可用保證金: [Flex 無此欄位 - 不適用]
  * 註: IB 使用 Flex Web Service (每日 02:10 HKT snapshot), 非即時. 即時需另起 IB Gateway.

* Firstrade 賬戶 (USD) — Apex Clearing 月結單 (manual copy, 無 API):
  * 總資產估值: USD 41,450 (約 HKD 323,309) [報表日 20260731, 落後 133 日 ⚠️ 資料落後]
  * 現金結餘: USD 455
  * 剩餘購買力 / 可用保證金: [月結單無此欄位 - 不適用]
  * 註: Firstrade 無公開 API, 月結單人手抄入 holdings_firstrade.json.

## 二、 實時持倉深度透視 + 微觀結構 X 光 (Full Positions + Micro-Structure) *v4.1*
| 賬戶 | 代號 | 股數 | 平均成本 | 最新市價 | 市值 | 佔總資產% | 累計P&L | 累計P&L% | IV Rank | Vol/30dAvg | 下次財報 | 數據來源 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Futu | US.SCHD | 588.0 | 30.206 USD | 34.35 USD | 20198 USD | 5.1% | 2437 USD | 13.7% | 38.8 | 1.35 | - | live-OpenD |
| Futu | US.QQQM | 35.0 | 240.873 USD | 260.51 USD | 9118 USD | 2.3% | 687 USD | 8.2% | 36.2 | 1.37 | - | live-OpenD |
| Futu | US.AVGO | 51.0 | 370.35 USD | 322.66 USD | 16456 USD | 4.2% | -2432 USD | -12.9% | 69.8 | 2.11 | - | live-OpenD |
| Futu | US.AAPL | 56.0 | 305.56 USD | 341.43 USD | 19120 USD | 4.8% | 2009 USD | 11.7% | 22.1 | 0.9 | - | live-OpenD |
| IB | GRID | 218.0 | 196.402405573 USD | 152.24 USD | 33188 USD | 8.4% | -9627 USD | -22.5% | 50.4 | 0.94 | - | Futu live |
| IB | PLTR | 227.0 | 131.423413062 USD | 180.87 USD | 41057 USD | 10.4% | 11224 USD | 37.6% | 53.3 | 0.76 | - | Futu live |
| IB | QQQM | 434.0 | 249.066141779 USD | 260.51 USD | 113061 USD | 28.5% | 4967 USD | 4.6% | 36.2 | 1.37 | - | Futu live |
| IB | SGOV | 387.0 | 100.683505574 USD | 100.5 USD | 38894 USD | 9.8% | -71 USD | -0.2% | 13.9 | 1.07 | - | Futu live |
| IB | SPCX | 122.0 | 140.002405574 USD | 139.22 USD | 16985 USD | 4.3% | -95 USD | -0.6% | 56.6 | 0.93 | - | Futu live |
| IB | URA | 840.0 | 50.432105573 USD | 28.47 USD | 23915 USD | 6.0% | -18448 USD | -43.5% | 153.2 | 0.87 | - | Futu live |
| IB | VRT | 85.0 | 289.688176106 USD | 170.46 USD | 14489 USD | 3.7% | -10134 USD | -41.2% | 76.2 | 0.9 | - | Futu live |
| Firstrade | CEG | 29.0 | 272.2 USD | 233.16 USD | 6762 USD | 1.7% | -1132 USD | -14.3% | 65.9 | 1.07 | - | Futu live |
| Firstrade | GEV | 9.0 | 945.0 USD | 691.76 USD | 6226 USD | 1.6% | -2279 USD | -26.8% | 60.2 | 1.18 | - | Futu live |
| Firstrade | QQQM | 86.3518 | 299.4 USD | 260.51 USD | 22496 USD | 5.7% | -3358 USD | -13.0% | 36.2 | 1.37 | - | Futu live |

* 📊 總資產估值 (FX→USD, 已 exclude 媽媽資產): **$396,428**
* 🎯 90/10 陣型評估 (CK auth 2026-07-14):
  - 增長 (growth): $357,538 = **90.2%** | 目標 90% | drift +0.2% ✅
  - 防禦 (defense: SGOV+現金): $46,648 = **11.8%** | 目標 10% | drift +1.8% ⚠️ 超配
  - 戶口現金: $7,759

## 三、 觀察名單與掛單深度 (Watchlist & Order Book) + 微觀結構 v4.1
* 活動掛單 (Active Orders):
  1. [IB 掛單需 IB Gateway 先讀到; Flex read-only 讀唔到掛單. CK 喺 IB 落單]

* 觀察名單技術快照 + 微觀結構 X 光 (報價: Futu OpenD → yfinance fallback):

| 代號 | 最新價 | IV Rank | Vol/30dAvg | 下次財報 |
| :--- | ---: | ---: | ---: | :--- |
| SPCX | $139.22 | 56.6 | 0.93 | - |
| P | $109.08 | 80.8 | 0.49 | - |
| AVGO | $322.66 | 69.8 | 2.11 | - |
| QQQM | $260.51 | 36.2 | 1.37 | - |
| URA | $28.47 | 153.2 | 0.87 | - |

## 四、 宏觀與風險雷達 (Macro Risk Radar) *v4.1 升級*
* MOVE Index: 86.09 (債市恐慌指標, >100=緊張)
* VIX (標普恐慌指數): 26.23 | VIX9D (9日短期): 28.34 | VIX9D/VIX Ratio: 1.08 (Ratio>1=短期恐慌升溫)
* PCC (Put/Call Ratio 全市場): None ( >1.2=極端恐慌/超賣反彈機會; <0.7=極端貪婪/頂部風險 )
* Sahm Rule: -0.03% (衰退指標, >0.5%=衰退信號)
* High-Yield Spread: 3.65% (信用違約風險, >6%=壓力)
* FOMC 倒數: None 天 (下次 None)

## 五、 Alpha 獵物名單 (Quant Screener) v4.1 動態 AI 生態圈版

* 掃描 [納斯達克 100 / 標普 500] 成份股 — 第0層硬門檻(市值>100億/30日均量>200萬/價>EMA200) + 第1層多因子計分(滿分100) — 僅列 總分>=65 前 3-5 隻
* 計分方法: 估值現金流 (ROIC>15% +15分, FCF>2% +15分, EV/EBITDA<35 +10分) + 錯殺支撐 (RSI 30-52 +15分, 價入EMA50±3% +10分, 12-1動能>0 +10分) + 微觀 (Vol比>1.2 +15分, IV Rank<50 +10分)

| 代號 | 最新價 | 總分 | EV/EBITDA | FCF% | RSI | Vol比 | 距離EMA50% |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | $341.43 | 75 | 30.1 | 2.13% | 43.1 | 0.83x | -0.93% |

* 數據更新: 2026-12-11 05:34:20 HKT

## 六、建議行動 (Actionable Insights)
1. ✅ **陣型健康** — 90/10 drift 在 ±3% 內，保持現狀
2. 🎯 **Alpha 機會**: AAPL (總分 75) — 考慮研究後分批建倉
3. ⚠️ **VIX 高企 (26.23)** → 市場恐慌，短期波動加劇，避免追高
4. 📊 **AVGO 成交異動** (Vol/Avg=2.1x) → 關注新聞/財報

=== [END OF MAX DATA PACK v4.1] ===
