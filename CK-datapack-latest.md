---
title: CK 投資組合最新數據包 (自動每日更新)
updated: 2026-12-01 07:05:27 HKT
source: portfolio_datapack.py (cron 06:00)
auto: true
note: 此檔由腳本自動生成，策略筆記請改 CK.md
---

=== [CK PORTFOLIO MAX DATA PACK v4.1] ===
* 數據提取時間 (HKT): 2026-12-01 07:00:21

## 一、 賬戶資金與流動性全景 (Liquidity & Buying Power) *v4.1 修復版*
* Futu 賬戶 (HKD/USD) — OpenD 即時:
  * 總資產估值: [OpenD accinfo 未授權 - 需 Futu 交易權限]
  * 現金結餘: [OpenD accinfo 未授權]
  * 剩餘購買力: [OpenD accinfo 未授權]
* IB 賬戶 (HKD/USD) — Flex Web Service (每日 02:10 HKT snapshot):
  * 總資產估值: USD 291,094 (約 HKD 2,270,533) [報表日 2026-11-27, 落後 4 日 ⚠️ 資料落後; 同步於 2026-12-01T05:50]
  * 現金結餘: HKD -0 / USD 7,216
  * 剩餘購買力 / 可用保證金: [Flex 無此欄位 - 不適用]
  * 註: IB 使用 Flex Web Service (每日 02:10 HKT snapshot), 非即時. 即時需另起 IB Gateway.

* Firstrade 賬戶 (USD) — Apex Clearing 月結單 (manual copy, 無 API):
  * 總資產估值: USD 41,450 (約 HKD 323,309) [報表日 20260731, 落後 123 日 ⚠️ 資料落後]
  * 現金結餘: USD 455
  * 剩餘購買力 / 可用保證金: [月結單無此欄位 - 不適用]
  * 註: Firstrade 無公開 API, 月結單人手抄入 holdings_firstrade.json.

## 二、 實時持倉深度透視 + 微觀結構 X 光 (Full Positions + Micro-Structure) *v4.1*
| 賬戶 | 代號 | 股數 | 平均成本 | 最新市價 | 市值 | 佔總資產% | 累計P&L | 累計P&L% | IV Rank | Vol/30dAvg | 下次財報 | 數據來源 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| IB | GRID | 218.0 | 196.402405573 USD | 153.65 USD | 33496 USD | 10.3% | - | - | 38.3 | 0.76 | - | Flex(2026-11-27) |
| IB | PLTR | 227.0 | 131.423413062 USD | 172.17 USD | 39083 USD | 12.0% | - | - | 58.5 | 1.25 | - | Flex(2026-11-27) |
| IB | QQQM | 434.0 | 249.066141779 USD | 268.05 USD | 116334 USD | 35.8% | - | - | 29.0 | 1.13 | - | Flex(2026-11-27) |
| IB | SGOV | 387.0 | 100.683505574 USD | 100.71 USD | 38975 USD | 12.0% | - | - | 4.1 | 1.61 | - | Flex(2026-11-27) |
| IB | SPCX | 122.0 | 140.002405574 USD | 133.59 USD | 16298 USD | 5.0% | - | - | 10.5 | 0.92 | - | Flex(2026-11-27) |
| IB | URA | 840.0 | 50.432105573 USD | 29.17 USD | 24503 USD | 7.5% | - | - | 66.1 | 1.42 | - | Flex(2026-11-27) |
| IB | VRT | 85.0 | 289.688176106 USD | 178.71 USD | 15190 USD | 4.7% | - | - | 75.4 | 1.01 | - | Flex(2026-11-27) |
| Firstrade | CEG | 29.0 | 272.2 USD | 262.75 USD | 7620 USD | 2.3% | - | - | 52.7 | 1.12 | - | Stmt(20260731) |
| Firstrade | GEV | 9.0 | 945.0 USD | 990.29 USD | 8913 USD | 2.7% | - | - | 60.3 | 1.29 | - | Stmt(20260731) |
| Firstrade | QQQM | 86.3518 | 299.4 USD | 283.29 USD | 24463 USD | 7.5% | - | - | 29.0 | 1.13 | - | Stmt(20260731) |

