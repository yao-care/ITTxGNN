# ITTxGNN - Claude CLI 使用指引

本 repo 的維運以母 repo（yao-care/txgnn）CLAUDE.md 為準；本檔只記本站自己的機制。

---

## 藥物頁查核機制（2026-11-12 起）

用戶 2026-11-12 決定：30 站各有自己的查核機制，核心流程比照 TwTxGNN（Tw 的 CLAUDE.md「藥物頁人工查核紀錄」兩節）與 UsTxGNN（第一個試做站）。
本站的規則與程式都在本 repo，頁面上的查核框與查核紀錄表用義大利文，依據是 AIFA 包裝清單（confezioni）；在地字樣集中在 `src/ittxgnn/regulatory/site_config.py`。

| 環節 | 本站檔案 | 說明 |
|------|----------|------|
| 查核紀錄 | `docs/_data/drug_reviews.json` | 單一真實來源，欄位同 Tw（correct／annotate／rereview／rereview_result／header_level／description_level、history、status） |
| 套用 | `scripts/apply_drug_reviews.py` | 套到 `docs/_drugs/*.md`：查核框 `<!-- review:begin id -->`、免責聲明前的查核紀錄表；可重複執行；`--check` 只檢查、`--touch` 連 last_modified_at 一起改 |
| 頁首等級 | `src/ittxgnn/regulatory/page_format.py` | 頁首＝Quick Overview 等級格的**第一個**等級（主預測）；這是本站產線原本的行為（2026-11-12 實測，見 site_config 的 HEADER_RULE_NOTE），不照 Tw 整格取最高。頁首 N/A 且沒有預測的頁不重算 |
| 撤回預測 | `src/ittxgnn/regulatory/withdrawn.py` | verdict=withdraw 的預測不進證據監測（`scripts/extract_drug_list.py`）、搜尋索引與 FHIR（母目錄 `.claude/rebuild_search_index.py`、`.claude/sync_fhir_levels.py` 會讀本站這支） |
| 許可證 | `scripts/sync_license_tables.py`（程式表前後有 `<!-- licenses:begin/end -->`，2026-11-24 起）、`snapshots/it_licenses.json.gz`、`scripts/build_license_snapshot.py`、`src/ittxgnn/regulatory/licenses.py` | 快照存事實層、本藥號碼、程式表列；gate 依快照驗程式區塊、號碼屬於本藥、狀態列與張數列＝事實層、表格列狀態不跟事實相反 |
| 刪改轉紀錄 | `scripts/reviews_from_edits.py` | 依 git 前後版本（或改寫前後目錄）把正文刪改轉成 correct 紀錄；site_config 的 COMMITS／REGEN_COMMITS 是 2026-10-31～11-06 的刪改與 AI 重產提交 |
| 待查清單 | `docs/_data/drug_reviews_uncertain.json`、`scripts/check_original_indications.py` | 原適應症交叉驗證，只列待查、不改頁面 |
| gate | `scripts/check_seo_docs.py` 第 17–20、22 項 | 紀錄都已套用、許可證＝快照（含程式表）、頁首＝主預測等級、撤回預測沒有對外發布、正文許可證張數＝程式改寫結果 |

原則（同 Tw）：基本事實照主管機關資料更正；模型預測原文不刪不改寫，只加註；證據等級與決策只經重審（rereview → rereview_result）變更。

改頁之後要跑：

```bash
python3 scripts/apply_drug_reviews.py          # 重套查核紀錄（sync_notes_to_docs.py、每週許可證排程結尾都會自動跑）
python3 scripts/build_license_snapshot.py --ws <工作目錄>   # 證據包或事實層變了才要（每週排程會自動跑）
python3 scripts/check_seo_docs.py              # 必須 exit 0
```

2026-10-31～11-06 正文裡跟許可證事實矛盾、直接刪掉的子句，2026-11-12 已用 `scripts/reviews_from_edits.py --git` 轉成 507 筆紀錄（264 頁；
其中 1 筆因報告在 11 月經 AI 重產、原句已不在頁面，標 resolved_by_regeneration）。

2026-11-12 表格列狀態對事實層（母目錄 `check_drug_page.py --row-status`）：levonorgestrel 036489019、norfloxacin 034401024／034941043／025000023 在表格寫「revocata」，AIFA 行政狀態（證據包原文）是 Autorizzata；以 `it-row-20261112-*`（每頁一筆）刪掉狀態註記。

## 新資料查不到的許可證（2026-11-17）

11-16 每週排程列出 137 張「新資料查不到」的 AIC（9 碼包裝碼）並開 issue。2026-11-17 用戶要求確認實際狀態：
AIFA 開放資料 confezioni.csv 是現行許可登錄（160,101 列，只有 Autorizzata／Sospesa；revoca、decadenza 後整筆移除），
137 張全是證據包從 2025-09-30 Classe A 給付清單收進來的包裝，現在 confezioni 與 Banca Dati Farmaci 線上查詢（依品名查 14,199 個現行 AIC）都不列。
其中 11 張的整個藥品見 AIFA sunset clause 失效公告（Determina 7/2025、456/2026、616/2026）；69 張還在 2026-06-30 Classe A 清單、43 張還在
2026-11-16 transparency 清單——給付清單不是許可登錄（撤銷後可售完庫存），不拿來判定有效。沒有找到「在別份現行許可清單上」的號。
- `scripts/license_adapter.py`：fetch() 把 confezioni 全部 AIC 記成 CURRENT（少於 100,000 不判定）；preprocess 對不在 CURRENT 的 9 碼 AIC 標
  `license_status: cancelled`＋`aifa_not_listed`（第一次發現日）、status 改「Non più autorizzata」（原值存 `aifa_status_before`），又出現就還原；
  `confirmed_absent()` 讓排程把這些列成「主管機關現行清單確認已不列」，不算「查不到」、不開 issue。
