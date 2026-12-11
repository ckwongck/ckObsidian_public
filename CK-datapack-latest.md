---
title: CK 投資組合最新數據包 (自動每日更新)
updated: 2026-12-12 07:01:34 HKT
source: portfolio_datapack.py (cron 06:00)
auto: true
note: 此檔由腳本自動生成，策略筆記請改 CK.md
---

=== [CK PORTFOLIO MAX DATA PACK v4.1] ===
* 數據提取時間 (HKT): 2026-12-12 07:00:47

## 一、 賬戶資金與流動性全景 (Liquidity & Buying Power) *v4.1 修復版*
* Futu 賬戶 (HKD/USD) — OpenD 即時:
  * 總資產估值: HKD 0 / USD 66,184
  * **實時現金結餘: USD 0 / HKD 0**
  * 剩餘購買力: 664,331 HKD+USD
* IB 賬戶 (HKD/USD) — Flex Web Service (每日 02:10 HKT snapshot):
  * 總資產估值: USD 288,893 (約 HKD 2,253,367) [報表日 2026-12-10, 落後 2 日 ⚠️ 資料落後; 同步於 2026-12-12T07:00]
  * 現金結餘: HKD -0 / USD 7,304
  * 剩餘購買力 / 可用保證金: [Flex 無此欄位 - 不適用]
  * 註: IB 使用 Flex Web Service (每日 02:10 HKT snapshot), 非即時. 即時需另起 IB Gateway.

* Firstrade 賬戶 (USD) — Apex Clearing 月結單 (manual copy, 無 API):
  * 總資產估值: USD 41,450 (約 HKD 323,309) [報表日 20260731, 落後 134 日 ⚠️ 資料落後]
  * 現金結餘: USD 455
  * 剩餘購買力 / 可用保證金: [月結單無此欄位 - 不適用]
  * 註: Firstrade 無公開 API, 月結單人手抄入 holdings_firstrade.json.

## 二、 實時持倉深度透視 + 微觀結構 X 光 (Full Positions + Micro-Structure) *v4.1*
| 賬戶 | 代號 | 股數 | 平均成本 | 最新市價 | 市值 | 佔總資產% | 累計P&L | 累計P&L% | IV Rank | Vol/30dAvg | 下次財報 | 數據來源 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Futu | US.SCHD | 588.0 | 30.206 USD | 34.02 USD | 20004 USD | 5.1% | 2243 USD | 12.6% | 14.1 | 1.29 | - | live-OpenD |
| Futu | US.QQQM | 35.0 | 240.873 USD | 263.72 USD | 9230 USD | 2.4% | 800 USD | 9.5% | 30.2 | 1.15 | - | live-OpenD |
| Futu | US.AVGO | 51.0 | 370.35 USD | 350.8 USD | 17891 USD | 4.6% | -997 USD | -5.3% | 20.7 | 2.16 | - | live-OpenD |
| Futu | US.AAPL | 56.0 | 305.56 USD | 338.65 USD | 18964 USD | 4.9% | 1853 USD | 10.8% | 11.8 | 0.95 | - | live-OpenD |
| IB | GRID | 218.0 | 196.402405573 USD | 152.29 USD | 33199 USD | 8.5% | -9617 USD | -22.5% | 43.9 | 0.88 | - | Futu live |
| IB | PLTR | 227.0 | 131.423413062 USD | 179.83 USD | 40821 USD | 10.5% | 10988 USD | 36.8% | 10.4 | 0.8 | - | Futu live |
| IB | QQQM | 434.0 | 249.066141779 USD | 263.72 USD | 114454 USD | 29.4% | 6360 USD | 5.9% | 30.2 | 1.15 | - | Futu live |
| IB | SGOV | 387.0 | 100.683505574 USD | 100.55 USD | 38913 USD | 10.0% | -52 USD | -0.1% | 5.8 | 1.01 | - | Futu live |
| IB | SPCX | 122.0 | 140.002405574 USD | 144.76 USD | 17661 USD | 4.5% | 580 USD | 3.4% | 14.9 | 2.19 | - | Futu live |
| IB | URA | 840.0 | 50.432105573 USD | 28.67 USD | 24083 USD | 6.2% | -18280 USD | -43.2% | 61.8 | 0.89 | - | Futu live |
| IB | VRT | 85.0 | 289.688176106 USD | 172.29 USD | 14645 USD | 3.8% | -9979 USD | -40.5% | 41.7 | 0.73 | - | Futu live |
| Firstrade | CEG | 29.0 | 272.2 USD | 225.93 USD | 6552 USD | 1.7% | -1342 USD | -17.0% | 42.7 | 1.82 | - | Futu live |
| Firstrade | GEV | 9.0 | 945.0 USD | 684.93 USD | 6164 USD | 1.6% | -2341 USD | -27.5% | 26.2 | 1.55 | - | Futu live |
| Firstrade | QQQM | 86.3518 | 299.4 USD | 263.72 USD | 22773 USD | 5.9% | -3081 USD | -11.9% | 30.2 | 1.15 | - | Futu live |

