# 第十三輪組織（Run 13）：Glasgow 周邊服務業（律師事務所、住房協會／慈善、電信／MSP、能源）＋ 蘇格蘭（Ayrshire、Grangemouth、Stirling、Scottish Borders、Aberdeen 能源轉型軟體）＋ 英國未覆蓋城市（Malvern、Newport、Warrington、Stockport、Leamington Spa、Chelmsford、Portsmouth、Telford、Huddersfield）＋ 歐洲（Tbilisi、Yerevan、Pristina、Rijeka、Ostrava、Gdańsk）——適配度與申請難度評級報告

- **核實檢查日**：2026-11-30（Asia/Taipei；verified13 的查核日）。**分析／編纂日**：2026-12-02（Asia/Taipei；本報告日期與天數快照）。檔名沿用 brief 指定的 2026-11-30。
- 資料來源：`brief.md`（Run 13 參數）、`scout13.tsv`（34 列）、`scout13-handoff.md`、`audit.md`、`covered-clean.txt`、`verified13.md`（34 列，檢查日 2026-11-30；含 verified13_A（#1–16）／verified13_B（#17–34）與 verified13.json）、`sponsors_latest.csv`（GOV.UK 持牌贊助登記冊 **2026-11-27 版**，2026-11-30 09:31 Asia/Taipei 取回，本地 142,605 行含表頭＝142,604 資料列；見 `sponsor_source.txt`）、Run 12 報告（格式、跨輪 Top 10 基準）、Run 9 報告（評級規則 A–W 原文）。
- **登記冊重查**：本報告用 `sponsors_latest.csv` 以法定名／交易名（不分大小寫、去除前後空白、完全比對）獨立重查（`gen/regcheck.py`），不只引用 verified13。另順手確認英國 Top 10 與前三候補的本名仍在本版登記冊（只作健全性檢查）。
- **分析者補查（只讀，2026-12-02）**：讀取下列公開頁面，用來確認分析日仍開放、以及贊助／工作權／國籍字樣：Third Kind Games Infrastructure Engineer JD；Lead Forensics 官方 Ashby job-board API（全部職缺全文）；CDL Intermediate Platform Engineer（Pinpoint 554049）；Krisp Staff DevOps Engineer；Avorix jobs 頁；Essex Solutions Architect（HTTP 403＝未檢查）；GOV.UK《Civil Service recruitment: nationality rules》與其 HTML 指引；GOV.UK《UK visa sponsorship for employers: Your licence rating》。未聯絡公司、未申請、未提交任何表單；其餘一律依 verified13。
- 原則：只用上述檔案與補查頁面中的資料；沒有資料的標「未驗證」；頁面無法載入的標「未檢查」（不等於沒有職缺）；只有官方頁面明寫時，才引原文說目前沒有職缺，且只當作當日快照。Taiwan passport 的雇主層級資格一律「未驗證」；**唯一例外**是 Civil Service 的兩列（IPO、ONS）：官方國籍規則明列合格國籍，Taiwan 不在其中（第二節）。時程適配另列（規則 3-3、F），不併入難度。**本輪沒有聯絡任何公司。**
- Dennis：Cloud & Security Platform Engineer（Go/Next.js/Python/PostgreSQL、SIEM、gRPC、AWS/Cloudflare），約 5–6 年，IELTS 7.5；UofG MSc Software Development (Conversion) 假設 2027-09-01 開學、2028-09-01 畢業；Taiwan passport；畢業後走 Graduate visa，再轉 Skilled Worker；入學前在台灣。
- 本輪範圍（brief）：A Glasgow 周邊約 9；B 蘇格蘭約 7；C 英國未覆蓋城市＋Huddersfield 約 11；D 歐洲約 7；目標約 34（實際 34：A 9、B 7、C 11、D 7）。
- 產生方式：`gen/entries.py`（逐家資料）、`gen/parts.py`、`gen/parts2.py`（各節文字）、`gen/regcheck.py`（登記冊重查）、`gen/build.py`（輸出本檔；`python3 /workspace/uk-career-intel-run13/gen/build.py`）。

---

## 一、摘要

- **規模**：34 列＝34 個本輪不重複雇主。**評級 34 家**（英國 27、歐洲非英國 7），**排除 0 家**（規則 V 沒有觸發；Third Kind Games 的 confirmation statement overdue 不是停業證據，見第五節）。
- **分組**：A（#1–9）9 家；B（#10–16）7 家；C（#17–27）11 家；D（#28–34）7 家。本輪 34 家與 Run 1–12 報告都沒有重複品牌（逐一比對 Run 1–12 報告全文與 `covered-clean.txt`；Picsart 的英國子公司在冊，但 Picsart 本身第一次出現）。
- **登記冊重查結果**：verifier 宣稱的 13 個同一法人命中（#2, 4, 10, 12, 14, 15, 18, 21, 22, 23, 24, 26, 27）**全部成立**，共 **13 個不重複雇主、18 筆登記列**（沒有完全重複列，18 個「名稱＋路線」組合）。其中 **Quarriers 是 B rating**（1 列），其餘 12 個雇主、17 列是 A rating。verifier 判為條件式／集團的 #11、#17、#19、#20 **同樣確認不計**。**與 verifier 沒有命中結論的分歧**；但本報告補上 B rating 的後果（B 級期間不能發新的 CoS，GOV.UK 原文），並補上 Civil Service 國籍規則對 IPO／ONS 的影響（第二、九節）。
- **分布**：見第四節末。本輪**沒有 高／低**；有 3 個 高／中（Lead Forensics、CDL、Krisp）與 1 個 中／低（Third Kind Games）。
- **最佳**：
  1. **Lead Forensics**（Portsmouth，高／中）：B2B SaaS，本名在冊，官方有資安與 Staff 全端職；但最對口的 Cyber Security Engineer 明寫「unable to offer sponsorship」（規則 E），所以不判低。
  2. **CDL**（Stockport，高／中）：Intermediate Platform Engineer（AWS、IaC、CI/CD）正對口；但登記冊只有控股公司，官網法律名 Cheshire Datasystems Limited 不在冊（規則 C）。
  3. **Krisp**（Yerevan，高／中）：Staff DevOps Engineer（multi-cloud、EKS、Terraform）；沒有搬遷／簽證字樣，亞美尼亞非 EU。
  4. **Third Kind Games**（Leamington Spa，中／低）：本名在冊＋JD 頁尾點名法人的 Infrastructure Engineer；但職能偏工作室 IT 營運，適配判中。
- **明文限制**：
  - 不擔保（規則 E／K）：Lead Forensics Cyber Security Engineer、Senior DBA；M&G 兩則 Stirling 科技職（全部對口職，判 中／高）；Essex 兩則 Digital Support 職（非對口，只標註）。
  - SC／eDV（規則 T）：QinetiQ Malvern 所有已讀對口職（中／高）。
  - 國籍：IPO、ONS 屬 Civil Service，官方國籍規則一般不含 Taiwan（中／高）。
  - 語言（規則 M）：Silky Coders DevOps 官網要求波蘭語（中／高）。
  - B rating：Quarriers 目前不能發新 CoS（低／高）。
- **Top 10 變動**：
  - 英國：**不變**。本輪沒有新的 高／低；Lead Forensics（高／中）接在 高／中 候補最後，Third Kind Games（中／低）接在 Next 之後（第七節）。
  - 歐洲：**不變**（規則 Q：本輪 7 家都沒有官方 relocation／visa 字樣）。Hostinger 仍是第一候補；Krisp（高／中）插在 Elitnet 之後、SiteGround 之前。
- **截止日**：分析日仍開放、有官方截止日、**且算得上對口**的職缺：**0 則**。有截止日的只作參考：Essex Solutions Architect（2026-12-02＝分析日，規則 3-4 不可行動）、Essex 兩則 Digital Support（2026-12-08，明文不擔保）、United Utilities Technology PMO Analyst（2026-12-10，非對口）、M&G 兩則 Stirling 職（2026-12-31，明文不擔保）、Silky Coders DevOps（LPP 站 2027-02-28，波蘭語）。見四之二。

---

### 登記冊逐列重查（sponsors_latest.csv，2026-11-27 版）

| # | 雇主（登記名） | 城市 | 類型與路線（登記列數） | 結果 |
|---:|---|---|---|---|
| 2 | Gilson Gray LLP | Edinburgh | Worker (A rating)：Skilled Worker（1） | 命中（登記城鎮 Edinburgh；職缺也在 Edinburgh） |
| 4 | Quarriers | Glasgow | Worker (B rating)：Skilled Worker（1） | 命中，但 **B rating**（B 級期間不能發新 CoS，GOV.UK） |
| 10 | PRA Group (UK) Ltd | Kilmarnock | Worker (A rating)：Skilled Worker；Worker (A rating)：Global Business Mobility: Senior or Specialist Worker（2） | 命中 |
| 12 | M & G PlC | London | Worker (A rating)：Global Business Mobility: Senior or Specialist Worker；Worker (A rating)：Skilled Worker（2） | 命中（登記寫法 M & G PlC、London；Workday hiringOrganization＝M&G PLC） |
| 14 | Xodus Group Limited | ABERDEEN | Worker (A rating)：Global Business Mobility: Senior or Specialist Worker；Worker (A rating)：Skilled Worker（2） | 命中 |
| 15 | Imrandd Ltd | Aberdeen | Worker (A rating)：Skilled Worker（1） | 命中 |
| 18 | Intellectual Property Office | Newport | Worker (A rating)：Skilled Worker（1） | 命中（Civil Service 機關；國籍規則另計，第二節） |
| 21 | Third Kind Games Limited | Leamington Spa | Worker (A rating)：Skilled Worker（1） | 命中 |
| 22 | Kwalee Ltd | Leamington Spa | Worker (A rating)：Skilled Worker（1） | 命中 |
| 23 | Essex County Council | Chelmsford | Worker (A rating)：Skilled Worker；Temporary Worker (A rating)：Government Authorised Exchange（2） | 命中 |
| 24 | Lead Forensics Limited | Portsmouth | Worker (A rating)：Global Business Mobility: Senior or Specialist Worker；Worker (A rating)：Skilled Worker（2） | 命中 |
| 26 | Accu Limited | Huddersfield | Worker (A rating)：Skilled Worker（1） | 命中 |
| 27 | Office for National Statistics | Newport | Worker (A rating)：Skilled Worker（1） | 命中（Civil Service 機關；國籍規則另計，第二節） |
| 2 | （Gilson Gray (England) Limited） | Lincoln | Skilled Worker（1） | 姊妹公司（Lincoln）；不是 Glasgow／本職缺的招聘法人，不另計 |
| 11 | （INEOS Chemical Grangemouth Ltd） | Grangemouth | Skilled Worker（1） | 職缺只寫 INEOS Grangemouth；登記名 Chemical 與 CH「CHEMICALS」拼法不同，另有 INEOS Grangemouth Limited，條件式，不計 |
| 17 | （QinetiQ Group Plc） | Farnborough | Global Business Mobility: Senior or Specialist Worker；Skilled Worker；Global Business Mobility: Graduate Trainee（3） | 集團母公司（Farnborough）；招聘法人較可能是不在冊的 QinetiQ Limited，未獨一確定，不計 |
| 19 | （United Utilities PLC） | Warrington | Global Business Mobility: Senior or Specialist Worker；Skilled Worker（2） | 官網法律頁指 United Utilities Group PLC／Water Limited（皆不在冊），招聘法人未獨一確定，條件式，不計 |
| 20 | （CDL Group Holdings Limited） | Stockport | Skilled Worker（1） | 同址控股公司；官網法律名 Cheshire Datasystems Limited 不在冊，不計 |
| 26 | （Accu Global Limited） | Doncaster | Skilled Worker（1） | 名稱相近的無關公司（Doncaster），不另計 |
| 34 | （PICSART UK LIMITED） | London | Global Business Mobility: Senior or Specialist Worker；Skilled Worker（2） | Picsart 的英國子公司（London）；本列是 Yerevan 的歐洲列，英國登記冊不適用，不計 |

合計：13 個不重複雇主、18 筆登記列（沒有完全重複列，18 個名稱＋路線組合；不含上表 7 列集團／條件式／無關同名）。其中 #4 Quarriers 是 B rating（1 列），其餘 12 個雇主、17 列是 A rating。與 verified13 的 13 個命中完全一致。持牌不等於個別職缺會擔保。本名查無：#1（Anderson Strathern）、#3（North Glasgow Housing／ng homes）、#5（Yellow Com／Yellowcom）、#6（Indigo E-Commerce Digital／Indigo Unified）、#7（Target Communications）、#8（Muirhall）、#9（Mear Technology）、#13（Berwickshire）、#16（Ailsa Reliability）、#25（Cloud Construct Ltd）；#20 Cheshire Datasystems Limited 本名也不在冊；歐洲品牌 Avorix、Krisp Technologies／KRISP LLC、Appstellar、Juice d.o.o.、K2 atmitec、Silky Coders、PIKSART LLC 也查無（英國登記冊本來不適用）。

**跨輪健全性檢查**：英國 Top 10（Monzo Bank Ltd、FanDuel Limited、GoCardless Limited、CHECKOUT LTD、Elliptic Enterprises Limited、Darktrace Holdings Limited、Chainalysis UK Limited、Ensek Ltd、Ripjar Ltd、Current Health Limited）與前三候補（Surrey Satellite Technology Ltd、Starling Bank Limited、Version 1 Solutions／Technology Limited）都仍在本版登記冊，全部 A rating。

---

## 二、簽證與聘僱路徑（本輪查核範圍）

- **英國**：本輪以 2026-11-27 版登記冊重查（13 雇主／18 列）。Graduate visa 18 個月與 New Entrant 門檻已在 Run 6 第二節以 gov.uk 原文確認，本輪沿用結論，不重複引述：2028-09 畢業 → Graduate visa 約 18 個月 → 轉 Skilled Worker；New Entrant 有 4 年上限（含 Graduate 期間）。
- **B rating（本輪新出現，不是新規則）**：GOV.UK「Your licence rating」原文：A 級被降為 B 級時「you will not be able to issue new certificates of sponsorship until you've made improvements and upgraded back to an A-rating」，只能為現有員工續簽發證（分析者 2026-12-02 讀取）。Quarriers 是 B rating，因此本報告不把它當作「有贊助」來判難度（第十節）。
- **Civil Service 國籍規則（本輪新出現，不是新規則）**：GOV.UK《Civil Service recruitment: nationality rules》頁：「You can apply for any job in the Civil Service as long as you are a UK national…about 75% of Civil Service posts are open to Commonwealth citizens and nationals of…the EEA」；HTML 指引摘要：「only nationals from the following countries…are generally eligible…: the United Kingdom (and British protected persons), the Republic of Ireland, and the Commonwealth. Certain EEA, Swiss and Turkish nationals are also eligible」。Taiwan 不在其列；指引另說有「other, although limited, exceptions」，本報告未逐項核對。IPO 與 ONS 是 Civil Service 機關，因此依難度量表「明確限制」判高；Essex County Council 是地方政府，不適用。
- **職缺上的贊助／限制字樣**：
  - 明示不贊助（規則 E／K）：Lead Forensics Cyber Security Engineer（「Candidates must be UK based and unfortunately we are unable to offer sponsorship」）、Senior DBA（「sponsorship is not available」）；M&G Technology Internship 與 Technology Data Graduate（「unable to provide visa sponsorship」＋申請時須有 UK right to work）；Essex Digital Support Analyst 與 Mobile Digital Support Analyst（「visa sponsorship is not available for this role」＋current, unrestricted right to work）。
  - SC／eDV（規則 T）：QinetiQ Malvern 的 Junior Cyber Security Engineer（willing to go through SC）、Senior Cloud Engineer／Senior Security Architect（eligible for SC, as a minimum）、Senior Platform／Infrastructure Engineer（eDV）、Cyber Security - eDV Required、Software & Embedded（eDV），並附國籍／過往國籍通用句。
  - 背景調查（不是 SC）：CDL 的「employment and security checks」是 Zinc 背景與信用調查，同句要求「proof of right to work in the UK」；本報告不套規則 T（第十節）。
  - 沒有贊助或 SC 字樣（正反皆無）：Third Kind Games Infrastructure Engineer、Lead Forensics Cyber Security Lead／Staff Engineer、CDL Intermediate Platform Engineer（分析者 2026-12-02 讀全文）；Essex Solutions Architect、PRA 兩職、Gilson Gray IT Support Analyst、United Utilities PMO（verifier）。
  - Accu 的 Armed Forces Covenant 是雇主承諾，不是 SC。
  - 其餘英國職缺都沒有贊助字樣；個別 CoS 一律未驗證。