- 64 頁狀態列／張數列、20 格許可證表狀態格照事實層同步；表格寫「valida」的 4 頁（atomoxetine、gemfibrozil、misoprostol、quinapril）以
  `it-row-20261117-*`、正文張數或狀態跟事實相反的 8 頁以 `it-lic-20261117-*` 更正（tobramycin 的 Nebicina 100／150 mg、meloxicam 的 MOBIC fiale／
  MELOXICAM Zentiva 原本就被寫成註銷，confezioni 為 Autorizzata，一併改正）。全部註銷的 2 頁依成分對 confezioni 確認：atomoxetine（STRATTERA 5 張，
  atomoxetina 現行 0 個包裝）、lenograstim（MYELOSTIM，現行 0 個；efbemalenograstim alfa 的 RYZNEUTA 是另一個藥）。

## 同一 DrugBank ID 的重複公開頁改轉址（2026-11-19）

用戶 2026-11-19 決定（照 ARTxGNN 同日做法）：公開藥物頁同一 DrugBank ID（front matter drugbank_id，沒有的用證據包與 dbXXXXX 轉址頁推斷）、預測相同的，留一頁、另一頁改轉址（layout: id_redirect、permalink 不變、sitemap: false、search_exclude、nav_exclude）。
11 組，各組預測、等級（全 L5）、許可證號完全相同；保留順序：查核紀錄數→字數（差 5% 內算平手）→義文 INN 名。
轉址：alfuzosina→alfuzosin、amlodipine→amlodipina（平手）、duloxetine→duloxetina、chlorpromazine→clorpromazina、clonidina→clonidine、doxazosin→doxazosina、epinephrine→adrenalina、apomorfina→apomorphine、desloratadine→desloratadina、colchicine→colchicina、ebastine→ebastina（平手）。
dbXXXXX 轉址頁原本指到被轉址頁的 8 頁（db00381、db00476、db00477、db00590、db00668、db00967、db01394、db11742）改成直接指保留頁，沒有轉址鏈。
被轉址頁 colchicine 的查核紀錄 it-lic-20261106-colchicine-1 留在 drug_reviews.json 當歷史（apply_drug_reviews 跳過轉址頁）；保留頁 colchicina 寫的是 2 張皆有效，沒有同樣的錯句。
公開藥物頁 448→437；FHIR 的 MK 以 DrugBank ID 對頁，不變（429）；衍生檔、hreflang 照重產。

## 作用機轉段的資料來源與查核機制（2026-11-19）

用戶 2026-11-19 決定把 NZTxGNN 同日的作法推到各站（seo-ops 轉交：搜「<藥名> mechanism of action」落在藥物頁排名 30–99，因為頁面寫「作用機轉資料不可得」）。
2026-11-19 量測：本站公開藥物頁（排除 noindex、轉址頁）有 261 頁在正文章節寫這種句子（證據包 drugbank.source＝vocab_only、沒有作用機轉文字，AI 照實寫「沒有資料」；本站最常見的寫法：「Al momento non sono disponibili dati dettagliati sul meccanismo d'azione.」）。
作用機轉是藥物本身的基本藥理事實、不是模型預測，所以照查核機制補：每段都節錄官方仿單或資料庫原文、附可點的出處與取用日期，不自己寫。

- 來源（理由同 NZTxGNN/CLAUDE.md 同名一節）：美國 FDA 核准仿單（openFDA drug label，連結到 NLM DailyMed 同一份 SPL setid；FDA 仿單是美國政府公開資料），美國沒有仿單時用 ChEMBL drug mechanism 表（CC BY-SA 3.0）；證據包的 DrugBank 欄位只有 vocab，DrugBank 文字授權也不允許轉載，不用。
  2026-11-19 這次用 openFDA 的 drug label 全量下載檔（download.open.fda.gov，同一批資料，只留 human prescription 仿單；`--fda-bulk <目錄>`），不吃 API 每日 1,000 次配額；之後少量重跑可直接用 API（不給 `--fda-bulk`）。快取目錄各站共用。