* 📊 總資產估值 (FX→USD, 已 exclude 媽媽資產): **$388,786**
* 🎯 90/10 陣型評估 (CK auth 2026-07-14):
  - 增長 (growth): $349,892 = **90.0%** | 目標 90% | drift -0.0% ✅
  - 防禦 (defense: SGOV+現金): $46,652 = **12.0%** | 目標 10% | drift +2.0% ⚠️ 超配
  - 戶口現金: $7,759

## 三、 觀察名單與掛單深度 (Watchlist & Order Book) + 微觀結構 v4.1
* 活動掛單 (Active Orders):
  1. [IB 掛單需 IB Gateway 先讀到; Flex read-only 讀唔到掛單. CK 喺 IB 落單]

* 觀察名單技術快照 + 微觀結構 X 光 (報價: Futu OpenD → yfinance fallback):

| 代號 | 最新價 | IV Rank | Vol/30dAvg | 下次財報 |
| :--- | ---: | ---: | ---: | :--- |
| SPCX | $144.76 | 14.9 | 2.19 | - |
| P | $105.23 | 82.6 | 0.67 | - |
| AVGO | $350.80 | 20.7 | 2.16 | - |
| QQQM | $263.72 | 30.2 | 1.15 | - |
| URA | $28.67 | 61.8 | 0.89 | - |

## 四、 宏觀與風險雷達 (Macro Risk Radar) *v4.1 升級*
* MOVE Index: 87.59 (債市恐慌指標, >100=緊張)
* VIX (標普恐慌指數): 23.25 | VIX9D (9日短期): 23.29 | VIX9D/VIX Ratio: 1.0 (Ratio>1=短期恐慌升溫)
* PCC (Put/Call Ratio 全市場): None ( >1.2=極端恐慌/超賣反彈機會; <0.7=極端貪婪/頂部風險 )
* Sahm Rule: -0.03% (衰退指標, >0.5%=衰退信號)
* High-Yield Spread: 3.76% (信用違約風險, >6%=壓力)
* FOMC 倒數: None 天 (下次 None)

## 五、 Alpha 獵物名單 (Quant Screener) v4.1 動態 AI 生態圈版

* 掃描 [納斯達克 100 / 標普 500] 成份股 — 第0層硬門檻(市值>100億/30日均量>200萬/價>EMA200) + 第1層多因子計分(滿分100) — 僅列 總分>=65 前 3-5 隻
* 計分方法: 估值現金流 (ROIC>15% +15分, FCF>2% +15分, EV/EBITDA<35 +10分) + 錯殺支撐 (RSI 30-52 +15分, 價入EMA50±3% +10分, 12-1動能>0 +10分) + 微觀 (Vol比>1.2 +15分, IV Rank<50 +10分)

| 代號 | 最新價 | 總分 | EV/EBITDA | FCF% | RSI | Vol比 | 距離EMA50% |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | $338.65 | 75 | 29.2 | 2.15% | 46.3 | 0.87x | -1.67% |

* 數據更新: 2026-12-12 05:34:22 HKT

## 六、建議行動 (Actionable Insights)
1. ✅ **陣型健康** — 90/10 drift 在 ±3% 內，保持現狀
2. 🎯 **Alpha 機會**: AAPL (總分 75) — 考慮研究後分批建倉
3. 📊 **SPCX 成交異動** (Vol/Avg=2.2x) → 關注新聞/財報
4. 📊 **AVGO 成交異動** (Vol/Avg=2.2x) → 關注新聞/財報

=== [END OF MAX DATA PACK v4.1] ===