- **歐洲**：
  - 克羅埃西亞（#31）、捷克（#32）、波蘭（#33）屬 EU：EU Blue Card 只標「相關」（規則 J），不算已證實路徑。
  - 喬治亞（#28）、亞美尼亞（#29、#34）、科索沃（#30）非 EU：**不適用 EU Blue Card，但這不等於不能合法工作**。各國工作許可程序本輪沒有查官方頁，不轉述；Taiwan passport 能否取得：未驗證。
  - 官方 relocation／visa 字樣：**本輪 7 家都沒有**。Avorix 的「residency & relocation」是對客戶的業務線；Krisp 的「Work from anywhere」與 Picsart 的「每年最多 60 天異地遠端」是工作彈性，都不是員工簽證支援。scout 記錄的唯一 rule Q 命中 Scalable Solutions（Tbilisi）因沒有 Maps 地點未列入（第八節）。
  - 國家公司登記：#29、#31、#32、#33、#34 verifier 已查；#28 Georgia NAPR、#30 Kosovo ARBK 未檢查。

---

## 三、評級標準（與 Run 1–12 相同，規則 A–W 全文沿用；本輪無新增規則）

**適配度（Fit）**（與 Run 1–5 完全相同）：以 Dennis 的目標職類與技術背景對照該公司的業務與已知職缺。
- 高：業務屬軟體／雲端／AI／資安產品或工程，且與 Dennis 的 Go／TS／Python、雲端平台、資安背景直接對口。
- 中：屬軟體或雲端／資安相關，但偏顧問、合規或支援，或技術棧／職缺方向未驗證，或規模很小。
- 低：主要為管理式 IT／ERP 導入／非技術職，或業務內容在 verified 檔中沒有足夠資料。
- Run 2 補充（沿用）：非 IT 核心機構依其已知 IT／軟體職缺是否對口判斷。

**申請難度（Difficulty）**（高＝較難；英國公司，與 Run 1–4 相同）：綜合贊助狀態、現有職缺、公司規模與其他門檻。
- 中：有贊助資格但缺職缺，或有招聘管道但無贊助。
- 高：無贊助且無職缺／無招聘管道，或有明確限制（如僅限英國公民／永居、規模極小、明示不受理招聘詢問）。
- 低：需同時「有贊助」且「有確認開放的對口職缺」。（Run 1–3 無；Run 4 FanDuel 為第一個；本輪英國條目無，荷蘭 Hadrian 依規則 H 為第一個非英國的低。）

**非英國公司（Run 2 量表，英國簽證贊助不適用）**：依「初階／對口職缺」「語言要求」「遠端／搬遷可能性」「Dennis 為台灣身分」四點判斷；本輪依 brief 把當地簽證路線併入（規則 H–J）。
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

A. **歸屬規則**：集團層級職缺（LBG）無法證明屬某個品牌時，不歸屬給該品牌。該品牌的適配度以「資料不足」判低，難度依該品牌自身的贊助與招聘管道判斷。
B. **資格不符的職缺不算「對口職缺」**：頁面明列的資格條件（例：Baillie Gifford 實習的「倒數第二年學生」）Dennis 明顯不符時，該職缺不計入「確認開放的對口職缺」。這是**資格**問題，與規則 3 的**時程**問題不同。
C. **登記冊法人與職缺僱主的對應未證實時，不評難度「低」**（Tesco；比照 Run 3 對 ScottishPower「實際雇主實體未確認」的處理）。
D. **東歐量表中「非初階但屬 Dennis 目標職類的職缺」視為入口**：Run 2 對 Atta（僅 Mid Level 職缺）、TestDevLab（僅 Intermediate／Senior）、Atea 的實際做法是判「中」，雖然量表文字寫「無初階職缺＝高」。本輪沿用該實際做法；無任何對口職缺與入口者（Nortal、Starship、Cybernetica）才判高。
E. **職缺廣告明文排除擔保**時，沿用 Run 3 對 ORE Catapult 的做法：公司層級仍依登記冊判中，並在說明標註（University of Dundee、4J Studios）。若實際對口職缺帶同樣限制，應改為高。
F. **時程假設**：MSc 開學暫定 2027-09-01、畢業暫定 2028-09-01（assessment／brief：12 個月全職、九月開學、預計 2027–28 入學），日期差距皆為由此推算的天數。
G. **薪資旁註**：僅在 Tesco 一列引用 assessment 檔的新人門檻（約 £38,300）作旗標，不據此改評級。

### Run 5 規則 H–Q（沿用，全文照列）

H. **荷蘭：IND 認可雇主名單視同英國登記冊**。列內法人（且與職缺／官網法人一致，規則 C）在 IND 名單時，難度改用英國量表：IND＋確認開放的對口職缺＝低；IND 但缺對口職缺＝中；明文排除（規則 K）或語言限制（規則 M）照常加重。理由：兩者都是官方的「雇主可擔保」名單；IND 認可同樣**不代表**個別職缺會擔保。
I. **愛爾蘭：Critical Skills Occupations List 不算已證實的簽證路徑**。CSOL 列有 2136／2137／2139 等，但 cloud／DevOps／security 職稱的 SOC 歸類與 Dennis 是否符合皆未驗證，故只作背景；只有職缺／招聘頁明文的 relocation／immigration support 才算「路徑」。愛爾蘭（與丹麥）不適用 EU Blue Card（EC 頁面）。
J. **其他 EU 國家：EU Blue Card 只標「相關」，不算已證實路徑**（資格與薪資門檻比較未驗證）；職缺或招聘頁明文的 relocation 才算。挪威非 EU、不適用 Blue Card，本國許可未查證。
K. **明文不提供簽證／搬遷**：若多數或全部對口職缺明寫不提供 visa sponsorship、relocation，或要求已在當地，判高（套用規則 E 的第二句）：Unity、Booking.com。僅非對口職缺有此字樣時（sennder），只標註。
L. **安全審查條款**：要求安全許可＋公民／永居的職缺不計入對口職缺（ICEYE 部分職缺）；適用全部職缺、但台灣是否受影響未驗證的國家條款（Isar 的 §13 SÜG）阻止評「低」。
M. **語言**：職缺明文要求 Dennis 個人檔未列的語言時，該職缺不計入對口；若所有對口職缺都要求，判高（Visma、Zscaler）。職缺只以當地語言撰寫但未明示要求（Coolblue）時，不當作要求（避免臆測），但阻止評「低」。
N. **適配度「本業非軟體」的上限**：沿用 Run 4 對 Tesco Bank／Baillie Gifford（金融本業判中）的處理——銀行（JPMorgan、Barclays、NatWest）、醫材製造（Medtronic、Boston Scientific）、能源服務（Enpal）即使有對口職缺，適配度最高判中。科技公司（含航太、衛星、半導體、資料中心）依職缺判斷：有對口軟體／雲端／資安職者判高（Isar、ICEYE），只有硬體／嵌入式／設施職者判中（比照 Run 4 Cirrus Logic、Starship）。線上平台／電商／marketplace 視為軟體（比照 Run 4 FanDuel、Bolt、Vinted）。
O. **以 Java／Kotlin／PHP 多年資為核心要求的職缺**：適配度依 FanDuel 先例可判高；但難度「低」所需的「確認開放的對口職缺」不計入這類職缺——個人檔只把 Java 列為技能、無 Java 職務年資，也未列 PHP（Picnic、bol、Myra、Kry）。FanDuel 的職缺只要求「some experience」，與此不同。
P. **職缺效期**：JSON-LD validThrough 已過或 ATS 顯示 active=false 者不計（bol Platform Engineer、Glovo Platform Engineer）；刊登已久但仍在板上者照計並標註天數（Talkdesk SOC 203 天、Cabify SRE 271 天）。
Q. **歐洲（非英國）跨輪 Top 10 的排序**：同級時依序看 (1) 列內法人在官方擔保名單（IND）或職缺／招聘頁明文 relocation／immigration support；(2) 確認開放、層級接近 Dennis 年資的對口職缺；(3) 明文只需英語；(4) 技術棧直接度。trainee 級職缺（低於 Dennis 年資）排在後面。這改變了 Run 4「波羅的海／東歐另表」把 GlobalLogic、Honeycomb 排前的做法（第六節）。

### Run 6 新增規則 R–W（本輪新增，第十節揭露理由）

R. **Fintech／數位銀行的適配度**：產品本身就是自家軟體平台的公司（Monzo、Starling、Revolut、Wise、GoCardless、Checkout.com）視為**軟體業**，不套規則 N 的「銀行本業適配度上限 中」。規則 N 照舊適用於傳統銀行與資產管理（Lloyds、JPMorgan、Barclays、NatWest、Tesco Bank、Baillie Gifford）。**邊界案例**：Monzo 與 Starling 的 SIC 是 64191 Banks——若改依 SIC 套規則 N，兩者會變成 中／低，排在所有 高／中 之後。

S. **「封閉集合」法人規則**：規則 C 要求職缺法人確認在冊。若證據已列出某雇主所有可能的英國聘用法人，且**每一個都在登記冊上**，則不論實際是哪一個聘用，都視為規則 C 已滿足（評「低」時註明「有條件」）。本輪套用：Version 1（Version 1 Technology Limited 與 Version 1 Solutions Limited 皆在冊）；跨輪套用：Barclays（GPG 2025 列出的 Barclays Execution Services Limited、Barclays Bank UK PLC、Barclays Bank PLC 皆在冊）。**不適用**：JPMorgan（可能的聘用法人如 J.P. Morgan Asset Management (UK) Limited 不在冊）、Lloyds（職缺法人未列出）。

T. **SC 與既有工作權限制**：職缺要求 UK SC vetting（原文如「normally includes 5 years UK residency」）、Active SC，或「unconditional right to work」／「must have the right to live and work in the UK」，該職缺**不算對口現行職缺**。若一家公司所有對口職缺都屬此類，依規則 E 第二句評難度 高。Taiwan 國民能否取得 SC：未驗證；但以 Dennis 2027-09 才入境、2028-09 畢業的時程，「5 年英國居住」在 Graduate visa 期間不可能滿足（本報告推論）。

U. **薪資旁註**：用官方 going rates 表依 SOC 計算 New Entrant 下限（max〔£33,400，70% going rate〕，第二節 2.2），對照職缺薪資。**只作旗標，不改評級**；每個職缺的實際 SOC：未驗證。

V. **排除條目**：疑似停業或營運不確定的列不進主表與 Top 10，另列一表，附「僅供參考」的評級與理由（第五節）。

W. **Top 10 插入規則**：本輪新的 高／低 條目排在前幾輪的 高／中 之前；同為 高／低 時，依證據強度排序（明寫可擔保 > 有條件的低）；前幾輪條目之間的相對順序不變。

**本輪如何適用（不是新規則）**：律師事務所、住房協會、慈善、電信／MSP、能源服務、公用事業、石化、資產管理、債權收購依規則 N 與 3-2；遊戲工作室、SaaS、保險軟體、電商平台視為軟體業（3-6）；QinetiQ 的 SC／eDV 依規則 T；Lead Forensics、M&G、Essex 的明文不擔保依規則 E／K；Quarriers 的 B rating 與 IPO／ONS 的 Civil Service 國籍規則依難度量表的「明確限制」；集團與條件式持牌依 A/C；未檢查依 3-1；截止日＝分析日依 3-4；職缺效期依 P（以分析日 2026-12-02 計）；PHP／Java 核心職依 O；Silky Coders 的波蘭語依 M；歐洲依 Run 2 量表與規則 D、J、M、Q；Top 10 插入依 W。

---

## 四、排名表（34 個不重複雇主＝34 列；第五節無排除列）

「未檢查」＝入口無法載入，不等於沒有職缺。時程另見四之二，不併入難度。英國列用英國難度量表，非英國列用 Run 2 量表。