- `scripts/build_mechanism_reviews.py --cache <目錄> [--fda-bulk <目錄>]`：掃公開頁正文章節（排除結論／下一步的待辦、安全性、摘要、總覽表、查核紀錄、免責聲明等）裡同時有「作用機轉」「資料」「沒有」字樣的短句（本站語言的字樣在檔內 L 的 KW／DATA／NEG／EXCL）→ 依 front matter monitor_inn（INN 另對 USAN，表在 US_NAME）查 openFDA，選仿單規則同 NZ：只用單一成分、主成分名（去鹽類；酯類要相同）跟本頁相同的處方藥仿單；排序全身給藥→節錄夠長→有 12.1→有品牌名→版本新；美國只有複方仿單的只節錄 12.1 裡講本藥成分的句子並寫明是複方；節錄照原文 2～4 句、不改寫。
  紀錄寫進 `docs/_data/drug_reviews.json`（action＝mechanism，id `it-moa-<日期>-<藥>-1`，sources 附 url、accessed、excerpt、label_version、section、set_id 或 chembl_id）；仿單與 ChEMBL 都沒有的，列進 `docs/_data/drug_reviews_uncertain.json`（source＝mechanism of action，附原因）。已有紀錄或已列待查的頁不重抓。`--list` 只列仍寫「不可得」的頁。
- 替換句格式：本站語言（italiano）的出處句＋節錄的忠實翻譯（標明「非官方翻譯」）＋英文原文（照引、為準）＋DailyMed 連結、仿單版本、取用日期（用戶 2026-11-19 決定「當地語言摘要＋英文原文」）。只換「不可得」那一句（英文站句首子句後接 so／but 的後半句是 AI 推論，保留），不加框；查核紀錄表列原句與出處。模型預測與其他正文不動。
- 翻譯：節錄的翻譯是 AI 輔助的忠實翻譯（不增不減，藥名、基因與受體符號、數字、「[…]」照原文），2026-11-19 批次產生，存在紀錄 sources 的 translation（translation_lang、translation_note 註明非官方、英文原文為準）；頁面上同時列英文原文。`--translations <檔>` 讀翻譯、`--need <檔>` 列出還沒翻的節錄（這些頁那次不寫紀錄，gate 會擋，翻好再跑）。
- 2026-11-19 結果：240 頁寫入紀錄（美國仿單 211、ChEMBL 29），21 頁列待查（美國沒有單一成分處方藥仿單、仿單段落不是作用機轉，且 ChEMBL 沒有已核准分子的機轉紀錄；多是胺基酸、維生素、礦物質、賦形劑、生物製劑或只在別國上市的藥）。
- `scripts/apply_drug_reviews.py` 支援 mechanism；gate 第 21 項（`scripts/check_seo_docs.py`，函式在 build_mechanism_reviews.gate_errors）：公開頁仍寫「不可得」、既沒有 mechanism 紀錄也沒列待查的，擋下；有紀錄沒套上的由查核紀錄那一項擋。
- 注意：節錄的是美國仿單，劑型與適應症可能跟本站市場的產品不同（例如取到外用仿單）；文字上已寫明是美國 FDA 核准仿單。`sync_notes_to_docs.py` 整頁重寫後會重套紀錄（claim 是頁面原句）；報告重產、原句改寫後要再跑 build_mechanism_reviews.py。
- 2026-11-20 補做：程式更新：同頁不只一句「不可得」時每句各一筆紀錄（-1、-2…）；同頁別筆紀錄的更正文字、錨點與已套上的節錄不再當成「不可得」句；gate 改成公開頁仍寫「不可得」、又沒列待查就擋（不再只看該頁有沒有紀錄）；ChEMBL 譯文（詞組清單）後補句號 29 筆；同 id 重發，前版 replacement 存 history。
- 2026-11-20 試跑母目錄「交付前驗證」規則時補做：偵測改成原條件不動、另加新增寫法（L2，比中的再用 NOT 排除以缺資料為前提的模型推論），字樣用獨立、更寬的偵測全量掃出的候選句逐句標註校準（A 沒有漏、B 沒有誤中）；節錄後面接著 AI 說明「上面描述依據」的句子（會讀成美國仿單的出處）1 筆改成那句在節錄前（原文不改，只換順序）；以上同 id 重發，前版存 history。程式另加 reorder_src_tail、同頁已引用同一段節錄時改指向上方（產生器 txgnn/.claude/moa_rollout_20261119/fix_20261120/）。
- 2026-12-01 放寬比對重抓（用戶決定「放寬比對重跑，查不到的結案」）：`scripts/build_mechanism_reviews.py` 原規則不動，另加一組只在原規則找不到時才試的規則（PRODRUG_MOIETIES：前驅藥載體與鹽類字樣，例 olmesartan medoxomil、perindopril erbumine，每筆附理由，不同的活性酯照舊不放寬；US_NAME_EXTRA：INN→USAN 補表，例 calcipotriol→calcipotriene；keep_own_tokens：藥名本身就是鹽類字樣的 arginine、magnesium sulfate 等以前被當成沒有 INN），`--retry-uncertain` 重抓已列待查的頁。結果：作用機轉待查 open 21 項 → 0；找到來源 1 頁（1 筆：美國仿單 1、ChEMBL 0），仍查不到的 20 頁標 unresolvable（searched 列出試過的名稱與來源），頁面已不寫「不可得」的 0 項標 resolved。
- 2026-12-01 補做（用戶要求不留待決事項）：`scripts/apply_drug_reviews.py` 的 mechanism 分支補上「頁面停在前版節錄時換成新版」（以前同 id 重發的 mechanism 紀錄套不上，要手改頁面）；ChEMBL 來源紀錄的查核紀錄表摘要原本照樣板寫成美國仿單節錄，29 筆改成 ChEMBL 資料庫寫法（只改顯示摘要），`scripts/build_mechanism_reviews.py` 之後的 ChEMBL 紀錄用 SUMMARY_CHEMBL。

