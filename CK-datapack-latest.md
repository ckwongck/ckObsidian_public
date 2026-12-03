---
title: CK 投資組合最新數據包 (自動每日更新)
updated: 2026-12-04 07:01:14 HKT
source: portfolio_datapack.py (cron 06:00)
auto: true
note: 此檔由腳本自動生成，策略筆記請改 CK.md
---

=== [CK PORTFOLIO MAX DATA PACK v4.1] ===
* 數據提取時間 (HKT): 2026-12-04 07:00:57

## 一、 賬戶資金與流動性全景 (Liquidity & Buying Power) *v4.1 修復版*
* Futu 賬戶 (HKD/USD) — OpenD 即時:
  * 總資產估值: HKD 0 / USD 67,541
  * **實時現金結餘: USD 0 / HKD 0**
  * 剩餘購買力: 675,130 HKD+USD
* IB 賬戶 (HKD/USD) — Flex Web Service (每日 02:10 HKT snapshot):
  * 總資產估值: USD 302,215 (約 HKD 2,357,277) [報表日 2026-12-02, 落後 2 日 ⚠️ 資料落後; 同步於 2026-12-04T07:01]
  * 現金結餘: HKD -0 / USD 7,216
  * 剩餘購買力 / 可用保證金: [Flex 無此欄位 - 不適用]
  * 註: IB 使用 Flex Web Service (每日 02:10 HKT snapshot), 非即時. 即時需另起 IB Gateway.

* Firstrade 賬戶 (USD) — Apex Clearing 月結單 (manual copy, 無 API):
  * 總資產估值: USD 41,450 (約 HKD 323,309) [報表日 20260731, 落後 126 日 ⚠️ 資料落後]
  * 現金結餘: USD 455
  * 剩餘購買力 / 可用保證金: [月結單無此欄位 - 不適用]
  * 註: Firstrade 無公開 API, 月結單人手抄入 holdings_firstrade.json.

## 二、 實時持倉深度透視 + 微觀結構 X 光 (Full Positions + Micro-Structure) *v4.1*
| 賬戶 | 代號 | 股數 | 平均成本 | 最新市價 | 市值 | 佔總資產% | 累計P&L | 累計P&L% | IV Rank | Vol/30dAvg | 下次財報 | 數據來源 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Futu | US.SCHD | 588.0 | 30.206 USD | 35.59 USD | 20927 USD | 5.2% | 3166 USD | 17.8% | 13.9 | 1.0 | - | live-OpenD |
| Futu | US.QQQM | 35.0 | 240.873 USD | 276.83 USD | 9689 USD | 2.4% | 1258 USD | 14.9% | 25.0 | 1.09 | - | live-OpenD |
| Futu | US.AVGO | 51.0 | 370.35 USD | 344.08 USD | 17548 USD | 4.3% | -1340 USD | -7.1% | 48.3 | 0.59 | - | live-OpenD |
| Futu | US.AAPL | 56.0 | 305.56 USD | 346.85 USD | 19424 USD | 4.8% | 2312 USD | 13.5% | 18.3 | 0.75 | - | live-OpenD |
| IB | GRID | 218.0 | 196.402405573 USD | 164.68 USD | 35900 USD | 8.9% | -6915 USD | -16.2% | 34.9 | 2.5 | - | Futu live |
| IB | PLTR | 227.0 | 131.423413062 USD | 181.77 USD | 41262 USD | 10.2% | 11429 USD | 38.3% | 42.1 | 0.64 | - | Futu live |
| IB | QQQM | 434.0 | 249.066141779 USD | 276.83 USD | 120144 USD | 29.8% | 12050 USD | 11.1% | 25.0 | 1.09 | - | Futu live |
| IB | SGOV | 387.0 | 100.683505574 USD | 100.44 USD | 38870 USD | 9.6% | -94 USD | -0.2% | 3.5 | 0.85 | - | Futu live |
| IB | SPCX | 122.0 | 140.002405574 USD | 138.74 USD | 16926 USD | 4.2% | -154 USD | -0.9% | 45.5 | 0.67 | - | Futu live |
| IB | URA | 840.0 | 50.432105573 USD | 31.29 USD | 26284 USD | 6.5% | -16079 USD | -38.0% | 66.8 | 0.87 | - | Futu live |
| IB | VRT | 85.0 | 289.688176106 USD | 205.54 USD | 17471 USD | 4.3% | -7153 USD | -29.0% | 57.7 | 0.65 | - | Futu live |
| Firstrade | CEG | 29.0 | 272.2 USD | 263.5 USD | 7642 USD | 1.9% | -252 USD | -3.2% | 59.7 | 0.59 | - | Futu live |
| Firstrade | GEV | 9.0 | 945.0 USD | 841.39 USD | 7573 USD | 1.9% | -932 USD | -11.0% | 50.5 | 0.85 | - | Futu live |
| Firstrade | QQQM | 86.3518 | 299.4 USD | 276.83 USD | 23905 USD | 5.9% | -1949 USD | -7.5% | 25.0 | 1.09 | - | Futu live |

