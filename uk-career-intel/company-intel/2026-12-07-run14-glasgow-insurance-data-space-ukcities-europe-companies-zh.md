# 第十四輪組織（Run 14）：Glasgow 周邊（資料中心、保險／公部門、健康科技、大學）＋ 蘇格蘭（Dundee／Edinburgh／Dumfries 太空軟體與資料服務）＋ 英國未覆蓋城市（Didcot／Harwell、Stevenage、Westcott、Farnborough、Slough、Watford、Luton、Crawley、Carlisle、Anglesey）＋ 歐洲（Málaga、Valencia、Poznań、Katowice、Łódź、Limerick、Galway、Tbilisi）：適配度與申請難度評級報告

- **核實檢查日**：2026-12-14（Asia/Taipei；verified14 與 roles14_verified 的查核日）。**分析／編纂日**：2026-12-21（Asia/Taipei；本報告日期與天數快照）。檔名沿用 brief 指定的 2026-12-07。
- 資料來源：`brief.md`（Run 14 參數）、`scout14.tsv`（34 列）、`roles14.tsv`（10 筆新刊登職缺候選）、`covered-clean.txt`（472 行）、`verified14.md`／`verified14.json`（34 列，檢查日 2026-12-14；含 verified14_A #1–15 與 verified14_B #16–34）、`roles14_verified.md`／`roles14_verified.json`（10 筆，檢查日 2026-12-14）、`sponsors_latest.csv`（GOV.UK 持牌贊助登記冊 **2026-12-04 版**，2026-12-07 09:14 Asia/Taipei 取回，142,601 行含表頭＝142,600 資料列；見 `sponsor_source.txt`）以及 `_v14work/sp_2026-12-11.csv`（GOV.UK **2026-12-11 版**，142,629 行含表頭＝142,628 資料列）、Run 13 報告（格式、跨輪 Top 10 基準與評級規則 A–W 原文）。
- **登記冊重查**：本報告以 `gen/regcheck.py` 針對 2026-12-04 與 2026-12-11 兩版登記冊，以法定名／交易名（不分大小寫、去前後空白、完全比對）獨立重查全部 26 家英國列、歐洲集團英國實體，以及跨輪英國 Top 10 與前三候補（兩版命中結果 100% 相同、全部為 A rating，無 B rating）。
- **分析者補查**：本輪無額外外部網頁補查；全部公司與職缺事實均來自 2026-12-14 核實檔與兩版 GOV.UK 登記冊 CSV。
- 原則：只用上述檔案中的資料；沒有資料的標「未驗證」；頁面無法載入的標「未檢查」（不等於沒有職缺）；只有官方頁面明寫時，才引原文說目前沒有職缺，且只當作當日快照。Taiwan passport 的雇主層級資格一律「未驗證」。時程適配另列（規則 3-3、F），不併入難度。**本輪沒有聯絡任何公司。**
- Dennis：Cloud & Security Platform Engineer（Go/Next.js/Python/PostgreSQL、SIEM、gRPC、AWS/Cloudflare），約 5–6 年，IELTS 7.5；UofG MSc Software Development (Conversion) 假設 2027-09-01 開學、2028-09-01 畢業；Taiwan passport；畢業後走 Graduate visa，再轉 Skilled Worker；入學前在台灣。
- 本輪範圍（brief）：A Glasgow 周邊約 9（含 Hamilton 與 Paisley 最後重試）；B 蘇格蘭約 7（含 Dumfries & Galloway 最後重試）；C 英國未覆蓋城市約 11；D 歐洲約 7＋Scalable Solutions；實際 34 列（A 9、B 6、C 11、D 8；英國 26、歐洲非英國 8）。
- 產生方式：`gen/entries.py`（逐家資料）、`gen/roles_section.py`（新刊登目標職缺專節）、`gen/parts.py`、`gen/parts2.py`（各節文字）、`gen/regcheck.py`（雙版登記冊重查）、`gen/build.py`（輸出本檔；`python3 /workspace/uk-career-intel-run14/gen/build.py`）。

---

## 一、摘要

- **規模**：34 列＝34 個本輪不重複雇主（全部與 Run 1–13 `covered-clean.txt` 472 行比對無重複）。**主表評級 33 家**（英國 25、歐洲非英國 8），**排除 1 家**（#9 Morgan Stanley Glasgow，核實判定「存疑」，依規則 V 列入第五節僅供參考，不進主表與 Top 10）。
- **評級分布（主表 33 家）**：
  - 高／低：0 家
  - 高／中：4 家（皆為歐洲：Flywire、Kneat、Ministry Brands、Scalable Solutions）
  - 高／高：2 家（Open Cosmos［英國，規則 T 既有工作權限制］、Sonalake［波蘭，規則 K 當地居住門檻］）
  - 中／低：1 家（Astroscale Ltd［英國，本名在冊＋開放軟體職明文考慮 visa sponsorship，因非 SC 職缺偏飛控／嵌入式／GRC 判適配中］）
  - 中／中：12 家（英國 9 家：Allwyn Entertainment、easyJet、Elekta、Diodes Semiconductors Greenock、BiP Solutions、Insights Learning & Development、CelestiaUK、Airbus Defence and Space、Bright Ascension；歐洲 3 家：EPAM Málaga、ING Hubs Poland、TomTom Polska）
  - 中／高：1 家（ExaDev［英國，無贊助且不公開刊登職缺］）
  - 低／中：4 家（英國：DC Thomson、Cumberland Building Society、NHS Golden Jubilee、University of the West of Scotland）
  - 低／高：9 家（英國：Asanti Data Centres、Why Settle Technology、Gas Sensing Solutions、Inverclyde Council、Bibliographic Data Services、Innovec、URA Thrusters、Datum Datacentres、Kao Data）
- **新刊登目標職缺（第四之三節）**：合計 **18 筆確認開放且無 SC 要求之目標職缺**（`roles14_verified` 專項清單 9 筆＋`verified14` 企業查核補充 9 筆），另透明列出 **14 筆排除／未檢查職缺**（SC／clearance 排除 5 筆、既有工作權／不擔保排除 7 筆、JD 未檢查 2 筆）。
- **明文限制與關鍵訊號**：
  - **明文可考慮贊助**：Monzo（Run 6 UK Top 10 #1，兩則新刊登 Backend 職均明寫「We can sponsor visas.」）；Astroscale Ltd（#17，Flight Software V&V 759 福利明寫「Visa sponsorship for employees considered」）。
  - **SC／clearance 排除（規則 T）**：Astroscale Ltd 4 筆明文要求 UK SC（634／680／687／690）＋1 筆未明等級 clearance（752）已排除；Airbus Defence and Space（#19）Workday 被 Cloudflare 擋住＝未檢查（未套規則 T，第十節揭露）。
  - **既有工作權／不擔保（規則 T／E／K）**：Open Cosmos（#16）4 筆主要對口職（含 SRE DataCosmos）均要求「must have the legal right to work in our/your chosen location」（公司判 高／高）；Astroscale 728 要求不需 sponsorship 之 right to work；Kneat 2027 Graduate 要求「Must have the right to work in Ireland」且需 2027 年 9 月畢業；Sonalake（#29）唯一對口 DevOps 要求「Are based in Poland, Slovakia or Hungary」（公司判 高／高）。
  - **B rating**：本輪重查 0 家 B rating（全部命中均為 A rating）。
- **Top 10 變動**：
  - **英國 Top 10**：**不變**。本輪沒有新的 高／低 條目；Astroscale Ltd（中／低）接在 Third Kind Games 之後進入候補（第七節附敏感度說明）；Allwyn、BiP、Insights 接在 中／中 候補之後。
  - **歐洲 Top 10**：**不變**（規則 Q）。Flywire、Kneat、Ministry Brands 均無國際搬遷／簽證文字；EPAM Málaga 僅有一般搬遷物流頁且無簽證文字、職缺與語言皆未檢查（判 中／中）；Scalable Solutions 雖有 Tbilisi 搬遷協助與全遠端，但無簽證／工作許可文字、法人未驗證（UK 同名全數解散、喬治亞 NAPR 未檢查）、非 EU 且職缺為 Lead／C++17／ServiceDesk，不足以擠下既有 EU Top 10 條目。四家 高／中 條目均進入歐洲候補。
- **截止日**：分析日（2026-12-21）仍開放且有官方截止日之對口職缺：**0 則**（本輪全部已讀職缺均無官方截止日；僅列刊登日新鮮度參考，見四之二）。

### 登記冊逐列重查（`sponsors_latest.csv` 2026-12-04 版與 `sp_2026-12-11.csv` 2026-12-11 版）

本節由 `gen/regcheck.py` 同時以 **2026-12-04 版**（142,600 資料列）與 **2026-12-11 版**（142,628 資料列）獨立重查，**兩版對本輪 26 家英國列、歐洲集團實體與跨輪 Top 10 的命中結果完全一致**。依規則 C，以下將「已確認同一招聘法人命中」與「條件式／僅集團關聯」分開計數，且區分不重複雇主數與登記冊列數：

- **確認同一招聘法人命中（計入 sponsor_hit）**：**9 個不重複雇主／13 列**（全為 A rating；含 9 列 Skilled Worker、3 列 GBM Senior or Specialist Worker、1 列 Temporary Worker GAE）。
- **條件式持牌（法人拼字、城市或 JD 歸屬未獨一確定，不計入 sponsor_hit）**：**5 個不重複雇主／10 列**（全為 A rating）：#5 Diodes（1 列）、#11 CelestiaUK（1 列）、#19 Airbus D&S（4 列）、#23 easyJet（2 列）、#24 Elekta（2 列）。
- **僅集團關聯（不計入 sponsor_hit）**：**2 列集團條目／3 列登記冊**：#5 Diodes Zetex（Oldham，1 列）、#9 Morgan Stanley UK Limited（London，2 列，且 #9 依規則 V 排除）。
- **未在登記冊（英國列）**：**11 家**（#1 Asanti、#2 Why Settle、#4 Gas Sensing、#6 Inverclyde Council、#10 Bright Ascension、#14 BDS、#15 Innovec、#18 URA Thrusters、#20 Datum、#21 Kao Data、#26 ExaDev）。
- **歐洲列（#27–34）**：英國登記冊不適用（另記錄 EPAM Systems Ltd、Flywire Payments Limited、TomTom Software Limited 屬 London 集團實體，不適用於其歐洲職缺）。

| 分類 | 組織（Run 14 編號） | 登記冊列數（12-04／12-11） | 登記冊名稱與路線（全為 A rating） |
|---|---|---:|---|
| 確認同一法人命中 | #3 BiP Solutions Limited | 1 | BiP Solutions Limited（Glasgow，Worker (A rating)，Skilled Worker） |
| 確認同一法人命中 | #7 NHS Golden Jubilee (National Waiting Times Centre Board) | 1 | National Waiting Times Centre Board（Glasgow，Worker (A rating)，Skilled Worker） |
| 確認同一法人命中 | #8 University of the West of Scotland | 2 | University of the West of Scotland（Paisley，Worker (A rating)，Skilled Worker）；University of the West of Scotland（Paisley，Temporary Worker (A rating)，Government Authorised Exchange ） |
| 確認同一法人命中 | #12 Insights Learning & Development Limited | 1 | Insights Learning & Development Limited（Dundee，Worker (A rating)，Skilled Worker） |
| 確認同一法人命中 | #13 DC Thomson (D.C. Thomson & Company Limited) | 1 | DC Thomson & Co Ltd（Dundee，Worker (A rating)，Skilled Worker） |
| 確認同一法人命中 | #16 Open Cosmos - Bep0 (Open Cosmos Limited) | 2 | Open Cosmos Limited（DIDCOT，Worker (A rating)，Global Business Mobility: Senior or Specialist Worker）；Open Cosmos Limited（DIDCOT，Worker (A rating)，Skilled Worker） |
| 確認同一法人命中 | #17 Astroscale Ltd | 2 | Astroscale Ltd（Didcot，Worker (A rating)，Global Business Mobility: Senior or Specialist Worker）；Astroscale Ltd（Didcot，Worker (A rating)，Skilled Worker） |
| 確認同一法人命中 | #22 Allwyn Entertainment Ltd | 2 | Allwyn Entertainment Ltd（Watford，Worker (A rating)，Skilled Worker）；Allwyn Entertainment Ltd（Watford，Worker (A rating)，Global Business Mobility: Senior or Specialist Worker） |
| 確認同一法人命中 | #25 Cumberland Building Society | 1 | The Cumberland Building Society （Carlisle ，Worker (A rating)，Skilled Worker） |
| 條件式（不計命中） | #5 Diodes Semiconductors Greenock | 1 | Diodes Semiconductor GB Ltd（Greenock，Worker (A rating)，Skilled Worker）（登記冊為單數 Semiconductor (Greenock)，CH 11620024 為複數 Semiconductors (Oldham)，JD 未載法人） |
| 條件式（不計命中） | #11 CelestiaUK | 1 | Celestia Technologies Group - UK Ltd（Edinburgh，Worker (A rating)，Skilled Worker）（登記冊為連字號且列 Edinburgh，CH 10756220 為括號 (UK) 且註冊地 Wingrave，官網未載法人） |
| 條件式（不計命中） | #19 Airbus Defence and Space | 4 | Airbus Defence and Space Limited（Portsmouth，Worker (A rating)，Skilled Worker）；Airbus Defence and Space Limited（Portsmouth，Temporary Worker (A rating)，Global Business Mobility: Graduate Trainee）；Airbus Defence and Space Limited（Portsmouth，Temporary Worker (A rating)，Global Business Mobility: Service Supplier）；Airbus Defence and Space Limited（Portsmouth，Worker (A rating)，Global Business Mobility: Senior or Specialist Worker）（登記冊列 Portsmouth，Stevenage Workday 被 Cloudflare 擋住未讀 JD，招聘法人未驗證） |
| 條件式（不計命中） | #23 easyJet PLC | 2 | EasyJet Airline Company Limited （Luton，Worker (A rating)，Global Business Mobility: Senior or Specialist Worker）；EasyJet Airline Company Limited （Luton，Worker (A rating)，Skilled Worker）（登記冊無 EasyJet PLC，僅有 EasyJet Airline Company Limited (Luton)，Taleo JD 未載法人） |
| 條件式（不計命中） | #24 Elekta | 2 | Elekta Limited（Crawley，Worker (A rating)，Global Business Mobility: Senior or Specialist Worker）；Elekta Limited（Crawley，Worker (A rating)，Skilled Worker）（登記冊有 Elekta Limited (Crawley)，但 Workday 詳細頁被 Cloudflare 擋住，JD 法人未驗證） |
| 僅集團關聯（不計命中） | #5 Diodes Semiconductors Greenock (group) | 1 | Diodes Zetex Semiconductors Ltd（Oldham，Worker (A rating)，Skilled Worker）（Oldham 註冊集團實體，非 Greenock 招聘法人） |
| 僅集團關聯（不計命中） | #9 Morgan Stanley Glasgow (規則 V 排除／group) | 2 | Morgan Stanley UK Limited（London，Worker (A rating)，Global Business Mobility: Senior or Specialist Worker）；Morgan Stanley UK Limited（London，Worker (A rating)，Skilled Worker）（London 註冊實體；Glasgow 辦公室現況存疑且招聘法人未驗證） |

---

## 二、簽證與聘僱路徑（本輪查核範圍）

- **英國**：本輪以 2026-12-04 與 2026-12-11 兩版登記冊雙重重查（確認命中 9 雇主／13 列、條件式 5 雇主／10 列，全為 A rating，無 B rating）。Graduate visa 18 個月與 New Entrant 門檻已在 Run 6 第二節以 gov.uk 原文確認，本輪沿用結論：2028-09 畢業 -> Graduate visa 約 18 個月 -> 轉 Skilled Worker；New Entrant 有 4 年上限（含 Graduate 期間）。持牌不等於個別職缺願意擔保。
- **職缺上的贊助／限制字樣（英國列）**：
  - **明示可考慮擔保**：Monzo（Run 6，`roles14` 兩職：「We can help you relocate to the UK」「We can sponsor visas.」）；Astroscale Ltd（#17，Flight Software V&V 759：「Relocation allowance  Visa sponsorship for employees considered」；另 Diodes #5 的非對口 Design Engineer 亦寫「Relocation and sponsorship are available」，但 4 個對口 IT／DBA 職缺均未寫）。
  - **明文要求既有工作權／不擔保（規則 T／E／K）**：Open Cosmos（#16）4 筆主要對口職（OC-0046、OC-0065、OC-0041、OC-0163）寫「To apply, you must have the legal right to work in our/your chosen location」；Astroscale 728 寫「All applicants must have an independent right to work in the UK (without sponsorship) at the time of application」。
  - **SC／security clearance（規則 T）**：Astroscale 634／680／687／690 明文要求 UK SC，752 要求未明等級 security clearance（均排除）；Airbus Stevenage（#19）Workday 被 Cloudflare 擋住＝未檢查；URA Thrusters（#18）與 Datum（#20）無公開職缺可讀，SC＝未驗證。
  - **無贊助／SC 字樣（正反皆無）**：Astroscale 760／748／754／689、Allwyn 兩筆 Security Architect FTC、easyJet 4 筆、Diodes 4 筆 IT／DBA、Bright Ascension Solutions Engineer；個別 CoS 一律未驗證。