## 說明頁與證據等級頁的在地資料（2026-11-19）

用戶 2026-11-19 決定的第一批改版（母目錄 `.claude/gen_local_pages_20261119.py` 產生，不逐站手改）：說明頁（about／guide／sources／downloads／methodology，自有結構站只有證據等級頁與隱私頁）加本站資料區塊（`<!-- local-facts -->`）、證據等級頁的事實段與藥名表（`<!-- tier-facts -->`、`<!-- tier-table -->`）、隱私頁的適用法律／權利／著作權與資料來源段（`<!-- privacy-law -->`）；en／es／de 樣板站的共用長段落縮成一段（`<!-- local-condensed -->`）。
資料檔 `docs/_data/local_facts.json`、`docs/_data/evidence_tier_facts.json` 由 `scripts/local_facts.py`（＝母目錄 `.claude/local_facts_lib.py`）依藥物頁、許可證快照、查核紀錄、FHIR 算；`apply_drug_reviews.py`、許可證快照程式結尾會自動 `--write`，`check_seo_docs.py` 跑 `--check` 擋過期。跨站欄位（cross：本站獨有預測、30 站中位數）與頁面區塊只由母目錄產生器更新；藥物頁改等級、noindex 或預測後要在母目錄重跑。

## 藥物頁 description 句尾在地化（2026-11-19）

用戶 2026-11-19 決定（「藥物頁簡述在地化」，SEO 工具判定 30 站藥物頁近似重複，原因之一是 description 句尾都是同一句「原適應症：本地資料未記載」）：公開藥物頁（排除 noindex、轉址頁）front matter description 句尾的「Indicazione originale: Non riportata nei dati locali」換成本站許可證快照事實層（`snapshots/*_licenses.json.gz`，經 `src/*/regulatory/licenses.py` 的 snapshot()）的品項數句子，資料名稱照本站口徑：AIFA 包裝（confezioni autorizzate）。藥名、預測新適應症、等級字樣不動（母目錄 sync_description_levels.py 照舊對得到）；已有原適應症原文的頁不動。
例：acarbose「Indicazione originale: Non riportata nei dati locali」→「In Italia, confezioni AIFA: 10 (autorizzate: 10)」；2026-11-19 改了 265 頁。
由母目錄 `.claude/drug_meta_description.py --apply --site ITTxGNN` 產生（站上複本 `tools/txgnn/.claude/drug_meta_description.py --apply --root .`），改動記在 `docs/_data/description_local_log.json`（pages＝目前句尾與原字樣、entries＝每次改動前後整行，可還原）。快照數字變了重跑會換新數字；`apply_drug_reviews.py`、`build_license_snapshot.py` 結尾會自動 --apply，`check_seo_docs.py` 跑 --check 擋「還是未記載句尾」或「數字跟快照不符」。只改 front matter，lastmod_fix 不算正文改動、last_modified_at 不動。
同日修：`apply_drug_reviews.py`、`build_license_snapshot.py` 結尾重算 local_facts 的 atexit 掛鉤在結束時取不到 `__file__`（NameError，之前其實沒跑成），改成先算好路徑。

## 市場段落許可證表與正文張數改由程式維護（2026-11-24）

用戶 2026-11-24 決定（30 站「許可證張數與狀態不再每週過期」，本站做表＋B）：每週許可證排程只改得到概覽表狀態列／張數列，市場段落 AI 寫的自由格式許可證表
（欄位五花八門：Forma farmaceutica 多半是 AI 從品名猜的、Indicazione approvata 全是「Non registrata」、狀態夾在號碼格或適應症格的括號裡）與正文寫死的張數，
會跟每週變的 AIFA confezioni 矛盾、讓 checker 擋整頁。
- A. `scripts/sync_license_tables.py`：「## Informazioni sul mercato italiano」段落的第一張表換成程式依證據包（tfda.records，AIFA 9 碼 AIC 包裝）產生的表
  「| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |」：列＝證據包全部紀錄（最多 20 筆），Autorizzata 在前；欄位照 AIFA 原文不翻譯
  （品名「NOME*confezione」的星號跳脫成 `\*`；證據包沒有劑型，不放劑型欄）；狀態＝STATO_AMMINISTRATIVO（Autorizzata／Sospesa，給付類別「(Classe A)」不寫），
  aifa_not_listed 的號碼寫本站既有寫法「Non più autorizzata」並加一句說明（NL_NOTE）。表後來源句；證據包只收到部分（total_matches 大於紀錄數）時加本站原有的
  「I dati contengono solo una parte delle autorizzazioni; l'elenco può essere incompleto.」；沒有紀錄時一句 NONE_LINE。段落沒有表、但有紀錄的頁在段落開頭補表；沒有市場段落的頁不加。
  快照存 rows／total（build_license_snapshot.py 用 rows_of），gate（licenses.py program_block_problems）驗程式區塊＝快照重算、市場段落不准有非程式表；
  `license_adapter.py` 的 `sync_tables` 讓每週排程重排、`PAGE_NOTE` 放行程式區塊的非表格行；`build_license_snapshot.py` 結尾全站重排一次；`sync_notes_to_docs.py` 整頁重寫時 carry_block 移植舊程式區塊。
  `--migrate`／`--captions` 拿掉只講舊表筆數的說明句（「Di seguito le prime 5.」「Sono mostrate 5 delle 8 autorizzazioni registrate.」「…; qui sono elencate le prime 5」等，查核紀錄更正文字所在的句子不動）。