* 📊 總資產估值 (FX→USD, 已 exclude 媽媽資產): **$403,572**
* 🎯 90/10 陣型評估 (CK auth 2026-07-14):
  - 增長 (growth): $364,709 = **90.4%** | 目標 90% | drift +0.4% ✅
  - 防禦 (defense: SGOV+現金): $46,534 = **11.5%** | 目標 10% | drift +1.5% ⚠️ 超配
  - 戶口現金: $7,671

## 三、 觀察名單與掛單深度 (Watchlist & Order Book) + 微觀結構 v4.1
* 活動掛單 (Active Orders):
  1. [IB 掛單需 IB Gateway 先讀到; Flex read-only 讀唔到掛單. CK 喺 IB 落單]

* 觀察名單技術快照 + 微觀結構 X 光 (報價: Futu OpenD → yfinance fallback):

| 代號 | 最新價 | IV Rank | Vol/30dAvg | 下次財報 |
| :--- | ---: | ---: | ---: | :--- |
| SPCX | $138.74 | 45.5 | 0.67 | - |
| P | $119.32 | 70.8 | 0.65 | - |
| AVGO | $344.08 | 48.3 | 0.59 | - |
| QQQM | $276.83 | 25.0 | 1.09 | - |
| URA | $31.29 | 66.8 | 0.87 | - |

## 四、 宏觀與風險雷達 (Macro Risk Radar) *v4.1 升級*
* MOVE Index: 92.72 (債市恐慌指標, >100=緊張)
* VIX (標普恐慌指數): 18.46 | VIX9D (9日短期): 17.99 | VIX9D/VIX Ratio: 0.97 (Ratio>1=短期恐慌升溫)
* PCC (Put/Call Ratio 全市場): None ( >1.2=極端恐慌/超賣反彈機會; <0.7=極端貪婪/頂部風險 )
* Sahm Rule: 0.0% (衰退指標, >0.5%=衰退信號)
* High-Yield Spread: 3.48% (信用違約風險, >6%=壓力)
* FOMC 倒數: 4 天 (下次 2026-12-08)

## 五、 Alpha 獵物名單 (Quant Screener) v4.1 動態 AI 生態圈版

* 掃描 [納斯達克 100 / 標普 500] 成份股 — 第0層硬門檻(市值>100億/30日均量>200萬/價>EMA200) + 第1層多因子計分(滿分100) — 僅列 總分>=65 前 3-5 隻
* 計分方法: 估值現金流 (ROIC>15% +15分, FCF>2% +15分, EV/EBITDA<35 +10分) + 錯殺支撐 (RSI 30-52 +15分, 價入EMA50±3% +10分, 12-1動能>0 +10分) + 微觀 (Vol比>1.2 +15分, IV Rank<50 +10分)

| 代號 | 最新價 | 總分 | EV/EBITDA | FCF% | RSI | Vol比 | 距離EMA50% |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | $346.85 | 75 | 30.0 | 2.10% | 40.8 | 0.69x | +0.90% |

* 數據更新: 2026-12-04 05:34:24 HKT

## 六、建議行動 (Actionable Insights)
1. ✅ **陣型健康** — 90/10 drift 在 ±3% 內，保持現狀
2. 🎯 **Alpha 機會**: AAPL (總分 75) — 考慮研究後分批建倉
3. 📅 **FOMC 倒數 4 天** → 議息前市場波動加劇，避免重倉操作

=== [END OF MAX DATA PACK v4.1] ===