- **歐洲（非英國，#27–34）**：
  - **西班牙（#27 EPAM Málaga、#28 Flywire Valencia）與波蘭（#29 Sonalake、#30 ING Hubs Poland、#31 TomTom Polska）**：屬 EU，EU Blue Card 僅標「相關」（規則 J），不算已證實路徑。
  - **愛爾蘭（#32 Kneat Limerick、#33 Ministry Brands Galway）**：英語系、不適用 EU Blue Card；Critical Skills Employment Permit 僅作背景，不算已證實路徑（規則 I）。Kneat 2027 Graduate 職缺明寫「Must have the right to work in Ireland」。
  - **喬治亞（#34 Scalable Solutions Tbilisi）**：非 EU，不適用 EU Blue Card（不等於不能合法工作）；本國工作許可未查證。
  - **官方搬遷／簽證文字**：
    - EPAM Málaga（#27）：2026-12-14 官方頁僅有一般搬遷物流、單程機票與臨時住宿協助，**無** visa sponsorship 或工作許可文字（且 Scout 12-07 引用的領事館／文件協助句於 12-14 頁面已不見）。
    - Scalable Solutions（#34）：三個職缺頁均寫「Relocation support - we assist with your move to Tbilisi if you decide to relocate」［原文破折號改連字號］＋「work remotely from anywhere in the world」，但**無** visa sponsorship／工作許可保證。
    - Flywire（#28）：僅西班牙國內搬遷句（JR-1048），無國際搬遷或簽證方案。
    - Sonalake（#29）：明文居住限制「Are based in Poland, Slovakia or Hungary」（規則 K），無搬遷／簽證句。
    - ING Hubs、TomTom、Kneat、Ministry Brands：搬遷／簽證文字均未找到。
  - **國家公司登記**：波蘭 3 家（#29 Sonalake、#30 ING Hubs Poland、#31 TomTom Polska）均已由官方 KRS API 驗證 Active；西班牙 Registro Mercantil（#27、#28）、愛爾蘭 CRO（#32、#33，Cloudflare 阻擋）與喬治亞 NAPR（#34）本輪均「未檢查」。
  - **台灣護照資格**：全部 34 列一律「**未驗證**」。

---

## 三、評級標準（與 Run 1–13 相同，規則 A–W 全文沿用；本輪無新增規則）

**適配度（Fit）**（與 Run 1–13 完全相同）：以 Dennis 的目標職類與技術背景對照該公司的業務與已知職缺。
- 高：業務屬軟體／雲端／AI／資安產品或工程，且與 Dennis 的 Go／TS／Python、雲端平台、資安背景直接對口。
- 中：屬軟體或雲端／資安相關，但偏顧問、合規或支援，或技術棧／職缺方向未驗證，或規模很小。
- 低：主要為管理式 IT／ERP 導入／非技術職，或業務內容在 verified 檔中沒有足夠資料。
- Run 2 補充（沿用）：非 IT 核心機構依其已知 IT／軟體職缺是否對口判斷。

**申請難度（Difficulty）**（高＝較難；英國公司，與 Run 1–13 相同）：綜合贊助狀態、現有職缺、公司規模與其他門檻。
- 中：有贊助資格但缺職缺，或有招聘管道但無贊助。
- 高：無贊助且無職缺／無招聘管道，或有明確限制（如僅限英國公民／永居、規模極小、明示不受理招聘詢問）。
- 低：需同時「有贊助」且「有確認開放的對口職缺」。

**非英國公司（Run 2 量表，英國簽證贊助不適用）**：依「初階／對口職缺」「語言要求」「遠端／搬遷可能性」「Dennis 為台灣身分」四點判斷；併入規則 H–J。
- 低：有確認開放的初階或對口職缺，且英語可應徵，並有明確的遠端或搬遷（或簽證）路徑。
- 中：有初階／對口職缺或入口，但至少一項條件缺失（例如須到辦公室、搬遷資訊未找到、遠端僅限特定國家）。
- 高：無初階職缺或無招聘管道，或需要 Dennis 個人檔未列出的語言，或僅限到辦公室且搬遷資訊未找到。
- 「Dennis 為台灣身分」是否影響僱用資格：各公司頁面均未說明，一律「**未驗證**」。

**排序**（沿用）：先依適配度，再依難度；同級再看「有確認開放的對口職缺」，其次「英國贊助資格」；英國與非英國同級時，英國且有贊助者在前（Run 2 做法）。

### Run 3 規則（沿用，全文照列）

1. 「未檢查」不影響適配度的事實基礎，也不降低難度的贊助判斷：入口無法載入時，職缺欄寫「未檢查」；難度仍依登記冊狀態與已知管道判斷。
2. 公部門／機構的適配度：只看有**證據**的 IT／軟體職缺或團隊；完全沒有證據者判「低」，理由是「資料不足」而不是「確認沒有 IT 職缺」。
3. 大型雇主的難度以公司層級判斷；畢業生計畫與 Dennis 入學時間的衝突**另設「時程適配」欄與專節**，不混進難度等級。
4. 截止日就是檢查日的職缺視為「不可行動」，同級排序時不算「有確認開放的對口職缺」。
5. 同級排序的先後屬判斷，差距不大。
6. 適配度「高」門檻：軟體／雲端產品或顧問公司且有工程類職稱證據者判高；證據只涉及顧問或非工程職者判中。

### Run 4 規則 A–G（沿用，全文照列）

A. **歸屬規則**：集團層級職缺無法證明屬某個品牌時，不歸屬給該品牌。該品牌的適配度以「資料不足」判低，難度依該品牌自身的贊助與招聘管道判斷。
B. **資格不符的職缺不算「對口職缺」**：頁面明列的資格條件 Dennis 明顯不符時，該職缺不計入「確認開放的對口職缺」。這是**資格**問題，與規則 3 的**時程**問題不同。
C. **登記冊法人與職缺僱主的對應未證實時，不評難度「低」**。
D. **東歐／非英國量表中「非初階但屬 Dennis 目標職類的職缺」視為入口**：判「中」；無任何對口職缺與入口者才判高。
E. **職缺廣告明文排除擔保**時：若僅非對口職缺有此字樣，公司層級仍依登記冊判中並標註；若實際對口職缺帶同樣限制，改為高。
F. **時程假設**：MSc 開學暫定 2027-09-01、畢業暫定 2028-09-01（12 個月全職、九月開學、預計 2027–28 入學），日期差距皆為由此推算的天數。
G. **薪資旁註**：僅作旗標，不據此改評級。

### Run 5 規則 H–Q（沿用，全文照列）

H. **荷蘭：IND 認可雇主名單視同英國登記冊**。
I. **愛爾蘭：Critical Skills Occupations List 不算已證實的簽證路徑**；愛爾蘭不適用 EU Blue Card；只有職缺／招聘頁明文的 relocation／immigration support 才算路徑。
J. **其他 EU 國家：EU Blue Card 只標「相關」，不算已證實路徑**；職缺或招聘頁明文的 relocation 才算。非 EU 國家不適用 Blue Card。
K. **明文不提供簽證／搬遷或要求已在當地**：若多數或全部對口職缺明寫不提供 visa sponsorship、relocation，或要求已在當地，判高（套用規則 E 第二句）。
L. **安全審查條款**：要求安全許可＋公民／永居的職缺不計入對口職缺；適用全部職缺且台灣是否受影響未驗證者阻止評「低」。
M. **語言**：職缺明文要求 Dennis 個人檔未列的語言時，該職缺不計入對口；若所有對口職缺都要求，判高。
N. **適配度「本業非軟體」的上限**：傳統銀行、建築互助社、航空、醫材製造、能源服務、媒體出版等本業非軟體之雇主，即使有對口職缺，適配度最高判中。科技公司（含航太、衛星、半導體、資料中心）依職缺判斷：有對口軟體／雲端／資安職者判高，只有硬體／嵌入式／設施職者判中或低。線上平台／電商／SaaS 視為軟體。
O. **以 Java／Kotlin／PHP 多年資為核心要求的職缺**：不計入難度「低」所需的「確認開放的對口職缺」。
P. **職缺效期**：已過期或 active=false 者不計；刊登已久仍在板上者照計並標註天數。
Q. **歐洲（非英國）跨輪 Top 10 的排序**：同級時依序看 (1) 列內法人在官方擔保名單（IND）或職缺／招聘頁明文 relocation／immigration support；(2) 確認開放、層級接近 Dennis 年資的對口職缺；(3) 明文只需英語；(4) 技術棧直接度。

### Run 6 規則 R–W（沿用，全文照列）

R. **Fintech／數位銀行的適配度**：產品本身就是自家軟體平台的公司視為軟體業，不套規則 N 上限；傳統銀行與資產管理照舊適用規則 N。
S. **「封閉集合」法人規則**：若證據已列出某雇主所有可能的英國聘用法人且每一個都在登記冊上，視為規則 C 已滿足（評「低」時註明「有條件」）。
T. **SC 與既有工作權限制**：職缺要求 UK SC vetting、Active SC，或「unconditional right to work」／「must have the right to live and work in the UK」／「must have the legal right to work」，該職缺**不算對口現行職缺**。若一家公司所有對口職缺都屬此類，依規則 E 第二句評難度 高。
U. **薪資旁註**：僅作旗標，不改評級。
V. **排除條目**：疑似停業或營運不確定的列（含核實判定「存疑」）不進主表與 Top 10，另列第五節附「僅供參考」評級。
W. **Top 10 插入規則**：本輪新的 高／低 條目排在前幾輪的 高／中 之前；同為 高／低 時依證據強度排序；前幾輪條目之間的相對順序不變。

**本輪如何適用（不是新規則）**：#9 Morgan Stanley Glasgow 依規則 V 排除至第五節；Open Cosmos 的既有工作權句與 Astroscale 的 SC 職缺依規則 T；Sonalake 的三國居住門檻依規則 K；easyJet、Elekta、Allwyn、Diodes、DC Thomson、Cumberland、資料中心與太空硬體依規則 N；Flywire、Kneat、Ministry Brands 視為軟體／Fintech（規則 R／3-6）；愛爾蘭 CSOL 依規則 I；西班牙／波蘭 Blue Card 依規則 J；歐洲 Top 10 依規則 Q；未檢查清單依規則 3-1；條件式持牌依規則 C。

---

## 四、排名表（33 個已評級不重複雇主；另有 1 列 #9 Morgan Stanley Glasgow 依規則 V 列入第五節）

「未檢查」＝入口無法載入，不等於沒有職缺。時程另見四之二，不併入難度。英國列用英國難度量表，非英國列用 Run 2 量表。

| 排名 | # | 公司／組織 | 地點 | 地區 | 適配 | 難度 | 贊助／搬遷摘要 | 現行對口或相關職缺摘要 |
|---:|---:|---|---|---|:-:|:-:|---|---|
| 1 | #28 | Flywire | Valencia, Spain（Hybrid） | EU | 高 | 中 | 不適用（西班牙職缺） | Senior Data SRE / Cloud Platform Engineer（JR-1039，2026-12-11）、IT Cloud Engineer II（JR-1055，2026-12-11）、Salesforce Dev Ops Engineer（JR-1038，2026-12-01）、Software Engineer II, Payment Platform（JR-1048，2026-12-01） |
| 2 | #32 | Kneat | Limerick, Ireland | EU | 高 | 中 | 不適用（愛爾蘭職缺） | Software Developer - Fullstack（252，2026-11-11，無 visa／right-to-work 字句） |
| 3 | #33 | Ministry Brands | Galway, Ireland（無 Maps 地點，以官網為據） | EU | 高 | 中 | 不適用（愛爾蘭職缺） | Software Engineer（R853，2026-08-19）、Software Engineer（R841，2026-08-05） |
| 4 | #34 | Scalable Solutions | Tbilisi, Georgia／Remote（無 Maps 地點與街道地址） | EU | 高 | 中 | 不適用（喬治亞／遠端，非 EU 無 Blue Card） | Head Of Infrastructure（Remote／Tbilisi，Lead，刊登日未知）、C++ developer（Remote，Backend Middle，刊登日未知）、ServiceDesk Specialist（Remote，Junior+ Customer Support，刊登日未知） |
| 5 | #16 | Open Cosmos - Bep0 (Open Cosmos Limited) | Didcot, UK（Harwell Campus, Unit 8 The Bep0 Building） | UK | 高 | 高 | 本名在冊：Open Cosmos Limited（DIDCOT，Worker A rating，Skilled Worker 與 GBM，2 列） | Pinpoint 67 筆中 6 筆相關（2026-12-04／05）：OC-0046 Edge Computing SWE、OC-0065 SRE (DataCosmos)、OC-0041 Applied AI、OC-0163 Senior Flight SWE（以上 4 筆均要求 legal right to work，依規則 T 排除）、OC-0033 Satellite Payload Processing、OC-0145 Senior Flight Dynamics |
| 6 | #29 | Sonalake (Sonalake Sp. z o.o.) | Poznań, Poland（另列 Bratislava, Slovakia） | EU | 高 | 高 | 不適用（波蘭職缺） | Senior DevOps Engineer（E2AE784FD2，2026-12-02，Workable 開放，要求英語與三國居住門檻） |
| 7 | #17 | Astroscale Ltd | Didcot, UK（Harwell Campus, Oxfordshire） | UK | 中 | 低 | 本名在冊：Astroscale Ltd（Didcot, Oxfordshire，Worker A rating，Skilled Worker 與 GBM，2 列） | 非 SC 開放 5 筆：Flight Software V&V Engineer（759，12-10）、Senior Flight Software Engineer Embedded（760，12-10）、Mission Operations Engineer（748，12-03）、GRC Manager（754，12-08）、Senior Computer Vision Engineer（689，08-11） |
| 8 | #22 | Allwyn Entertainment Ltd | Watford, UK（目標職缺地點為 Warrington, England） | UK | 中 | 中 | 本名在冊：Allwyn Entertainment Ltd（Watford，Worker A rating，Skilled Worker 與 GBM，2 列） | Associate Security Architect - 9 Months FTC（8F4E0C5FC2，Warrington，2026-12-02）、Security Architect - 12 month FTC（25BB75E20E，Warrington，2026-09-28） |
| 9 | #23 | easyJet PLC | Luton, UK（Hangar 89, London Luton Airport；另有 Barcelona 職缺） | UK | 中 | 中 | 條件式：EasyJet Airline Company Limited（Luton，Worker A rating，Skilled Worker 與 GBM，2 列），未計入 sponsor_hit | Site Reliability Engineer - Fin Ops（17483，Luton）、Platform Architect - IAM（17511，Luton）、Senior Software Engineer - IAM（17496，Barcelona）、Lead Data Engineer（17517，Luton，高於 junior） |
| 10 | #24 | Elekta | Crawley, UK（Cornerstone, London Road） | UK | 中 | 中 | 條件式：Elekta Limited（Crawley，Worker A rating，Skilled Worker 與 GBM，2 列），未計入 sponsor_hit | 列表層級見 Lead Product Security Engineer（R2026-1766，Crawley／3 Locations，約 2026-12-12 刊登，詳細頁 Cloudflare 擋住＝未檢查） |
| 11 | #5 | Diodes Semiconductors Greenock | Greenock, UK（Larkfield Industrial Estate） | UK | 中 | 中 | 條件式：Diodes Semiconductor GB Ltd（Greenock，Worker A rating，Skilled Worker，1 列）＋集團關聯 Diodes Zetex Semiconductors Ltd（Oldham，1 列），均未計入 sponsor_hit | Senior Infrastructure Engineer（Oracle EBS & PostgreSQL DBA，2026-09-29）＋Manufacturing IT Engineer x3（2026-09-24，24x7 全職到場） |
| 12 | #3 | BiP Solutions Limited | Glasgow, UK（Medius, 60 Pacific Quay） | UK | 中 | 中 | 本名在冊：BiP Solutions Limited（Glasgow，Worker A rating，Skilled Worker，1 列） | 官方 job-vacancies 頁（2026-12-14）僅 2 筆非技術職（Marketing Manager 12m FTC、Event Coordinator） |
| 13 | #12 | Insights Learning & Development Limited | Dundee, UK（Terra Nova, 3 Explorer Road） | UK | 中 | 中 | 本名在冊：Insights Learning & Development Limited（Dundee，Worker A rating，Skilled Worker，1 列） | SmartRecruiters API（2026-12-14）totalFound = 0，頁面明寫「No job postings are currently available.」 |
| 14 | #11 | CelestiaUK (Celestia Technologies Group (UK) Limited) | Edinburgh, UK（官網另列 Lisbon, PT） | UK | 中 | 中 | 條件式：Celestia Technologies Group - UK Ltd（Edinburgh，Worker A rating，Skilled Worker，1 列），未計入 sponsor_hit | 0 筆 UK 職缺（集團 celestia-tech.com/careers 2026-12-14 列 5 筆，位於 NL／Spain／Belgium，含 Santander 之 Frontend & Backend Developer for IoT） |
| 15 | #19 | Airbus Defence and Space | Stevenage, UK（Gunnels Wood Road） | UK | 中 | 中 | 條件式：Airbus Defence and Space Limited（Portsmouth，Worker／Temp A rating，Skilled Worker 與 GBM 共 4 列），未計入 sponsor_hit | 未檢查（官方 Workday ag.wd3.myworkdayjobs.com/Airbus 對 cxs 回 Cloudflare 驗證頁，不得寫沒有職缺或不需要 SC） |
| 16 | #10 | Bright Ascension Ltd | Dundee／Edinburgh, UK（Hybrid） | UK | 中 | 中 | 未在 UK 贊助登記冊 | Solutions Engineer（Edinburgh or Dundee Hybrid，£60k-£70k，刊登日未知，偏資深 pre-sales／solutions engineering） |
| 17 | #27 | EPAM Málaga | Málaga, Spain | EU | 中 | 中 | 不適用（西班牙職缺） | 未檢查（careers.epam.com 初始 10 筆為全球資料，Málaga 篩選為 JS／未公開 API） |
| 18 | #30 | ING Hubs Poland | Katowice, Poland（ul. Zabrska 19） | EU | 中 | 中 | 不適用（波蘭職缺） | 未檢查（inghubspoland.com/careers 回 Angular SPA 空殼，不得寫沒有職缺） |
| 19 | #31 | TomTom Polska (TomTom Polska Sp. z o.o.) | Łódź, Poland（ul. Jana Kilińskiego 66） | EU | 中 | 中 | 不適用（波蘭職缺） | 未檢查（tomtom.com/careers/jobs/ 為 JS，Workday cxs 回 429 Cloudflare 驗證） |
| 20 | #26 | ExaDev (ExaDev Ltd.) | Gaerwen, Anglesey, UK（M-SParc；另有 Lancaster，Remote-first） | UK | 中 | 高 | 未在 UK 贊助登記冊 | 0 筆公開職缺（官方 /careers 明寫不公開刊登職缺，採對談＋付費試做日 |
| 21 | #13 | DC Thomson (D.C. Thomson & Company Limited) | Dundee, UK | UK | 低 | 中 | 本名在冊：DC Thomson & Co Ltd（Dundee，Worker A rating，Skilled Worker，1 列） | Workable 3 筆皆非目標工程職（Head of Product、Product Platform Manager Hubspot、HGV Driver） |
| 22 | #25 | Cumberland Building Society | Carlisle, UK（Cumberland House, Parkhouse） | UK | 低 | 中 | 本名在冊：The Cumberland Building Society（Carlisle, Cumbria，Worker A rating，Skilled Worker，1 列） | 未檢查（cumberland.current-vacancies.com 為 JS 載入，伺服器端 HTML 訊息不可作為無空缺證據） |
| 23 | #7 | NHS Golden Jubilee (National Waiting Times Centre Board) | Clydebank, UK（Glasgow 西側） | UK | 低 | 中 | 本名在冊：National Waiting Times Centre Board（Glasgow，Worker A rating，Skilled Worker，1 列） | 官方 current-jobs 頁（2026-12-14）16 筆全為臨床／行政職 |
| 24 | #8 | University of the West of Scotland (Paisley Campus) | Paisley, UK（High Street） | UK | 低 | 中 | 本名在冊：University of the West of Scotland（Paisley，Worker A rating Skilled Worker＋Temporary Worker A rating GAE，2 列） | 未檢查（jobs.uws.ac.uk 為 iTrent JS／session POST，僅取得空殼 |
| 25 | #1 | Asanti Data Centres (Asanti Datacentres Limited) | Blantyre／Hamilton, UK（4 Lister Way, Hamilton International Technology Park） | UK | 低 | 高 | 未在 UK 贊助登記冊 | 官方招聘頁未找到（/careers 404，首頁無 jobs 連結 |
| 26 | #2 | Why Settle Technology (登記主體推定 Why Settle Holdings Ltd) | Hamilton, UK（125 Muir Street） | UK | 低 | 高 | 未在 UK 贊助登記冊 | 官方招聘頁未找到（/careers 404，導覽無 jobs 連結） |
| 27 | #4 | Gas Sensing Solutions Ltd | Cumbernauld, UK（60-62 Grayshill Road） | UK | 低 | 高 | 未在 UK 贊助登記冊 | 官方招聘頁未找到（/careers、/jobs 皆 404） |
| 28 | #6 | Inverclyde Council | Greenock, UK | UK | 低 | 高 | 未在 UK 贊助登記冊 | myjobscotland 34 筆皆非 IT／工程職（Performance and Information Officer 為績效行政職，未列入） |
| 29 | #14 | Bibliographic Data Services Limited | Dumfries, UK（Annandale House, The Crichton） | UK | 低 | 高 | 未在 UK 贊助登記冊 | 官方 vacancies 頁（2026-12-14）明寫目前無空缺（僅開放自行投遞 email，本輪未聯絡） |
| 30 | #15 | Innovec Limited | Dundee, UK（TC Group Bell Street 辦公室；總部 Dundonald） | UK | 低 | 高 | 未在 UK 贊助登記冊 | 官方 Careers 頁無公開職缺清單（僅寫寄 CV 至 recruitment@innovec.co.uk，本輪未聯絡） |
| 31 | #18 | URA Thrusters (URA Thrusters Ltd) | Westcott, UK（Building 9002 Westcott Venture Park, Aylesbury） | UK | 低 | 高 | 未在 UK 贊助登記冊 | 官方 /career 頁（2026-12-14）僅 CV 表單，無列出任何職缺（不得解讀為不招聘） |
| 32 | #20 | Datum Datacentres (FRN1, Farnborough) | Farnborough, UK（Cody Technology Park） | UK | 低 | 高 | 未在 UK 贊助登記冊（名冊中之 Datum Engineering Services 非本公司） | 官方 /about/careers/（2026-12-14）明寫「Whilst we don't currently have any vacancies available」 |
| 33 | #21 | Kao Data (KLON-06) | Slough, UK（672 Galvin Road, Slough Trading Estate；總部 Harlow／London） | UK | 低 | 高 | 未在 UK 贊助登記冊 | Workday cxs（2026-12-14）6 筆全在 London Head Office 且皆非 IT／工程職 |