- B. `scripts/rewrite_license_counts.py`＋`src/ittxgnn/regulatory/count_prose.py`（照 Kr／My／FR 移植，義大利文句型：「N autorizzazioni valide (su M)」「delle M autorizzazioni N risultano valide」
  「Sono presenti N autorizzazioni」「Tutte (e) (le) N autorizzazioni … valide」「N autorizzazioni, tutte valide」）依快照事實層改寫；有保留、講表上筆數、相對數、劑型或廠商或單方子集、partial 頁不動；
  文字數詞（due、entrambe、tutte e tre…）與 una sola 不改、事實不符時列待查（wordnum／singular）；說全部有效而事實有註銷的列 premise。
  `apply_drug_reviews.py`（非 --check）與 `build_license_snapshot.py` 結尾自動跑；gate 第 22 項擋「再跑一次會變」。
- 2026-11-24 套用（資料 data-20261123-152548）：公開藥物頁 437 頁中 432 頁 AI 表換成程式表（連 noindex 共 437 頁；abacavir 證據包唯一紀錄沒有號碼、anastrozole／asenapine 沒有市場段落，沒有表）；
  舊表說明句拿掉 79 頁（--migrate）＋44 頁（--captions）。錨在舊表列上的 6 筆 it-row-* 標 superseded。正文張數改寫 0 句（現有張數句都已跟事實層一致；以事實層 ±1 模擬，改寫器會改 26／14 頁，
  判斷不了的 wordnum 9～10 句、premise 13 句、singular 1～2 句）。
  查核紀錄更正文字（用戶決定）：11 筆 replacement 裡的舊表筆數句刪掉、寫死的總數／有效數改成不寫數字的寫法（entecavir、fluvastatin、ketorolac、salbutamol、misoprostol、doxazosina、raloxifene、
  losartan、nebivolol、piroxicam、tadalafil），377 筆說明裡的「risultano N autorizzazioni …, di cui V valide」（31 筆已跟事實層不符）改成「I numeri aggiornati … nella panoramica rapida …」，同 id 重發、前版存 history。
  「non tutte le autorizzazioni risultano valide」會被 checker 當成「沒有有效許可」（M3b），改寫成「accanto alle autorizzazioni valide figurano anche confezioni uscite dall'elenco AIFA…」。
  另寫的寬偵測（同句有許可字樣＋數字不在事實層任一讀法、或寫註銷而事實全部有效、或寫全部有效而事實有註銷、或講表上列了幾筆）全量掃：45 句→30 句；
  補 `it-lic-20261124-*` 10 筆：midazolam（4 張 BUCCOLAM 寫成註銷）、galantamine（REMINYL 24 mg 寫成註銷）、silodosin、nebivolol（舊表下的「其他品名也已註銷」）、
  salmeterol（舊表說明「只列單方」，新表 20 筆中 16 筆 Salmeterolo/fluticasone）、5 頁待辦條目以「許可已撤銷」為前提（fluorouracil、reboxetine、insulin_degludec、irbesartan、piroxicam，只拿掉錯的前提）。
  剩 30 句：partial 頁的「(almeno) 20 autorizzazioni …; l'elenco può essere parziale」20 句（跟收到的紀錄一致、有保留）、本次改寫的不寫數字更正 4 句、描述「表上列出的許可」狀態或劑型且仍成立 6 句（列進待查清單）。
  checker 全量前後 0；gate exit 0。last_modified_at：改到的 438 頁改 2026-11-24。
- 母目錄 `.claude/license_labels/ITTxGNN.json` 目前只有「Valida」；程式表會寫「Autorizzata」（valid）、「Non più autorizzata」（cancelled），之後可能有「Sospesa」「Revocata」，要在母目錄補（本站不改）。
- 2026-11-24 第二輪（用戶決定，處理第一輪列待查的事）：待查清單 6 句（adrenalina、amiodarone、cortisone、clozapina、levofloxacin×2，講「表上列出的許可」狀態或劑型）逐句對照證據包與快照事實層全部成立，標 resolved、頁面不改；
  文字數詞句（Entrambe／Tutte e N／Le due／unica…）全站掃 133 句（含 partial 頁的程式說明句），跟事實層、程式表的張數、持有人、單方說法都相符，0 句要改；
  另以「revoca／cancellate／solo revocate」等前提字樣全量掃，8 句待辦或結論句以「許可已撤銷／只剩註銷」為前提而事實全部有效（insulin_aspart、insulin_detemir、insulin_glulisine、paliperidone、rasagiline、rivaroxaban、rosuvastatin、topiramate），
  以 `it-lic-20261124b-*` 只拿掉錯的前提；劑型全稱說法（「unici prodotti … cerotti」「Tutti i prodotti sono colliri」等）18 句對照證據包全部品項都成立，不改。
  site_config `T["figures"]` 改成不寫數字；說明裡仍寫死張數的 4 筆 resolved_by_regeneration 紀錄（clorpromazina、colchicina×2、vortioxetine）同 id 重發、前版存 history。checker 全量 0、gate exit 0。