| 排名 | 組織（#） | 國家／城市 | 適配 | 適配理由（一句） | 難度 | 難度理由（一句） | 簽證／搬遷（簡） | 對口開放職缺（核實 2026-11-30；效期以 2026-12-02 計） | 時程 |
|---:|---|---|:-:|---|:-:|---|---|---|---|
| 1 | Lead Forensics (Lead Forensics Limited)（#24） | UK／Portsmouth（Cosham；多數職缺 Remote／Hybrid） | 高 | B2B SaaS（銷售情報平台；產品本身是自家軟體＝軟體業）；官方 Ashby 有 Cyber Security Engineer（on-prem 與 cloud、identity、endpoint 的實作資安）、Cyber Security Lead（約 60% hands-on 的 player-manager）、Staff Engineer（NodeJS microservices、TypeScript、AWS、DevSecOps），與 Dennis 的資安與雲端平台背景直接對口。 | 中 | Lead Forensics Limited 本名在冊（2 列）。但最直接對口的個人貢獻職 Cyber Security Engineer 明寫「Candidates must be UK based and unfortunately we are unable to offer sponsorship」，Senior DBA 也寫「sponsorship is not available」。沒寫限制的 Cyber Security Lead 要求「proven background in leading cyber security across a business」，Staff Engineer 要求約 5 年以上 production TypeScript，Dennis 能否符合未驗證（規則 B 的精神）。依規則 E，公司層級判中，不判低（判斷，第十節）。 | 本名在冊（Skilled Worker＋GBM Senior or Specialist，A rating）；Cyber Security Engineer 與 Senior DBA 明文不擔保（規則 E／K，只套該兩職）；Cyber Security Lead、Staff Engineer、Software Development Manager 未見贊助或 SC 字樣（分析者 2026-12-02 讀 Ashby job-board API 全文，正反皆無） | Cyber Security Engineer（Remote，2026-11-20 刊登，明文不擔保，不計）；Cyber Security Lead（Remote，2026-11-19 刊登，Asia/Taipei）；Staff Engineer（Portsmouth／Manchester Hub，2026-07-23 刊登）；Senior Database Administrator（明文不擔保，SQL Server，非對口）；Software Development Manager、Senior Data Scientist（非對口） | 各職無截止日；Cyber Security Lead 已刊登 13 天、Staff Engineer 132 天；Dennis 入學前在台灣，現職不可行動；快照距開學 273 天、距畢業 639 天 |
| 2 | CDL (Cheshire Datasystems Limited；品牌 CDL Software)（#20） | UK／Stockport（Kings Reach Road；North West UK Hybrid） | 高 | 保險／金融軟體公司（自家產品＝軟體業）；官方 Intermediate Platform Engineer 是 AWS、IaC、CI/CD、operational automation，與 Dennis 的雲端平台背景直接對口。 | 中 | 有確認開放的對口職，但登記冊只有同址控股公司 CDL Group Holdings Limited；官網版權與隱私頁的法律名是 Cheshire Datasystems Limited（03991057），不在冊。規則 C：法人對應未證實，不評低＝中。 | 只有集團法人在冊（CDL Group Holdings Limited，Stockport，1 列）；JD 寫「you must therefore have proof of right to work in the UK」，屬錄用前的背景／信用審查（Zinc），沒有寫「unable to offer sponsorship」，本報告不套規則 T（判斷，第十節） | Intermediate Platform Engineer（Pinpoint 554049，North West UK Hybrid，2026-07-27 刊登，無截止日；分析者 2026-12-02 確認仍可開啟）；Project Manager（非對口） | Intermediate Platform Engineer 已刊登 128 天、無截止日；法人條件式；快照距開學 273 天、距畢業 639 天 |
| 3 | Krisp (Krisp Technologies, Inc.／“KRISP” LLC)（#29） | AM／Yerevan, Armenia | 高 | 即時語音 AI 平台（軟體產品）；官方 Staff DevOps Engineer：multi-cloud（AWS、Azure、Google Cloud、on-prem）、Kubernetes／EKS、Terraform／Ansible、CI/CD、observability，與 Dennis 的雲端平台背景直接對口（Staff 級，可能高於 Dennis 年資）。 | 中 | Run 2 量表：有確認開放的對口職（規則 D 入口）；但 JD 沒寫語言要求，工作型態是 Armenia Hybrid，官方頁沒有任何搬遷／簽證／工作許可字樣＝至少一項缺失＝中。 | 亞美尼亞非 EU，不適用 EU Blue Card（這不等於不能合法工作）；搬遷／簽證文字未找到；careers 頁的「Work from anywhere」是工作型態，不是簽證支援 | Staff DevOps Engineer（Armenia, Hybrid；日期未示；分析者 2026-12-02 確認仍可開啟）；Senior Data Analyst、Senior GTM Engineer（非對口） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 4 | Third Kind Games (Third Kind Games Limited)（#21） | UK／Leamington Spa（The Old School, Holly Walk） | 中 | 遊戲 co-development 工作室（軟體業，規則 3-6；Virtuos 旗下）；官方 Infrastructure Engineer 內文是「Senior IT Infrastructure Engineer」：cloud、server、storage、networking、endpoint、automation／scripting、security policies、DR，並當 Service Desk 的升級窗口。屬基礎設施對口職，但偏工作室 IT 營運，JD 沒有列具體雲端或資安技術棧＝中（判斷，第十節）。 | 低 | Third Kind Games Limited 本名在冊（1 列）＋官方確認開放的基礎設施職（JD 頁尾點名 Third Kind Games Ltd、Company Number 10449910，規則 C 滿足）＝低。 | 本名在冊（Skilled Worker，A rating）；Infrastructure Engineer JD 未見贊助、SC、right-to-work 字樣（verifier 2026-11-30；分析者 2026-12-02 重讀全文同） | Infrastructure Engineer（Leamington Spa Hybrid，Permanent，日期未示；分析者 2026-12-02 確認仍開放）；Senior Unreal Programmer（UK Remote；C++／Unreal，非 Dennis 技術棧） | Infrastructure Engineer 日期未示、無截止日；Dennis 入學前在台灣，現職不可行動；快照距開學 273 天、距畢業 639 天 |
| 5 | Essex County Council（#23） | UK／Chelmsford（County Hall 一帶；hybrid） | 中 | 地方政府（規則 3-2：只看有證據的 IT 職）；官方 Information Services／Essex Digital Service 有 Solutions Architect（cloud／SaaS、data、integration、identity、security），屬對口方向但偏架構治理＝中。 | 中 | 本名在冊（2 列）；Solutions Architect 截止日 2026-12-02 23:59＝分析日（規則 3-4，不可行動，不算確認開放）；兩則 Digital Support 職明文不擔保但都不是對口職（規則 K 只標註）＝中。 | 本名在冊（Skilled Worker；Temporary Worker Government Authorised Exchange，A rating）；Digital Support Analyst／Mobile Digital Support Analyst：「visa sponsorship is not available for this role」＋須有 current, unrestricted right to work；Solutions Architect 全文沒有同等句（verifier），不得推及 | Solutions Architect（23305，截止 2026-12-02，分析日 curl 403＝未檢查）；Digital Support Analyst（24205，截止 2026-12-08，明文不擔保，非對口）；Mobile Digital Support Analyst（24247，截止 2026-12-08，明文不擔保，需英國駕照，非對口） | Solutions Architect 截止日＝分析日（規則 3-4，不可行動）；快照距開學 273 天、距畢業 639 天 |
| 6 | PRA Group (PRA Group (UK) Limited)（#10） | UK／Kilmarnock（HALO Enterprise & Innovation Centre） | 中 | 債權收購／金融服務（規則 N：本業非軟體，上限中）；有自家 contact technology 團隊：Head of Contact Technologies（Genesys Cloud 歐洲 Product Owner、platform availability／resilience／security），但屬資深產品／平台領導職，不是 Dennis 的工程主軸＝中。 | 中 | 本名在冊（2 列）；已讀官方職缺不是對口工程職（Head 級產品領導、Digital Campaign Manager）＝有贊助但缺對口職缺＝中。 | 本名在冊（Skilled Worker＋GBM Senior or Specialist，A rating）；已讀 JD 未見贊助或 SC 字樣（nationality 只在平等機會條款） | Head of Contact Technologies（22104，2026-10-27 刊登，非對口）；Digital Campaign Manager（22103，非對口）；Workday 完整清單未檢查（API 400） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 7 | Kwalee (Kwalee Ltd)（#22） | UK／Leamington Spa（Southam Road） | 中 | 手機與主機遊戲發行／開發商（軟體業）；官方 Lever 的英國職缺以 Game Designer、產品、成長、行銷、分析為主，沒有 software／cloud／DevOps／security 工程職稱＝依規則 3-6 判中。 | 中 | 本名在冊（1 列）；沒有英國對口職缺＝中。 | 本名在冊（Skilled Worker，A rating）；已讀職缺未見 SC 字樣 | 英國：未找到對口工程職（Senior Data Analyst 等不計）；這不是「沒有職缺」 | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 8 | Accu (Accu Limited；Maps 名 Accu Components)（#26） | UK／Holmfirth（Huddersfield，Hope Bank Works） | 中 | 工程零件電商平台（規則 N：線上電商視為軟體）；但官方頁目前沒有任何工程職，DevOps 職只出現在聚合站（不計）＝沒有工程職證據，依規則 3-6 判中。 | 中 | 本名在冊（1 列）；官方職涯頁明寫目前沒有空缺（2026-11-30 當日快照）＝有贊助但缺職缺＝中。 | 本名在冊（Skilled Worker，A rating）；無現行 JD 可引用贊助字樣；Armed Forces Covenant 與 Defence Employer Recognition 是雇主承諾，不是 SC 要求 | 官方：目前無空缺（當日快照）；聚合站 DevOps 職不當作官方職缺 | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 9 | Avorix (AVORIX LLC)（#28） | GE／Tbilisi, Georgia | 中 | 官方自述橫跨「AI & software engineering, real estate investment, residency & relocation, and hospitality staffing」，軟體只是其中一條業務線（規則 N 的精神）；官方 DevOps / Cloud Engineer（multi-region Kubernetes、GitOps、observability、AWS＋Terraform）與 Senior Full-Stack（React／Next.js、Node／Python）技術上直接對口，但公司規模與國家登記都未驗證＝中（判斷，第十節）。 | 中 | Run 2 量表：有確認開放的對口職；但 DevOps 職沒寫語言要求，工作地 Tbilisi／Hybrid，沒有員工搬遷／簽證字樣＝中。 | 喬治亞非 EU，不適用 EU Blue Card（這不等於不能合法工作）；頁面的「residency & relocation」是對客戶的服務業務，不是員工簽證方案（verifier；分析者 2026-12-02 重讀同） | DevOps / Cloud Engineer（Tbilisi／Hybrid）；Senior Full-Stack Engineer（Tbilisi／Hybrid）；Frontend Engineer（Remote）；QA／Test Automation、AI／ML Engineer——全部在 avorix.ge/jobs 單頁，沒有個別 permalink 與日期 | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 10 | Juice (Juice d.o.o.)（#31） | HR／Rijeka, Croatia（Hybrid） | 中 | Web3／企業應用開發公司（軟體）；官方 Mid-Senior Software Engineer（AI-Augmented Development）是 Angular＋Node.js／PHP、PostgreSQL、MongoDB、BigQuery、基礎 AWS／GCP；另有 NodeJs/PHP Software Developer。屬軟體工程，但核心是前端＋Node／PHP，不是 Dennis 的 Go／雲端平台主軸，PHP 部分依規則 O＝中。 | 中 | Run 2 量表：有開放的軟體職（入口，規則 D）、職缺頁是英文；但沒有搬遷／簽證字樣，工作地 Rijeka Hybrid＝中。 | 克羅埃西亞屬 EU：EU Blue Card 只標「相關」（規則 J）；搬遷／簽證文字未找到 | Mid-Senior Software Engineer, AI-Augmented Development (m/ž)（Rijeka Hybrid）；NodeJs/PHP Software Developer（地點未寫）——皆無日期 | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 11 | QinetiQ (Malvern；QinetiQ Limited／QinetiQ Group Plc)（#17） | UK／Malvern（Technology Centre, St Andrew's Road） | 中 | 國防科技（規則 N：依職缺判斷）；Malvern 有 Junior Cyber Security Engineer、Senior Cloud Engineer、Senior Security Architect、Senior Platform／Infrastructure Engineer（eDV）等，職能對口，但全部附國安審查，Dennis 實際無法對應＝中。 | 高 | **所有**已讀對口 JD 都要求 SC（willing to go through／eligible for SC, as a minimum）或 eDV（hold／Active eDV），並附「nationality or previous nationalities may affect the roles」通用句；依規則 T 全部不算對口現行職缺＝高（比照 Run 11 Thales）。另外，登記冊只有 QinetiQ Group Plc（Farnborough），招聘法人較可能是不在冊的 QinetiQ Limited（規則 A/C）。 | 只有集團法人在冊（QinetiQ Group Plc，Farnborough，3 列）；JD 要求 SC／eDV＋國籍限制（規則 T） | Junior Cyber Security Engineer（SF20434，SC）；Senior Cloud Engineer（SF19441，SC）；Senior Security Architect（SF19490，SC）；Senior Platform Engineer（eDV，SF20744）；Senior Infrastructure Engineer（eDV，SF20571）；Cyber Security - eDV Required；Software & Embedded Software Engineer Opportunities（eDV）——全部規則 T，不計；皆無日期 | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 12 | M&G (M&G PLC；Stirling／Kildean)（#12） | UK／Stirling（Kildean） | 中 | 資產管理／保險（規則 N：比照 Baillie Gifford，上限中）；Stirling 有 Technology 職能（Technology Internship、Technology Data Graduate）。 | 高 | M & G PlC 本名在冊（London，2 列；Workday hiringOrganization＝M&G PLC）；但兩則 Stirling 科技職**都**明寫「unable to provide visa sponsorship」＋申請時須有 UK right to work（規則 K／T），等於所有已讀對口職都排除擔保＝高（規則 E 第二句）。 | 本名在冊（Skilled Worker＋GBM Senior or Specialist，A rating）；兩則 Stirling 職明文不擔保、要求既有工作權 | Technology Internship (Stirling)（R20892，截止 2026-12-31；明文不擔保；實習對象資格依規則 B 不符）；Technology Data Graduate (Stirling)（R20951，截止 2026-12-31；明文不擔保；要求 2027 夏季畢業，與 Dennis 2028-09 畢業不合，規則 3-3） | 兩職截止 2026-12-31（距今 29 天），但明文不擔保且資格／時程不合；快照距開學 273 天、距畢業 639 天 |
| 13 | Intellectual Property Office (IPO)（#18） | UK／Newport（Concept House, Duffryn） | 中 | 英國政府機關（規則 3-2）；官方 civil-service-careers 有 IPO「STEM and DDaT」職系頁，證實有 digital／data／technology 團隊；個別職缺未讀＝方向未驗證＝中。 | 高 | 本名在冊（1 列），但 IPO 屬 Civil Service，依官方 Civil Service Nationality Rules，Taiwan 國民一般不具任職資格（明確國籍限制＝高）；Civil Service Jobs 清單是驗證牆＝未檢查。 | 本名在冊（Skilled Worker，A rating）；GOV.UK《Civil Service Nationality Rules》（分析者 2026-12-02 只讀）：一般只有英國、愛爾蘭、Commonwealth 國民，以及特定 EEA、瑞士、土耳其國民具資格；Taiwan passport 不在其列（官方另有「有限例外」，Dennis 是否適用：未驗證） | 未檢查（Civil Service Jobs「Quick check needed」驗證牆，不等於沒有職缺） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 14 | Office for National Statistics (ONS)（#27） | UK／Newport（Cardiff Road, Duffryn） | 中 | 英國官方統計機關（規則 3-2）；careers.ons.gov.uk 有 Digital and Data 職系頁，證實有資料工程與數位團隊；個別職缺未讀＝方向未驗證＝中。 | 高 | 本名在冊（1 列），但 ONS 屬 Civil Service，依官方 Civil Service Nationality Rules，Taiwan 國民一般不具任職資格（明確國籍限制＝高）；Civil Service Jobs 清單是驗證牆＝未檢查。 | 本名在冊（Skilled Worker，A rating）；GOV.UK《Civil Service Nationality Rules》（分析者 2026-12-02 只讀）：一般只有英國、愛爾蘭、Commonwealth 國民，以及特定 EEA、瑞士、土耳其國民具資格；Taiwan passport 不在其列（官方另有「有限例外」，Dennis 是否適用：未驗證） | 未檢查（Civil Service Jobs 驗證牆；careers.ons.gov.uk 只有職系介紹） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 15 | Cloud Construct (Cloud Construct Ltd)（#25） | UK／Telford（Innovation Centre） | 中 | 客製軟體／AWS 顧問（軟體與雲端相關）；沒有工程職稱證據、規模小＝中（規則 3-6）。 | 高 | 本名不在冊＋官方頁聲明目前沒有空缺（當日快照）＝無贊助且無職缺＝高。 | 不在冊（BINCLOUD CONSTRUCTION LTD、Cloud Construction Control Limited 是不同公司） | 官方：目前無空缺（歡迎投遞履歷不等於在招職缺） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 16 | Silky Coders (Silky Coders Sp. z o.o.；LPP 集團)（#33） | PL／Gdańsk, Poland（Hybrid） | 中 | 服飾零售集團 LPP 的自有 IT／電商公司（規則 N：母集團本業是服飾零售，非純線上平台，上限中）；官方 DevOps Engineer（CI/CD、Terraform、Ansible、Kubernetes、AWS／GCP／Azure）技術上直接對口。 | 高 | 雇主自己的 silkycoders.com JD 要求波蘭語與英語（「Posługujesz się językiem polskim i angielskim…」），依規則 M 該職不計；其他列名職缺（Backend Java＋React、Senior PHP、Junior RPA）沒有讀全文，且 Java／PHP 依規則 O 不計＝沒有可計的對口職＝高（Run 2 量表：需要個人檔未列的語言）。 | 波蘭屬 EU：EU Blue Card 只標「相關」（規則 J）；搬遷／簽證文字未找到 | DevOps Engineer（Gdańsk／Warszawa Hybrid；LPP 站寫有效至 2027-02-28；官網要求波蘭語，規則 M，不計）；Backend Engineer (Java + React)、Senior PHP Engineer、Junior RPA Developer（未讀全文） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 17 | Appstellar（#30） | XK／Pristina, Kosovo | 中 | 雲端與 DevOps 服務公司（顧問型）；有已關閉的 DevOps Engineer 頁，但沒有現行工程職、法律名稱未在官網確認＝中。 | 高 | 官方 careers 明寫目前不在招聘（當日快照）＝沒有對口職缺或入口＝高（Run 2 量表；比照 Run 11 Profico）。 | 科索沃非 EU，不適用 EU Blue Card（這不等於不能合法工作）；搬遷／簽證文字未找到 | 官方：目前不在招聘；appstellar.io/careers/devops-engineer 已關閉，不計 | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 18 | Picsart (PicsArt, Inc.／“PIKSART” LLC)（#34） | AM／Yerevan, Armenia | 中 | 消費級創作／設計平台（軟體產品）；本輪沒有工程職稱證據（官方 0 個職缺）＝依規則 3-6 判中。 | 高 | 官方職涯頁渲染結果為 0 個職缺、Armenia 0 Open Role（當日快照）＝沒有對口職缺＝高。 | 亞美尼亞非 EU，不適用 EU Blue Card；官方「每年最多 60 天在另一國遠端」是工作彈性，不是搬遷或簽證方案 | 官方：0 個職缺（網站渲染結果，當日快照） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 19 | Gilson Gray (Gilson Gray LLP)（#2） | UK／Glasgow（160 West George Street）；職缺在 Edinburgh | 低 | 律師事務所（本業非軟體）；唯一 IT 職是 IT Support Analyst（第一／二線支援、Windows／Microsoft 365／PC hardware，AD／Entra ID／Intune 加分），屬桌面支援，低於 Dennis 層級、不是雲端／資安平台職＝低。 | 中 | Gilson Gray LLP 本名在冊（Edinburgh，1 列）；沒有對口職缺＝中。 | 本名在冊（Skilled Worker，A rating）；IT Support Analyst 頁未見贊助或 SC 字樣 | IT Support Analyst（Edinburgh，Permanent，日期未示；非對口） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 20 | INEOS Grangemouth（招聘法人未定）（#11） | UK／Grangemouth（Inchyra Road） | 低 | 石化製造（規則 N）；有站點 IT 應用與資料團隊的證據（IT Applications & Data Team Leader、Applications Support Engineer、SharePoint Developer），但全部已關閉，也不是雲端／資安平台職＝資料不足，判低（規則 3-2）。 | 中 | 登記冊有 INEOS Chemical Grangemouth Ltd，但職缺只寫 INEOS Grangemouth，CH 是 INEOS CHEMICALS GRANGEMOUTH LIMITED，另有 INEOS GRANGEMOUTH LIMITED（規則 C，條件式）；有官方招聘管道、清單未檢查＝中。 | sponsors_latest.csv（2026-11-27 版）：只有集團／條件式法人在冊，依規則 A/C 不計命中（INEOS Chemical Grangemouth Ltd，1 列） | 未檢查（ineos.com/careers/jobs 為 JS）；已讀的 Grangemouth IT 職全部已關閉 | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 21 | United Utilities（招聘法人未定）（#19） | UK／Warrington（Lingley Mere） | 低 | 供水公用事業（規則 N）；已讀的 Technology 職只有 Technology PMO Analyst（專案治理），沒有工程職證據＝資料不足，判低（規則 3-2）。 | 中 | United Utilities PLC 在冊，但官網法律頁是 United Utilities Group PLC、營運公司是 United Utilities Water Limited（皆不在冊），招聘法人未獨一確定（規則 C）；有官方招聘管道、Technology 清單是 cookie 牆＝中。 | sponsors_latest.csv（2026-11-27 版）：只有集團／條件式法人在冊，依規則 A/C 不計命中（United Utilities PLC，2 列） | Technology PMO Analyst（1284，截止 2026-12-10，非對口）；Technology 分類清單未檢查（SuccessFactors cookie 牆） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 22 | Xodus Group (Xodus Group Limited)（#14） | UK／Aberdeen（The Capitol Building, Union Street） | 低 | 能源顧問（規則 N：能源服務，上限中）；scout 提到 XAMIN 雲端資產資料平台，但官方 Workable 的 2 則職缺都是能源專業職，沒有軟體／雲端職證據＝資料不足，判低。 | 中 | 本名在冊（2 列）；沒有對口職缺＝中。 | 本名在冊（Skilled Worker＋GBM Senior or Specialist，A rating） | 未找到對口職（Workable API 兩則：Power Market Simulation/Forecasting Expert（US）、Principal Environmental Consultant（Aberdeen），都不計） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 23 | IMRANDD (Imrandd Ltd)（#15） | UK／Aberdeen（214 Union Street） | 低 | 資產完整性／資料與數位服務（能源服務，規則 N）；沒有已讀的軟體或雲端職＝資料不足，判低（規則 3-2）。 | 中 | 本名在冊（1 列）；Occupop 清單未檢查（規則 3-1：不影響贊助判斷）＝有贊助但沒有確認職缺＝中。 | 本名在冊（Skilled Worker，A rating） | 未檢查（imrandd.occupop-careers.com 是 JS，只載入殼頁） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 24 | Quarriers（#4） | UK／Glasgow（20 St Kenneth Drive） | 低 | 社會照護慈善機構；官方 ATS 沒有 IT 職＝資料不足，判低（規則 3-2）。 | 高 | 在冊但是 **Worker (B rating)**。GOV.UK「Your licence rating」頁：B 級期間「you will not be able to issue new certificates of sponsorship until you've made improvements and upgraded back to an A-rating」（分析者 2026-12-02 讀取）。目前實際上不能擔保新員工，又沒有對口職缺＝高（判斷，第十節）。 | 本名在冊但 B rating（Skilled Worker，1 列）：B 級期間不能發新的 CoS（GOV.UK 原文） | 未找到對口職（官方 ATS 預設搜尋「Sorry we are unable to find any roles matching your criteria」） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 25 | Indigo Unified Communications (Indigo E-Commerce Digital Limited)（#6） | UK／Glasgow（Baillieston，Glasgow Business Park） | 低 | 電信／MSP（管理式 IT）；唯一職缺是入門 First Line Technician（不需 IT 經驗、£25,420–£26,000、最好有英國駕照），不是對口職＝低。 | 高 | 本名不在冊（名冊其他 Indigo* 不是同一家）＋沒有對口職缺＝高。 | 不在冊 | First Line Technician（兩個名額，in person；非對口） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 26 | Anderson Strathern (Anderson Strathern LLP)（#1） | UK／Glasgow（George House, George Square） | 低 | 律師事務所；官方 vacancies 都是 Solicitor、Legal PA、Cashier、Paraplanner 等，沒有 IT 職證據＝資料不足，判低。 | 高 | 本名不在冊＋沒有對口職缺＝高。 | 不在冊 | 未找到對口職（官方 vacancies 皆為法律／行政職） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 27 | ng homes (North Glasgow Housing Association Limited)（#3） | UK／Glasgow（Reidhouse Street, Springburn） | 低 | 住房協會；官方 vacancies 是 Voids Manager、油漆、木工、水電，沒有 IT 職證據＝資料不足，判低。 | 高 | 本名（含 NG HOMES LIMITED）不在冊＋沒有對口職缺＝高。 | 不在冊 | 未找到對口職 | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 28 | Yellowcom (Yellow Com Limited)（#5） | UK／Glasgow（Baillieston，Springhill Parkway） | 低 | 商用電信供應商；careers 頁只有招募說明、沒有具體職稱＝資料不足，判低。 | 高 | 本名不在冊＋沒有確認職缺＝高。 | 不在冊 | 未找到對口職（careers 頁未列職稱；不等於雇主明寫沒有職缺） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 29 | Target Communications Group (Target Communications Group Limited)（#7） | UK／East Kilbride（Redwood Crescent） | 低 | 電信公司；官網沒有 careers 頁＝資料不足，判低。 | 高 | 本名不在冊＋沒有招聘管道＝高。 | 不在冊 | 未找到（官網沒有 careers／jobs 頁，該路徑 404；不等於已確認沒有職缺） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 30 | Muirhall Energy (Muirhall Energy Limited)（#8） | UK／Motherwell（Maxim, Parklands Avenue） | 低 | 陸上風電開發商（能源，規則 N）；沒有 IT 職證據＝資料不足，判低。 | 高 | 本名不在冊＋官方 current-vacancies 頁沒有列出職稱＝高。 | 不在冊 | 未找到（current-vacancies 頁未列職稱；不是頁面明寫沒有職缺） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 31 | Mear Technology (Mear Technology Limited)（#9） | UK／Livingston（Eliburn Office Park） | 低 | 小型 IT 支援／管理式服務商（管理式 IT）＝低。 | 高 | 本名不在冊＋官方職缺頁明寫目前沒有招募（當日快照）＝高。 | 不在冊 | 官方：目前沒有招募（當日快照） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 32 | Berwickshire Housing Association (Berwickshire Housing Association Limited)（#13） | UK／Eyemouth（38 Church Street；登記地 Duns） | 低 | 住房協會；曾有 ICT & Digital Transformation Lead（myjobscotland，已關閉），沒有現行 IT 職＝資料不足，判低。 | 高 | 本名不在冊＋官方 careers 明寫目前沒有職缺（當日快照）＝高。 | 不在冊 | 官方：目前沒有職缺（當日快照）；ICT & Digital Transformation Lead 已關閉，不計 | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 33 | Ailsa Reliability Solutions (Ailsa Reliability Solutions Ltd)（#16） | UK／Kilwinning（Montgomerie House, Byrehill） | 低 | 設備可靠度顧問，附 Ailsa Vision 監測平台；沒有軟體工程職證據、規模很小＝資料不足，判低。 | 高 | 本名不在冊（名冊上的 Ailsa* 是照護／診所）＋沒有列出職稱＝高。 | 不在冊 | 未找到（官網只有一般投遞說明，沒有職稱；本報告未聯絡公司） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |
| 34 | K2 atmitec (K2 atmitec s.r.o.)（#32） | CZ／Ostrava, Czechia | 低 | ERP 產品軟體（適配度量表：ERP 類判低）。 | 高 | 官方職缺頁寫目前團隊已滿（當日快照）＋招聘站是捷克文＝沒有對口職缺＝高。 | 捷克屬 EU：EU Blue Card 只標「相關」（規則 J）；搬遷／簽證文字未找到 | 官方：團隊已滿（當日快照） | 無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天 |