* 📊 總資產估值 (FX→USD, 已 exclude 媽媽資產): **$324,873**
* 🎯 90/10 陣型評估 (CK auth 2026-07-14):
  - 增長 (growth): $285,898 = **88.0%** | 目標 90% | drift -2.0% ⚠️ 不足
  - 防禦 (defense: SGOV+現金): $46,646 = **14.4%** | 目標 10% | drift +4.4% ⚠️ 超配
  - 戶口現金: $7,671

## 三、 觀察名單與掛單深度 (Watchlist & Order Book) + 微觀結構 *v4.1*
* 活動掛單 (Active Orders):
  1. [IB 掛單需 IB Gateway 先讀到; Flex read-only 讀唔到掛單. CK 喺 IB 落單]
* 觀察名單技術快照 + 微觀結構 X 光 (報價: Futu OpenD → yfinance fallback):
  * SPCX: 最新價 $137.92 | IV Rank: 10.5 | Vol/30dAvg: 0.92 | 下次財報: -
  * P: 最新價 $106.15 | IV Rank: 74.6 | Vol/30dAvg: 1.02 | 下次財報: -
  * AVGO: 最新價 $324.30 | IV Rank: 13.2 | Vol/30dAvg: 1.34 | 下次財報: -
  * QQQM: 最新價 $270.85 | IV Rank: 29.0 | Vol/30dAvg: 1.13 | 下次財報: -
  * URA: 最新價 $29.84 | IV Rank: 66.1 | Vol/30dAvg: 1.42 | 下次財報: -

## 四、 宏觀與風險雷達 (Macro Risk Radar) *v4.1 升級*
* MOVE Index: 94.37 (債市恐慌指標, >100=緊張)
* VIX (標普恐慌指數): 21.96 | VIX9D (9日短期): 22.89 | VIX9D/VIX Ratio: 1.04 (Ratio>1=短期恐慌升溫)
* PCC (Put/Call Ratio 全市場): None ( >1.2=極端恐慌/超賣反彈機會; <0.7=極端貪婪/頂部風險 )
* Sahm Rule: 0.0% (衰退指標, >0.5%=衰退信號)
* High-Yield Spread: 3.68% (信用違約風險, >6%=壓力)
* FOMC 倒數: 7 天 (下次 2026-12-08)

## 五、 Alpha 獵物名單 (Quant Screener) *v4.1 動態 AI 生態圈版*
* 掃描 [納斯達克 100 / 標普 500] 成份股 — 第0層硬門檻(市值>100億/30日均量>200萬/價>EMA200) + 第1層多因子計分(滿分100) — 僅列 總分>=65 前 3-5 隻
* 計分: 估值現金流(ROIC>15%+15/FCF>2%+15/EV-EBITDA<35+10) | 錯殺支撐(RSI30-52+15/價入EMA50±3%+10/12-1動能>0+10) | 微觀(Vol比>1.2+15/IV Rank<50+10)
| 代號 | 最新價 | 總分 | EV/EBITDA | FCF% | RSI | Vol比 | 距離 EMA50 % |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| VZ | $47.25 | 75 | 7.5 | 8.17% | 65.1 | 1.31x | +2.78% |
| FOXA | $66.83 | 75 | 7.0 | 3.15% | 47.4 | 1.09x | +2.61% |
| AAPL | $354.00 | 65 | 30.6 | 2.05% | 53.8 | 1.28x | +3.20% |
* 數據更新: 2026-12-01 05:35:04 HKT

## 六、建議行動 (Actionable Insights)
1. 💰 **現金/SGOV 過多 4.4%** → 錯失增長機會，考慮分批轉增長倉
2. 🎯 **Alpha 機會**: VZ (總分 75) — 考慮研究後分批建倉
3. 📅 **FOMC 倒數 7 天** → 議息前市場波動加劇，避免重倉操作

=== [END OF MAX DATA PACK v4.1] ===