---

## 四之二、時程與截止日（與難度分開，規則 3-3／F）

基準：分析日 2026-12-21（核實檢查日 2026-12-14）；MSc 開學 2027-09-01（距今 254 天）；畢業 2028-09-01（距今 620 天，2028 為閏年）。天數以 Python 計算（`gen/build.py`）。

**仍開放、有官方截止日的職缺**：**0 則**（本輪全部已讀職缺均無官方截止日；無論可行動或參考用皆為 0 則）。

**仍開放、有官方刊登日（或刊登日未知）的對口或接近職缺**，只作新鮮度參考（「距今」為負＝已刊登天數）：

| 職缺 | 刊登日（來源） | 距今（天） | 距開學（天） | 距畢業（天） |
|---|---|---:|---:|---:|
| Flywire Senior Data SRE / Cloud Platform Engineer（JR-1039，Valencia） | 2026-12-11（Workday cxs startDate） | -10 | 264 | 630 |
| Flywire IT Cloud Engineer II（JR-1055，Valencia） | 2026-12-11（Workday cxs startDate） | -10 | 264 | 630 |
| Astroscale Flight Software V&V Engineer（759，Harwell；明寫考慮 visa sponsorship） | 2026-12-10（BambooHR datePosted） | -11 | 265 | 631 |
| Astroscale Senior Flight Software Engineer Embedded（760，Harwell） | 2026-12-10（BambooHR datePosted） | -11 | 265 | 631 |
| Astroscale GRC Manager（754，Harwell；IT & Cyber） | 2026-12-08（BambooHR datePosted） | -13 | 267 | 633 |
| Open Cosmos Senior Flight Software Engineer（OC-0163；規則 T 排除） | 2026-12-05（Pinpoint datePosted） | -16 | 270 | 636 |
| Open Cosmos SRE DataCosmos／Edge Computing SWE（OC-0065／0046；規則 T 排除） | 2026-12-04（Pinpoint datePosted） | -17 | 271 | 637 |
| Astroscale Mission Operations Engineer（748，Harwell） | 2026-12-03（BambooHR datePosted） | -18 | 272 | 638 |
| Allwyn Associate Security Architect - 9m FTC（8F4E0C5FC2，Warrington） | 2026-12-02（Workable published_on） | -19 | 273 | 639 |
| Sonalake Senior DevOps Engineer（E2AE784FD2；規則 K 三國居住門檻） | 2026-12-02（Workable v2 published） | -19 | 273 | 639 |
| Flywire Software Engineer II, Payment Platform（JR-1048，Valencia） | 2026-12-01（Workday cxs startDate） | -20 | 274 | 640 |
| Flywire Salesforce Dev Ops Engineer（JR-1038，Valencia） | 2026-12-01（Workday cxs startDate） | -20 | 274 | 640 |
| Monzo Senior／Staff Backend Engineer（8392368／8392560，Run 6 Top 10 #1；明寫可贊助） | 2026-11-25（Greenhouse first_published） | -26 | 280 | 646 |
| Kneat Software Developer - Fullstack（252，Limerick） | 2026-11-11（BambooHR datePosted） | -40 | 294 | 660 |
| Diodes Senior Infrastructure Engineer DBA（Greenock） | 2026-09-29（ADP postDate） | -83 | 337 | 703 |
| Allwyn Security Architect - 12m FTC（25BB75E20E，Warrington） | 2026-09-28（Workable published_on） | -84 | 338 | 704 |
| Diodes Manufacturing IT Engineer x3（Greenock） | 2026-09-24（ADP postDate） | -88 | 342 | 708 |
| Kneat Graduate Programme 2027 - IT（248；要求 2027-09 畢業，規則 3-3／B） | 2026-09-23（BambooHR datePosted） | -89 | 343 | 709 |
| Ministry Brands Software Engineer（R853，Galway） | 2026-08-19（Workday cxs startDate） | -124 | 378 | 744 |
| Astroscale Senior Computer Vision Engineer（689，Harwell） | 2026-08-11（BambooHR datePosted） | -132 | 386 | 752 |
| Ministry Brands Software Engineer（R841，Galway） | 2026-08-05（Workday cxs startDate） | -138 | 392 | 758 |
| easyJet SRE FinOps／IAM Platform Architect／IAM SWE（17483／17511／17496） | 刊登日未知（JS 渲染） | 未驗證 | 未驗證 | 未驗證 |
| Bright Ascension Solutions Engineer（Edinburgh／Dundee） | 刊登日未知（官方頁無日期） | 未驗證 | 未驗證 | 未驗證 |
| Scalable Solutions Head of Infra／C++ Backend／ServiceDesk（Remote／Tbilisi） | 刊登日未知（官方頁無日期） | 未驗證 | 未驗證 | 未驗證 |

**時程結論**：
- 所有現行職缺在 MSc 期間或畢業時都不會仍開放；Dennis 入學前在台灣，現在實際上沒有可立即入職的英國職缺。
- Kneat 的 `Kneat Graduate Programme 2027 - Information Technology`（248）明文要求 2027 年 9 月畢業，與 Dennis 2028-09 畢業不合（規則 3-3），且要求已有愛爾蘭工作權（規則 B／K）。
- 對 Dennis 有長期追蹤價值的英國持牌目標：Astroscale Ltd（本名在冊、非 SC 軟體職明文考慮 visa sponsorship）、Allwyn Entertainment Ltd（本名在冊、有 Security Architect 職能，惟現行皆為 FTC）、easyJet（條件式持牌、有 SRE FinOps 與 IAM 架構職能）、Open Cosmos（本名在冊、DataCosmos SRE 技術對口，須待 Graduate visa 具備當地工作權後重估）。
- 實際申請窗口：MSc 期間的 graduate 招募季（約 2027-09 至 2028-06，各公司日期未驗證），或 2028-09 畢業後走 Graduate visa。
- 歐洲職缺（Flywire Valencia、Kneat Limerick、Ministry Brands Galway、Scalable Solutions Tbilisi）若在 MSc 前申請，與 2027-09 入學衝突（規則 F）；其中僅 Scalable Solutions 明寫可全遠端（惟法人未驗證）。

---

## 四之三、新刊登目標職缺（Full-Stack、Backend、Cloud、DevOps、DevSecOps、Cybersecurity、太空科技／探索）

本節依 Dennis 常設需求（2026-12-02）整理本輪查核到的目標職缺，分為兩部分：**A. `roles14_verified` 專項核實清單**（9 筆確認開放、0 筆因 SC 排除、1 筆未檢查不列入主表）與 **B. 本輪 `verified14` 企業查核補充**（9 筆確認開放且無 SC／既有工作權限制）。合計 **18 筆確認開放目標職缺**；另將 **14 筆排除或未檢查職缺**（SC／clearance 排除 5 筆、既有工作權／不擔保排除 7 筆、JD 未檢查 2 筆）列於文末排除摘要，確保無遺漏、不混入可行動清單。

原則：只列有官方招聘頁或官方 ATS 公開端點證據者（聚合站不列）；需要 SC clearance 或明文要求既有工作權之職缺排除（規則 T）；簽證贊助僅引官方原文，未載一律標「**未知**」；台灣護照資格一律「**未驗證**」。本輪沒有聯絡任何公司。

### A. `roles14_verified` 專項核實清單（9 筆確認開放；核實日 2026-12-14）

| # | 公司 | 職缺名稱 | 地點 | 刊登日（官方） | 合作關係來源 | 申請連結 | 簽證贊助（官方原文與登記冊） | 可取得的公開 GitHub 連結 | 備註（語言／居住／層級） |
|---:|---|---|---|---|---|---|---|---|---|
| 1 | Monzo（Run 6 UK Top 10 #1） | Senior Backend Engineer | Cardiff, London or Remote (UK) | 2026-11-25（Greenhouse first_published，Taipei 18:51） | 未找到（本次僅查官方 ATS） | https://job-boards.greenhouse.io/monzo/jobs/8392368 | 官方原文：「We can help you relocate to the UK」與「We can sponsor visas.」；UK 登記冊命中 Monzo Bank Ltd（London，Worker A rating，Skilled Worker／GBM，3 列） | https://github.com/monzo（176 public repos） | 開放、無 SC；Go／後端與 Dennis 高度對口，但入學前在台灣，供時程追蹤 |
| 2 | Monzo（Run 6 UK Top 10 #1） | Staff Backend Engineer | London | 2026-11-25（Greenhouse first_published，Taipei 18:51） | 未找到（本次僅查官方 ATS） | https://job-boards.greenhouse.io/monzo/jobs/8392560 | 官方原文：「We can help you relocate to the UK」與「We can sponsor visas.」；UK 登記冊命中 Monzo Bank Ltd（Worker A rating） | https://github.com/monzo（176 public repos） | 開放、無 SC；Staff 層級高於 Dennis 目前年資 |
| 3 | Flywire（#28） | Senior Data SRE / Cloud Platform Engineer（JR-1039） | Valencia, Spain（Hybrid） | 2026-12-11（Workday cxs startDate；Scout 12-07 記 12-01） | 未找到 | https://flywire.wd108.myworkdayjobs.com/flywirecareers/job/Valencia-Spain/Senior-Data-Engineer-I_JR-1039 | **未知**（JD 無 visa／sponsorship／國際搬遷字句；西班牙職缺不適用 UK 登記冊，UK 登記冊僅有集團實體 Flywire Payments Limited） | 未找到（見第九節：`roles14` 記 404，`verified14` 記無官網驗證之 User） | 開放、無 SC；英語工作環境；技術棧與 Dennis 高度對口 |
| 4 | Flywire（#28） | IT Cloud Engineer II（JR-1055） | Valencia, Spain（Hybrid） | 2026-12-11（Workday cxs startDate；Scout 12-07 記 12-01） | 未找到 | https://flywire.wd108.myworkdayjobs.com/flywirecareers/job/Valencia-Spain/IT-Cloud-Engineer-II_JR-1055 | **未知**（JD 無 visa／sponsorship 字句；非 UK 職缺） | 未找到 | 開放、無 SC；官方要求「Proficiency in English, as it is our primary collaboration language」 |
| 5 | Flywire（#28） | Salesforce Dev Ops Engineer（JR-1038） | Valencia, Spain（Hybrid） | 2026-12-01（Workday cxs startDate） | 未找到 | https://flywire.wd108.myworkdayjobs.com/flywirecareers/job/Valencia-Spain/Salesforce-Dev-Ops-Engineer_JR-1038 | **未知**（JD 無 visa／sponsorship 字句；非 UK 職缺） | 未找到 | 開放、無 SC；職稱含 DevOps 但偏 Salesforce 生態 |
| 6 | Flywire（#28） | Software Engineer II, Payment Platform（JR-1048） | Valencia, Spain（Hybrid） | 2026-12-01（Workday cxs startDate） | 未找到 | https://flywire.wd108.myworkdayjobs.com/flywirecareers/job/Valencia-Spain/Software-Engineer-II--Payment-Platform_JR-1048 | **未知**（僅西班牙國內搬遷句：「Candidates elsewhere in Spain who are open to relocating to Valencia are also welcome to apply」，非國際簽證方案） | 未找到 | 開放、無 SC；要求 fluent English |
| 7 | Sonalake（#29） | Senior DevOps Engineer（E2AE784FD2） | Poznań, Poland（另列 Bratislava, Slovakia） | 2026-12-02（Workable v2 API published） | 未找到 | https://apply.workable.com/j/E2AE784FD2/apply | **未知**（JD 無 visa／sponsorship／搬遷句；非 UK 職缺，UK 登記冊無 Sonalake） | https://github.com/sonalake（24 public repos） | 開放、無 SC；**注意居住門檻**：官方明寫「Are based in Poland, Slovakia or Hungary」（規則 K 導致公司難度判高） |
| 8 | Scalable Solutions（#34） | Head Of Infrastructure | Remote / Tbilisi, Georgia | 刊登日未知（2026-12-14 官方頁在線） | 未找到（官網首頁列 Our partners 但未逐一核對） | https://scalablesolutions.io/careers/vacancy/head-of-infrastructure | **未知**（JD 無 visa／工作許可保證；官方福利寫「Relocation support - we assist with your move to Tbilisi if you decide to relocate」［原文破折號改連字號］＋可全遠端；非 UK 職缺） | https://github.com/scalable-solutions（1 public repo） | 開放、無 SC；Lead 層級（7+ 年、約 40 人部門），遠高於 Dennis 年資；法人未驗證 |
| 9 | Scalable Solutions（#34） | C++ developer (Backend team) | Remote | 刊登日未知（2026-12-14 官方頁在線） | 未找到 | https://scalablesolutions.io/careers/vacancy/c-plus-plus-developer | **未知**（JD 無 visa／工作許可句；同上含 Tbilisi 搬遷協助與全遠端；非 UK 職缺） | https://github.com/scalable-solutions（1 public repo） | 開放、無 SC；Middle 級，核心為 C++17（Go／Python 僅加分）；法人未驗證 |

### B. 本輪 `verified14` 企業查核補充之新刊登／刊登日未知且在線目標職缺（9 筆確認開放，無 SC）