分布（不重複雇主）：適配 高 3／中 15／低 16；難度 低 1／中 14／高 19。組合：高／低 0、高／中 3、高／高 0、中／低 1、中／中 6、中／高 8、低／中 5、低／高 11。

---

## 四之二、時程與截止日（與難度分開，規則 3-3／F）

基準：分析日 2026-12-02（核實檢查日 2026-11-30）；MSc 開學 2027-09-01（距今 273 天）；畢業 2028-09-01（距今 639 天）。天數以 Python 計算（`gen/build.py`）。

**仍開放、有官方截止日的職缺**（0 則算對口；下表全部只作參考）：

| 職缺 | 截止日 | 距今 | 距開學 | 距畢業 |
|---|---|---:|---:|---:|
| Essex Solutions Architect（23305；截止日＝分析日，規則 3-4，不可行動；分析日 HTTP 403＝未檢查） | 2026-12-02 | 0 | 273 | 639 |
| Essex Network Programme Manager（只有搜尋卡摘要、未讀全文，verifier 未列入，不計） | 2026-12-06 | 4 | 269 | 635 |
| Essex Digital Support Analyst（24205；明文不擔保，規則 E／K；非對口） | 2026-12-08 | 6 | 267 | 633 |
| Essex Mobile Digital Support Analyst（24247；明文不擔保＋英國駕照；非對口） | 2026-12-08 | 6 | 267 | 633 |
| United Utilities Technology PMO Analyst（1284；非對口；法人條件式） | 2026-12-10 | 8 | 265 | 631 |
| M&G Technology Internship (Stirling)（R20892；明文不擔保＋既有工作權；規則 B） | 2026-12-31 | 29 | 244 | 610 |
| M&G Technology Data Graduate (Stirling)（R20951；明文不擔保；要求 2027 夏季畢業，規則 3-3） | 2026-12-31 | 29 | 244 | 610 |
| Silky Coders DevOps Engineer（LPP 站 Oferta ważna do；官網要求波蘭語，規則 M，不計） | 2027-02-28 | 88 | 185 | 551 |

**仍開放、只有刊登日（或沒有日期）的對口或接近職缺**，只作新鮮度參考（「距今」為負＝已刊登天數）：

| 職缺 | 日期（類型） | 距今 | 距開學 | 距畢業 |
|---|---|---:|---:|---:|
| Lead Forensics Cyber Security Engineer（明文不擔保，規則 E／K，不計） | 2026-11-20（Ashby publishedAt，Asia/Taipei） | -12 | 285 | 651 |
| Lead Forensics Cyber Security Lead（Remote；JD 未寫限制） | 2026-11-19（Ashby publishedAt 11-18T16:31Z，Asia/Taipei） | -13 | 286 | 652 |
| Lead Forensics Senior Database Administrator（明文不擔保；非對口） | 2026-10-08（Ashby publishedAt，Asia/Taipei） | -55 | 328 | 694 |
| PRA Group Head of Contact Technologies（22104；非對口） | 2026-10-27（Workday datePosted） | -36 | 309 | 675 |
| CDL Intermediate Platform Engineer（Pinpoint 554049；法人條件式，規則 C） | 2026-07-27（Pinpoint datePosted，Asia/Taipei） | -128 | 401 | 767 |
| Lead Forensics Staff Engineer（Portsmouth／Manchester Hub） | 2026-07-23（Ashby publishedAt，Asia/Taipei） | -132 | 405 | 771 |
| Third Kind Games Infrastructure Engineer（Leamington Spa Hybrid；分析者 2026-12-02 確認仍開放） | 日期未示 | — | — | — |
| Third Kind Games Senior Unreal Programmer（UK Remote；C++／Unreal） | 日期未示 | — | — | — |
| QinetiQ Malvern 7 則資安／雲端／平台職（SC／eDV，規則 T，不計） | 日期未示 | — | — | — |
| Gilson Gray IT Support Analyst（Edinburgh；非對口） | 日期未示 | — | — | — |
| Indigo First Line Technician（careers 頁 Last updated 2026-11-06；非對口） | 日期未示 | — | — | — |
| Krisp Staff DevOps Engineer（Armenia Hybrid） | 日期未示 | — | — | — |
| Avorix DevOps / Cloud Engineer／Senior Full-Stack Engineer（Tbilisi Hybrid） | 日期未示 | — | — | — |
| Juice Mid-Senior Software Engineer／NodeJs/PHP Software Developer（Rijeka；PHP 依規則 O） | 日期未示 | — | — | — |
| Silky Coders Backend Engineer (Java + React)／Senior PHP Engineer（Gdańsk；規則 O） | 日期未示 | — | — | — |

**已過期／已關閉／已無 JobPosting，不可申請（規則 3-4／P），只作為職能證據**：

| 職缺 | 截止／下架日 | 距開學 | 距畢業 |
|---|---|---:|---:|
| INEOS IT Applications & Data Team Leader（18528） | 2026-11-02（官方 closing date，applications closed） | 303 | 669 |
| INEOS Applications Support Engineer (IT)（17952） | 2026-09-17（官方 closing date，applications closed） | 349 | 715 |
| INEOS SharePoint Developer（17744） | 2026-03-17（官方 closing date，applications closed） | 533 | 899 |
| M&G Lead Engineer - Investment Data Platform（R16110）與舊 Technology Internship（R18237）（官方 URL 已無 JobPosting） | 日期未驗證 | — | — |
| PRA Customer Solutions Agent（22080；無 JobPosting） | 日期未驗證 | — | — |
| Berwickshire HA ICT & Digital Transformation Lead（myjobscotland，已關閉） | 日期未驗證 | — | — |
| Appstellar DevOps Engineer（官方頁已關閉） | 日期未驗證 | — | — |

**時程結論**：
- 所有現行職缺在 MSc 期間或畢業時都不會仍開放；Dennis 入學前在台灣，現在實際上沒有可行動的職缺。
- 對 Dennis 有用的是「這家公司會招此類職能」與持牌狀態：Lead Forensics（資安、TypeScript 全端，本名在冊）、Third Kind Games（基礎設施，本名在冊）、CDL（AWS 平台，法人條件式）、Essex（雲端／身分架構，本名在冊）、PRA（contact technology 平台）。
- M&G 的 Technology Data Graduate 要求 2027 夏季畢業，與 Dennis 2028-09 畢業不合（規則 3-3）；Technology Internship 結束後銜接的是 2028-09 的 Graduate Programme，時間點相合，但 2027 方案明文不擔保，2028 方案條件未驗證。
- 實際申請窗口：MSc 期間的 graduate 招募季（約 2027-09 至 2028-06，各公司日期未驗證），或畢業後走 Graduate visa。
- 歐洲職缺若在 MSc 前申請，與 2027-09 入學衝突（規則 F）；Krisp、Avorix 都是 Hybrid，遠端兼職是否可行：未驗證。

---

## 五、排除／存疑（規則 V；僅供參考評級，不進主表與 Top 10）

本輪**沒有**排除列。verified13 34 列全部「已確認營運」，分析者也沒有找到停業或解散證據。以下幾列看起來像存疑，但都不符合規則 V：

| # | 組織 | 看起來的疑點 | 本報告判定 |
|---:|---|---|---|
| 21 | Third Kind Games Limited | CH confirmation statement（到期 2026-11-08）11-30 仍顯示 overdue | CH 沒有停業紀錄，accounts 已申報，官網與職缺 2026-12-02 仍在（分析者重讀）；逾期申報不是停業，照常評級（中／低），列入第八節。 |
| 7 | Target Communications Group | 官網沒有 careers 頁（404） | CH 有紀錄、官網在線；沒有招聘頁不是停業證據，照常評級（低／高）。 |
| 30 | Appstellar | 法律名稱與登記號未在官網確認；Kosovo ARBK 未讀到紀錄 | 官網與 careers 頁在線；登記處「未檢查」不等於不存在，照常評級（中／高），列入第八節。 |
| 28 | Avorix | Georgia NAPR 未檢出紀錄；業務橫跨 AI、房地產、居留服務、飯店人力 | 官網、隱私與條款頁點名 AVORIX LLC，職缺頁在線；照常評級（中／中），法人列入第八節。 |

- 判定依 CH／各國登記／官網，不依 Maps 名稱或分類。
- scout 未列入的 MONY Group（Ewloe）、Scalable Solutions（Tbilisi）、Evonem（Pristina）、Loreburn、Hypercube、SBHA（Hawick listing Permanently closed）都沒有進入 TSV，不評級（第八節）。

---

## 六、逐家說明（依排名）


### 1. Lead Forensics (Lead Forensics Limited)（#24）｜Portsmouth（Cosham；多數職缺 Remote／Hybrid）

- **公司簡介**：Portsmouth 的 B2B 銷售情報 SaaS，CH 07158006 Active；同址另有較新的 Holdings 公司，職缺以 Lead Forensics 品牌發布。
- **適配度：高**：B2B SaaS（銷售情報平台；產品本身是自家軟體＝軟體業）；官方 Ashby 有 Cyber Security Engineer（on-prem 與 cloud、identity、endpoint 的實作資安）、Cyber Security Lead（約 60% hands-on 的 player-manager）、Staff Engineer（NodeJS microservices、TypeScript、AWS、DevSecOps），與 Dennis 的資安與雲端平台背景直接對口。
- **申請難度：中**：Lead Forensics Limited 本名在冊（2 列）。但最直接對口的個人貢獻職 Cyber Security Engineer 明寫「Candidates must be UK based and unfortunately we are unable to offer sponsorship」，Senior DBA 也寫「sponsorship is not available」。沒寫限制的 Cyber Security Lead 要求「proven background in leading cyber security across a business」，Staff Engineer 要求約 5 年以上 production TypeScript，Dennis 能否符合未驗證（規則 B 的精神）。依規則 E，公司層級判中，不判低（判斷，第十節）。
- **簽證／搬遷**：本名在冊（Skilled Worker＋GBM Senior or Specialist，A rating）；Cyber Security Engineer 與 Senior DBA 明文不擔保（規則 E／K，只套該兩職）；Cyber Security Lead、Staff Engineer、Software Development Manager 未見贊助或 SC 字樣（分析者 2026-12-02 讀 Ashby job-board API 全文，正反皆無）；Taiwan passport 資格：未驗證
- **對口開放職缺**：Cyber Security Engineer（Remote，2026-11-20 刊登，明文不擔保，不計）；Cyber Security Lead（Remote，2026-11-19 刊登，Asia/Taipei）；Staff Engineer（Portsmouth／Manchester Hub，2026-07-23 刊登）；Senior Database Administrator（明文不擔保，SQL Server，非對口）；Software Development Manager、Senior Data Scientist（非對口）
- **語言**：英語；未見非英語要求
- **時程**：各職無截止日；Cyber Security Lead 已刊登 13 天、Staff Engineer 132 天；Dennis 入學前在台灣，現職不可行動；快照距開學 273 天、距畢業 639 天
- **備註**：分析者 2026-12-02 重讀官方 Ashby job-board API：上述職缺都仍 isListed=true；Cyber Security Lead 與 Staff Engineer 全文沒有 sponsor／visa／right to work 字樣。
- **備註**：Cyber Security Lead 的 publishedAt 是 2026-11-18T16:31Z，換算 Asia/Taipei 是 2026-11-19 00:31；verifier 寫 11-18（第九節）。
- **備註**：Staff Engineer 已刊登 132 天（規則 P 照計並標註）；Manchester Hub 與 Cape Town 有同名職。
- **備註**：若 Cyber Security Lead 或 Staff Engineer 被視為 Dennis 可符合的對口職，字面上會是 高／低；本報告不這樣判，理由見第十節。
- **來源**：verified13.md #24；api.ashbyhq.com/posting-api/job-board/lead-forensics（分析者 2026-12-02 讀取）；jobs.ashbyhq.com/lead-forensics/ab54ec71…、58818647…、7585212d…、4a2da1fd…；CH 07158006；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 2. CDL (Cheshire Datasystems Limited；品牌 CDL Software)（#20）｜Stockport（Kings Reach Road；North West UK Hybrid）

