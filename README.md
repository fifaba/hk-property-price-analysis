# 香港私人住宅樓價 vs 恒生地產分類指數（^HSNP）滯後相關性分析
# HK Private Domestic Property Prices vs Hang Seng Properties Index (^HSNP): Lead–Lag Correlation Study

**中文**：本專案量化檢驗「地產股（二級市場預期）」與「實體私人住宅樓價」之間的時間傳導規律：以 2015-01 至 2026-10 共 142 個月的月度資料，把兩組指數都轉成月度環比漲跌幅（MoM %）以消除非平穩趨勢，再對恒生地產分類指數做領先 0–6 個月的平移，計算皮爾遜相關係數並執行雙尾 t 檢定（95% 顯著性門檻 $r_{crit} \approx 0.17$）。

**English**: This project quantifies how "property stocks (secondary-market expectations)" lead "physical private residential prices": over 142 months (2015-01 → 2026-10) both series are converted to month-on-month percentage changes (MoM %) to remove non-stationary trends, then the Hang Seng Properties Index (^HSNP) is shifted forward by 0–6 months to compute Pearson correlations with two-tailed t-tests (95% significance threshold $r_{crit} \approx 0.17$).

## 核心結論 / Key findings

| 滯後期（地產股領先）<br>Lag (stocks lead) | 有效樣本<br>n | 相關係數 r | 雙尾 p 值<br>two-tailed p | 判定<br>Verdict |
|---|---|---|---|---|
| Lag 0（當月 / same month） | 141 | 0.0226 | 0.7901 | 不顯著 / not significant |
| **Lag 1（領先 1 個月 / 1 month）** | 140 | **0.3527** | **< 0.0001** | 1% 水準高度顯著 / highly significant at 1% |
| Lag 2 | 139 | 0.2724 | 0.0012 | 1% 水準顯著 / significant at 1% |
| Lag 3 | 138 | 0.3067 | 0.0003 | 1% 水準顯著 / significant at 1% |
| Lag 4 | 137 | 0.1822 | 0.0331 | 5% 水準顯著 / significant at 5% |
| Lag 5 | 136 | 0.1018 | 0.2385 | 不顯著 / not significant |
| Lag 6 | 135 | 0.0110 | 0.8992 | 不顯著 / not significant |

**中文**

- **傳導倍數**：OLS 回歸斜率 0.072——地產股指數單月漲跌 10%，次月官方樓價指數平均同向變動約 **0.40%–0.72%**；142 個有效月份中有 **58.6%** 落在「股漲樓漲／股跌樓跌」的同向象限。
- **黃金傳導窗口**：領先 1–4 個月均顯著，最佳點在領先 1 個月（r = 0.3527）；領先 5–6 個月跌回不顯著，說明股市的領先信息約在 4 個月內被實體樓價消化完畢。
- **當月無感應**：Lag 0 幾乎為零（r = 0.0226），實體交易與官方統計的摩擦使當月樓價來不及反應。

**English**

- **Transmission multiplier**: the OLS slope is 0.072 — a 10% monthly move in the property stock index corresponds to roughly **0.40%–0.72%** same-direction movement in the official price index the following month; **58.6%** of the 142 valid months sit in the same-direction quadrants.
- **The sweet spot**: lags 1–4 are all significant, peaking at lag 1 (r = 0.3527); at lags 5–6 significance collapses, so equity-market information is absorbed into physical prices within about four months.
- **No same-month link**: lag 0 is essentially zero (r = 0.0226) — transaction and official-statistics frictions stop physical prices reacting within the month.

![滯後相關性分析圖 / lead–lag correlation chart](assets/hsnp_vs_rvd_lag_analysis.png)

圖說：左為「領先 1 個月」的 OLS 迴歸（含 95% 置信帶），右為 Lag 0–6 的相關係數結構與 $r_{crit}$ ≈ 0.17 門檻線。
Caption: left is the OLS fit for the 1-month lead with the 95% confidence band; right is the correlation structure across lags 0–6 against the $r_{crit}$ ≈ 0.17 threshold.

## 資料來源 / Data sources

**中文**

- **香港私人住宅售價指數**：香港特區政府差餉物業估價署（RVD），全港私人住宅各類單位售價指數（All Classes，基期 1999 = 100），月度頻次；取自香港政府「資料一線通」 `https://www.rvd.gov.hk/datagovhk/1.4M.csv`（近期月份為臨時數字，後續可能修訂）。
- **恒生地產分類指數（^HSNP）**：恒生指數公司四大行業分類指數之一，追蹤恒指成分股中地產發展商與收租股（新鴻基地產 0016、恒基地產 0012、長實集團 1113、恒隆地產 0101、九龍倉置業 1997、領展 0823、華潤置地 1109、中國海外發展 0688 等）整體股價表現，按每月最後一個交易日收盤價採樣；經 Yahoo Finance（`yfinance`）取得。

**English**