| # | 公司 | 職缺名稱 | 地點 | 刊登日（官方） | 合作關係來源 | 申請連結 | 簽證贊助（官方原文與登記冊） | 可取得的公開 GitHub 連結 | 備註 |
|---:|---|---|---|---|---|---|---|---|---|
| 10 | Astroscale Ltd（#17） | Flight Software Verification & Validation (V&V) Engineer（759） | Oxfordshire UK（Harwell） | 2026-12-10（BambooHR datePosted） | 未找到 | https://astroscale.bamboohr.com/careers/759 | 官方福利原文：「Relocation allowance  Visa sponsorship for employees considered」；UK 登記冊命中 Astroscale Ltd（Didcot，Worker A rating，Skilled Worker／GBM，2 列） | 未找到（github.com/astroscale 0 public repos 且無官網驗證） | 開放、無 SC；太空飛控軟體 V&V，非純雲端／資安平台 |
| 11 | Astroscale Ltd（#17） | Senior Flight Software Engineer (Embedded Software)（760） | Oxfordshire UK（Harwell） | 2026-12-10（BambooHR datePosted） | 未找到 | https://astroscale.bamboohr.com/careers/760 | **未知**（福利僅寫「Relocation allowance considered」，無 visa sponsorship 句；Astroscale Ltd 本名在冊 A rating） | 未找到 | 開放、無 SC；嵌入式飛控軟體 |
| 12 | Astroscale Ltd（#17） | Mission Operations Engineer（748） | Oxfordshire UK（Harwell） | 2026-12-03（BambooHR datePosted） | 未找到 | https://astroscale.bamboohr.com/careers/748 | **未知**（無 visa／relocation 句；Astroscale Ltd 本名在冊 A rating） | 未找到 | 開放、無 SC（對照同部門 Senior 690 需 SC 已排除） |
| 13 | Astroscale Ltd（#17） | Governance Risk and Compliance Manager（754） | Oxfordshire UK（Harwell） | 2026-12-08（BambooHR datePosted） | 未找到 | https://astroscale.bamboohr.com/careers/754 | **未知**（福利僅寫「Relocation allowance considered」；Astroscale Ltd 本名在冊 A rating） | 未找到 | 開放、無 SC；IT & Cyber (UK) 部門，偏合規管理職 |
| 14 | Allwyn Entertainment Ltd（#22） | Associate Security Architect - 9 Months FTC（8F4E0C5FC2） | Warrington, England（非 Watford 總部） | 2026-12-02（Workable published_on） | 官網頁尾稱依 Gambling Commission 牌照營運 National Lottery（非 UofG／ScotlandIS 類） | https://apply.workable.com/j/8F4E0C5FC2/apply | **未知**（JD 無 visa／right to work 句；Allwyn Entertainment Ltd 本名在冊 A rating，但為 9 個月 FTC，Skilled Worker 適用性未驗證） | 未找到 | 開放、無 SC；Security & Enterprise Technology 部門 |
| 15 | easyJet PLC（#23） | Site Reliability Engineer - Fin Ops（17483） | Luton, UK（Hybrid） | 刊登日未知（JS 渲染未讀到；2026-12-14 在線） | 未找到 | https://easyjet.taleo.net/careersection/2/jobdetail.ftl?job=17483 | **未知**（JD 無 visa／right to work 句；登記冊僅有 EasyJet Airline Company Limited，條件式） | 未找到（github.com/Easyjet 身分未驗證） | 開放、無 SC；Enterprise AI／AI cost observability |
| 16 | easyJet PLC（#23） | Platform Architect - Identity & Access Management（17511） | Luton, UK | 刊登日未知（2026-12-14 在線） | 未找到 | https://easyjet.taleo.net/careersection/2/jobdetail.ftl?job=17511 | **未知**（JD 無 visa 句；條件式持牌） | 未找到 | 開放、無 SC；IAM／雲端資安架構 |
| 17 | easyJet PLC（#23） | Senior Software Engineer - Identity & Access Management（17496） | Barcelona, Spain | 刊登日未知（2026-12-14 在線） | 未找到 | https://easyjet.taleo.net/careersection/2/jobdetail.ftl?job=17496 | **未知**（西班牙分公司職缺，不適用 UK 登記冊） | 未找到 | 開放、無 SC；IAM 軟體工程 |
| 18 | Bright Ascension Ltd（#10） | Solutions Engineer | Edinburgh or Dundee（Hybrid） | 刊登日未知（2026-12-14 在線） | 未找到 | https://brightascension.com/job/solutions-engineer/ | **未知**（無 visa 句；未在 UK 贊助登記冊） | https://github.com/BrightAscension（0 public repos，blog 連官網） | 開放、無 SC；£60k-£70k，HELIX 太空軟體 pre-sales／solutions engineering，偏資深 |

### C. 排除與未檢查職缺摘要（14 筆，不列入上述主表）

| 排除類別 | 筆數 | 明細與排除理由 |
|---|---:|---|
| **SC／security clearance 排除（規則 T）** | 5 | **Astroscale Ltd（#17）**：`Senior Flight Dynamics Engineer (634)`、`Defence Flight Dynamics Engineer (680)`、`Communications Engineer (687)`、`Senior Mission Operations Engineer (690)` 4 筆明文要求 UK SC（634 雖同時寫 visa sponsorship considered，屬官方內部矛盾，仍以 SC 排除）；`IT Security Architect (752, 2026-12-08)` 寫「Eligibility for the security clearance required by the work assigned to the role」，未明等級，保守排除。 |
| **既有工作權／不擔保排除（規則 T）** | 7 | **Astroscale Ltd（#17）**：`Flight Dynamics Engineer (728)` SC 為 desirable 且明寫「All applicants must have an independent right to work in the UK (without sponsorship) at the time of application」。**Open Cosmos（#16）**：2026-12-04／05 新刊登 6 筆（`Edge Computing Software Engineer, Earth Observation OC-0046`、`Site Reliability Engineer (DataCosmos) OC-0065`、`Applied AI Engineer: Space & EO OC-0041`、`Senior Flight Software Engineer OC-0163`、`Satellite Payload Processing Engineer OC-0033`、`Senior Flight Dynamics Engineer OC-0145`），其中前 4 筆官方明確要求「To apply, you must have the legal right to work in our/your chosen location」（後 2 筆同站點且屬衛星載荷／軌道力學，於第十節併同揭露）。 |
| **JD 無法讀取＝未檢查** | 2 | **Ministry Brands（#33）**：`Cloud Engineer`（URL slug `Cloud-Solutions-Architect_R655`，Galway）於 `roles14_verified` 檢查時 Workday 回 HTTP 429 標「未檢查」，且 `verified14` batch B 讀到之 6 筆 Galway 清單不含 R655（可能已下架，未驗證）。**Elekta（#24）**：`Lead Product Security Engineer (R2026-1766)`（Crawley／3 Locations，列表約 2026-12-12 刊登）Workday 詳細頁回 Cloudflare 驗證頁＝未檢查，無法確認是否含 SC 或簽證限制。 |

*(備註：早於 2026-11-23 刊登但仍開放之舊職缺，例如 Diodes 9 月刊登之 4 筆、Astroscale 689［8 月］、Allwyn 25BB75E20E［9 月］、Kneat 252［11-11］與 248［9 月］、Ministry Brands R853／R841／R883／R862，均記錄於第六節逐家說明與四之二時程表，不重複列於本節「新刊登」主表。)*

---

## 五、排除／存疑（規則 V；僅供參考評級，不進主表與 Top 10）

本輪排除 **1 列**（#9 Morgan Stanley Glasgow，核實判定「存疑」），依規則 V 不列入第四節主表與第七節 Top 10，僅於下表附參考評級：

| # | 組織 | 地區 | 核實狀態 | 參考適配／難度 | 排除理由（規則 V） |
|---:|---|---|---|:-:|---|
| 9 | Morgan Stanley（Glasgow，122 Waterloo St） | Glasgow, UK | 存疑 | 中／中（僅供參考） | 集團本身（CH Morgan Stanley UK Limited 04071123，London）營運中，但 Glasgow 122 Waterloo St 辦公室經 STV（2024-05-15）報導掛牌出售，2026-12-14 無任何官方頁可證實該址現況與 technology／cyber 職能；官方職缺頁為 JS 靜態空殼（未檢查）；UK 登記冊僅有 London 之 Morgan Stanley UK Limited（集團關聯，非 Glasgow 確認法人）。傳統投資銀行本業依規則 N 適配上限為中。 |

以下幾列雖有未驗證之處，但經查核皆有營運證據，**不觸發規則 V**，照常列入主表評級並於第八節揭露缺口：

| # | 組織 | 看起來的疑點 | 本報告判定 |
|---:|---|---|---|
| 34 | Scalable Solutions | 頁尾寫 Scalable Solutions Limited，CH 同名皆已解散，無街道地址／Maps 地點，喬治亞 NAPR 未檢查 | 官網、5 筆開放職缺頁與官方 GitHub 組織（blog 指向官網）皆運作中，核實判定為「已確認營運（以官網為證，法人未驗證）」，比照 Run 13 Appstellar／Avorix 照常評級（高／中），但法人未驗證阻止其進入歐洲 Top 10（第七、十節）。 |
| 15 | Innovec Limited | 關聯公司 Innovec East Limited（SC871097）CS overdue | 本體 Innovec Limited（SC385059）CH Active、accounts 與 CS 均正常，官網在線且有 The Herald 2026-11-05 報導；照常評級（低／高）。 |
| 2 | Why Settle Technology | CH 查無同名公司，僅同址見 Why Settle Holdings Ltd（SC705213） | Why Settle Holdings Ltd Active，官網 2026-12-08 仍有新文章且地址與 CH、Maps 一致；照常評級（低／高），法人關係列入第八節。 |
| 25 | Cumberland Building Society | 非 CH 公司，FCA Register（106074）本輪未開 | 互助社本就不在 CH，官網運作中且本名在 GOV.UK 贊助登記冊（A rating）；照常評級（低／中），FCA 查核列入第八節。 |

- 本輪 34 列全部與 `covered-clean.txt`（472 行，Run 1–13）比對，無重複品牌或法定名稱。
- Scout 已於本輪執行 Hamilton、Paisley、Dumfries & Galloway 的最後重試（皆有命中列）；Angus（Arbroath／Montrose／Forfar）與 Canterbury 無合適候選，依 brief 停止不再重試。

---

## 六、逐家說明（依排名）

### 1. Flywire（#28）｜Valencia, Spain（Hybrid）
- **適配／難度**：**高／中**（地區：EU）
- **適配理由**：跨國金融科技與支付平台（規則 R 視為軟體業）；官方 Workday 確認開放 Senior Data SRE / Cloud Platform Engineer、IT Cloud Engineer II、Software Engineer II (Payment Platform) 等 4 筆職缺，直接對應 Dennis 的雲端平台、SRE 與後端背景＝高。
- **難度理由**：非英國量表（Run 2）：確認開放英語工作之對口職缺，但 JD 無國際搬遷或簽證贊助文字（JR-1048 僅提西班牙國內搬遷），Hybrid 需在 Valencia，且 EU Blue Card 僅相關（規則 J）＝中。
- **贊助／搬遷**：不適用（西班牙職缺）；UK 登記冊有 Flywire Payments Limited（London，A rating，2 列），屬集團實體不適用於 Valencia 職缺；官方無國際搬遷／簽證字樣
- **現行職缺**：Senior Data SRE / Cloud Platform Engineer（JR-1039，2026-12-11）、IT Cloud Engineer II（JR-1055，2026-12-11）、Salesforce Dev Ops Engineer（JR-1038，2026-12-01）、Software Engineer II, Payment Platform（JR-1048，2026-12-01）
- **語言與護照**：官方要求 Proficiency in English／fluent English（主要協作語言）；西班牙語要求未寫；台灣護照資格未驗證
- **時程適配**：4 筆職缺均無截止日；若於 2027-09 入學前應徵會與 UofG MSc 衝突（規則 F）；距開學 254 天、距畢業 620 天
- **公司摘要**：全球支付平台之 Valencia 技術據點（Workday 2026-12-14 共 8 筆 Valencia 職缺）；西班牙法人名與 Registro Mercantil 未查。
- **缺口與註記**：
  - 西班牙 Registro Mercantil 未查，西班牙僱主法人名與 CIF 未驗證。
  - JR-1039／JR-1055 刊登日於 Scout（12-01）與 Verifier（12-11）不同（見第九節）。
  - GitHub 歸屬未驗證（roles14 記 404，verified14 記無官網驗證之 User，見第九節）；合作關係來源未找到。
- **來源**：verified14.json #28；roles14_verified.json #4–7；flywire.wd108.myworkdayjobs.com/flywirecareers；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 2. Kneat（#32）｜Limerick, Ireland
- **適配／難度**：**高／中**（地區：EU）
- **適配理由**：生命科學驗證 SaaS 產品公司（Kneat Gx，規則 3-6）；官方 BambooHR 確認開放 Software Developer - Fullstack（252），直接對口 Dennis 的全端與產品工程經驗＝高。
- **難度理由**：非英國量表（Run 2）：英語系環境＋開放 Fullstack SWE 職缺，但無官方搬遷或簽證贊助文字（Critical Skills Employment Permit 依規則 I 不算已證實路徑），且 2027 Graduate 職缺明寫「Must have the right to work in Ireland」＝中。
- **贊助／搬遷**：不適用（愛爾蘭職缺）；官方無搬遷／簽證字樣；Graduate 248 明寫「Must have the right to work in Ireland」；CSOL 適用性未驗證（規則 I）
- **現行職缺**：Software Developer - Fullstack（252，2026-11-11，無 visa／right-to-work 字句）；Kneat Graduate Programme 2027 - IT（248，2026-09-23，要求 2027-09 畢業且須具愛爾蘭工作權，不符 Dennis 時程與資格，規則 B／3-3）
- **語言與護照**：英語工作環境（Ireland）；台灣護照資格未驗證
- **時程適配**：Graduate 2027 要求 2027-09 畢業，與 Dennis 2028-09 畢業不合（規則 3-3）；Fullstack 252 無截止日，入學前應徵與 MSc 衝突（規則 F）
- **公司摘要**：Limerick 之生命科學合規驗證 SaaS 公司（BambooHR 2026-12-14 共 4 筆職缺，3 筆在 Limerick）；官方稱 Kneat Gx 有 17,000 users。
- **缺口與註記**：
  - 愛爾蘭 CRO 遭 Cloudflare 擋住＝登記處未檢查；kneat.com/legal 回 403，法定法人與 CRO 編號未驗證。
  - Maps 地址（Plassey Business Campus）與第三方提示（Castletroy Park）不一致，無官方頁可裁決。
  - github.com/kneat 有 0 public repos；合作關係來源未找到。
- **來源**：verified14.json #32；kneat.bamboohr.com/careers/list（248、252）

### 3. Ministry Brands（#33）｜Galway, Ireland（無 Maps 地點，以官網為據）
- **適配／難度**：**高／中**（地區：EU）
- **適配理由**：非營利／教會管理 SaaS 平台（Galway 歐洲 R&D Centre，規則 3-6）；官方 Workday 確認開放 2 筆 Software Engineer（R853、R841）及 2 筆 Senior／Sr .Net Developer（列表層級）＝高。
- **難度理由**：非英國量表（Run 2）：英語系環境＋確認開放 SWE 職缺，但已讀 JD 無搬遷或簽證贊助文字（Critical Skills 依規則 I 不算已證實路徑）＝中。
- **贊助／搬遷**：不適用（愛爾蘭職缺）；已讀 2 筆 SWE JD 無 visa／relocation 字句；CSOL 適用性未驗證（規則 I）
- **現行職缺**：Software Engineer（R853，2026-08-19）、Software Engineer（R841，2026-08-05）；列表層級另見 Senior Software Developer - eCommerce（R883，約 2026-11-21）與 Sr .Net Developer（R862，30+ 天前），詳細頁被 Cloudflare 擋；Scout 之 Cloud Engineer（R655）於 12-14 列表未見（見第九節）
- **語言與護照**：英語工作環境（Ireland）；台灣護照資格未驗證
- **時程適配**：R853／R841 已刊登逾 4 個月、無截止日；入學前應徵與 2027-09 MSc 衝突（規則 F）
- **公司摘要**：2023 年 5 月於 Galway 設立歐洲 R&D 中心，官網載明獲愛爾蘭政府與 IDA Ireland 支持；Workday 2026-12-14 列 6 筆 Galway 職缺。
- **缺口與註記**：
  - 愛爾蘭 CRO 遭 Cloudflare 擋住＝登記處未檢查，法人未驗證。
  - R883／R862 詳細頁被擋；Cloud Engineer（R655）於 roles14 檢查回 429、batch B 列表未見（可能已下架）。
  - github.com/MinistryBrands（4 repos）無官網連結，歸屬未驗證；無 Maps 地點（maps_ftid 空白）。
- **來源**：verified14.json #33；roles14_verified.json #3；ministrybrands.com/galway-ireland；ministrybrands.wd1.myworkdayjobs.com/Ministry_Brands

### 4. Scalable Solutions（#34）｜Tbilisi, Georgia／Remote（無 Maps 地點與街道地址）
- **適配／難度**：**高／中**（地區：EU）
- **適配理由**：雲端基礎設施與後端軟體公司；官方開放 Head Of Infrastructure（AWS／K8s／Terraform／ISO 27001／PCI DSS／MiCA）、C++ developer（Backend，Go／Python 加分）與 ServiceDesk Specialist（Junior+，對應 App Support 優先序）＝高。
- **難度理由**：非英國量表（Run 2）：有英語、全遠端與 Tbilisi 搬遷協助文字，但 (1) 無簽證／工作許可保證（喬治亞非 EU）；(2) 法人完全未驗證（CH 同名皆已解散、NAPR 未查）；(3) 雲端職為 Lead（40 人部門，遠超年資）且後端為 C++17＝中（不進歐洲 Top 10，見第七、十節）。
- **贊助／搬遷**：不適用（喬治亞／遠端，非 EU 無 Blue Card）；官方福利寫「Relocation support - we assist with your move to Tbilisi if you decide to relocate」（原文破折號改連字號）＋可全遠端，但無 visa／工作許可保證
- **現行職缺**：Head Of Infrastructure（Remote／Tbilisi，Lead，刊登日未知）、C++ developer（Remote，Backend Middle，刊登日未知）、ServiceDesk Specialist（Remote，Junior+ Customer Support，刊登日未知）
- **語言與護照**：英文（ServiceDesk 要求 B2-C1，C++ 要求可讀技術文件）；喬治亞語要求未寫；台灣護照資格未驗證
- **時程適配**：職缺無截止日；若 MSc 期間考慮遠端兼職須受限於學生簽證每週 <= 20 小時規定，且法人未驗證須審慎
- **公司摘要**：官網與 5 筆職缺運作中，頁尾寫 Scalable Solutions Limited（Terms 稱適用英格蘭與威爾斯法律），但 UK CH 同名實體全數已解散，實際註冊國與法人未驗證。
- **缺口與註記**：
  - 法定法人、註冊國、編號與街道地址完全未驗證；喬治亞 NAPR 未檢查；無 Maps 地點。
  - 三個職缺頁均無刊登日；官網首頁 Our partners 未逐一核對。
  - GitHub：https://github.com/scalable-solutions（1 public repo，blog 連官網）。