- **公司簡介**：Stockport 的保險軟體公司，Cheshire Datasystems Limited（03991057）；控股公司 CDL Group Holdings Limited（04051544）同址。
- **適配度：高**：保險／金融軟體公司（自家產品＝軟體業）；官方 Intermediate Platform Engineer 是 AWS、IaC、CI/CD、operational automation，與 Dennis 的雲端平台背景直接對口。
- **申請難度：中**：有確認開放的對口職，但登記冊只有同址控股公司 CDL Group Holdings Limited；官網版權與隱私頁的法律名是 Cheshire Datasystems Limited（03991057），不在冊。規則 C：法人對應未證實，不評低＝中。
- **簽證／搬遷**：只有集團法人在冊（CDL Group Holdings Limited，Stockport，1 列）；JD 寫「you must therefore have proof of right to work in the UK」，屬錄用前的背景／信用審查（Zinc），沒有寫「unable to offer sponsorship」，本報告不套規則 T（判斷，第十節）；Taiwan passport 資格：未驗證
- **對口開放職缺**：Intermediate Platform Engineer（Pinpoint 554049，North West UK Hybrid，2026-07-27 刊登，無截止日；分析者 2026-12-02 確認仍可開啟）；Project Manager（非對口）
- **語言**：英語；未見非英語要求
- **時程**：Intermediate Platform Engineer 已刊登 128 天、無截止日；法人條件式；快照距開學 273 天、距畢業 639 天
- **備註**：「security checks」是 Zinc 背景調查（過去 3 年工作與居住紀錄＋信用查核），不是 SC／國安審查（verifier）。
- **備註**：官方薪資 £38,000–£42,000（verifier 引）；規則 U 只作旗標：本職 SOC 與 New Entrant 門檻的比較未驗證。
- **備註**：已刊登 128 天（規則 P 照計並標註）。
- **來源**：verified13.md #20；cdlsoftware.pinpointhq.com/en/jobs/554049（分析者 2026-12-02 讀取）；cdl.co.uk/careers/vacancies.html；CH 03991057、04051544；sponsors_latest.csv（2026-11-27 版）：只有集團／條件式法人在冊，依規則 A/C 不計命中

### 3. Krisp (Krisp Technologies, Inc.／“KRISP” LLC)（#29）｜Yerevan, Armenia

- **公司簡介**：語音降噪／會議 AI 公司；官網頁尾 Krisp Technologies, Inc.（美國），亞美尼亞登記處有 “KRISP” LLC（e-register.moj.am 50560844，verifier 已查）。
- **適配度：高**：即時語音 AI 平台（軟體產品）；官方 Staff DevOps Engineer：multi-cloud（AWS、Azure、Google Cloud、on-prem）、Kubernetes／EKS、Terraform／Ansible、CI/CD、observability，與 Dennis 的雲端平台背景直接對口（Staff 級，可能高於 Dennis 年資）。
- **申請難度：中**：Run 2 量表：有確認開放的對口職（規則 D 入口）；但 JD 沒寫語言要求，工作型態是 Armenia Hybrid，官方頁沒有任何搬遷／簽證／工作許可字樣＝至少一項缺失＝中。
- **簽證／搬遷**：亞美尼亞非 EU，不適用 EU Blue Card（這不等於不能合法工作）；搬遷／簽證文字未找到；careers 頁的「Work from anywhere」是工作型態，不是簽證支援；Taiwan passport 資格：未驗證
- **對口開放職缺**：Staff DevOps Engineer（Armenia, Hybrid；日期未示；分析者 2026-12-02 確認仍可開啟）；Senior Data Analyst、Senior GTM Engineer（非對口）
- **語言**：職缺以英文撰寫，未見語言要求；實際工作語言未驗證
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：招聘法人在 Inc. 與 LLC 之間未獨一確定。
- **備註**：亞美尼亞官方登記地址（Antarain 172）與 Maps（Marshal Baghramyan）不一致（verifier）。
- **來源**：verified13.md #29；krisp.ai/jobs/staff-devops-engineer/（分析者 2026-12-02 讀取）；krisp.ai/careers/；e-register.moj.am/en/companies/50560844；英國登記冊不適用（非英國雇主）

### 4. Third Kind Games (Third Kind Games Limited)（#21）｜Leamington Spa（The Old School, Holly Walk）

- **公司簡介**：2016 年由前 Activision 成員創立的 co-development 工作室，官方自述「over 120 strong across the UK」、是「a Virtuos Studio」；CH 10449910。
- **適配度：中**：遊戲 co-development 工作室（軟體業，規則 3-6；Virtuos 旗下）；官方 Infrastructure Engineer 內文是「Senior IT Infrastructure Engineer」：cloud、server、storage、networking、endpoint、automation／scripting、security policies、DR，並當 Service Desk 的升級窗口。屬基礎設施對口職，但偏工作室 IT 營運，JD 沒有列具體雲端或資安技術棧＝中（判斷，第十節）。
- **申請難度：低**：Third Kind Games Limited 本名在冊（1 列）＋官方確認開放的基礎設施職（JD 頁尾點名 Third Kind Games Ltd、Company Number 10449910，規則 C 滿足）＝低。
- **簽證／搬遷**：本名在冊（Skilled Worker，A rating）；Infrastructure Engineer JD 未見贊助、SC、right-to-work 字樣（verifier 2026-11-30；分析者 2026-12-02 重讀全文同）；Taiwan passport 資格：未驗證
- **對口開放職缺**：Infrastructure Engineer（Leamington Spa Hybrid，Permanent，日期未示；分析者 2026-12-02 確認仍開放）；Senior Unreal Programmer（UK Remote；C++／Unreal，非 Dennis 技術棧）
- **語言**：英語；未見非英語要求
- **時程**：Infrastructure Engineer 日期未示、無截止日；Dennis 入學前在台灣，現職不可行動；快照距開學 273 天、距畢業 639 天
- **備註**：CH 顯示 confirmation statement overdue（應於 2026-11-08 前完成，11-30 仍逾期；verifier）。逾期申報不是停業證據（規則 V 不觸發），但列入第八節。
- **備註**：若把 Infrastructure Engineer 視為與 Dennis 直接對口，本列會是 高／低，並與 Current Health 爭英國 Top 10 第 10 名（第七節敏感度）。
- **來源**：verified13.md #21；thirdkindgames.com/careers/infrastructure-engineer/（分析者 2026-12-02 讀取）；thirdkindgames.com/careers/senior-unreal-programmer/；CH 10449910；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 5. Essex County Council（#23）｜Chelmsford（County Hall 一帶；hybrid）

- **公司簡介**：Essex 郡議會；workingforessex.com 為官方招聘站。地方政府不屬 Civil Service，Civil Service Nationality Rules 不適用。
- **適配度：中**：地方政府（規則 3-2：只看有證據的 IT 職）；官方 Information Services／Essex Digital Service 有 Solutions Architect（cloud／SaaS、data、integration、identity、security），屬對口方向但偏架構治理＝中。
- **申請難度：中**：本名在冊（2 列）；Solutions Architect 截止日 2026-12-02 23:59＝分析日（規則 3-4，不可行動，不算確認開放）；兩則 Digital Support 職明文不擔保但都不是對口職（規則 K 只標註）＝中。
- **簽證／搬遷**：本名在冊（Skilled Worker；Temporary Worker Government Authorised Exchange，A rating）；Digital Support Analyst／Mobile Digital Support Analyst：「visa sponsorship is not available for this role」＋須有 current, unrestricted right to work；Solutions Architect 全文沒有同等句（verifier），不得推及；Taiwan passport 資格：未驗證
- **對口開放職缺**：Solutions Architect（23305，截止 2026-12-02，分析日 curl 403＝未檢查）；Digital Support Analyst（24205，截止 2026-12-08，明文不擔保，非對口）；Mobile Digital Support Analyst（24247，截止 2026-12-08，明文不擔保，需英國駕照，非對口）
- **語言**：英語；未見非英語要求
- **時程**：Solutions Architect 截止日＝分析日（規則 3-4，不可行動）；快照距開學 273 天、距畢業 639 天
- **備註**：官方搜尋另有 Network Programme Manager（截止 2026-12-06），只有搜尋卡摘要，verifier 未列入，本報告也不計。
- **備註**：myessex.csod.com 完整職缺庫：未檢查。
- **來源**：verified13.md #23；workingforessex.com/apply/solutions-architect-23305（分析者 2026-12-02 嘗試讀取，HTTP 403＝未檢查）；workingforessex.com/apply/digital-support-analyst-24205；workingforessex.com/apply/mobile-digital-support-analyst-24247；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 6. PRA Group (PRA Group (UK) Limited)（#10）｜Kilmarnock（HALO Enterprise & Innovation Centre）

- **公司簡介**：PRA Group 的英國法人，CH 04267803；同集團 PRA Group UK Portfolios Ltd 不是本列招聘法人。
- **適配度：中**：債權收購／金融服務（規則 N：本業非軟體，上限中）；有自家 contact technology 團隊：Head of Contact Technologies（Genesys Cloud 歐洲 Product Owner、platform availability／resilience／security），但屬資深產品／平台領導職，不是 Dennis 的工程主軸＝中。
- **申請難度：中**：本名在冊（2 列）；已讀官方職缺不是對口工程職（Head 級產品領導、Digital Campaign Manager）＝有贊助但缺對口職缺＝中。
- **簽證／搬遷**：本名在冊（Skilled Worker＋GBM Senior or Specialist，A rating）；已讀 JD 未見贊助或 SC 字樣（nationality 只在平等機會條款）；Taiwan passport 資格：未驗證
- **對口開放職缺**：Head of Contact Technologies（22104，2026-10-27 刊登，非對口）；Digital Campaign Manager（22103，非對口）；Workday 完整清單未檢查（API 400）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：Customer Solutions Agent（22080）頁面沒有 JobPosting，不計為開放（verifier）。
- **來源**：verified13.md #10；pra.wd1.myworkdayjobs.com/en-US/PRA_Europe_Careers/job/Head-of-Contact-Technologies_22104；…/Digital-Campaign-Manager_22103；CH 04267803；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 7. Kwalee (Kwalee Ltd)（#22）｜Leamington Spa（Southam Road）

- **公司簡介**：Leamington Spa 的遊戲公司，CH 07648078；Kwalee Labs Ltd 同址但不在冊，職缺以 Kwalee 品牌發布。
- **適配度：中**：手機與主機遊戲發行／開發商（軟體業）；官方 Lever 的英國職缺以 Game Designer、產品、成長、行銷、分析為主，沒有 software／cloud／DevOps／security 工程職稱＝依規則 3-6 判中。
- **申請難度：中**：本名在冊（1 列）；沒有英國對口職缺＝中。
- **簽證／搬遷**：本名在冊（Skilled Worker，A rating）；已讀職缺未見 SC 字樣；Taiwan passport 資格：未驗證
- **對口開放職缺**：英國：未找到對口工程職（Senior Data Analyst 等不計）；這不是「沒有職缺」
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #22；api.eu.lever.co/v0/postings/kwalee；CH 07648078；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 8. Accu (Accu Limited；Maps 名 Accu Components)（#26）｜Holmfirth（Huddersfield，Hope Bank Works）

- **公司簡介**：Huddersfield／Holmfirth 的工程零件電商，CH 08016434；Accu Global Limited（Doncaster）是不同公司。
- **適配度：中**：工程零件電商平台（規則 N：線上電商視為軟體）；但官方頁目前沒有任何工程職，DevOps 職只出現在聚合站（不計）＝沒有工程職證據，依規則 3-6 判中。
- **申請難度：中**：本名在冊（1 列）；官方職涯頁明寫目前沒有空缺（2026-11-30 當日快照）＝有贊助但缺職缺＝中。
- **簽證／搬遷**：本名在冊（Skilled Worker，A rating）；無現行 JD 可引用贊助字樣；Armed Forces Covenant 與 Defence Employer Recognition 是雇主承諾，不是 SC 要求；Taiwan passport 資格：未驗證
- **對口開放職缺**：官方：目前無空缺（當日快照）；聚合站 DevOps 職不當作官方職缺
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：brief 要求 Huddersfield 本輪補搜一次；本列是 C 組唯一的 Huddersfield 結果。
- **來源**：verified13.md #26；accu.co.uk/p/21-job-opportunities；CH 08016434；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 9. Avorix (AVORIX LLC)（#28）｜Tbilisi, Georgia

- **公司簡介**：Tbilisi 公司，官方隱私／條款寫 AVORIX LLC（24 Petre Iberi St）；Georgia NAPR 紀錄未檢查，法人編號未驗證。
- **適配度：中**：官方自述橫跨「AI & software engineering, real estate investment, residency & relocation, and hospitality staffing」，軟體只是其中一條業務線（規則 N 的精神）；官方 DevOps / Cloud Engineer（multi-region Kubernetes、GitOps、observability、AWS＋Terraform）與 Senior Full-Stack（React／Next.js、Node／Python）技術上直接對口，但公司規模與國家登記都未驗證＝中（判斷，第十節）。
- **申請難度：中**：Run 2 量表：有確認開放的對口職；但 DevOps 職沒寫語言要求，工作地 Tbilisi／Hybrid，沒有員工搬遷／簽證字樣＝中。
- **簽證／搬遷**：喬治亞非 EU，不適用 EU Blue Card（這不等於不能合法工作）；頁面的「residency & relocation」是對客戶的服務業務，不是員工簽證方案（verifier；分析者 2026-12-02 重讀同）；Taiwan passport 資格：未驗證
- **對口開放職缺**：DevOps / Cloud Engineer（Tbilisi／Hybrid）；Senior Full-Stack Engineer（Tbilisi／Hybrid）；Frontend Engineer（Remote）；QA／Test Automation、AI／ML Engineer——全部在 avorix.ge/jobs 單頁，沒有個別 permalink 與日期
- **語言**：職缺以英文撰寫，未見語言要求；實際工作語言未驗證（同頁接待員職寫 Fluent English required，不得套用到工程職）
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：工程職與房地產、飯店職同列一頁，沒有日期，是否為長期常駐的招募頁：未驗證。
- **來源**：verified13.md #28；avorix.ge/jobs（分析者 2026-12-02 讀取）；avorix.ge/privacy；avorix.ge/terms；英國登記冊不適用（非英國雇主）

### 10. Juice (Juice d.o.o.)（#31）｜Rijeka, Croatia（Hybrid）

- **公司簡介**：Juice d.o.o.，OIB 92263793945（FINA Info.BIZ Status Aktivan，verifier）；sudreg 法院登記介面未檢查。
- **適配度：中**：Web3／企業應用開發公司（軟體）；官方 Mid-Senior Software Engineer（AI-Augmented Development）是 Angular＋Node.js／PHP、PostgreSQL、MongoDB、BigQuery、基礎 AWS／GCP；另有 NodeJs/PHP Software Developer。屬軟體工程，但核心是前端＋Node／PHP，不是 Dennis 的 Go／雲端平台主軸，PHP 部分依規則 O＝中。
- **申請難度：中**：Run 2 量表：有開放的軟體職（入口，規則 D）、職缺頁是英文；但沒有搬遷／簽證字樣，工作地 Rijeka Hybrid＝中。
- **簽證／搬遷**：克羅埃西亞屬 EU：EU Blue Card 只標「相關」（規則 J）；搬遷／簽證文字未找到；Taiwan passport 資格：未驗證
- **對口開放職缺**：Mid-Senior Software Engineer, AI-Augmented Development (m/ž)（Rijeka Hybrid）；NodeJs/PHP Software Developer（地點未寫）——皆無日期
- **語言**：職缺以英文撰寫，未見語言要求；實際工作語言未驗證（(m/ž) 是性別標示，不是語言要求）
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #31；juice.com.hr/jobs/mid-senior-ai-augumented；juice.com.hr/jobs/nodejs-php-dev；infobiz.fina.hr OIB 92263793945；英國登記冊不適用（非英國雇主）