## 缺市場段落的公開頁補程式表（2026-11-24 第三輪）

用戶 2026-11-24 決定（比照 JpTxGNN 第二輪 `add_section`）：公開頁（非 noindex、非轉址）整頁沒有市場段落、證據包卻有許可證紀錄的，
`scripts/sync_license_tables.py` 的 `add_section` 在安全性段之前（沒有就結論、查核紀錄、免責聲明段之前）補「## Informazioni sul mercato italiano」與程式表；noindex 頁、證據包沒有紀錄的頁不補。
gate（licenses.py 的 page_problems 第 5 項）擋「公開頁快照有程式表列卻沒有市場段落」；PAGE_NOTE 放行新標題行。
2026-11-24 全量量測 2 頁（anastrozole、asenapine），補上；正文沒有跟新表矛盾的句子，沒有新查核紀錄。checker 前後都是 0、gate exit 0。

## 正文寫死的許可證狀態改成不寫死（2026-12-01）

用戶 2026-12-01 決定（DE、ES 試點後，其餘站照同做法分批做）：每週主管機關資料一改某張許可的狀態，正文寫死狀態或張數的句子（「全部有效」「唯一一張已註銷」「N 張中 N 張有效」「沒有註銷」等）就跟新事實矛盾，checker 擋頁、排程失敗；程式張數改寫（count_prose）管不到這類全稱／唯一／在市說法。
- 找法：母目錄 `.claude/status_claim_sim.py <站> <輸出.json>` 模擬「每頁許可證狀態變一張（一張失效，或多一張新許可）」，先套 count_prose、再跑 checker M3，留下會被擋的句子（程式區塊不算）；另寫獨立寬掃（全稱／唯一＋許可＋狀態字樣）逐句讀過。
- 2026-12-01 處理：新紀錄 `it-lic-20261201s-*` 53 筆、既有紀錄同 id 重發約 3 筆（前版存 history）。只拿掉寫死的狀態與張數，其他事實保留，改成指向概覽表與程式許可證表；待辦與決策理由只拿掉前提，模型預測、證據等級、決策不動。lenograstim 頁的 11-06 加註紀錄（history 含更正版）跟新紀錄衝突、每次套用會重複插字，新紀錄撤掉、保留原紀錄。
- 部分收錄頁（證據包只存部分許可證、checker 不檢查的頁）：沒有保留語的全稱或寫死張數的狀態句一律改寫（用戶 2026-12-01 決定），新紀錄 `it-lic-20261201p-*` 19 筆；「至少 N」這類保留句不動。
- 驗證：同一支模擬重掃 0 句；checker 全量 0、row-status 0；gate 通過；本機排程 exit 0（另註明者除外）；full_check.sh 通過。
- 之後新寫或重產的報告若又出現這類句子，重跑模擬即可找出。

## 概覽表同義列由程式同步（2026-12-01）

用戶 2026-12-01 決定（30 站量測，有不一致的照 FRTxGNN／ThTxGNN 做法改程式同步）：報告（AI）在概覽表另寫了跟程式狀態列「Stato di mercato in Italia」、張數列「Numero di autorizzazioni」同義的列，每週排程的 sync_market_rows 不認，一直停在舊值。
- `scripts/sync_known_rows.py`：「Stato di mercato in Italy」（狀態），照同頁程式列的值同步（狀態類照狀態列、張數類照張數列）；寫「見上列」的指向寫法、頁上沒有程式列的頁、轉址頁、查核紀錄 claim／replacement／anchor 用到的列不動。`apply_drug_reviews.py`（非 --check）結尾每次跑（sync_notes_to_docs.py、每週排程 4b 都經過）；`check_seo_docs.py` 第 23 項擋兩列不一致。
- 2026-12-01 套用：0 頁（noindex 0 頁）同步，last_modified_at 改 2026-12-01；受查核紀錄保護而沒同步的 0 列；正文沒有因此矛盾的句子，沒有新查核紀錄。2 列目前跟狀態列一致，沒有改頁；程式照樣每次跑、gate 擋之後不一致。
- 驗證：apply --check 0、gate exit 0、full_check.sh 通過。

## 搜尋索引的原適應症改讀頁面（2026-12-01）

用戶 2026-12-01 決定「全部改讀頁面」（照 TwTxGNN 第七輪、JpTxGNN 51bc129）：搜尋索引 `docs/data/search-index.json` 的 drugs[].original 以前取自證據包（知識圖譜的英文已知適應症，或收錯品項的適應症），跟頁面對不上，SMART App 與站內搜尋顯示的是這個值。
- `scripts/sync_search_index_originals.py`：值＝頁面快速總覽「原適應症」列（列名照母目錄 drug_meta_description.py 的 ORIG_LABEL；原文照抄，只拿掉只有連結的「…PDF」與 markdown）；沒有這列用 front matter description 的「<原適應症標籤>：…」；都沒有＝空字串（SMART 顯示「—」）。截 50 字。母目錄 rebuild_search_index.py 會沿用既有 original，同步後重產不會被改回。
- `scripts/apply_drug_reviews.py`（非 --check）結尾每次跑；`scripts/check_seo_docs.py` 擋索引跟頁面不一致。
- 2026-12-01 套用：437 個藥中 432 個改變（頁面寫「本地資料未記載」的照抄那句；空字串 33 個）。頁面沒有改。