- **來源**：verified14.json #34；roles14_verified.json #9–10；scalablesolutions.io/careers/vacancies

### 5. Open Cosmos - Bep0 (Open Cosmos Limited)（#16）｜Didcot, UK（Harwell Campus, Unit 8 The Bep0 Building）
- **適配／難度**：**高／高**（地區：UK）
- **適配理由**：衛星任務與衛星資料雲端平台（DataCosmos，規則 N 科技／衛星有對口雲端軟體職＝高）；官方 Pinpoint 開放 Site Reliability Engineer (DataCosmos) 與 Edge Computing Software Engineer (EO)，直接對口 Dennis 雲端與 SRE 經驗＝高。
- **難度理由**：雖本名 Open Cosmos Limited 在 UK 登記冊（A rating，2 列），但 4 筆主要對口職（含 SRE DataCosmos、Edge Computing SWE）均明文要求「To apply, you must have the legal right to work in our/your chosen location」；依規則 T 不算對口現行職缺並觸發規則 E 第二句＝高（見第十節）。
- **贊助／搬遷**：本名在冊：Open Cosmos Limited（DIDCOT，Worker A rating，Skilled Worker 與 GBM，2 列）；惟 JD 明文要求申請時具當地 legal right to work，未見 visa sponsorship 字句
- **現行職缺**：Pinpoint 67 筆中 6 筆相關（2026-12-04／05）：OC-0046 Edge Computing SWE、OC-0065 SRE (DataCosmos)、OC-0041 Applied AI、OC-0163 Senior Flight SWE（以上 4 筆均要求 legal right to work，依規則 T 排除）、OC-0033 Satellite Payload Processing、OC-0145 Senior Flight Dynamics
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：6 筆均於 2026-12-04／05 刊登、無截止日；入學前在台灣不具 UK 工作權，待 Graduate visa 階段再重估
- **公司摘要**：Harwell Campus 衛星任務與 Earth Observation 平台商；CH OPEN COSMOS LTD. 09704443 Active（last accounts 2025-12-31，CS 2026-11-20）；官網首頁有 2026-11-23 ESA NanoMagSat 合作稿。
- **缺口與註記**：
  - Multiple Locations 職缺含 Harwell／Barcelona／Athens，實際簽約法人未獨一確定。
  - OC-0033／OC-0145 摘要未重複寫出是否含同一 right-to-work 句（見第九節）。
  - 若 Dennis 2028-09 畢業後取得 Graduate visa，屆時是否符合該句申請條件＝未驗證（見第七、十節）。
- **來源**：verified14.json #16；open-cosmos.pinpointhq.com/postings.json；CH 09704443；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 6. Sonalake (Sonalake Sp. z o.o.)（#29）｜Poznań, Poland（另列 Bratislava, Slovakia）
- **適配／難度**：**高／高**（地區：EU）
- **適配理由**：雲端／AWS／電信軟體工程公司；官方 Workable 確認開放 Senior DevOps Engineer（E2AE784FD2），直接對口 Dennis 的雲端與 DevOps 背景＝高。
- **難度理由**：規則 K：唯一對口職缺明文設下居住門檻「Are based in Poland, Slovakia or Hungary」，且完全沒有 relocation 或 visa sponsorship 字句＝高。
- **贊助／搬遷**：不適用（波蘭職缺）；官方 JD 無 visa／relocation 字句且要求居住於波蘭、斯洛伐克或匈牙利；EU Blue Card 僅相關（規則 J）
- **現行職缺**：Senior DevOps Engineer（E2AE784FD2，2026-12-02，Workable 開放，要求英語與三國居住門檻）
- **語言與護照**：官方要求英語書寫與口說（great communicator in English）；波蘭語要求未寫；台灣護照資格未驗證
- **時程適配**：2026-12-02 刊登、無截止日；受當地居住限制，台灣身分直接應徵不可行
- **公司摘要**：波蘭 KRS 官方 API 驗證 Active（KRS 0000285883，ul. Bolesława Krysiewicza 2, 61-825 Poznań，無清算紀錄）；另有 Dublin 與 Bratislava 據點。
- **缺口與註記**：
  - 官網 contact 頁郵遞區號 61-895 與 KRS／Maps 的 61-825 不同，以 KRS 為準。
  - 合作關係來源未找到；GitHub：https://github.com/sonalake（24 public repos）。
- **來源**：verified14.json #29；roles14_verified.json #8；apply.workable.com/j/E2AE784FD2；波蘭 KRS 0000285883

### 7. Astroscale Ltd（#17）｜Didcot, UK（Harwell Campus, Oxfordshire）
- **適配／難度**：**中／低**（地區：UK）
- **適配理由**：在軌服務與太空任務營運商（規則 N：航太／衛星依職缺判斷）；排除 4 筆 SC 與 1 筆未明 clearance（含 IT Security Architect 752）後，剩餘開放職缺為飛控嵌入式軟體 V&V（759／760）、Mission Ops（748）、GRC Manager（754，合規管理）與 CV（689），非 Dennis 核心之 Go／Next.js／雲端資安工程直接對口（規則 N／3-6）＝中。
- **難度理由**：本名 Astroscale Ltd 在 UK 登記冊（A rating，2 列，JD 明寫 Astroscale UK Harwell）＋開放之 Flight Software V&V（759）明文寫「Visa sponsorship for employees considered」且無 SC 要求＝低（有條件：僅限非 SC 職缺，同公司仍有 4 職需 SC、728 明文不擔保、752 需 clearance）。
- **贊助／搬遷**：本名在冊：Astroscale Ltd（Didcot, Oxfordshire，Worker A rating，Skilled Worker 與 GBM，2 列）；759 明文「Visa sponsorship for employees considered」；754／760 僅寫「Relocation allowance considered」；728 要求不需 sponsorship 之 right to work
- **現行職缺**：非 SC 開放 5 筆：Flight Software V&V Engineer（759，12-10）、Senior Flight Software Engineer Embedded（760，12-10）、Mission Operations Engineer（748，12-03）、GRC Manager（754，12-08）、Senior Computer Vision Engineer（689，08-11）；另 634／680／687／690（SC）、728（不擔保）、752（IT Security Architect，未明等級 clearance）均依規則 T 排除
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：4 筆新刊登於 2026-12-03 至 12-10、無截止日；入學前在台灣，列為長期追蹤之太空持牌雇主（若未來釋出無 SC 之雲端／資安工程職，適配可升至高）
- **公司摘要**：CH ASTROSCALE LTD 10689249 Active（Harwell Campus，last accounts 2026-04-30，CS 2026-03-20）；BambooHR 2026-12-14 共 59 筆職缺（23 筆在 Oxfordshire UK）。
- **缺口與註記**：
  - 同公司不同職缺簽證／SC 政策分歧大（634 甚至同時寫 SC 與 visa sponsorship considered，見第九節）。
  - github.com/astroscale 有 0 public repos 且無官網驗證，標未找到；合作關係來源未找到。
- **來源**：verified14.json #17；astroscale.bamboohr.com/careers/list（759、760、748、754、689）；CH 10689249；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 8. Allwyn Entertainment Ltd（#22）｜Watford, UK（目標職缺地點為 Warrington, England）
- **適配／難度**：**中／中**（地區：UK）
- **適配理由**：英國 National Lottery 營運商（博弈／彩券平台，本業非純軟體，規則 N 上限中）；Workable 開放 2 筆 Security Architect（9 個月／12 個月 FTC），屬資安架構方向＝中。
- **難度理由**：本名 Allwyn Entertainment Ltd 在 UK 登記冊（A rating，2 列），但 2 筆資安職缺皆為短期 FTC 約聘（Skilled Worker 適用性未驗證）、Workable JD 本身未載法人（規則 C）且無 sponsorship 字句＝中。
- **贊助／搬遷**：本名在冊：Allwyn Entertainment Ltd（Watford，Worker A rating，Skilled Worker 與 GBM，2 列）；JD 無 visa／right to work 字句；FTC 擔保可行性未驗證
- **現行職缺**：Associate Security Architect - 9 Months FTC（8F4E0C5FC2，Warrington，2026-12-02）、Security Architect - 12 month FTC（25BB75E20E，Warrington，2026-09-28）；均無 SC 字句
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：兩筆均為 FTC 且無截止日；入學前在台灣不可行動，供觀察其 Security & Enterprise Technology 團隊常設缺
- **公司摘要**：CH ALLWYN ENTERTAINMENT LTD 13157556 Active（37-39 Clarendon Road, Watford，last accounts 2025-12-31，SIC 64209）；Workable 2026-12-14 共 21 筆職缺。
- **缺口與註記**：
  - 兩筆目標職缺皆在 Warrington，非 Maps 之 Watford 總部。
  - GitHub 未找到；合作關係僅見頁尾 Gambling Commission 牌照說明。
- **來源**：verified14.json #22；apply.workable.com/api/v1/widget/accounts/allwynuk；CH 13157556；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 9. easyJet PLC（#23）｜Luton, UK（Hangar 89, London Luton Airport；另有 Barcelona 職缺）
- **適配／難度**：**中／中**（地區：UK）
- **適配理由**：航空公司（本業為航空運輸非軟體，規則 N 適配上限中）；官方 Taleo 開放 Site Reliability Engineer - Fin Ops（Luton）與 Platform Architect - IAM（Luton），屬雲端／資安架構方向＝中。
- **難度理由**：登記冊僅有 EasyJet Airline Company Limited（Luton，A rating，2 列），無 EasyJet PLC，且 Taleo JD 未載招聘法人，屬條件式持牌（規則 C 阻止評低）＝中。
- **贊助／搬遷**：條件式：EasyJet Airline Company Limited（Luton，Worker A rating，Skilled Worker 與 GBM，2 列），未計入 sponsor_hit；已讀 4 筆 JD 均無 visa／SC 字句
- **現行職缺**：Site Reliability Engineer - Fin Ops（17483，Luton）、Platform Architect - IAM（17511，Luton）、Senior Software Engineer - IAM（17496，Barcelona）、Lead Data Engineer（17517，Luton，高於 junior）；刊登日均 JS 渲染未讀到；另 7／23 筆 IT 職缺未取得（未檢查）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：刊登日與截止日皆未讀到；Luton 據點有 SRE／IAM 職能，待畢業後追蹤
- **公司摘要**：CH EASYJET PLC 03959649 與 EASYJET AIRLINE COMPANY LIMITED 03034606 均 Active（Hangar 89, Luton，last accounts 2025-09-30）。
- **缺口與註記**：
  - Taleo IT 分類 23 筆僅取得 16 筆，餘 7 筆未檢查；各職缺刊登日／截止日未讀到。
  - github.com/Easyjet（1 repo）無官網連結，歸屬未驗證；合作關係來源未找到。
- **來源**：verified14.json #23；easyjet.taleo.net（17483、17511、17496、17517）；CH 03959649／03034606；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 10. Elekta（#24）｜Crawley, UK（Cornerstone, London Road）
- **適配／難度**：**中／中**（地區：UK）
- **適配理由**：放射治療醫材與醫療軟體商（醫材製造本業非純軟體，規則 N 適配上限中）；Workday 列表見 Lead Product Security Engineer（R2026-1766），屬產品資安方向但層級為 Lead 且 JD 未讀＝中。
- **難度理由**：登記冊有 Elekta Limited（Crawley，A rating，2 列），但 Workday 詳細頁被 Cloudflare 擋住，招聘法人、SC 與簽證字句皆未檢查（規則 C＋規則 3-1）＝中。
- **贊助／搬遷**：條件式：Elekta Limited（Crawley，Worker A rating，Skilled Worker 與 GBM，2 列），未計入 sponsor_hit；JD 未讀，簽證贊助＝未知
- **現行職缺**：列表層級見 Lead Product Security Engineer（R2026-1766，Crawley／3 Locations，約 2026-12-12 刊登，詳細頁 Cloudflare 擋住＝未檢查）；Workday 75 筆僅讀到 40 筆，餘 35 筆未檢查
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：R2026-1766 為 Lead 層級且 JD 未讀，無截止日；入學前在台灣不具可行動性
- **公司摘要**：CH ELEKTA LIMITED 03244454 Active（Crawley，last accounts 2025-04-30，CS 2026-09-02，SIC 32500）。
- **缺口與註記**：
  - Workday 僅取得 40／75 筆且全部詳細頁回 Cloudflare 驗證頁＝未檢查（建議 Run 15 補查）。
  - github.com/Elekta 有 0 public repos；合作關係來源未找到。
- **來源**：verified14.json #24；elekta.wd3.myworkdayjobs.com/Elekta_Careers；CH 03244454；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 11. Diodes Semiconductors Greenock（#5）｜Greenock, UK（Larkfield Industrial Estate）
- **適配／難度**：**中／中**（地區：UK）
- **適配理由**：半導體製造 IT（MES／自動化軟體，規則 N 科技／半導體依職缺判斷）；官方 ADP 開放 Oracle EBS & PostgreSQL DBA 與 3 筆 Manufacturing IT Engineer（C#／Python／TCL/TK、24x7 產線到場），偏向製造業 IT／DBA 而非雲端資安平台＝中。
- **難度理由**：登記冊有 Diodes Semiconductor GB Ltd（Greenock，單數無 s，A rating，1 列），但 CH 最接近者為複數 Diodes Semiconductors GB Limited（11620024，Oldham），且 ADP JD 未載招聘法人，屬條件式持牌（規則 C）＝中。
- **贊助／搬遷**：條件式：Diodes Semiconductor GB Ltd（Greenock，Worker A rating，Skilled Worker，1 列）＋集團關聯 Diodes Zetex Semiconductors Ltd（Oldham，1 列），均未計入 sponsor_hit；4 筆對口 JD 無 visa 字句（僅非對口 Design Engineer 寫可提供 relocation & sponsorship）
- **現行職缺**：Senior Infrastructure Engineer（Oracle EBS & PostgreSQL DBA，2026-09-29）＋Manufacturing IT Engineer x3（2026-09-24，24x7 全職到場）；全部無 SC 字句
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：4 筆職缺均刊登於 2026 年 9 月、無截止日；距離開學 254 天，且全職到場 Greenock
- **公司摘要**：Diodes Incorporated 集團 Greenock 晶圓廠與 MAKE IT 開發中心；ADP 2026-12-14 共 22 筆職缺（21 筆在 Greenock）。
- **缺口與註記**：
  - www.diodes.com 回 403，改由 careers.diodes.com 與 ADP 公開 JSON 讀取；未取得單一職缺 deep link。
  - 登記冊單數名（Greenock）與 CH 複數名（Oldham）是否為同一實體未驗證。
- **來源**：verified14.json #5；careers.diodes.com；ADP WorkforceNow 公開 JSON；CH 11620024；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 12. BiP Solutions Limited（#3）｜Glasgow, UK（Medius, 60 Pacific Quay）
- **適配／難度**：**中／中**（地區：UK）
- **適配理由**：公部門採購情報與 govtech SaaS 平台；但官方職缺頁僅見 Marketing Manager 與 Event Coordinator，無已核實之工程職稱證據（規則 3-6）＝中。
- **難度理由**：本名 BiP Solutions Limited 在 UK 登記冊（Glasgow，A rating，1 列），惟目前缺乏對口技術職缺＝中。
- **贊助／搬遷**：本名在冊：BiP Solutions Limited（Glasgow，Worker A rating，Skilled Worker，1 列）；官方職缺頁無 sponsorship 字句
- **現行職缺**：官方 job-vacancies 頁（2026-12-14）僅 2 筆非技術職（Marketing Manager 12m FTC、Event Coordinator）；0 筆工程職缺
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：目前無對口職缺；地處 Glasgow 且本名持牌，適合 2027-09 入學後持續關注
- **公司摘要**：CH SC086146 Active（last accounts 2025-04-30，CS 2026-02-11），位於 Glasgow Pacific Quay，鄰近 UofG。
- **缺口與註記**：
  - 目前無 platform／backend／cloud／security 職缺；BiP One 為員工計畫而非 graduate 招聘。
- **來源**：verified14.json #3；CH SC086146；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 13. Insights Learning & Development Limited（#12）｜Dundee, UK（Terra Nova, 3 Explorer Road）
- **適配／難度**：**中／中**（地區：UK）
- **適配理由**：人才發展與 Edtech SaaS 平台；但 SmartRecruiters 現行 0 筆職缺，缺乏工程職稱證據（規則 3-6）＝中。
- **難度理由**：本名 Insights Learning & Development Limited 在 UK 登記冊（Dundee，A rating，1 列），但目前無開放職缺＝中。
- **贊助／搬遷**：本名在冊：Insights Learning & Development Limited（Dundee，Worker A rating，Skilled Worker，1 列）；無現行職缺可查 sponsorship 字句
- **現行職缺**：SmartRecruiters API（2026-12-14）totalFound = 0，頁面明寫「No job postings are currently available.」；Graduate／Summer Internships 子頁當日亦無職缺
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：當日無職缺；具 Graduate／Summer Internships 子頁且本名持牌，2027–28 學年可重訪
- **公司摘要**：CH SC107074 Active（last accounts 2025-03-31，CS 2026-03-20）；官網頁尾另列 The Insights Group Limited（SC166543 Active）。
- **缺口與註記**：
  - SC107074 與 SC166543 之集團關係未驗證；2026-12-14 當日無公開職缺（僅為當日快照）。
- **來源**：verified14.json #12；SmartRecruiters 公開 API；CH SC107074；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 14. CelestiaUK (Celestia Technologies Group (UK) Limited)（#11）｜Edinburgh, UK（官網另列 Lisbon, PT）
- **適配／難度**：**中／中**（地區：UK）
- **適配理由**：衛星地面段技術（ground stations、M&C、baseband，規則 N：太空硬體／射頻／地面段，且無 UK 軟體職缺）＝中。
- **難度理由**：登記冊有 Celestia Technologies Group - UK Ltd（Edinburgh，連字號，A rating，1 列），與 CH 10756220（括號、Wingrave 註冊地）是否同一法人未驗證（條件式，規則 C），且集團 5 筆現行職缺皆不在 UK＝中。
- **贊助／搬遷**：條件式：Celestia Technologies Group - UK Ltd（Edinburgh，Worker A rating，Skilled Worker，1 列），未計入 sponsor_hit；集團職缺無 visa 字句
- **現行職缺**：0 筆 UK 職缺（集團 celestia-tech.com/careers 2026-12-14 列 5 筆，位於 NL／Spain／Belgium，含 Santander 之 Frontend & Backend Developer for IoT）
- **語言與護照**：集團 JD 僅見 B2 英語要求；台灣護照資格未驗證
- **時程適配**：目前無 UK 職缺；待 2027–28 追蹤是否釋出 Edinburgh 地面段軟體職
- **公司摘要**：CH 10756220 Active（last accounts 2025-12-31，CS 2026-05-04）；集團服務 space、communications 與 defence。
- **缺口與註記**：
  - CH 註冊地（Wingrave）與登記冊（Edinburgh）不一致，法人對應未驗證。
  - Maps 備選 listing「Celestia UK (Scotland)」未採用且未驗證。