### 11. QinetiQ (Malvern；QinetiQ Limited／QinetiQ Group Plc)（#17）｜Malvern（Technology Centre, St Andrew's Road）

- **公司簡介**：英國國防科技集團的 Malvern 研究據點；QinetiQ Limited（03796233）與 QinetiQ Group Plc（04586941）。
- **適配度：中**：國防科技（規則 N：依職缺判斷）；Malvern 有 Junior Cyber Security Engineer、Senior Cloud Engineer、Senior Security Architect、Senior Platform／Infrastructure Engineer（eDV）等，職能對口，但全部附國安審查，Dennis 實際無法對應＝中。
- **申請難度：高**：**所有**已讀對口 JD 都要求 SC（willing to go through／eligible for SC, as a minimum）或 eDV（hold／Active eDV），並附「nationality or previous nationalities may affect the roles」通用句；依規則 T 全部不算對口現行職缺＝高（比照 Run 11 Thales）。另外，登記冊只有 QinetiQ Group Plc（Farnborough），招聘法人較可能是不在冊的 QinetiQ Limited（規則 A/C）。
- **簽證／搬遷**：只有集團法人在冊（QinetiQ Group Plc，Farnborough，3 列）；JD 要求 SC／eDV＋國籍限制（規則 T）；Taiwan passport 資格：未驗證
- **對口開放職缺**：Junior Cyber Security Engineer（SF20434，SC）；Senior Cloud Engineer（SF19441，SC）；Senior Security Architect（SF19490，SC）；Senior Platform Engineer（eDV，SF20744）；Senior Infrastructure Engineer（eDV，SF20571）；Cyber Security - eDV Required；Software & Embedded Software Engineer Opportunities（eDV）——全部規則 T，不計；皆無日期
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：Taiwan 國民能否取得 SC／eDV：未驗證；以 Dennis 2027-09 才入境的時程，居英年限類條件在 Graduate visa 期間難以滿足（規則 T 推論，同前幾輪）。
- **備註**：官方 Malvern 搜尋另有 Senior Cryptosecurity Engineer 等職，verifier 未讀 JD，本報告不補寫審查條件。
- **來源**：verified13.md #17；careers.qinetiq.com/job/Malvern-Junior-Cyber-Security-Engineer-Engl/1435010633/ 等 7 則官方 JD；CH 03796233、04586941；sponsors_latest.csv（2026-11-27 版）：只有集團／條件式法人在冊，依規則 A/C 不計命中

### 12. M&G (M&G PLC；Stirling／Kildean)（#12）｜Stirling（Kildean）

- **公司簡介**：英國資產管理集團，M&G PLC（11444019）；Stirling Kildean 是科技營運據點之一。
- **適配度：中**：資產管理／保險（規則 N：比照 Baillie Gifford，上限中）；Stirling 有 Technology 職能（Technology Internship、Technology Data Graduate）。
- **申請難度：高**：M & G PlC 本名在冊（London，2 列；Workday hiringOrganization＝M&G PLC）；但兩則 Stirling 科技職**都**明寫「unable to provide visa sponsorship」＋申請時須有 UK right to work（規則 K／T），等於所有已讀對口職都排除擔保＝高（規則 E 第二句）。
- **簽證／搬遷**：本名在冊（Skilled Worker＋GBM Senior or Specialist，A rating）；兩則 Stirling 職明文不擔保、要求既有工作權；Taiwan passport 資格：未驗證
- **對口開放職缺**：Technology Internship (Stirling)（R20892，截止 2026-12-31；明文不擔保；實習對象資格依規則 B 不符）；Technology Data Graduate (Stirling)（R20951，截止 2026-12-31；明文不擔保；要求 2027 夏季畢業，與 Dennis 2028-09 畢業不合，規則 3-3）
- **語言**：英語；未見非英語要求
- **時程**：兩職截止 2026-12-31（距今 29 天），但明文不擔保且資格／時程不合；快照距開學 273 天、距畢業 639 天
- **備註**：Internship 結束後可申請 2028-09 起的 Technology Graduate Programme；時間點與 Dennis 畢業相合，但 2028 方案的贊助條件：未驗證（本輪只讀到 2027 方案「不擔保」）。
- **備註**：Lead Engineer - Investment Data Platform（R16110）、舊 Internship R18237 與聚合站 Lead Python Developer：官方 URL 已無 JobPosting，不計（verifier）。
- **備註**：登記冊寫法「M & G PlC」與 CH「M&G PLC」只差空白與大小寫，本報告同意命中（第九節）。
- **來源**：verified13.md #12；mgpru.wd3.myworkdayjobs.com/…/Technology-Internship--Stirling-_R20892；…/Technology-Data-Graduate--Stirling-_R20951；CH 11444019；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 13. Intellectual Property Office (IPO)（#18）｜Newport（Concept House, Duffryn）

- **公司簡介**：英國智慧財產局，DSIT 轄下的 executive agency，總部 Newport。
- **適配度：中**：英國政府機關（規則 3-2）；官方 civil-service-careers 有 IPO「STEM and DDaT」職系頁，證實有 digital／data／technology 團隊；個別職缺未讀＝方向未驗證＝中。
- **申請難度：高**：本名在冊（1 列），但 IPO 屬 Civil Service，依官方 Civil Service Nationality Rules，Taiwan 國民一般不具任職資格（明確國籍限制＝高）；Civil Service Jobs 清單是驗證牆＝未檢查。
- **簽證／搬遷**：本名在冊（Skilled Worker，A rating）；GOV.UK《Civil Service Nationality Rules》（分析者 2026-12-02 只讀）：一般只有英國、愛爾蘭、Commonwealth 國民，以及特定 EEA、瑞士、土耳其國民具資格；Taiwan passport 不在其列（官方另有「有限例外」，Dennis 是否適用：未驗證）
- **對口開放職缺**：未檢查（Civil Service Jobs「Quick check needed」驗證牆，不等於沒有職缺）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：持牌只代表機關可擔保；國籍規則是另一道獨立門檻，持牌不能克服它。
- **備註**：國籍規則的「有限例外」（如特定家屬身分）本報告未逐項核對。
- **來源**：verified13.md #18；civil-service-careers.gov.uk/departments/working_for_ipo/ipo-stem-and-ddat/；gov.uk/government/publications/nationality-rules（分析者 2026-12-02 讀取）；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 14. Office for National Statistics (ONS)（#27）｜Newport（Cardiff Road, Duffryn）

- **公司簡介**：英國統計局（UK Statistics Authority 的執行機關），主要據點 Newport。
- **適配度：中**：英國官方統計機關（規則 3-2）；careers.ons.gov.uk 有 Digital and Data 職系頁，證實有資料工程與數位團隊；個別職缺未讀＝方向未驗證＝中。
- **申請難度：高**：本名在冊（1 列），但 ONS 屬 Civil Service，依官方 Civil Service Nationality Rules，Taiwan 國民一般不具任職資格（明確國籍限制＝高）；Civil Service Jobs 清單是驗證牆＝未檢查。
- **簽證／搬遷**：本名在冊（Skilled Worker，A rating）；GOV.UK《Civil Service Nationality Rules》（分析者 2026-12-02 只讀）：一般只有英國、愛爾蘭、Commonwealth 國民，以及特定 EEA、瑞士、土耳其國民具資格；Taiwan passport 不在其列（官方另有「有限例外」，Dennis 是否適用：未驗證）
- **對口開放職缺**：未檢查（Civil Service Jobs 驗證牆；careers.ons.gov.uk 只有職系介紹）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：verified13 的 ONS 來源列混入一條 IPO recruitment URL（第九節）。
- **來源**：verified13.md #27；careers.ons.gov.uk/find-your-role/digital-and-data-roles/；gov.uk/government/publications/nationality-rules（分析者 2026-12-02 讀取）；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 15. Cloud Construct (Cloud Construct Ltd)（#25）｜Telford（Innovation Centre）

- **公司簡介**：Telford 的軟體／AWS 顧問公司，CH 08133882。
- **適配度：中**：客製軟體／AWS 顧問（軟體與雲端相關）；沒有工程職稱證據、規模小＝中（規則 3-6）。
- **申請難度：高**：本名不在冊＋官方頁聲明目前沒有空缺（當日快照）＝無贊助且無職缺＝高。
- **簽證／搬遷**：不在冊（BINCLOUD CONSTRUCTION LTD、Cloud Construction Control Limited 是不同公司）；Taiwan passport 資格：未驗證
- **對口開放職缺**：官方：目前無空缺（歡迎投遞履歷不等於在招職缺）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #25；cloudconstruct.co.uk/why-work-for-cloud-construct-current-vacancies/；CH 08133882；本名登記冊查無（sponsors_latest.csv，2026-11-27 版）

### 16. Silky Coders (Silky Coders Sp. z o.o.；LPP 集團)（#33）｜Gdańsk, Poland（Hybrid）

- **公司簡介**：LPP SA 全資的軟體公司，KRS 0000896121（verifier 以司法部 api-krs 官方 Odpis 確認唯一股東為 LPP SA）。
- **適配度：中**：服飾零售集團 LPP 的自有 IT／電商公司（規則 N：母集團本業是服飾零售，非純線上平台，上限中）；官方 DevOps Engineer（CI/CD、Terraform、Ansible、Kubernetes、AWS／GCP／Azure）技術上直接對口。
- **申請難度：高**：雇主自己的 silkycoders.com JD 要求波蘭語與英語（「Posługujesz się językiem polskim i angielskim…」），依規則 M 該職不計；其他列名職缺（Backend Java＋React、Senior PHP、Junior RPA）沒有讀全文，且 Java／PHP 依規則 O 不計＝沒有可計的對口職＝高（Run 2 量表：需要個人檔未列的語言）。
- **簽證／搬遷**：波蘭屬 EU：EU Blue Card 只標「相關」（規則 J）；搬遷／簽證文字未找到；Taiwan passport 資格：未驗證
- **對口開放職缺**：DevOps Engineer（Gdańsk／Warszawa Hybrid；LPP 站寫有效至 2027-02-28；官網要求波蘭語，規則 M，不計）；Backend Engineer (Java + React)、Senior PHP Engineer、Junior RPA Developer（未讀全文）
- **語言**：官網 DevOps JD 要求波蘭語＋英語；LPP 集團站同一職只寫英語（兩份官方文字不一致，本報告以雇主自己的官網為準）
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：若以 LPP 站版本（只寫英語）為準，DevOps 職可計入，本列會是 中／中。
- **來源**：verified13.md #33；silkycoders.com/oferta-pracy/devops-engineer.html；lpp.com/kariera/oferty-pracy/devops-engineer-1771811/；api-krs.ms.gov.pl KRS 0000896121；英國登記冊不適用（非英國雇主）

### 17. Appstellar（#30）｜Pristina, Kosovo

- **公司簡介**：Pristina 的雲端／DevOps 服務公司；Kosovo ARBK 紀錄未讀到＝國家登記未檢查，法律名稱與登記號未驗證。
- **適配度：中**：雲端與 DevOps 服務公司（顧問型）；有已關閉的 DevOps Engineer 頁，但沒有現行工程職、法律名稱未在官網確認＝中。
- **申請難度：高**：官方 careers 明寫目前不在招聘（當日快照）＝沒有對口職缺或入口＝高（Run 2 量表；比照 Run 11 Profico）。
- **簽證／搬遷**：科索沃非 EU，不適用 EU Blue Card（這不等於不能合法工作）；搬遷／簽證文字未找到；Taiwan passport 資格：未驗證
- **對口開放職缺**：官方：目前不在招聘；appstellar.io/careers/devops-engineer 已關閉，不計
- **語言**：職缺以英文撰寫，未見語言要求；實際工作語言未驗證
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #30；appstellar.io/careers；appstellar.io/careers/devops-engineer；英國登記冊不適用（非英國雇主）

### 18. Picsart (PicsArt, Inc.／“PIKSART” LLC)（#34）｜Yerevan, Armenia

- **公司簡介**：PicsArt, Inc.（頁尾）；亞美尼亞登記處有 “PIKSART” LLC（e-register.moj.am 49263567，verifier 已查）。
- **適配度：中**：消費級創作／設計平台（軟體產品）；本輪沒有工程職稱證據（官方 0 個職缺）＝依規則 3-6 判中。
- **申請難度：高**：官方職涯頁渲染結果為 0 個職缺、Armenia 0 Open Role（當日快照）＝沒有對口職缺＝高。
- **簽證／搬遷**：亞美尼亞非 EU，不適用 EU Blue Card；官方「每年最多 60 天在另一國遠端」是工作彈性，不是搬遷或簽證方案；Taiwan passport 資格：未驗證
- **對口開放職缺**：官方：0 個職缺（網站渲染結果，當日快照）
- **語言**：職缺以英文撰寫，未見語言要求；實際工作語言未驗證
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：英國登記冊另有 PICSART UK LIMITED（London，2 列）：是英國子公司，不是本列 Yerevan 招聘法人，不計（規則 A）；官方 FAQ 也把 London 列為辦公室之一，日後若出現 London 職缺可另評。
- **來源**：verified13.md #34；picsart.com/careers/jobs/；picsart.com/careers/locations/；e-register.moj.am/en/companies/49263567；英國登記冊不適用（非英國雇主）

### 19. Gilson Gray (Gilson Gray LLP)（#2）｜Glasgow（160 West George Street）；職缺在 Edinburgh

- **公司簡介**：蘇格蘭律師事務所，Gilson Gray LLP（SO304731）；姊妹公司 Gilson Gray (England) Limited（Lincoln）也在冊，但不是本列招聘法人。
- **適配度：低**：律師事務所（本業非軟體）；唯一 IT 職是 IT Support Analyst（第一／二線支援、Windows／Microsoft 365／PC hardware，AD／Entra ID／Intune 加分），屬桌面支援，低於 Dennis 層級、不是雲端／資安平台職＝低。
- **申請難度：中**：Gilson Gray LLP 本名在冊（Edinburgh，1 列）；沒有對口職缺＝中。
- **簽證／搬遷**：本名在冊（Skilled Worker，A rating）；IT Support Analyst 頁未見贊助或 SC 字樣；Taiwan passport 資格：未驗證
- **對口開放職缺**：IT Support Analyst（Edinburgh，Permanent，日期未示；非對口）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：verifier 把 IT Support Analyst 列為「符合職缺」；本報告不計為對口（第九節）。
- **來源**：verified13.md #2；gilsongray.co.uk/vacancy/it-support-analyst/；CH SO304731；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 20. INEOS Grangemouth（招聘法人未定）（#11）｜Grangemouth（Inchyra Road）

- **公司簡介**：INEOS 在 Grangemouth 的石化據點，多個法人並存（06981897、08698417 等）。
- **適配度：低**：石化製造（規則 N）；有站點 IT 應用與資料團隊的證據（IT Applications & Data Team Leader、Applications Support Engineer、SharePoint Developer），但全部已關閉，也不是雲端／資安平台職＝資料不足，判低（規則 3-2）。
- **申請難度：中**：登記冊有 INEOS Chemical Grangemouth Ltd，但職缺只寫 INEOS Grangemouth，CH 是 INEOS CHEMICALS GRANGEMOUTH LIMITED，另有 INEOS GRANGEMOUTH LIMITED（規則 C，條件式）；有官方招聘管道、清單未檢查＝中。
- **簽證／搬遷**：sponsors_latest.csv（2026-11-27 版）：只有集團／條件式法人在冊，依規則 A/C 不計命中（INEOS Chemical Grangemouth Ltd，1 列）；Taiwan passport 資格：未驗證
- **對口開放職缺**：未檢查（ineos.com/careers/jobs 為 JS）；已讀的 Grangemouth IT 職全部已關閉
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #11；careers.ineos.com/jobs/it-applications-data-team-leader_18528/details 等；CH 06981897、08698417；sponsors_latest.csv（2026-11-27 版）：只有集團／條件式法人在冊，依規則 A/C 不計命中

### 21. United Utilities（招聘法人未定）（#19）｜Warrington（Lingley Mere）