- **HK private domestic price index**: Rating and Valuation Department (RVD), All Classes private domestic price index (base 1999 = 100), monthly, pulled from the HK Government DATA.GOV.HK endpoint `https://www.rvd.gov.hk/datagovhk/1.4M.csv` (recent months are provisional and may be revised).
- **Hang Seng Properties Index (^HSNP)**: one of the four HSI sector indices, tracking property developers and landlords in the HSI (Sun Hung Kai 0016, Henderson Land 0012, CK Asset 1113, Hang Lung 0101, Wharf REIC 1997, Link REIT 0823, China Resources Land 1109, COLI 0688, …); sampled at each month's last trading day and fetched via Yahoo Finance (`yfinance`).

## 方法 / Methodology

**中文**

1. **平穩化處理**：對兩組指數分別計算月度環比漲跌幅 $MoM_t = \frac{P_t - P_{t-1}}{P_{t-1}} \times 100\%$，避免水平序列的偽相關。
2. **跨期滯後**：建構地產股指數領先 $k$ 個月（k = 0, 1, …, 6）的序列，與當月樓價環比漲跌幅配對。
3. **顯著性檢驗**：計算皮爾遜相關係數 $r$，執行雙尾 t 檢定，並以 $r_{crit} \approx \pm 1.96/\sqrt{N} \approx 0.17$ 作為 95% 置信門檻；另以 OLS 回歸量化傳導斜率。

**English**

1. **Stationarity**: both series are converted to MoM percentage changes $MoM_t = \frac{P_t - P_{t-1}}{P_{t-1}} \times 100\%$ to avoid spurious correlation on level series.
2. **Lead–lag pairing**: the property index is shifted by $k$ months ($k = 0,1,\dots,6$) and paired with the current-month price change.
3. **Significance**: Pearson $r$ with two-tailed t-tests, using $r_{crit} \approx \pm 1.96/\sqrt{N} \approx 0.17$ as the 95% threshold; an OLS slope quantifies the transmission magnitude.

## 微觀結構解讀 / Why the lag exists

**中文**：報告把 1–3 個月的時滯拆成四重機制——T+0 二級市場即時定價（高流動性、標準化資產）；T+15 至 45 日二手買賣雙方的實體與法律摩擦（睇樓、議價、臨時買賣合約）；T+30 至 60 日正式合約與銀行估價、律師查冊；T+60 至 90 日土地註冊處登記與 RVD 月度統計滯後。另加兩條跨市場紐帶：財富效應與發展商推盤定價策略。

**English**: The report decomposes the 1–3 month lag into four mechanisms: T+0 secondary-market instant pricing (liquid, standardised assets); T+15–45 days of physical and legal friction between buyer and seller (viewings, negotiation, provisional agreement); T+30–60 days of formal sale & purchase agreement plus bank valuation and title search; T+60–90 days of Land Registry registration and RVD's monthly compilation lag. Two cross-market links are added: the wealth effect and developers' launch-pricing strategy.

## 線上預覽 / Online preview

**中文**：GitHub 對 notebook 內嵌的大尺寸 matplotlib 圖片（本檔約 174 KB base64）支援不穩定，檔案頁可能出現「Unable to render code block」。完整渲染（含圖表）請用 nbviewer：
`https://nbviewer.org/github/fifaba/hk-property-price-analysis/blob/main/hk_property_vs_hsnp.ipynb`

**English**: GitHub's notebook renderer is unreliable for large embedded matplotlib PNGs (≈174 KB base64 here), and the file page may show "Unable to render code block". Use nbviewer for the fully rendered version (charts included):
`https://nbviewer.org/github/fifaba/hk-property-price-analysis/blob/main/hk_property_vs_hsnp.ipynb`

## 檔案結構 / Repository layout

```
.
├── hk_property_vs_hsnp.ipynb                    # 分析 notebook（抓數 → 對齊 → 相關係數 → 出圖/出 Excel）
│                                                # analysis notebook (fetch → align → correlate → chart/Excel)
├── HK_Property_vs_HSNP_Analysis_Report.pdf      # 6 頁完整分析報告（中文）
│                                                # 6-page written report (Chinese)
├── assets/hsnp_vs_rvd_lag_analysis.png          # README 預覽圖 / preview chart
├── requirements.txt
└── LICENSE
```

## 如何執行 / How to run

```bash
pip install -r requirements.txt
jupyter notebook hk_property_vs_hsnp.ipynb
```

**中文**：notebook 首次執行會把 RVD 的 CSV 下載到當前目錄（`rvd_private_domestic_price_index.csv`）作為緩存，之後直接複用；執行後另會輸出 `HK_Property_vs_HSNP_Lag_Analysis.xlsx`（滯後檢驗表）與高清圖表 PNG。

**English**: On first run the notebook downloads the RVD CSV into the working directory (`rvd_private_domestic_price_index.csv`) and reuses it afterwards; it also writes `HK_Property_vs_HSNP_Lag_Analysis.xlsx` (lag test table) and a high-resolution PNG chart.

## 作者與日期 / Author and date

**中文**：作者 Cyber｜報告日期 2026-12-01｜樣本區間 2015-01–2026-10（142 個月）｜技術棧 Python、Pandas、SciPy、Matplotlib、yfinance。

**English**: Author Cyber | report date 2026-12-01 | sample window 2015-01–2026-10 (142 months) | stack: Python, Pandas, SciPy, Matplotlib, yfinance.

## 授權 / License

MIT，見 / see [LICENSE](LICENSE).