## 作用機轉節錄防重複（2026-12-01）

用戶 2026-12-01 問「未來不會重複發生吧」：ethinylestradiol 那筆是複方仿單講複方療效的句子被當成本藥機轉，原因在程式，所以補程式防線並照同一規則全量更正。
- `scripts/build_mechanism_reviews.py`（另成一組，原規則不動，標記 WEAK_EXCERPT_2026_12_01）：`weak_excerpt` 判定節錄沒有本藥作用機轉內容（講複方「the combination of／fixed-dose combination／consists of」、只寫機轉不明而沒有機轉內容、「X and Y is …」複方當主詞而後文不再提本藥）；複方仿單路徑的句子也過這個判定；選到的美國仿單節錄是 weak 時，ChEMBL 有具體機轉（不是 Unknown）就改用 ChEMBL，沒有就照用仿單。`chembl_source` 在本體編號查不到機轉時依 parent_molecule_chembl_id 查同一成分的鹽類（例 doxylamine succinate、minocycline hydrochloride、abacavir sulfate），來源附 note 寫明鹽類。
- 既有紀錄照同一規則更正：weak 的美國仿單節錄 2 筆同 id 重發改用 ChEMBL（前版存 history；ChEMBL 也沒有具體機轉的 cantharidin、edaravone、pentosan polysulfate、pirfenidone 照留仿單原文）。
- 之前標 unresolvable、ChEMBL 依鹽類查得到的頁：6 頁、新紀錄 6 筆（待查項目標 resolved，resolution 寫明依鹽類補查；仿單不重查，2026-12-01 已查過）。作用機轉待查剩 unresolvable 14 項（美國仿單與 ChEMBL 本體、鹽類都沒有）。
- `scripts/apply_drug_reviews.py` 查核紀錄說明寫明「官方仿單或資料庫」的節錄（ChEMBL 來源不是仿單）。
- 驗證：apply --check 0、gate 通過、逐語言抽頁讀過成品；full_check.sh 通過。
- 2026-12-01 追加（用戶：「不能每次重產後都靠 AI 去驗證」）：改成全部由程式做，不需要人或 AI 讀過才放行。
  - gate（`scripts/check_seo_docs.py` 作用機轉那一項，函式 build_mechanism_reviews.gate_errors＋weak_record_errors）：已套用的作用機轉紀錄，美國仿單節錄沒有本藥機轉內容、又沒有 weak_kept（程式查過 ChEMBL 也沒有具體機轉）就擋。
  - `scripts/build_mechanism_reviews.py --fix-weak`：程式自動把這類節錄同 id 重發改用 ChEMBL（前版存 history），ChEMBL 也沒有就標 weak_kept 並寫明查過的日期；ChEMBL 連不上時不動、回報，gate 照擋。
  - `scripts/sync_notes_to_docs.py` 重寫頁面後自動跑 `auto_after_regen`（補「不可得」句的附出處紀錄＋fix_weak），再重套紀錄；查不到來源的頁照舊列待查。
  - 翻譯記憶：非英文站同語言同一段英文節錄，沿用本站與同層各站紀錄裡已有的翻譯；真的沒有的新節錄才列出待翻（這時頁面維持原句，gate 會擋，不會發布未翻譯的節錄）。
  - 測試：拿掉 riluzole 紀錄、頁面還原「不可得」原句（模擬重產）→ gate 擋 → 只跑 auto_after_regen → 程式自動判定仿單節錄 weak、改用 ChEMBL、沿用翻譯 → gate 通過；把 abacavir 紀錄換回舊的複方節錄 → weak_record_errors 擋下。
- 2026-12-02 補做（用戶：「為什麼又留下一個事情沒做」）：翻譯也改成程式做，不留給人。全新節錄沒有翻譯記憶時，`scripts/build_mechanism_reviews.py` 的 `auto_translate`（標記 AUTO_TRANSLATE_2026_12_02）用 claude CLI 依固定規則翻（不增不減；藥名、基因與受體符號、數字、單位、「[…]」照原文；附本站已核可的譯例），譯文先過 `translation_problems`（空白或沒翻、少數字、少字母數字符號、「[…]」數目、句尾標點跟原文不一致（泰文不比）、沒有本站文字、長度比例），沒過就帶問題重翻一次，再沒過不寫紀錄、頁面維持原句、gate 擋；`auto_after_regen`（sync_notes_to_docs.py 重寫後）與 `--fix-weak` 都會自動翻。claude CLI 不可用時照舊列出、gate 擋。
  - gate（作用機轉那一項，`translation_record_errors`）對所有已存的譯文跑同一支檢查。規則先用 30 站既有 8,037 筆譯文校準（希臘字母名與單一字母可在地化，如 alfa1、bêta2、ดี3；純縮寫可在地化，如 DNA→ADN；中日韓長度下限另訂），全部通過；再以少數字、少 CYP3A4、沒翻、沒有本站文字、空白的假譯文確認會擋。
  - 測試：ES 拿掉 riluzole 紀錄、頁面還原原句、停用翻譯記憶（模擬全新節錄）→ 只跑 auto_after_regen → 自動翻譯通過檢查、補上 ChEMBL 紀錄 → apply、gate 通過；之後還原原紀錄。程式檢查只擋可機械判定的錯，不判斷語意。