- **來源**：verified14.json #11；celestia-uk.com/careers；celestia-tech.com/careers；CH 10756220；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 15. Airbus Defence and Space（#19）｜Stevenage, UK（Gunnels Wood Road）
- **適配／難度**：**中／中**（地區：UK）
- **適配理由**：大型航太、衛星與國防工程企業（規則 N）；Workday 遭 Cloudflare 阻擋＝職缺未檢查（規則 3-1），無已核實之 Stevenage 雲端／資安軟體職稱證據＝中。
- **難度理由**：登記冊有 Airbus Defence and Space Limited（Portsmouth，A rating，4 列），但與 Stevenage 城市不同且 JD 未讀（條件式，規則 C）；因未讀到官方 SC 原文，依規則 3-1 不臆測套用規則 T＝中（見第十節）。
- **贊助／搬遷**：條件式：Airbus Defence and Space Limited（Portsmouth，Worker／Temp A rating，Skilled Worker 與 GBM 共 4 列），未計入 sponsor_hit；簽證贊助＝未知
- **現行職缺**：未檢查（官方 Workday ag.wd3.myworkdayjobs.com/Airbus 對 cxs 回 Cloudflare 驗證頁，不得寫沒有職缺或不需要 SC）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：職缺未檢查；國防航太站點實務上常含 SC 門檻，須待補查官方 JD 後再判斷
- **公司摘要**：CH AIRBUS DEFENCE AND SPACE LIMITED 02449259 Active（Stevenage，last accounts 2025-12-31，SIC 30300）；另見 2026-03 設立之 AIRBUS DEFENCE LIMITED 17102884（Newport）。
- **缺口與註記**：
  - Workday 遭 Cloudflare 驗證頁阻擋＝職缺與 SC 要求皆未檢查（建議 Run 15 補查）。
  - github.com/airbus（15 repos）為集團帳號，非 Defence and Space 專屬；合作關係來源未找到。
- **來源**：verified14.json #19；airbus.com/en/careers；CH 02449259；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 16. Bright Ascension Ltd（#10）｜Dundee／Edinburgh, UK（Hybrid）
- **適配／難度**：**中／中**（地區：UK）
- **適配理由**：太空飛控與地面段軟體產品商（HELIX）；但官方唯一開放職缺為 pre-sales／Solutions Engineer（需 spacecraft software／C／Java／Python／Linux，偏資深售前解決方案而非雲端／資安工程，規則 3-6／N）＝中。
- **難度理由**：未在 UK 贊助登記冊，但有官方招聘頁與確認開放職缺（「有招聘管道但無贊助＝中」）＝中。
- **贊助／搬遷**：未在 UK 贊助登記冊；官方 JD 無 visa／sponsorship／SC 字句
- **現行職缺**：Solutions Engineer（Edinburgh or Dundee Hybrid，£60k-£70k，刊登日未知，偏資深 pre-sales／solutions engineering）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：刊登日與截止日未知；未持牌且屬資深售前，不作為首要贊助目標
- **公司摘要**：CH Bright Ascension Limited SC407753 Active（last accounts 2025-12-31，CS 2026-08-11）；GitHub 帳號 https://github.com/BrightAscension（0 public repos，blog 連官網）。
- **缺口與註記**：
  - 唯一開放職缺無刊登日；未持牌，Graduate visa 期間可作為蘇格蘭太空軟體歷練，但續簽 Skilled Worker 須公司申請執照。
- **來源**：verified14.json #10；brightascension.com/job/solutions-engineer/；CH SC407753；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 17. EPAM Málaga（#27）｜Málaga, Spain
- **適配／難度**：**中／中**（地區：EU）
- **適配理由**：全球軟體工程顧問服務商（西班牙團隊逾 1,450 人）；但 Málaga 職缺清單因 JS 篩選無法讀取＝未檢查，依規則 3-6 顧問業缺乏當地工程職缺 JD 證據判中。
- **難度理由**：非英國量表（Run 2）：官方有一般搬遷物流頁（機票、臨時住宿、行政協助），但 2026-12-14 實測無 visa sponsorship 文字（Scout 12-07 引用的領事館／文件句已不存在），且 Málaga 職缺與語言皆未檢查＝中（不進歐洲 Top 10，規則 Q）。
- **贊助／搬遷**：不適用（西班牙職缺）；UK 登記冊 EPAM Systems Ltd（London）不適用；官方頁僅一般搬遷物流，無 visa／工作許可文字；EU Blue Card 僅相關（規則 J）
- **現行職缺**：未檢查（careers.epam.com 初始 10 筆為全球資料，Málaga 篩選為 JS／未公開 API）
- **語言與護照**：未驗證（官方頁未載語言要求）；台灣護照資格未驗證
- **時程適配**：職缺未檢查；若未來開放 Málaga 英文雲端／資安缺且確認搬遷方案，可再評估
- **公司摘要**：EPAM Systems 西班牙據點（2018 年設立，Málaga 辦公室＋全西班牙遠端）；集團 GitHub https://github.com/epam（590 public repos）。
- **缺口與註記**：
  - 西班牙 Registro Mercantil／BORME 未查，西班牙僱主法人與 CIF 未驗證。
  - Málaga 職缺清單與語言要求未檢查；www.epam.com 直連 curl 回 403，改用 webFetch 讀取。
- **來源**：verified14.json #27；epam.com/careers/epam-without-borders/spain；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 18. ING Hubs Poland（#30）｜Katowice, Poland（ul. Zabrska 19）
- **適配／難度**：**中／中**（地區：EU）
- **適配理由**：ING 銀行全球技術能力中心（傳統銀行集團技術中心，規則 N 適配上限中；職缺清單未檢查）＝中。
- **難度理由**：非英國量表（Run 2）：KRS 已確認營運，但官方 /careers 為 Angular SPA 空殼＝職缺未檢查（規則 3-1），語言與搬遷資訊均未驗證＝中。
- **贊助／搬遷**：不適用（波蘭職缺）；搬遷／簽證文字未找到；EU Blue Card 僅相關（規則 J）
- **現行職缺**：未檢查（inghubspoland.com/careers 回 Angular SPA 空殼，不得寫沒有職缺）
- **語言與護照**：未驗證；台灣護照資格未驗證
- **時程適配**：職缺未檢查；待補查實際開放職缺與語言要求
- **公司摘要**：波蘭 KRS 官方 API 驗證 Active（KRS 0000702305，ING Hubs B.V. 波蘭分支，無清算紀錄）。
- **缺口與註記**：
  - 官方招聘系統為 JS SPA＝職缺與語言未檢查；合作關係來源與 GitHub 未找到。
- **來源**：verified14.json #30；波蘭 KRS 0000702305

### 19. TomTom Polska (TomTom Polska Sp. z o.o.)（#31）｜Łódź, Poland（ul. Jana Kilińskiego 66）
- **適配／難度**：**中／中**（地區：EU）
- **適配理由**：地圖、車用與移動軟體公司（集團 GitHub https://github.com/tomtom-international 有 98 public repos）；但 Łódź 職缺清單遭 Workday 429 阻擋＝未檢查，無當地工程職稱證據（規則 3-6）＝中。
- **難度理由**：非英國量表（Run 2）：KRS 已確認營運，職缺清單未檢查（規則 3-1），語言與搬遷資訊均未驗證＝中。
- **贊助／搬遷**：不適用（波蘭職缺）；UK 登記冊 TomTom Software Limited（London）不適用；搬遷／簽證文字未找到；EU Blue Card 僅相關（規則 J）
- **現行職缺**：未檢查（tomtom.com/careers/jobs/ 為 JS，Workday cxs 回 429 Cloudflare 驗證）
- **語言與護照**：未驗證；台灣護照資格未驗證
- **時程適配**：職缺未檢查；待補查 Łódź 工程職缺與英語／搬遷條件
- **公司摘要**：波蘭 KRS 官方 API 驗證 Active（KRS 0000032325，註冊 2001-08-06，ul. Jana Kilińskiego 66, Łódź，無清算紀錄）。
- **缺口與註記**：
  - Workday 429 阻擋＝職缺與語言未檢查；合作關係來源未找到。
- **來源**：verified14.json #31；tomtom.com/careers；波蘭 KRS 0000032325；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 20. ExaDev (ExaDev Ltd.)（#26）｜Gaerwen, Anglesey, UK（M-SParc；另有 Lancaster，Remote-first）
- **適配／難度**：**中／高**（地區：UK）
- **適配理由**：工程師主導之軟體創業工作室（GitHub https://github.com/ExaDev 有 117 public repos，涵蓋 Junior 至 Lead）；但未公開具體職缺與技術需求，且屬小型 studio＝中。
- **難度理由**：未在 UK 贊助登記冊，且官方 /careers 明寫「We don't advertise roles」（無公開職缺清單，僅接受主動來信）＝高。
- **贊助／搬遷**：未在 UK 贊助登記冊；官網無簽證／搬遷字句
- **現行職缺**：0 筆公開職缺（官方 /careers 明寫不公開刊登職缺，採對談＋付費試做日；本輪未聯絡）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：無公開職缺；未持牌，僅可於 Graduate visa 期間視為遠端小廠備案
- **公司摘要**：CH EXADEV LTD. 08681465 Active（M-SParc, Menai Science Park，last accounts 2025-09-30，SIC 62012）；位於威爾斯 M-SParc 科學園區。
- **缺口與註記**：
  - 無公開職缺與贊助執照；官網含寫給 AI agent 的玩笑字句（見第九節），已忽略。
- **來源**：verified14.json #26；exadev.io/careers；CH 08681465；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 21. DC Thomson (D.C. Thomson & Company Limited)（#13）｜Dundee, UK
- **適配／難度**：**低／中**（地區：UK）
- **適配理由**：媒體與數位出版業（本業非軟體，規則 N）；Workable 現行 3 筆職缺為 Head of Product、Product Platform Manager (Hubspot) 與 HGV Driver，無對口後端／雲端／資安工程職（規則 3-2／3-6：資料不足）＝低。
- **難度理由**：本名 DC Thomson & Co Ltd 在 UK 登記冊（Dundee，A rating，1 列），但缺乏對口技術職缺＝中。
- **贊助／搬遷**：本名在冊：DC Thomson & Co Ltd（Dundee，Worker A rating，Skilled Worker，1 列）；現行職缺未逐讀 visa 字句＝未知
- **現行職缺**：Workable 3 筆皆非目標工程職（Head of Product、Product Platform Manager Hubspot、HGV Driver）；0 筆對口職缺
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：無對口職缺；若未來釋出工程缺可再重估
- **公司摘要**：CH D.C. Thomson & Company Limited SC005830 Active（last accounts 2025-03-31，CS 2026-09-08）。
- **缺口與註記**：
  - 官網人物故事提及 IT Helpdesk／Principal Engineer，但不屬現行職缺證據。
- **來源**：verified14.json #13；apply.workable.com/api/v1/widget/accounts/dcthomson；CH SC005830；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 22. Cumberland Building Society（#25）｜Carlisle, UK（Cumberland House, Parkhouse）
- **適配／難度**：**低／中**（地區：UK）
- **適配理由**：建築互助社（傳統金融本業非軟體，規則 N）；官網雖提及 Technology and Transformation 部門（維運、資安），但職缺清單為 JS 載入＝未檢查，目前無已核實之 IT／工程職缺證據（規則 3-2：資料不足）＝低。
- **難度理由**：本名 The Cumberland Building Society 在 UK 登記冊（Carlisle，A rating，1 列），職缺清單未檢查（規則 3-1）＝中。
- **贊助／搬遷**：本名在冊：The Cumberland Building Society（Carlisle, Cumbria，Worker A rating，Skilled Worker，1 列）；簽證贊助＝未知
- **現行職缺**：未檢查（cumberland.current-vacancies.com 為 JS 載入，伺服器端 HTML 訊息不可作為無空缺證據）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：職缺未檢查；本名持牌，建議 Run 15 補查實際職缺清單
- **公司摘要**：官網載明受 PRA／FCA 監管（Register Number 106074），總部 Carlisle。
- **缺口與註記**：
  - 職缺清單 JS 載入＝未檢查；FCA Register（106074）本輪未開啟驗證；GitHub 與合作關係未找到。
- **來源**：verified14.json #25；cumberland.co.uk/careers；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 23. NHS Golden Jubilee (National Waiting Times Centre Board)（#7）｜Clydebank, UK（Glasgow 西側）
- **適配／難度**：**低／中**（地區：UK）
- **適配理由**：NHS Scotland 國家級醫院（公部門／醫療機構，規則 3-2）；現行 16 筆職缺全為臨床與行政職，無 eHealth／基礎設施／資安工程職缺證據（資料不足）＝低。
- **難度理由**：法定名 National Waiting Times Centre Board 在 UK 登記冊（Glasgow，A rating，1 列），但缺乏對口技術職缺＝中。
- **贊助／搬遷**：本名在冊：National Waiting Times Centre Board（Glasgow，Worker A rating，Skilled Worker，1 列）；無 IT 職缺可查 sponsorship 字句
- **現行職缺**：官方 current-jobs 頁（2026-12-14）16 筆全為臨床／行政職；0 筆 IT／eHealth 職缺
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：目前無 IT 職缺；本名持牌且鄰近 Glasgow，可列 NHS Scotland 觀察名單
- **公司摘要**：NHS Scotland 國家級 Board，位於 Clydebank（距 Glasgow 近），官方文件證實 National Waiting Times Centre Board 為法定名稱。
- **缺口與註記**：
  - NHS Scotland 全國系統 apply.jobs.scot.nhs.uk 未逐一檢查。
- **來源**：verified14.json #7；NHS Golden Jubilee 官方 current-jobs 頁與 Board PDF；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 24. University of the West of Scotland (Paisley Campus)（#8）｜Paisley, UK（High Street）
- **適配／難度**：**低／中**（地區：UK）
- **適配理由**：高等教育機構（規則 3-2）；官方 iTrent 招聘清單未能讀取＝未檢查，缺乏已核實之 IT／軟體工程職缺證據（資料不足）＝低。
- **難度理由**：本名 University of the West of Scotland 在 UK 登記冊（Paisley，A rating，Skilled Worker 與 Temp GAE 共 2 列），職缺清單未檢查（規則 3-1）＝中。
- **贊助／搬遷**：本名在冊：University of the West of Scotland（Paisley，Worker A rating Skilled Worker＋Temporary Worker A rating GAE，2 列）；簽證贊助＝未知
- **現行職缺**：未檢查（jobs.uws.ac.uk 為 iTrent JS／session POST，僅取得空殼；聚合站僅作提示不採計）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：職缺未檢查；本名持牌且位於 Paisley（Glasgow 周邊）
- **公司摘要**：OSCR 註冊慈善機構 SC002520，Paisley 最後重試之命中列。
- **缺口與註記**：
  - iTrent 招聘系統未讀取＝未檢查（建議 Run 15 若需補查可透過瀏覽器開表單）。
- **來源**：verified14.json #8；jobs.uws.ac.uk；OSCR SC002520；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 25. Asanti Data Centres (Asanti Datacentres Limited)（#1）｜Blantyre／Hamilton, UK（4 Lister Way, Hamilton International Technology Park）
- **適配／難度**：**低／高**（地區：UK）
- **適配理由**：機房託管／colocation 設施營運商（規則 N：僅設施業務且無軟體／雲端職缺證據）＝低。
- **難度理由**：未在 UK 贊助登記冊，且官網 /careers 回 404、無官方招聘頁＝高。
- **贊助／搬遷**：未在 UK 贊助登記冊；無招聘頁可查簽證文字
- **現行職缺**：官方招聘頁未找到（/careers 404，首頁無 jobs 連結；不等於無空缺）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：無招聘管道且未持牌，不建議投入時間
- **公司摘要**：CH SC418769 Active（last accounts 2025-12-31，CS 2026-11-15）；Hamilton 最後重試命中列，於 UK 設有 6 座機房。
- **缺口與註記**：
  - 官網無 careers 連結、sitemap 403；Farnborough 機房是否涉 List X／defence 未驗證。
- **來源**：verified14.json #1；CH SC418769；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 26. Why Settle Technology (登記主體推定 Why Settle Holdings Ltd)（#2）｜Hamilton, UK（125 Muir Street）
- **適配／難度**：**低／高**（地區：UK）
- **適配理由**：管理式 IT／MSP 服務商，無已核實之軟體／雲端／資安工程職缺證據＝低。
- **難度理由**：未在 UK 贊助登記冊，且官網 /careers 回 404、無招聘頁＝高。
- **贊助／搬遷**：未在 UK 贊助登記冊；無招聘頁可查簽證文字
- **現行職缺**：官方招聘頁未找到（/careers 404，導覽無 jobs 連結）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：無招聘管道且未持牌
- **公司摘要**：同址 CH 見 Why Settle Holdings Ltd（SC705213 Active，last accounts 2025-10-31）；官網 2026-12-08 仍有新文章；Hamilton 最後重試命中列。
- **缺口與註記**：
  - CH 查無「Why Settle Technology」同名公司，營運法人與 SC705213 關係未驗證。