- **公司簡介**：英格蘭西北部供水公司；United Utilities PLC（02366616）、Group PLC（06559020）、Water Limited（02366678）同在 Warrington 園區。
- **適配度：低**：供水公用事業（規則 N）；已讀的 Technology 職只有 Technology PMO Analyst（專案治理），沒有工程職證據＝資料不足，判低（規則 3-2）。
- **申請難度：中**：United Utilities PLC 在冊，但官網法律頁是 United Utilities Group PLC、營運公司是 United Utilities Water Limited（皆不在冊），招聘法人未獨一確定（規則 C）；有官方招聘管道、Technology 清單是 cookie 牆＝中。
- **簽證／搬遷**：sponsors_latest.csv（2026-11-27 版）：只有集團／條件式法人在冊，依規則 A/C 不計命中（United Utilities PLC，2 列）；Taiwan passport 資格：未驗證
- **對口開放職缺**：Technology PMO Analyst（1284，截止 2026-12-10，非對口）；Technology 分類清單未檢查（SuccessFactors cookie 牆）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：Technology 清單未檢查，不得寫成只有 PMO 一職。
- **來源**：verified13.md #19；careers.unitedutilities.com/job/Technology-PMO-Analyst/1284-en_GB/；CH 02366616、06559020、02366678；sponsors_latest.csv（2026-11-27 版）：只有集團／條件式法人在冊，依規則 A/C 不計命中

### 22. Xodus Group (Xodus Group Limited)（#14）｜Aberdeen（The Capitol Building, Union Street）

- **公司簡介**：Aberdeen 的能源與能源轉型顧問公司，CH SC286421。
- **適配度：低**：能源顧問（規則 N：能源服務，上限中）；scout 提到 XAMIN 雲端資產資料平台，但官方 Workable 的 2 則職缺都是能源專業職，沒有軟體／雲端職證據＝資料不足，判低。
- **申請難度：中**：本名在冊（2 列）；沒有對口職缺＝中。
- **簽證／搬遷**：本名在冊（Skilled Worker＋GBM Senior or Specialist，A rating）；Taiwan passport 資格：未驗證
- **對口開放職缺**：未找到對口職（Workable API 兩則：Power Market Simulation/Forecasting Expert（US）、Principal Environmental Consultant（Aberdeen），都不計）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #14；apply.workable.com/api/v1/widget/accounts/xodus-group；CH SC286421；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 23. IMRANDD (Imrandd Ltd)（#15）｜Aberdeen（214 Union Street）

- **公司簡介**：Aberdeen 的資產完整性與數位服務公司，CH SC512739。
- **適配度：低**：資產完整性／資料與數位服務（能源服務，規則 N）；沒有已讀的軟體或雲端職＝資料不足，判低（規則 3-2）。
- **申請難度：中**：本名在冊（1 列）；Occupop 清單未檢查（規則 3-1：不影響贊助判斷）＝有贊助但沒有確認職缺＝中。
- **簽證／搬遷**：本名在冊（Skilled Worker，A rating）；Taiwan passport 資格：未驗證
- **對口開放職缺**：未檢查（imrandd.occupop-careers.com 是 JS，只載入殼頁）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #15；imrandd.com/careers；CH SC512739；sponsors_latest.csv（2026-11-27 版，本報告重查命中）

### 24. Quarriers（#4）｜Glasgow（20 St Kenneth Drive）

- **公司簡介**：蘇格蘭社會照護慈善機構，CH SC014361；Scottish Charity SC001960。
- **適配度：低**：社會照護慈善機構；官方 ATS 沒有 IT 職＝資料不足，判低（規則 3-2）。
- **申請難度：高**：在冊但是 **Worker (B rating)**。GOV.UK「Your licence rating」頁：B 級期間「you will not be able to issue new certificates of sponsorship until you've made improvements and upgraded back to an A-rating」（分析者 2026-12-02 讀取）。目前實際上不能擔保新員工，又沒有對口職缺＝高（判斷，第十節）。
- **簽證／搬遷**：本名在冊但 B rating（Skilled Worker，1 列）：B 級期間不能發新的 CoS（GOV.UK 原文）；Taiwan passport 資格：未驗證
- **對口開放職缺**：未找到對口職（官方 ATS 預設搜尋「Sorry we are unable to find any roles matching your criteria」）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **備註**：B rating 是過渡評級，恢復 A 後可再發 CoS；何時恢復：未驗證。
- **來源**：verified13.md #4；careers.quarriers.org.uk；gov.uk/uk-visa-sponsorship-employers/your-licence-rating（分析者 2026-12-02 讀取）；CH SC014361；sponsors_latest.csv（2026-11-27 版，本報告重查命中）（B rating）

### 25. Indigo Unified Communications (Indigo E-Commerce Digital Limited)（#6）｜Glasgow（Baillieston，Glasgow Business Park）

- **公司簡介**：Indigo E-Commerce Digital Limited（SC599200）的 trading name。
- **適配度：低**：電信／MSP（管理式 IT）；唯一職缺是入門 First Line Technician（不需 IT 經驗、£25,420–£26,000、最好有英國駕照），不是對口職＝低。
- **申請難度：高**：本名不在冊（名冊其他 Indigo* 不是同一家）＋沒有對口職缺＝高。
- **簽證／搬遷**：不在冊；Taiwan passport 資格：未驗證
- **對口開放職缺**：First Line Technician（兩個名額，in person；非對口）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #6；indigocomms.co.uk/about-us/careers/；CH SC599200；本名登記冊查無（sponsors_latest.csv，2026-11-27 版）

### 26. Anderson Strathern (Anderson Strathern LLP)（#1）｜Glasgow（George House, George Square）

- **公司簡介**：蘇格蘭律師事務所，Anderson Strathern LLP（SO301485），註冊地 Edinburgh。
- **適配度：低**：律師事務所；官方 vacancies 都是 Solicitor、Legal PA、Cashier、Paraplanner 等，沒有 IT 職證據＝資料不足，判低。
- **申請難度：高**：本名不在冊＋沒有對口職缺＝高。
- **簽證／搬遷**：不在冊；Taiwan passport 資格：未驗證
- **對口開放職缺**：未找到對口職（官方 vacancies 皆為法律／行政職）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #1；andersonstrathern.co.uk/careers/vacancies/；CH SO301485；本名登記冊查無（sponsors_latest.csv，2026-11-27 版）

### 27. ng homes (North Glasgow Housing Association Limited)（#3）｜Glasgow（Reidhouse Street, Springburn）

- **公司簡介**：Mutuals 1865 RS（SP1865RS）、charity SC030635；子公司 NG HOMES LIMITED（SC430471）。
- **適配度：低**：住房協會；官方 vacancies 是 Voids Manager、油漆、木工、水電，沒有 IT 職證據＝資料不足，判低。
- **申請難度：高**：本名（含 NG HOMES LIMITED）不在冊＋沒有對口職缺＝高。
- **簽證／搬遷**：不在冊；Taiwan passport 資格：未驗證
- **對口開放職缺**：未找到對口職
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #3；nghomes.net/vacancies/；mutuals.fca.org.uk 16082；本名登記冊查無（sponsors_latest.csv，2026-11-27 版）

### 28. Yellowcom (Yellow Com Limited)（#5）｜Glasgow（Baillieston，Springhill Parkway）

- **公司簡介**：Yellow Com Limited（SC311729）。
- **適配度：低**：商用電信供應商；careers 頁只有招募說明、沒有具體職稱＝資料不足，判低。
- **申請難度：高**：本名不在冊＋沒有確認職缺＝高。
- **簽證／搬遷**：不在冊；Taiwan passport 資格：未驗證
- **對口開放職缺**：未找到對口職（careers 頁未列職稱；不等於雇主明寫沒有職缺）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #5；yellowcom.co.uk/careers/；CH SC311729；本名登記冊查無（sponsors_latest.csv，2026-11-27 版）

### 29. Target Communications Group (Target Communications Group Limited)（#7）｜East Kilbride（Redwood Crescent）

- **公司簡介**：Target Communications Group Limited（SC669543）。
- **適配度：低**：電信公司；官網沒有 careers 頁＝資料不足，判低。
- **申請難度：高**：本名不在冊＋沒有招聘管道＝高。
- **簽證／搬遷**：不在冊；Taiwan passport 資格：未驗證
- **對口開放職缺**：未找到（官網沒有 careers／jobs 頁，該路徑 404；不等於已確認沒有職缺）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #7；target-comms.co.uk；CH SC669543；本名登記冊查無（sponsors_latest.csv，2026-11-27 版）

### 30. Muirhall Energy (Muirhall Energy Limited)（#8）｜Motherwell（Maxim, Parklands Avenue）

- **公司簡介**：Muirhall Energy Limited（SC355143）；同址另有關係企業。
- **適配度：低**：陸上風電開發商（能源，規則 N）；沒有 IT 職證據＝資料不足，判低。
- **申請難度：高**：本名不在冊＋官方 current-vacancies 頁沒有列出職稱＝高。
- **簽證／搬遷**：不在冊；Taiwan passport 資格：未驗證
- **對口開放職缺**：未找到（current-vacancies 頁未列職稱；不是頁面明寫沒有職缺）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #8；muirhallenergy.co.uk/careers/current-vacancies；CH SC355143；本名登記冊查無（sponsors_latest.csv，2026-11-27 版）

### 31. Mear Technology (Mear Technology Limited)（#9）｜Livingston（Eliburn Office Park）

- **公司簡介**：Mear Technology Limited（SC404950）。
- **適配度：低**：小型 IT 支援／管理式服務商（管理式 IT）＝低。
- **申請難度：高**：本名不在冊＋官方職缺頁明寫目前沒有招募（當日快照）＝高。
- **簽證／搬遷**：不在冊；Taiwan passport 資格：未驗證
- **對口開放職缺**：官方：目前沒有招募（當日快照）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #9；meartechnology.co.uk/job-vacancies/；CH SC404950；本名登記冊查無（sponsors_latest.csv，2026-11-27 版）

### 32. Berwickshire Housing Association (Berwickshire Housing Association Limited)（#13）｜Eyemouth（38 Church Street；登記地 Duns）

- **公司簡介**：Mutuals 2482 RS（SP2482RS）、charity SC042342；官網已改為 bhahomes.org.uk。
- **適配度：低**：住房協會；曾有 ICT & Digital Transformation Lead（myjobscotland，已關閉），沒有現行 IT 職＝資料不足，判低。
- **申請難度：高**：本名不在冊＋官方 careers 明寫目前沒有職缺（當日快照）＝高。
- **簽證／搬遷**：不在冊；Taiwan passport 資格：未驗證
- **對口開放職缺**：官方：目前沒有職缺（當日快照）；ICT & Digital Transformation Lead 已關閉，不計
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #13；bhahomes.org.uk/careers/；mutuals.fca.org.uk 9659；本名登記冊查無（sponsors_latest.csv，2026-11-27 版）

### 33. Ailsa Reliability Solutions (Ailsa Reliability Solutions Ltd)（#16）｜Kilwinning（Montgomerie House, Byrehill）

- **公司簡介**：Ailsa Reliability Solutions Ltd（SC674407）；官網、Maps、CH 地址三者不一致但公司號相同。
- **適配度：低**：設備可靠度顧問，附 Ailsa Vision 監測平台；沒有軟體工程職證據、規模很小＝資料不足，判低。
- **申請難度：高**：本名不在冊（名冊上的 Ailsa* 是照護／診所）＋沒有列出職稱＝高。
- **簽證／搬遷**：不在冊；Taiwan passport 資格：未驗證
- **對口開放職缺**：未找到（官網只有一般投遞說明，沒有職稱；本報告未聯絡公司）
- **語言**：英語；未見非英語要求
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #16；ailsareliabilitysolutions.com；CH SC674407；本名登記冊查無（sponsors_latest.csv，2026-11-27 版）

### 34. K2 atmitec (K2 atmitec s.r.o.)（#32）｜Ostrava, Czechia

- **公司簡介**：K2 atmitec s.r.o.，IČO 42767717（ARES AKTIVNI，verifier）。
- **適配度：低**：ERP 產品軟體（適配度量表：ERP 類判低）。
- **申請難度：高**：官方職缺頁寫目前團隊已滿（當日快照）＋招聘站是捷克文＝沒有對口職缺＝高。
- **簽證／搬遷**：捷克屬 EU：EU Blue Card 只標「相關」（規則 J）；搬遷／簽證文字未找到；Taiwan passport 資格：未驗證
- **對口開放職缺**：官方：團隊已滿（當日快照）
- **語言**：招聘站為捷克文；沒有現行職缺可判斷語言要求（規則 M 不套用）
- **時程**：無現行可行動截止日；快照（2026-12-02）距開學 273 天、距畢業 639 天
- **來源**：verified13.md #32；tym.k2.cz/kariera；ares.gov.cz IČO 42767717；英國登記冊不適用（非英國雇主）

---

## 七、跨輪比較：Run 1–Run 13

### 十三輪規模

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
| **Run 13** | **34** | **34 列／34 雇主** | **0** | **Lead Forensics、CDL、Krisp（高／中）；Third Kind Games（中／低）** |
| 合計 | 462 列 | — | — | 以列計，不是不重複雇主數 |

**英國難度「低」累計**：
- Run 4：FanDuel
- Run 6：五家
- Run 7：三家
- Run 8：ENSEK（高／低）、OQC（中／低）
- Run 9：無
- Run 10：Ripjar（高／低，有條件）、Next（中／低，有條件）
- Run 11：無
- Run 12：Current Health、SSTL（皆 高／低，有條件）
- **Run 13：Third Kind Games（中／低）**。Lead Forensics 字面上可能是低，但本報告判中（第十節）。

### 更新後英國 Top 10（十三輪合併，英國且有贊助者）

方法：沿用 Run 2–12。適配優先，同級看贊助與確認開放的對口職缺；規則 W：本輪新的 高／低 排在前幾輪的 高／中 之前；同為 高／低 時依證據強度排序（明寫可擔保 > 有條件的低）；前幾輪條目之間的相對順序不變。

本輪**沒有新的 高／低**，所以 Top 10 與 Run 12 完全相同。

| 總排名 | 公司 | 輪次 | 適配／難度 | 理由 |
|---:|---|---|:-:|---|
| 1 | Monzo | Run 6 | 高／低 | 職缺明寫「We can sponsor visas」 |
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
- **登記冊健全性檢查**（2026-11-27 版，`gen/regcheck.py`）：上表 10 家與前三候補（SSTL、Starling Bank、Version 1）的本名都仍在冊、都是 A rating。這只是確認持牌狀態，**沒有**重新核對各家的職缺（前幾輪條目的職缺證據維持原輪次的快照）。
- **候補（節錄）**：
  - 第一候補：**SSTL**（Run 12，高／低，有條件）。
  - 第二候補：**Starling Bank**（Run 6，高／低，Engine 法人未驗證，有條件）。
  - 第三候補：**Version 1**（Run 6，高／低，規則 S 封閉集合，有條件）。
  - 其後依序（高／中）：Texaport、Spire、Proofpoint、Bellrock、AAC Clyde Space、Skyscanner、Scott Logic、Waracle、Made Tech、Wise、Rapid7、Pulsion、Encompass、Revolut、Kainos、Datactics、Data Intellect、Copper、Crypto Facilities、Amazon Development Centre Scotland、Aiimi、Epos Now、Connexin、**Lead Forensics（Run 13，高／中）**。
  - 再其後：OQC（中／低）、Barclays（中／低）、Next（Run 10，中／低，有條件）、**Third Kind Games（Run 13，中／低）**、JPMorgan／Lloyds（中／中）、Scottish Water、Met Office（中／中）、Run 10 的 Pulsant 與大學列（中／中）、Run 11 的 Siemens Energy、Rolls-Royce、Capgemini UK、Huawei R&D、Double Eleven、STAR-Dundee（中／中）、Run 12 的 Hello Games、YBS、Arnold Clark、Allstate NI、Speech Graphics、Space Intelligence、Smarter Grid、Unit4、Nationwide、Asset55（中／中）。
  - **Run 13 新增（中／中，本名在冊）**，接在最後，依證據強度：Essex County Council（有對口方向的 Solutions Architect，但截止日＝分析日）、PRA Group（有 contact technology 平台職，非對口）、Kwalee、Accu。
  - **不列候補**：CDL（高／中，規則 C：只有控股公司在冊，比照 William Grant）；QinetiQ（中／高，規則 T＋集團法人，比照 Thales）；IPO、ONS（中／高，Civil Service 國籍規則）；M&G（中／高，Stirling 對口職全部明文不擔保）；Quarriers（低／高，B rating）；United Utilities、INEOS（低／中，條件式）；Cloud Construct（中／高，未持牌）。
- **敏感度**：
  - **Third Kind Games**：若把 Infrastructure Engineer 視為直接對口（適配高），會是 高／低。它的 JD 頁尾點名 Third Kind Games Ltd（法人證據比 Current Health 強），但職能偏工作室 IT、CH 申報逾期；那時要和 Current Health 比第 10 名，屬判斷（規則 3-5）。
  - **Lead Forensics**：若 Cyber Security Lead 或 Staff Engineer 被當作 Dennis 可符合、且未受同隊不擔保字樣影響的對口職，會是 高／低；但同隊最對口職明文不擔保，證據弱於 SSTL、Starling、Version 1，最多排在第三候補之後。
  - **CDL**：若 JD 點名 CDL Group Holdings Limited，或 Cheshire Datasystems Limited 出現在登記冊，會是 高／低，並依規則 W 與 Current Health 比較。
  - **SSTL**：若 Current Health 的 Software Engineer II 下架，SSTL 會補進第 10（反之亦然；本輪沒有重查）。
  - **DataVita**（Run 11）：本版登記冊仍查無 DataVita。
  - Epos Now、Connexin、Aiimi 的敏感度（Run 9–10）仍未解決。
  - 本報告不推論。

