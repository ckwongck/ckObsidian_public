---
title: CK 投資組合最新數據包 (自動每日更新)
updated: 2026-12-03 22:33:09 HKT
source: portfolio_datapack.py (cron 06:00)
auto: true
note: 此檔由腳本自動生成，策略筆記請改 CK.md
---

=== [CK PORTFOLIO MAX DATA PACK v4.1] ===
* 數據提取時間 (HKT): 2026-12-03 22:33:01

## 一、 賬戶資金與流動性全景 (Liquidity & Buying Power) *v4.1 修復版*
* Futu 賬戶 (HKD/USD) — OpenD 即時:
  * 總資產估值: HKD 0 / USD 67,248
  * **實時現金結餘: USD 0 / HKD 0**
  * 剩餘購買力: 671,349 HKD+USD
* IB 賬戶 (HKD/USD) — Flex Web Service (每日 02:10 HKT snapshot):
  * 總資產估值: USD 302,215 (約 HKD 2,357,277) [報表日 2026-12-02, 落後 1 日; 同步於 2026-12-03T22:14]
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
| Futu | US.SCHD | 588.0 | 30.206 USD | 35.38 USD | 20803 USD | 5.2% | 3042 USD | 17.1% | 0.8 | 0.07 | - | live-OpenD |
| Futu | US.QQQM | 35.0 | 240.873 USD | 273.505 USD | 9573 USD | 2.4% | 1142 USD | 13.5% | 0.4 | 0.13 | - | live-OpenD |
| Futu | US.AVGO | 51.0 | 370.35 USD | 340.85 USD | 17383 USD | 4.3% | -1504 USD | -8.0% | 61.0 | 0.05 | - | live-OpenD |
| Futu | US.AAPL | 56.0 | 305.56 USD | 346.1002 USD | 19382 USD | 4.8% | 2270 USD | 13.3% | 39.0 | 0.07 | - | live-OpenD |
| IB | GRID | 218.0 | 196.402405573 USD | 163.53 USD | 35650 USD | 8.8% | -7166 USD | -16.7% | 0.8 | 0.08 | - | Futu live |
| IB | PLTR | 227.0 | 131.423413062 USD | 182.3194 USD | 41387 USD | 10.3% | 11553 USD | 38.7% | 59.8 | 0.04 | - | Futu live |
| IB | QQQM | 434.0 | 249.066141779 USD | 273.505 USD | 118701 USD | 29.4% | 10606 USD | 9.8% | 0.4 | 0.13 | - | Futu live |
| IB | SGOV | 387.0 | 100.683505574 USD | 100.43 USD | 38866 USD | 9.6% | -98 USD | -0.3% | 0.4 | 0.09 | - | Futu live |
| IB | SPCX | 122.0 | 140.002405574 USD | 138.9506 USD | 16952 USD | 4.2% | -128 USD | -0.8% | 0.2 | 0.05 | - | Futu live |
| IB | URA | 840.0 | 50.432105573 USD | 31.06 USD | 26090 USD | 6.5% | -16273 USD | -38.4% | 0.8 | 0.03 | - | Futu live |
| IB | VRT | 85.0 | 289.688176106 USD | 206.89 USD | 17586 USD | 4.4% | -7038 USD | -28.6% | 0.4 | 0.03 | - | Futu live |
| Firstrade | CEG | 29.0 | 272.2 USD | 263.7 USD | 7647 USD | 1.9% | -246 USD | -3.1% | 0.8 | 0.02 | - | Futu live |
| Firstrade | GEV | 9.0 | 945.0 USD | 840.44 USD | 7564 USD | 1.9% | -941 USD | -11.1% | 0.4 | 0.05 | - | Futu live |
| Firstrade | QQQM | 86.3518 | 299.4 USD | 273.505 USD | 23618 USD | 5.9% | -2236 USD | -8.6% | 0.4 | 0.13 | - | Futu live |

* 📊 總資產估值 (FX→USD, 已 exclude 媽媽資產): **$403,087**
* 🎯 90/10 陣型評估 (CK auth 2026-07-14):
  - 增長 (growth): $364,224 = **90.4%** | 目標 90% | drift +0.4% ✅
  - 防禦 (defense: SGOV+現金): $46,534 = **11.5%** | 目標 10% | drift +1.5% ⚠️ 超配
  - 戶口現金: $7,671

## 三、 觀察名單與掛單深度 (Watchlist & Order Book) + 微觀結構 v4.1
* 活動掛單 (Active Orders):
  1. [IB 掛單需 IB Gateway 先讀到; Flex read-only 讀唔到掛單. CK 喺 IB 落單]

* 觀察名單技術快照 + 微觀結構 X 光 (報價: Futu OpenD → yfinance fallback):

| 代號 | 最新價 | IV Rank | Vol/30dAvg | 下次財報 |
| :--- | ---: | ---: | ---: | :--- |
| SPCX | $138.92 | 0.2 | 0.05 | - |
| P | $111.62 | 0.8 | 0.57 | - |
| AVGO | $340.84 | 61.0 | 0.05 | - |
| QQQM | $273.51 | 0.4 | 0.13 | - |
| URA | $31.09 | 0.8 | 0.03 | - |

## 四、 宏觀與風險雷達 (Macro Risk Radar) *v4.1 升級*
* MOVE Index: 89.43 (債市恐慌指標, >100=緊張)
* VIX (標普恐慌指數): 20.21 | VIX9D (9日短期): 17.76 | VIX9D/VIX Ratio: 0.88 (Ratio>1=短期恐慌升溫)
* PCC (Put/Call Ratio 全市場): None ( >1.2=極端恐慌/超賣反彈機會; <0.7=極端貪婪/頂部風險 )
* Sahm Rule: 0.0% (衰退指標, >0.5%=衰退信號)
* High-Yield Spread: 3.51% (信用違約風險, >6%=壓力)
* FOMC 倒數: 5 天 (下次 2026-12-08)

## 五、 Alpha 獵物名單 (Quant Screener) v4.1 動態 AI 生態圈版

* 掃描 [納斯達克 100 / 標普 500] 成份股 — 第0層硬門檻(市值>100億/30日均量>200萬/價>EMA200) + 第1層多因子計分(滿分100) — 僅列 總分>=65 前 3-5 隻
* 計分方法: 估值現金流 (ROIC>15% +15分, FCF>2% +15分, EV/EBITDA<35 +10分) + 錯殺支撐 (RSI 30-52 +15分, 價入EMA50±3% +10分, 12-1動能>0 +10分) + 微觀 (Vol比>1.2 +15分, IV Rank<50 +10分)

| 代號 | 最新價 | 總分 | EV/EBITDA | FCF% | RSI | Vol比 | 距離EMA50% |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | $350.95 | 75 | 30.0 | 2.07% | 44.5 | 0.64x | +2.13% |
| FOXA | $67.99 | 65 | 7.2 | 3.10% | 50.0 | 0.50x | +4.03% |

* 數據更新: 2026-12-03 05:33:35 HKT

## 六、建議行動 (Actionable Insights)
1. ✅ **陣型健康** — 90/10 drift 在 ±3% 內，保持現狀
2. 🎯 **Alpha 機會**: AAPL (總分 75) — 考慮研究後分批建倉
3. 📅 **FOMC 倒數 5 天** → 議息前市場波動加劇，避免重倉操作

=== [END OF MAX DATA PACK v4.1] ===