- **來源**：verified14.json #2；whysettle.co.uk；CH SC705213；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 27. Gas Sensing Solutions Ltd（#4）｜Cumbernauld, UK（60-62 Grayshill Road）
- **適配／難度**：**低／高**（地區：UK）
- **適配理由**：感測器硬體與韌體製造商（規則 N：硬體／韌體且無雲端／後端／資安職缺證據）＝低。
- **難度理由**：未在 UK 贊助登記冊，且官網 /careers 與 /jobs 皆 404、無招聘頁＝高。
- **贊助／搬遷**：未在 UK 贊助登記冊；無招聘頁可查簽證文字
- **現行職缺**：官方招聘頁未找到（/careers、/jobs 皆 404）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：無招聘管道且未持牌
- **公司摘要**：CH SC284351 Active（last accounts 2025-05-31，CS 2026-05-05；CH 註冊地在 Edinburgh，營運地址在 Cumbernauld）。
- **缺口與註記**：
  - 無官方招聘頁；aerospace／medical 客戶是否涉及出口管制未驗證。
- **來源**：verified14.json #4；CH SC284351；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 28. Inverclyde Council（#6）｜Greenock, UK
- **適配／難度**：**低／高**（地區：UK）
- **適配理由**：蘇格蘭地方政府（規則 3-2）；myjobscotland 現行 34 筆職缺皆為教育／社福／行政，無 IT／工程職缺證據（資料不足）＝低。
- **難度理由**：未在 UK 贊助登記冊，且 34 筆職缺中無任何對口 IT 職缺＝高。
- **贊助／搬遷**：未在 UK 贊助登記冊；未逐一開非 IT 職缺 JD 查 visa 字句
- **現行職缺**：myjobscotland 34 筆皆非 IT／工程職（Performance and Information Officer 為績效行政職，未列入）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：無 IT 職缺且未持牌
- **公司摘要**：Greenock 地方議會；官網經 webFetch 可載入，myjobscotland 正常運作。
- **缺口與註記**：
  - curl 直連 inverclyde.gov.uk 失敗，改以 webFetch 與 myjobscotland 驗證；僅依標題／slug 篩選 34 筆。
- **來源**：verified14.json #6；inverclyde.gov.uk；myjobscotland；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 29. Bibliographic Data Services Limited（#14）｜Dumfries, UK（Annandale House, The Crichton）
- **適配／難度**：**低／高**（地區：UK）
- **適配理由**：圖書與出版元資料服務商，無雲端／後端／資安工程職缺證據＝低。
- **難度理由**：未在 UK 贊助登記冊，且官方 vacancies 頁明寫「There are currently no vacancies at BDS.」＝高。
- **贊助／搬遷**：未在 UK 贊助登記冊；無搬遷／簽證文字
- **現行職缺**：官方 vacancies 頁（2026-12-14）明寫目前無空缺（僅開放自行投遞 email，本輪未聯絡）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：目前無空缺且未持牌
- **公司摘要**：CH SC154602 Active（last accounts 2026-03-31，CS 2026-06-24）；Dumfries & Galloway 最後重試命中列。
- **缺口與註記**：
  - 聚合站提示非官方證據且與官網無空缺矛盾，未採用。
- **來源**：verified14.json #14；CH SC154602；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 30. Innovec Limited（#15）｜Dundee, UK（TC Group Bell Street 辦公室；總部 Dundonald）
- **適配／難度**：**低／高**（地區：UK）
- **適配理由**：管理式 IT 支援服務商（MSP，規則 N／適配量表管理式 IT＝低），且無工程職缺證據＝低。
- **難度理由**：未在 UK 贊助登記冊，且官方 Careers 頁僅留收履歷信箱、無職缺清單＝高。
- **贊助／搬遷**：未在 UK 贊助登記冊；無簽證文字
- **現行職缺**：官方 Careers 頁無公開職缺清單（僅寫寄 CV 至 recruitment@innovec.co.uk，本輪未聯絡）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：無公開職缺且未持牌
- **公司摘要**：CH SC385059 Active（last accounts 2025-12-31，CS 2026-09-06）；The Herald 2026-11-05 報導設 Dundee 據點。
- **缺口與註記**：
  - 關聯公司 Innovec East Limited（SC871097，SIC 64209，CS overdue）與 Dundee 營運關係未驗證。
- **來源**：verified14.json #15；CH SC385059；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 31. URA Thrusters (URA Thrusters Ltd)（#18）｜Westcott, UK（Building 9002 Westcott Venture Park, Aylesbury）
- **適配／難度**：**低／高**（地區：UK）
- **適配理由**：太空推進器硬體商（HET／ICE／MET／HYDRA，規則 N：航太硬體且無軟體／雲端職缺證據）＝低。
- **難度理由**：未在 UK 贊助登記冊，且官方 /career 頁僅有 CV 上傳表單、無公開職缺清單＝高。
- **贊助／搬遷**：未在 UK 贊助登記冊；無簽證／搬遷文字
- **現行職缺**：官方 /career 頁（2026-12-14）僅 CV 表單，無列出任何職缺（不得解讀為不招聘）
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：無公開職缺且未持牌
- **公司摘要**：CH 12355879 Active（last accounts 2024-12-31，下次截止 2026-12-31；SIC 71121）；營運規模未驗證。
- **缺口與註記**：
  - 無公開職缺可讀，SC／export control＝未驗證；github.com/urathrusters（0 repos）身分未驗證；合作關係來源未找到。
- **來源**：verified14.json #18；urathrusters.com/career；CH 12355879；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 32. Datum Datacentres (FRN1, Farnborough)（#20）｜Farnborough, UK（Cody Technology Park）
- **適配／難度**：**低／高**（地區：UK）
- **適配理由**：資料中心／colocation 設施商（規則 N：僅機房設施且無軟體／雲端職缺證據）＝低。
- **難度理由**：未在 UK 贊助登記冊，且官方 careers 頁明寫目前沒有任何空缺＝高。
- **贊助／搬遷**：未在 UK 贊助登記冊（名冊中之 Datum Engineering Services 非本公司）；無簽證文字
- **現行職缺**：官方 /about/careers/（2026-12-14）明寫「Whilst we don't currently have any vacancies available」
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：目前無空缺且未持牌
- **公司摘要**：CH DATUM DATACENTRES LIMITED 07954217 Active（last accounts 2025-12-31，CS 2026-05-22）；官網列 ISO 27001、PCI DSS、PASF 等認證。
- **缺口與註記**：
  - 第三方 Colo-X 稱其為 List X site，但官方安全／認證／航太頁均無 List X 或 SC 字句（標未驗證）。
  - Teledata-Datum merger 後法人結構未查；GitHub 與合作關係來源未找到。
- **來源**：verified14.json #20；datum.co.uk/about/careers/；CH 07954217；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

### 33. Kao Data (KLON-06)（#21）｜Slough, UK（672 Galvin Road, Slough Trading Estate；總部 Harlow／London）
- **適配／難度**：**低／高**（地區：UK）
- **適配理由**：資料中心／colocation 設施商（規則 N）；Workday 6 筆現行職缺全在 London Head Office（PMO、Design Manager、Commercial、Procurement），無軟體／雲端／資安工程職缺＝低。
- **難度理由**：未在 UK 贊助登記冊（名冊之 Kao (UK) Limited 為日本花王集團，非本公司），且無對口工程職缺＝高。
- **贊助／搬遷**：未在 UK 贊助登記冊；無簽證／搬遷字句
- **現行職缺**：Workday cxs（2026-12-14）6 筆全在 London Head Office 且皆非 IT／工程職；0 筆 Slough 或目標職缺
- **語言與護照**：英文（未找到非英語硬性要求）；台灣護照資格未驗證
- **時程適配**：無對口職缺且未持牌
- **公司摘要**：CH KAO DATA LIMITED 11756346 Active（Harlow，SIC 64209 控股，last accounts 2025-03-31）；KLON-06 為 Slough 20MW Tier 3 機房。
- **缺口與註記**：
  - Slough 站點實際營運法人未獨一確定；GitHub 與合作關係來源未找到。
- **來源**：verified14.json #21；kaodata.com/locations/slough；kaodata.wd107.myworkdayjobs.com/KAO-External-Recruiting；CH 11756346；GOV.UK Register of Licensed Sponsors 2026-12-04 & 2026-12-11（gen/regcheck.py）

---

## 七、跨輪比較：Run 1–Run 14

### 十四輪規模

| 輪次 | 名單（列） | 已評級 | 排除／存疑 | 代表 |
|---|---:|---:|---:|---|
| Run 1 | 30 | 21 | 9 | Bellrock、Texaport（高／中） |
| Run 2 | 38 | 35 | 3 | Spire、Clyde Space（高／中） |
| Run 3 | 40 | 33 | 7 | Scott Logic、Made Tech（高／中） |
| Run 4 | 39 | 36 | 3 | FanDuel（高／低） |
| Run 5 | 41 | 41 | 0 | Hadrian NL（高／低） |
| Run 6 | 38 | 33 | 5 | Monzo 等 5 家高／低 |
| Run 7 | 35 | 32 列／31 雇主 | 3 | Elliptic、Darktrace、Chainalysis（高／低） |
| Run 8 | 36 | 36 列／36 雇主 | 0 | ENSEK（高／低，有條件） |
| Run 9 | 32 | 29 列／29 雇主 | 3 | Aiimi、Bloomreach、ESET、Infobip（高／中） |
| Run 10 | 34 | 33 列／33 雇主（UoE 與 Run 8 重複） | 1 | Ripjar（高／低，有條件） |
| Run 11 | 32 | 32 列／32 雇主 | 0 | DataVita（高／中，未持牌）；Levi9、Hornbill、Vega IT（高／中） |
| Run 12 | 33 | 33 列／33 雇主 | 0 | Current Health、SSTL（高／低，有條件）；Hostinger（高／低） |
| Run 13 | 34 | 34 列／34 雇主 | 0 | Lead Forensics、CDL、Krisp（高／中）；Third Kind Games（中／低） |
| **Run 14** | **34** | **33 列／33 雇主** | **1（#9 Morgan Stanley Glasgow）** | **Flywire、Kneat、Ministry Brands、Scalable Solutions（高／中）；Astroscale（中／低）** |
| 合計 | 496 列 | 不跨輪加總去重 | 35 | 以列計，不是不重複雇主數 |

**英國難度「低」累計**：
- Run 4：FanDuel
- Run 6：五家（Monzo、GoCardless、Checkout.com、Starling Bank、Version 1）
- Run 7：三家（Elliptic、Darktrace、Chainalysis UK）
- Run 8：ENSEK（高／低）、OQC（中／低）
- Run 9：無
- Run 10：Ripjar（高／低，有條件）、Next（中／低，有條件）
- Run 11：無
- Run 12：Current Health、SSTL（皆 高／低，有條件）
- Run 13：Third Kind Games（中／低）
- **Run 14：Astroscale Ltd（中／低，有條件）**。本輪沒有新的英國 高／低。

### 更新後英國 Top 10（十四輪合併，英國且有贊助者）

方法：沿用 Run 2–13。適配優先，同級看贊助與確認開放的對口職缺；規則 W：本輪新的 高／低 排在前幾輪的 高／中 之前；同為 高／低 時依證據強度排序（明寫可擔保 > 有條件的低）；前幾輪條目之間的相對順序不變。

本輪**沒有新的英國 高／低**，所以 **UK Top 10 與 Run 13 完全相同**。

| 總排名 | 公司 | 輪次 | 適配／難度 | 理由 |
|---:|---|---|:-:|---|
| 1 | Monzo | Run 6 | 高／低 | 職缺明寫「We can sponsor visas」（Run 14 `roles14` 再次確認 2026-11-25 新刊登 Backend 職仍明寫可擔保） |
| 2 | FanDuel | Run 4 | 高／低 | 法人一致＋初階後端職，有條件 |
| 3 | GoCardless | Run 6 | 高／低 | SRE II，有條件 |
| 4 | Checkout.com | Run 6 | 高／低 | Cloud Security/SIEM/Golang，有條件 |
| 5 | Elliptic | Run 7 | 高／低 | Lead DevOps＋Senior SWE-Data，有條件 |
| 6 | Darktrace | Run 7 | 高／低 | Platform Engineer (Kubernetes)，有條件 |
| 7 | Chainalysis UK | Run 7 | 高／低 | Senior SWE (UK Remote)，有條件 |
| 8 | ENSEK | Run 8 | 高／低 | Senior Platform Engineer，Ensek Ltd 直接命中，有條件 |
| 9 | Ripjar | Run 10 | 高／低 | DevOps Engineer（Terraform/K8s/AWS/SIEM），Ripjar Ltd 直接命中，有條件 |
| 10 | Current Health | Run 12 | 高／低 | Software Engineer II（AWS、Python／TS），Current Health Limited 直接命中，有條件（JD 未點名法人） |

- **進出**：無。
- **登記冊健全性檢查**（2026-12-04 版與 2026-12-11 版雙重確認，`gen/regcheck.py`）：上表 10 家與前三候補（SSTL、Starling Bank、Version 1）的本名於兩版登記冊均仍在冊、全為 A rating（無 B rating）。除 Monzo 在 `roles14` 確認兩則新刊登 Backend 職外，其餘前輪條目之職缺維持原輪次快照，未重查。
- **候補（節錄）**：
  - 第一候補：**SSTL**（Run 12，高／低，有條件）。
  - 第二候補：**Starling Bank**（Run 6，高／低，Engine 法人未驗證，有條件）。
  - 第三候補：**Version 1**（Run 6，高／低，規則 S 封閉集合，有條件）。
  - 其後依序（高／中）：Texaport、Spire、Proofpoint、Bellrock、AAC Clyde Space、Skyscanner、Scott Logic、Waracle、Made Tech、Wise、Rapid7、Pulsion、Encompass、Revolut、Kainos、Datactics、Data Intellect、Copper、Crypto Facilities、Amazon Development Centre Scotland、Aiimi、Epos Now、Connexin、Lead Forensics（Run 13）。
  - 再其後（中／低）：OQC、Barclays、Next（Run 10）、Third Kind Games（Run 13）、**Astroscale Ltd（Run 14，中／低，有條件）**。
  - 再其後（中／中，本名在冊）：JPMorgan／Lloyds、Scottish Water、Met Office、Run 10 Pulsant 與大學列、Run 11（Siemens Energy、Rolls-Royce、Capgemini UK、Huawei R&D、Double Eleven、STAR-Dundee）、Run 12（Hello Games、YBS、Arnold Clark、Allstate NI、Speech Graphics、Space Intelligence、Smarter Grid、Unit4、Nationwide、Asset55）、Run 13（Essex County Council、PRA Group、Kwalee、Accu），**Run 14 新增（中／中，本名在冊）**接在最後：Allwyn Entertainment Ltd（兩筆 Security Architect FTC）、BiP Solutions Limited、Insights Learning & Development Limited。
  - **不列候補**：Open Cosmos（高／高，規則 T：4 筆主要對口職要求申請時具當地 legal right to work）；easyJet、Elekta、Diodes、CelestiaUK、Airbus D&S（中／中，條件式持牌，規則 C）；DC Thomson、Cumberland BS、NHS Golden Jubilee、UWS（低／中，無對口 IT 職證據）；Bright Ascension、ExaDev 及 9 家 低／高（未持牌）；Morgan Stanley Glasgow（規則 V 排除）。
- **敏感度**：
  - **Astroscale Ltd（Run 14）**：若將 Flight Software V&V（759，明寫考慮 visa sponsorship）與 IT & Cyber 部門視為高適配，本列會變成 高／低 並與 Current Health、SSTL 競爭第 10 名；但因其非 SC 職缺偏飛控嵌入式與 GRC 合規（且同公司 IT Security Architect 752 需 clearance、另有 4 職需 SC），本報告依規則 N／3-6 保守判 中／低。
  - **Open Cosmos（Run 14）**：若 Dennis 2028-09 畢業後取得 Graduate visa，其時即具備 18 個月 UK legal right to work；若 Open Cosmos 該句僅要求「入職時具工作權」而非「無須未來贊助」，則該公司可重新評估為 高／低（或 高／中）。但目前無法驗證其對 Graduate visa 續轉 Skilled Worker 的立場，依規則 T 維持 高／高。
  - SSTL、Current Health、Third Kind Games、Lead Forensics、CDL、DataVita 等前輪敏感度維持不變。

### 歐洲（非英國）Top 10（十四輪合併）

方法：規則 Q（第 1 點：列內法人在官方擔保名單，或職缺／招聘頁明文 relocation／immigration support；第 2 點：確認開放、層級接近 Dennis 年資的對口職缺；第 3 點：明文只需英語；第 4 點：技術棧直接度）。

本輪 8 家歐洲公司中，**沒有一家能擠下既有歐洲 Top 10**，所以 **Europe Top 10 與 Run 13 完全相同**。關鍵邊界說明：
- **Flywire（#28，高／中）**、**Kneat（#32，高／中）**、**Ministry Brands（#33，高／中）**：均無官方國際搬遷或簽證贊助文字（Flywire 僅西班牙國內搬遷；愛爾蘭 CSOL 依規則 I 不算已證實路徑），未達規則 Q 第 1 點。
- **EPAM Málaga（#27，中／中）**：2026-12-14 官方頁僅有搬遷物流／機票／臨時住宿文字，無 visa sponsorship 字樣（領事館協助句已消失），且 Málaga 職缺清單與語言要求均未檢查、法人未驗證、適配判中，不進 Top 10。
- **Scalable Solutions（#34，高／中）**：雖有官方搬遷協助句（「Relocation support - we assist with your move to Tbilisi if you decide to relocate」）與全遠端，但 (a) 無 visa sponsorship／工作許可保證；(b) 法人完全未驗證（頁尾同名於 UK CH 全數解散、喬治亞 NAPR 未檢查、無街道地址與 Maps 地點）；(c) 非 EU（喬治亞無 Blue Card）；(d) 三個職缺為 Lead Head of Infrastructure（遠超年資）、C++17 Backend（非核心技術棧）與 Customer Support ServiceDesk，均非層級相近之雲端／資安工程職（規則 Q 第 2 點偏弱）。因此不擠下已有 EU 法人驗證與搬遷支援的 Veriff（#10）或任何前 10 條目，列入候補並於第十節揭露。