### 歐洲（非英國）Top 10（十三輪合併）

方法：規則 Q（第 1 點：列內法人在官方擔保名單，或職缺／招聘頁明文 relocation／immigration support）。本輪 7 家**都沒有**官方 relocation／visa 字樣，Taiwan 資格也未驗證；最佳的 Krisp 是 高／中，不足以擠下已有 relocation 或官方名單證據的條目。**Top 10 與 Run 12 完全相同。**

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
- **第一候補：Hostinger**（Run 12，Kaunas，高／低）：規則 Q 門檻沒有達到（visa／relocation 原文只在 C-level 職）。條件同 Run 12。
- 現有：Synerise、Kentico、Nord Security、Bitdefender、Tresorit、UiPath、Bloomreach SK、ESET、Infobip Zagreb、Endava Timișoara、OPSWAT Timișoara、Workable Athens、Levi9、Hornbill、Vega IT。
- Run 12 新增（高／中）：ESTEN、Coinis、Elitnet，**接著插入 Run 13 的 Krisp**，再接 SiteGround：
  - **Krisp**（Yerevan，Run 13，高／中）：Staff DevOps Engineer 確認開放（規則 Q 第 2 點；Staff 級可能高於 Dennis 年資），multi-cloud／EKS／Terraform（第 4 點直接）；語言未寫（第 3 點缺）；非 EU。和 ESTEN、Coinis、Elitnet 同樣有第 2 點，同級時新條目排在舊條目之後；但 SiteGround 的職缺列表未檢查（第 2 點未滿足），所以 Krisp 排在 SiteGround 之前。前幾輪條目的相對順序不變。
- 之後依序：OpenText Cork、Einride、OutSystems、Talkdesk、Glovo、Myra、Feedzai、sennder、Zalando Dublin、Pipedrive、GlobalLogic、Honeycomb、Qualcomm Cork、Medtronic Galway；Accedia、Ciklum、GoTo Hungary（中／中）、Centric Iași（Run 10，中／中）、Run 11 的 Deutsche Telekom IT Solutions Debrecen、Amdaris Chișinău、DualSOFT Niš（中／中）、Run 12 的 NFQ Technologies Kaunas、Tridens Maribor（中／中）、**Run 13 的 Avorix Tbilisi、Juice Rijeka（中／中）**、Printful（中／高）、Comtrade、Cosylab、Outfit7（中／高）；Run 10 的 EPSILONNET、Sorsix、G+D Netcetera、Ministry of Programming 與 Run 11 的 Profico（中／高）、**Run 13 的 Silky Coders、Appstellar、Picsart（中／高）**接在最後。
- 不列候補：K2 atmitec（低／高）。

### 與 Run 12 相比：本輪改變了什麼

1. **兩個 Top 10 都不變**。本輪沒有 高／低；最接近的是 Lead Forensics（高／中，同隊對口職明文不擔保）與 Third Kind Games（中／低，職能偏工作室 IT）。
2. 登記冊更新為 2026-11-27 版（142,604 資料列，比 11-19 版少 341 列）並獨立重查：13 雇主／18 列；verifier 的 13 個命中與 4 個條件式／集團判定全部正確。
3. **第一次遇到 B rating 雇主**（Quarriers）與 **Civil Service 國籍規則**（IPO、ONS）。兩者都用既有難度量表處理（「明確限制」＝高），沒有新增規則，官方原文見第二節。
4. brief 新增的產業（律師事務所、住房協會／慈善、電信／MSP、公用事業、國防資安、地方政府）在冊比例不低，但對口工程職很少：A 組 9 家只有 2 家在冊、0 家有對口職；B 組在冊的 PRA、M&G、Xodus、Imrandd 都沒有可計的對口職。
5. 歐洲第一次覆蓋高加索（Tbilisi、Yerevan）與科索沃；verifier 依 brief 首次查各國公司登記（5／7 已查），但規則 Q 的 relocation／visa 字樣仍然一則都沒有。
6. **沒有新增規則**。

---

## 八、未驗證／缺口

1. **個別職缺贊助**：只有 Lead Forensics（兩職）、M&G（兩職）、Essex（兩職）明寫不擔保；其他英國職缺沒有贊助字樣，CoS 一律未驗證。
2. **官方職缺未確認或未讀**：
   - Third Kind Games、QinetiQ、Krisp、Avorix、Juice、Silky Coders 的職缺頁沒有刊登日（規則 P 無法計天數）。
   - Essex Solutions Architect 在分析日 HTTP 403（未檢查），截止日又正好是分析日。
   - Lead Forensics Cyber Security Lead／Staff Engineer 的實際錄用條件是否同樣「UK based、不擔保」：未驗證（JD 沒寫）。
   - M&G 2028-09 Technology Graduate Programme 的贊助條件：未驗證。
   - QinetiQ Malvern 的 Senior Cryptosecurity Engineer 等職未讀 JD。
   - Silky Coders 除 DevOps 外的職缺沒有讀全文；兩份官方 DevOps 文字對語言要求不一致。
3. **JS／被擋的職缺板（未檢查）**：
   - 英國：Civil Service Jobs（IPO、ONS；驗證牆）、INEOS jobs（JS）、United Utilities Technology 清單（cookie 牆）、Imrandd Occupop（JS）、PRA 與 M&G Workday 清單（API 400）、myessex.csod.com。
   - 歐洲：Juice 的 sudreg 法院登記介面、K2 的 or.justice.cz（404，改用 ARES）、Silky Coders 的 ekrs 網頁（403，改用 api-krs）。
4. **聘用法人與登記**：
   - 條件式（規則 C）：INEOS（INEOS Chemical vs Chemicals、多法人）、United Utilities（PLC／Group PLC／Water Limited）。
   - 集團（規則 A）：QinetiQ（Group Plc 在冊，QinetiQ Limited 不在冊）、CDL（Holdings 在冊，Cheshire Datasystems 不在冊）、Picsart（英國子公司在冊，與 Yerevan 列無關）。
   - Quarriers：B rating；何時恢復 A：未驗證。
   - Third Kind Games：CH confirmation statement overdue（2026-11-08 到期）。
   - M&G：登記冊寫法「M & G PlC」、城鎮 London；Stirling 據點以 Workday hiringOrganization 對應。
   - Gilson Gray：職缺在 Edinburgh，不是 scout 的 Glasgow 辦公室。
   - 歐洲：Georgia NAPR（Avorix）、Kosovo ARBK（Appstellar）未檢查；Krisp（Inc.／LLC）、Picsart（Inc.／LLC）招聘法人未獨一確定；Appstellar 法律名稱未驗證。
5. **歐洲**：
   - 搬遷、工作許可、EU Blue Card、實際工作語言、Taiwan passport 資格全部未驗證。
   - brief 要求「找明文 relocation／visa 字樣」：本輪 7 家都沒有。scout 唯一找到的 Scalable Solutions（Tbilisi）因沒有 Maps 地點未列入，下一輪可考慮以官網為準補查（只是建議，本報告不評級）。
   - 非 EU 國家（喬治亞、亞美尼亞、科索沃）的工作許可官方頁本輪沒有查。
6. **範圍**：
   - Hamilton、Paisley、Dumfries & Galloway 本輪沒有產出列；Prestwick 航太／國防沒有新列（已覆蓋）。
   - Cwmbran、Colchester、Shrewsbury、Worcester、Gdynia 以配對城市涵蓋（Newport、Chelmsford、Telford、Malvern、Gdańsk）。
   - scout 未列入：MONY Group（Ewloe 無地點）、Scalable Solutions、Evonem、Loreburn、Hypercube、SBHA（Permanently closed）。
   - Huddersfield 依 brief 補搜一次，只產出 Accu（中／中）。
7. **其他**：
   - LinkedIn、Indeed、Otta、Wellfound 本輪都未登入深查。
   - 各公司 2027–28 的 graduate 招募日期全部未驗證。
   - Civil Service 國籍規則的「有限例外」未逐項核對。

---

## 九、verified13 的不一致與需注意之處

1. **#4 Quarriers 的 B rating**：verifier 正確標出 B rating 並計為命中，但沒有說明 B 級期間不能發新的 CoS（GOV.UK 原文）。本報告同意「命中」，但難度不把它當作有贊助（低／高）。
2. **#18 IPO、#27 ONS 的國籍規則**：verifier 只寫「台灣護照資格未驗證」，沒有提到 Civil Service Nationality Rules。分析者 2026-12-02 讀 GOV.UK 官方頁，Taiwan 一般不在合格國籍內；兩列因此判 中／高。
3. **#24 Lead Forensics Cyber Security Lead 的時間換算**：verifier 寫「2026-11-18 00:31 Asia/Taipei（Ashby publishedAt 2026-11-18T16:31:02+00:00）」。16:31Z 換算 Asia/Taipei 應為 **2026-11-19 00:31**。同列其他職缺的換算都正確。
4. **#27 ONS 的來源**：sources 混入一條 IPO 的 recruitment URL（gov.uk/…/intellectual-property-office/about/recruitment），看起來是複製錯誤；不影響評級。
5. **#19 United Utilities 的雙重分類**：同時出現在 conditional 與 group_only，所以總覽「條件式 2＋集團 3」實際只涉及 4 個不重複雇主（#11、#17、#19、#20）。
6. **#2 Gilson Gray 的「符合職缺」**：verifier 把 IT Support Analyst（第一／二線桌面支援）列為符合職缺；本報告不算對口（規則 3-6／適配量表「管理式 IT」）。
7. **兩套計數**：verified13.md 開頭「總覽」是全 34 列（13 命中）；兩個批次段落各自有「計數」（#1–16：6 命中；#17–34：7 命中），批次範圍有寫明，合計一致。本報告以 verified13.json 全 34 列重算，命中結論一致。
8. **登記冊版本與列數**：verified13 註明 2026-11-27 版但沒有記列數；本報告計得 142,604 資料列（142,605 行含表頭）。Run 12 的 2026-11-19 版是 142,945 資料列，跨輪比較列數時要注意。
9. **#33 Silky Coders 的兩份官方文字**：verifier 已並陳（雇主官網要求波蘭語、LPP 站只寫英語），本報告同意以雇主官網為準，但在第十節揭露另一種讀法。
10. **#12 M&G 的登記名寫法**：登記冊「M & G PlC」（London）與 CH「M&G PLC」只差空白與大小寫；verifier 以 Workday hiringOrganization 對應 Stirling 職缺，本報告同意命中。
11. **scout flag 與 verifier 一致之處**：Lead Forensics「名冊有牌但資安職不擔保」、QinetiQ「SC 字句」、Silky Coders「波蘭語」都與 verifier 原文一致；scout 對 Accu「DevOps 只見聚合站」的提醒，verifier 也沒有把它計為官方職缺。

---

## 十、判斷與揭露（無新增規則）

1. **Lead Forensics 判 高／中，不判 高／低**：
   - 適配高：SaaS 產品公司，資安與 TypeScript／AWS 職直接對口。
   - 難度中：本名在冊，但最對口的個人貢獻職 Cyber Security Engineer（向 Cyber Security Lead 匯報）明寫「UK based、不擔保」，Senior DBA 也一樣。沒寫限制的 Cyber Security Lead 要求帶領全公司資安的經歷，Staff Engineer 要求約 5 年 production TypeScript，Dennis 是否符合未驗證（規則 B 的精神）。本報告依規則 E 以公司層級判中。
   - 字面讀法：規則 K 的「多數或全部對口職缺」沒有成立（3 則對口職只有 1 則寫不擔保），若把 Lead 或 Staff 職當作確認開放的對口職，會是低。本報告認為同隊明文不擔保的訊號足以阻止評低（比照規則 L「可能適用的條款阻止評低」的精神）。
2. **Third Kind Games 判 中／低**：
   - 適配中：遊戲 co-dev 工作室是軟體業，但 Infrastructure Engineer 的內文是「Senior IT Infrastructure Engineer」，含 endpoint、Service Desk 升級、備份、DR，JD 沒有點名 AWS／Kubernetes／Terraform／SIEM 等具體技術（比照 Run 12 Hello Games Build Engineer 判中的理由：職能鄰近但不是 Dennis 的雲端／資安主軸）。
   - 難度低：本名在冊＋確認開放的基礎設施職＋JD 頁尾點名法人與公司編號（規則 C 滿足）；比照 Run 8 OQC、Run 10 Next 的 中／低。
   - 另一種讀法（適配高）見第七節敏感度。
3. **CDL 判 高／中**：
   - 適配高：保險軟體公司的 AWS 平台職，直接對口。
   - 難度中：規則 C（只有控股公司在冊）。「proof of right to work in the UK」本報告不套規則 T：它寫在錄用前的背景審查流程裡，持簽證受雇者同樣需要出示工作權證明；JD 沒有「unconditional」「pre-existing」或「unable to sponsor」等字樣。若讀者認為這等於要求既有工作權，CDL 會是 高／高。
4. **Quarriers 判 低／高**：在冊但 B rating；GOV.UK 原文說 B 級期間不能發新的 CoS，所以對新員工而言等於目前沒有贊助，再加上沒有對口職缺＝高。若日後恢復 A rating，會是 低／中。
5. **IPO、ONS 判 中／高**：持牌，但 Civil Service 國籍規則一般不含 Taiwan，屬難度量表的「明確限制」。這是本系列第一次以官方原文判定 Taiwan passport 的資格（一般不合格；有限例外未核對），所以不寫「未驗證」。
6. **M&G 判 中／高**：規則 N 上限中；兩則 Stirling 科技職都明文不擔保＋要求既有工作權（規則 K／T），等於所有已讀對口職都排除擔保（規則 E 第二句）。Lead Engineer 等舊職已無 JobPosting，不計。
7. **QinetiQ 判 中／高**：所有已讀對口職都要求 SC 或 eDV（規則 T），比照 Run 11 Thales；登記冊又只有 Group Plc（規則 A/C）。
8. **Essex County Council 判 中／中**：Solutions Architect 屬對口方向，但截止日＝分析日（規則 3-4），不算確認開放；Digital Support 兩職明文不擔保但不是對口（規則 K 只標註）。
9. **Avorix 判 中／中**：DevOps／Full-Stack 職技術上直接對口，但公司官方自述橫跨 AI、房地產、居留服務、飯店人力，軟體只是其中一條線（規則 N 的精神），Georgia 登記也未檢查，所以適配給中。若只看職缺，會是 高／中，排在 Krisp 之後。
10. **Silky Coders 判 中／高**：母集團 LPP 是服飾零售（規則 N 上限中）；雇主官網 DevOps JD 要求波蘭語（規則 M），其他職未讀或屬 Java／PHP（規則 O）。若以 LPP 站版本（只寫英語）為準，會是 中／中。
11. **Juice 判 中／中**：軟體公司，但職缺核心是 Angular／Node／PHP（規則 O 對 PHP），不是 Dennis 的 Go／雲端主軸。
12. **Appstellar、Picsart 判 中／高；K2 判 低／高**：官方當日快照沒有職缺（「不在招聘」「0 open roles」「團隊已滿」），比照 Run 11 Profico；K2 是 ERP 產品（適配量表的 ERP 類），招聘站是捷克文。
13. **能源服務與公用事業判低**（Xodus、Imrandd、United Utilities、INEOS、Muirhall）：本業非軟體（規則 N），沒有已核實的對口 IT 職，依規則 3-2 以「資料不足」判低；清單未檢查者依規則 3-1 不寫沒有職缺。
14. **律師事務所、住房協會、慈善、電信／MSP 判低**（Anderson Strathern、Gilson Gray、ng homes、Berwickshire HA、Quarriers、Yellowcom、Indigo、Target、Mear、Ailsa）：沒有雲端／資安平台職證據；有 IT 職的（Gilson Gray IT Support Analyst、Indigo First Line Technician）都是桌面支援或入門職，依適配量表「管理式 IT」判低。
15. **Kwalee、Accu 判 中／中**：軟體／電商平台，但沒有英國官方工程職證據（規則 3-6）；Accu 的 DevOps 只在聚合站，不計。
16. **英國列與歐洲列混排**：第四節排名表把英國與歐洲列放在同一張表（同 Run 7–12），但兩者適用不同的難度量表，跨區比較只供參考。
17. **分析者補查**：見檔頭清單（2026-12-02，只讀、未聯絡公司、未申請）；結果已寫入第二、六、九節。
18. **日期**：核實檢查日 2026-11-30，分析日 2026-12-02；職缺效期與天數一律以 2026-12-02 計。

本輪所有判斷都能用 Run 1–12 的規則（3-1～3-6、A–W）處理，**沒有新增規則**（若需要，會從 X 開始編號並揭露）。