## 新聞關鍵字、同義詞與搜尋來源（2026-12-02）

用戶 2026-12-02 決定（TwTxGNN 試點後逐站推；規則與理由見 TwTxGNN/CLAUDE.md「新聞關鍵字的藥物連結：修誤連…」「新聞試點：擴大來源…」兩節）：
- 改前：keywords.json 的適應症關鍵字是空的（2026-03-29 起），新聞比對不到任何適應症；比對用子字串，適應症新聞頁不分預測與原適應症。
- `scripts/news_lang.py`：各站共用、依站名取設定。本站：語言 it、在地詞放在 keywords.json 的「it」鍵、Google News hl=it&gl=IT&ceid=IT:it、同義詞語言「Italian」。
- `scripts/news_links.py`：keywords.json 每次由 synonyms.json（人工）＋ data/news/synonyms_auto.json（預測病名在地同義詞）＋每個預測病名的英文標準名重建（不沿用舊條目）；related_drugs＝預測適應症對上（related_basis 記是哪個預測、等級）、original_drugs＝原適應症提到，分開列；癌症等大類詞與程式判為太寬的詞只連 L1–L4 預測；人工同義詞表的詞不做太寬判定（大類與亞型刻意列在一起）。
- `scripts/build_news_synonyms.py`：claude CLI 依固定規則給每個預測病名 0～4 個「Italian」說法（只給專指這個病的、罕見病沒有通行說法就不給），每個詞過程式檢查（本站文字、長度、不是泛稱、同一個詞不指兩個病、不跟人工表衝突，拼音文字不分大小寫）。2026-12-02：755 個預測病名全部處理，收 452 個病名、725 個詞，不收 68 個。
- `scripts/fetchers/google_search.py`：依 keywords.json 有預測藥物的在地詞每小時輪查 60 個（近 7 天、每詞最多 10 則），news-monitor 排程在 news_links.py 之後、process_news.py 之前跑；查到的新聞仍要被關鍵字比對到才上頁面。
- `scripts/process_news.py` 換成跟 Tw 相同的版本：適應症新聞頁分「預測適應症相關」與「原適應症提及」兩張卡、每則新聞一行「對應」依據（預測名與等級／原適應症／新聞提到本藥）、英文整詞比對、在地詞最長詞優先、全大寫短縮寫大小寫相符、沿用上次配對先以現行規則複核。
- 本站原本沒有新聞總覽頁，新增 docs/news.md（標題＝新聞頁的母頁，本站語言）。
- gate（scripts/check_seo_docs.py）擋 keywords.json 跟重算不一致、同義詞沒過檢查或有預測病名還沒處理；母目錄 .claude/rebuild_search_index.py 寫完索引會自動補同義詞並重算。
- 量測（2026-12-02 本機：搜尋跑一輪 60 詞＋既有來源）：新聞 73 則、對到 23 則；新聞頁 藥物 40、適應症 10；關鍵字 760 個（有預測藥物 757、有原適應症藥物 12；太寬的詞 20 個）。新聞頁由每小時排程產生，本機產生的頁沒有提交。gate exit 0。
- 異常追蹤（2026-12-03 用戶決定「每個 repo 固定一個 issue」）：news-monitor.yml 最後一步 `scripts/news_health.py`（`if: always()`，不論前面成敗都跑）。異常＝本次有步驟失敗，或某個新聞來源（data/news/*.json 裡有 fetched_at 與筆數的檔，例如 google_rss、google_search、本站 *_news）連續 3 次排程收 0 則或沒更新（google_search 全部查詢失敗也算 0 則；單次 0 則可能剛好沒新聞，不算）。異常時重開本 repo 唯一的 `news-health` issue（標題「新聞排程異常追蹤（自動）」）並留言，同樣的異常不重複留言；恢復時留言並關閉。issue 不另開，歷次重開與留言就是反覆發生的紀錄；各來源連續次數存在 issue 內文的隱藏註解，不寫進 repo。google_search.py 連線失敗或回錯誤頁（feedparser 不丟例外）改算查詢失敗。
- 來源修正（2026-12-03，用戶要求檢查 CH、FR 的 google_rss 0 則與 Tw 的慈濟嘉義來源）：`scripts/process_news.py`（30 站同一份）以前只讀來源檔的 `news` 欄，存在 `articles`／`items`（Ca／Hk／Sg 是 `{"articles": {"all": [...]}}`）的來源（多站的 google_rss.json、Ca／Hk／Sg／Eu／Th 的在地新聞）一直沒被讀到；改由 `source_items()` 轉成統一格式（日期解析不了用來源檔 fetched_at），已是統一格式的不動。`scripts/fetchers/google_rss.py` 加 `parse_with_retry`（Google News 偶爾整次回空或錯誤頁，最多試 3 次、間隔 20 秒）。`scripts/news_health.py` 來源檔從 repo 移除後不再追蹤。