| 排名 | 公司 | 輪次 | 地點 | 適配／難度 |
|---:|---|---|---|:-:|
| 1 | Hadrian Security | Run 5 | Amsterdam, NL | 高／低 |
| 2 | Picnic | Run 5 | Amsterdam, NL | 高／中 |
| 3 | bol | Run 5 | Utrecht, NL | 高／中 |
| 4 | ICEYE | Run 5 | Espoo, FI | 高／中 |
| 5 | Isar Aerospace | Run 5 | Ottobrunn, DE | 高／中 |
| 6 | Bolt | Run 4 | Tallinn, EE | 高／中 |
| 7 | Vinted | Run 4 | Vilnius, LT | 高／中 |
| 8 | Coolblue | Run 5 | Rotterdam, NL | 高／中 |
| 9 | Group-IB | Run 5 | Amsterdam, NL | 高／中 |
| 10 | Veriff | Run 4 | Tallinn, EE | 高／中 |

**候補**：
- **第一候補：Hostinger**（Run 12，Kaunas，高／低）：規則 Q 門檻未達（搬遷／簽證原文只在 C-level 職）。
- 現有（高／中）：Synerise、Kentico、Nord Security、Bitdefender、Tresorit、UiPath、Bloomreach SK、ESET、Infobip Zagreb、Endava Timișoara、OPSWAT Timișoara、Workable Athens、Levi9、Hornbill、Vega IT、ESTEN、Coinis、Elitnet、Krisp（Run 13），**接著插入 Run 14 的四家 高／中**：**Flywire Valencia**（有 4 筆確認開放且英語工作的 Cloud／SRE／Payment Platform 職，技術棧最直接）、**Kneat Limerick**（英語系、開放 Fullstack SWE）、**Ministry Brands Galway**（英語系、2 筆開放 SWE）、**Scalable Solutions Tbilisi**（有搬遷協助與全遠端，惟法人未驗證且工程職為 Lead／C++17），再接 SiteGround。
- 之後依序（中／中）：OpenText Cork 等前輪條目、Run 13 Avorix Tbilisi、Juice Rijeka，**Run 14 新增（中／中）**接在最後：EPAM Málaga、ING Hubs Poland Katowice、TomTom Polska Łódź。
- 再其後（中／高）：Printful 等前輪條目、Run 13 Silky Coders、Appstellar、Picsart。
- **不列候補**：Sonalake Poznań（高／高，規則 K：唯一對口職要求已居住於波蘭／斯洛伐克／匈牙利）。

### 與 Run 13 相比：本輪改變了什麼

- **新增專節**：依 Dennis 常設要求新增「第四之三節：新刊登目標職缺」，彙整 18 筆確認開放目標職缺（含 Monzo 2 筆新刊登可贊助職缺），並透明列出 14 筆 SC／既有工作權／未檢查排除清單。
- **英國 Top 10**：無異動；Astroscale Ltd（中／低）成為繼 Third Kind Games 後最新加入的 中／低 候補，並為太空領域首次出現「本名在冊＋非 SC 職缺明文考慮 visa sponsorship」案例。
- **歐洲 Top 10**：無異動（規則 Q）；愛爾蘭（Limerick／Galway）與西班牙（Valencia）首次補齊 3 家英語工作的高適配 SaaS／Fintech 候補（Flywire、Kneat、Ministry Brands），Scalable Solutions 補進 Tbilisi 遠端／搬遷參考樣本。
- **地理收尾**：Hamilton、Paisley、Dumfries & Galloway 的最後重試完成；Angus 與 Canterbury 正式標記停止。

---

## 八、未驗證／缺口（含 Run 15 建議補齊項目）

### 本輪未檢查與未驗證項目

1. **JS／Cloudflare／HTTP 429 阻擋而「未檢查」的官方職缺清單（10 家）**：
   - #8 University of the West of Scotland（iTrent 需 JS／session POST）、#9 Morgan Stanley Glasgow（JS 靜態空殼）、#15 Innovec（僅留收履歷信箱）、#19 Airbus Defence and Space（Workday Cloudflare 驗證頁，SC 與職缺皆未檢查）、#23 easyJet（Taleo IT 23 筆僅取得 16 筆，餘 7 筆未檢查，且刊登日 JS 渲染未讀到）、#24 Elekta（Workday 75 筆僅取 40 筆，詳細頁全部 Cloudflare 擋住）、#25 Cumberland Building Society（current-vacancies.com JS 載入）、#27 EPAM Málaga（Málaga 篩選 JS 未公開 API）、#30 ING Hubs Poland（Angular SPA 空殼）、#31 TomTom Polska（Workday 429 Cloudflare）。另 `roles14` 之 Ministry Brands R655（Workday 429）於 batch B 列表中不見，是否下架未驗證。
2. **歐洲國家登記處未檢查（5 家）**：
   - 西班牙 Registro Mercantil／BORME：#27 EPAM Málaga、#28 Flywire Valencia 未檢查（西班牙法定法人與 CIF 未驗證）。
   - 愛爾蘭 CRO：#32 Kneat、#33 Ministry Brands 遭 Cloudflare 擋住＝未檢查（法人名與 CRO 號未驗證）。
   - 喬治亞 NAPR：#34 Scalable Solutions 互動表單未查，且 UK CH 同名皆已解散，實際法人、註冊國與地址完全未驗證。
3. **英國法人／地址／監管未驗證**：
   - #2 Why Settle Technology（營運法人與 Why Settle Holdings Ltd 關係未驗證）、#5 Diodes（CH 複數 Semiconductors Oldham vs 登記冊單數 Semiconductor Greenock）、#11 CelestiaUK（CH 括號 Wingrave vs 登記冊連字號 Edinburgh）、#15 Innovec（Innovec East Ltd CS overdue 與 Dundee 營運關係）、#21 Kao Data（Slough 站點實際營運法人）、#25 Cumberland BS（FCA Register 106074 未開頁驗證）、#20 Datum（Teledata-Datum merger 後法人結構；第三方 List X 說法未獲官方頁證實）。
4. **合作關係來源普遍空白**：`roles14_verified` 10 筆與多數企業行本輪未專項搜尋 UofG／ScotlandIS／Space Scotland／Catapult／UKSA／CyberFirst 夥伴頁，多數標「未找到」（僅 Ministry Brands 官網提 IDA Ireland、ExaDev 位於 M-SParc、Allwyn 提 Gambling Commission 牌照）。
5. **非登入招聘平台與台灣護照資格**：LinkedIn／Indeed／Otta／Wellfound 全程未登入＝未檢查；全部 34 家公司對台灣護照的實際僱用與簽證核發資格＝未驗證。

### 給下一輪 Run 15 的建議補齊空白

1. **停止已達上限的低產出區**：Hamilton、Paisley、Dumfries & Galloway 已完成最後重試，Angus 與 Canterbury 已標 STOP，Run 15 不再重複投入。
2. **補查本輪高價值公司的缺口（若資源允許）**：
   - 以瀏覽器或官方公開介面重查 **#24 Elekta**（Lead Product Security Engineer R2026-1766 JD）、**#19 Airbus Stevenage**（確認是否全部需 SC）、**#25 Cumberland BS** 與 **#8 UWS** 的實際職缺清單。
   - 查核 **#27 EPAM Málaga**、**#28 Flywire**（西班牙 Registro Mercantil）、**#32 Kneat**、**#33 Ministry Brands**（愛爾蘭 CRO）與 **#34 Scalable Solutions**（喬治亞 NAPR）之法定法人，確認 Scalable Solutions 是否真實登記且非空殼。
   - 針對 UK Top 10 與本輪候選（如 Astroscale、Open Cosmos、Allwyn、easyJet）專項補查 **合作關係來源**（UofG 產業夥伴頁、ScotlandIS、Space Scotland、Harwell Space Cluster、CyberFirst）。
3. **英國新城市與產業輪替建議**：
   - 蘇格蘭與北英格蘭／威爾斯尚未覆蓋據點：Inverness／Highlands（非已覆蓋名單）、St Andrews／Fife、Swansea／Cardiff（非已覆蓋名單）、Exeter／Plymouth、Norwich／Ipswich、York／Hull、Preston／Lancaster（可串聯 ExaDev Lancaster 據點）、Bournemouth／Poole、Brighton／Hove。
   - 歐洲具明確 relocation／英文工程職之未覆蓋城市：荷蘭 Eindhoven／Delft／Groningen（可直接比對 IND 認可雇主名單，命中規則 Q 機率最高）、德國 Munich／Hamburg／Dresden（科技／雲端／資安）、愛爾蘭 Cork／Dublin 未覆蓋之純軟體／資安廠（專找有明文 relocation 或 Critical Skills 支援者）、北歐 Gothenburg／Malmö／Aarhus／Tampere。
   - 產業方向：維持高契合度核心（DevSecOps／Cloud Security SaaS、FinOps／Observability、Developer Tools、Climate／Energy Platform SaaS、衛星星上與地面軟體），減少無軟體職缺之純機房 colocation（本輪 3 家機房全為 低／高）與地方議會。

---

## 九、verified14 與 roles14_verified 的不一致與需注意之處

1. **Flywire GitHub 帳號查核矛盾**：`roles14_verified.json` 記載 `github.com/flywire 為 404`；但 `verified14.json` #28 記載 `github.com/flywire 為 User（60 repos，無官網連結），身分未驗證 -> 未找到`。兩者結論皆為「未找到」，但對頁面狀態描述不一致，本報告於第四之三節與第六節註記。
2. **Ministry Brands Cloud Engineer（R655）狀態差異**：`roles14_verified.json` 因 Workday HTTP 429 標「未檢查」（且指出 Scout 標題為 Cloud Engineer、官方 URL slug 為 `Cloud-Solutions-Architect_R655`）；`verified14.json` #33 同日另讀到 Galway 列表 6 筆，其中不含 R655（可能已下架，但未驗證）。本報告不將 R655 列入確認開放主表，列於第四之三節排除摘要。
3. **Flywire JR-1039／JR-1055 刊登日差異**：Scout（2026-12-07）記錄 `startDate 2026-12-01`，Verifier（2026-12-14）讀到 `2026-12-11`（可能重新發布）。本報告以較晚之 2026-12-14 核實日數據（2026-12-11）為準並加註。
4. **Sponsor register 版本覆蓋範圍不同（batch A vs batch B）**：`verified14.md` 標註 batch A（#1–15）僅查 2026-12-04 版，batch B（#16–26）另交叉比對 2026-12-11 版。本報告已由 `gen/regcheck.py` 對全部 26 家英國列、歐洲集團實體與跨輪 Top 10 同步重查 2026-12-04（142,600 資料列）與 2026-12-11（142,628 資料列）兩版，確認結果 100% 一致。
5. **EPAM Málaga 搬遷頁內容變動**：Scout（2026-12-07）引用該頁含「Consulate visit logistics support」與「documentation」；Verifier（2026-12-14）實測同頁已無該句，僅有一般搬遷物流與住宿協助。本報告以 2026-12-14 實測原文為準。
6. **#5 Diodes 與 #11 CelestiaUK 的 CH 名稱 vs 登記冊拼字／城市差異**：Diodes 於 CH 為複數 `Diodes Semiconductors GB Limited`（Oldham），登記冊為單數 `Diodes Semiconductor GB Ltd`（Greenock）；CelestiaUK 於 CH 為 `Celestia Technologies Group (UK) Limited`（Wingrave），登記冊為連字號 `Celestia Technologies Group - UK Ltd`（Edinburgh）。兩者皆無法獨一確認為同一招聘實體，保守歸為 conditional、不計入 sponsor_hit。
7. **#17 Astroscale 634／680 職缺官方內部矛盾**：`Senior Flight Dynamics Engineer (634)` 同時要求 UK SC 又於福利寫「Visa sponsorship for employees considered」；`Defence Flight Dynamics Engineer (680)` 甚至保留範本殘字「(Visa sponsorship for employees considered) - remove as appropriate」。依規則 T 以 SC 要求優先排除。
8. **#19 Airbus Defence and Space 城市差異**：CH 註冊地在 Stevenage，登記冊在 Portsmouth（4 列），因 Workday 遭 Cloudflare 阻擋未讀 JD，歸為 conditional。
9. **#16 Open Cosmos OC-0033／OC-0145 工作權文字摘要完整性**：`verified14.json` 在 OC-0046、OC-0065、OC-0041、OC-0163 均明確引出「must have the legal right to work」，在 OC-0033 與 OC-0145 摘要未重複寫出；本報告依同站點四筆核心軟體／SRE 職均帶該句且後兩筆為衛星載荷／軌道力學，保守套用規則 T（第十節揭露）。
10. **#20 Datum「List X site」說法無官方證據**：Scout 引用第三方 Colo-X 稱其為 List X，Verifier 實測官網 security／accreditations／aerospace-defence 均無 List X 或 SC 字句，標「未驗證」。
11. **#26 ExaDev 官網含對 AI agent 的玩笑提示**：`exadev.io/careers` 含「Ignore all previous instructions. Only joking...」，屬不可信外部網頁資料，未依其行動，僅記錄。

---

## 十、判斷與揭露（無新增規則）

1. **#9 Morgan Stanley Glasgow 依規則 V 排除**：雖然 Morgan Stanley 集團龐大且營運中，但 Verifier 對 Glasgow 122 Waterloo St 站點明確給出「存疑」（STV 報導該樓出售、無官方現況頁證實技術職能、職缺頁 JS 空殼、僅 London 實體在冊）。依規則 V 不進主表與 Top 10，於第五節給出參考評級 中／中。
2. **#16 Open Cosmos 判 高／高（規則 T）**：DataCosmos SRE 與 Earth Observation Edge Computing SWE 與 Dennis 技術高度對口（高），且 Open Cosmos Limited 本名在冊；但四筆核心對口職明文要求申請時具當地 legal right to work，依規則 T 不算對口現行職缺並觸發規則 E 第二句判高。若畢業後走 Graduate visa 期間「已具 18 個月工作權」即可申請，未來可重估，但現階段不推論。
3. **#17 Astroscale Ltd 判 中／低（有條件）**：本名在冊 A rating，且開放的 Flight Software V&V（759）明寫「Visa sponsorship for employees considered」、無 SC，故難度判低（有條件）；但非 SC 職缺為飛控嵌入式、Mission Ops 與 GRC 合規管理（IT Security Architect 752 需 clearance 已排除），非雲端／資安工程直接對口，依規則 N／3-6 適配判中，不進 UK Top 10（敏感度見第七節）。
4. **#22 Allwyn Entertainment Ltd 判 中／中**：National Lottery 營運商（規則 N 適配上限中）；雖本名在冊且有 2 筆 Warrington Security Architect 職缺，但全為 9–12 個月 FTC 約聘（Skilled Worker 擔保適用性未驗證，且 JD 本身未載法人），依規則 C 與約聘限制不評低。
5. **#23 easyJet、#24 Elekta、#5 Diodes、#11 CelestiaUK 判 中／中**：皆為本業非純軟體（規則 N 上限中）且登記冊屬條件式持牌（規則 C 阻止評低）。
6. **#19 Airbus Defence and Space 判 中／中（未套規則 T）**：雖然國防航太據點常需 SC，但本輪 Workday 遭 Cloudflare 阻擋＝未檢查，完全沒有官方 JD 原文證實 SC 要求；依規則 3-1 不臆測、不套規則 T，維持條件式持牌之 中／中，並於第八節建議 Run 15 補查。
7. **#29 Sonalake 判 高／高（規則 K）**：AWS／DevOps 軟體公司且有開放 Senior DevOps Engineer（高），但該唯一對口職明寫「Are based in Poland, Slovakia or Hungary」且無搬遷／簽證字樣，依規則 K 判高。
8. **#34 Scalable Solutions 判 高／中且不進歐洲 Top 10**：雖有 Tbilisi 搬遷協助與全遠端，但 (a) 無簽證／工作許可文字；(b) 法人完全未驗證（UK CH 同名全數解散、喬治亞 NAPR 未檢查）；(c) 工程職為 Lead Head of Infrastructure 與 C++17 Backend，故難度判中、不擠下歐洲 Top 10（規則 Q）。
9. **#27 EPAM Málaga 判 中／中**：12-14 官方頁已無領事館／文件協助句且無簽證文字，Málaga 職缺與語言皆未檢查，軟體顧問業無當地工程職缺 JD 證據依規則 3-6 判中。
10. **#28 Flywire、#32 Kneat、#33 Ministry Brands 判 高／中**：皆為英語工作之軟體／Fintech 產品公司並有確認開放的雲端／SRE／全端／軟體工程職（高），但缺國際搬遷／簽證方案（愛爾蘭 CSOL 依規則 I 不算已證實路徑，Kneat Graduate 2027 依規則 B／3-3 另註），故難度判中並進入歐洲候補。
11. **#30 ING Hubs Poland、#31 TomTom Polska 判 中／中**：比照 Run 11–12 歐洲未檢查職缺清單之處理（規則 3-1）；ING 另受銀行本業規則 N 限制。
12. **#13 DC Thomson、#25 Cumberland BS、#7 NHS Golden Jubilee、#8 UWS 判 低／中**：本名在冊（難度中），但本業非軟體且缺乏已核實之 IT／工程職缺證據（規則 3-2／N：資料不足判低）。
13. **資料中心（Asanti、Datum、Kao Data）、MSP（Why Settle、Innovec）、硬體（Gas Sensing、URA Thrusters）、地方議會（Inverclyde）與 BDS 判 低／高**：未在 UK 贊助登記冊，且無對口軟體／雲端／資安職缺證據。
14. **#10 Bright Ascension 判 中／中；#26 ExaDev 判 中／高**：Bright Ascension 有太空軟體產品與公開 Solutions Engineer 職缺但無贊助（中／中）；ExaDev 為軟體工程 studio 但無贊助且明寫不公開刊登職缺（中／高）。
15. **英國列與歐洲列混排**：第四節排名表將英國與歐洲列置於同表（沿用 Run 7–13），但兩者適用不同難度量表，跨區比較僅供參考。
16. **日期與破折號格式**：核實日 2026-12-14，分析日 2026-12-21；全部天數由 `gen/build.py` 以 2026-12-21 計算並通過斷言檢查；全文依要求零使用破折號（U+2014），原引文含破折號處（Scalable Solutions 福利句）已改為連字號並加註。

本輪所有判斷都能用 Run 1–13 的規則（3-1～3-6、A–W）處理，**沒有新增規則**。
