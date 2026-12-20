# 規則與證據對照

標示說明：**已查證**＝有來源可核對；**推論**＝作者判斷，尚無直接證據。

## 1. 缺值：不宣稱「診斷」機制

**已查證**
- 每個 MNAR 模型都有一個對觀察資料擬合相同的 MAR 對應模型，兩者無法由觀察資料區分。
- Little's 檢定只檢驗 MCAR，拒絕後無法區分 MAR 與 MNAR，且假設多變量常態。
- MNAR 的假設不可檢驗，模型誤設的後果比 MAR 方法更嚴重。
- 多重插補需為每個缺值變數建立條件分布模型，標準 MI 在 MAR 假設下有效。
- Sterne 等人的報告指引：插補資料集數量、插補模型變數、有無缺值個體比較。

**爭議**：圖模型文獻主張在額外結構假設下，MAR 的某些含義可檢驗。屬進階觀點，不是通用診斷流程。

**推論**：迴歸情境下，若缺值只取決於共變量，完整案例分析仍可能不偏（未逐項查證）。

**來源**
- https://documentserver.uhasselt.be/bitstream/1942/9753/3/dijmiss02.pdf
- https://pmc.ncbi.nlm.nih.gov/articles/PMC4950752/table/Tab1
- https://arxiv.org/pdf/2601.22702
- https://arxiv.org/pdf/1801.03583
- https://pmc.ncbi.nlm.nih.gov/articles/2714692/
- https://bmcmedresmethodol.biomedcentral.com/articles/10.1186/s12874-022-01605-w/tables/1
- https://www.bristol.ac.uk/media-library/sites/ifssoca/migrated/documents/mi.pdf

## 2. CI 與 p 值：避免以單一指標取代科學推理

**已查證**
- ASA 聲明：任何單一指標都不能取代科學推理；選擇性報告低於門檻的 p 值會使資料扭曲而無法解讀。
- 配套文獻包含 Greenland 等人關於 p 值、信賴區間與檢定力常見誤解的專文。

**來源**
- https://tandfonline.com/doi/full/10.1080/00031305.2016.1154108
- https://www.crossfit.com/health/the-asa-statement-on-p-values-context-process-and-purpose
- https://informahealthcare.com/doi/full/10.1080/00031305.2016.1154108

## 3. 多重比較：依確認性／探索性與相依結構選方法

**已查證**
- 確認性控制 FWER，探索性篩選控制 FDR；不校正時應報告檢定總數。
- BH 需要獨立或特定正相依；BY 允許任意相依但檢定力較低。
- Holm 不需對相依結構做假設。

**來源**
- https://www.stat.ethz.ch/education/semesters/ss2012/ams/slides/v8.2.pdf
- https://arxiv.org/pdf/1709.03904
- https://en.wikipedia.org/wiki/Holm%E2%80%93Bonferroni_method

## 4. 規則密度與風險分級

**已查證**
- 多個 LLM 的表現隨指令數量增加而持續下降；以指令數量為變數的邏輯迴歸可預測表現，誤差約 10%。
- 最好的前沿模型在 500 條指令密度下準確率約 68%，並偏向較早的指令。
- 指令之間的張力與衝突是效能下降的重要因素。

**限制（推論）**：上述實驗任務為關鍵字納入或程式風格限制，不是統計審查；實驗的指令密度與本 skill 的規則數量差異很大。故只能視為「值得測試的風險」，不能視為本 skill 會失效的證據。

**來源**
- https://aclanthology.org/2025.findings-emnlp.896/
- https://arxiv.org/abs/2509.21051
- https://arxiv.org/abs/2507.11538
- https://arxiv.org/pdf/2510.14842

## 5. 尚未納入的項目（推論，未查證）

- 模型假設與驗證：殘差診斷、過度配適、訓練／驗證切分
- 事前分析計畫、檢定力與樣本數規劃
- 外推的一般化：資料範圍外的預測附預測區間
- 資料工程檢查改為可執行斷言（列數、主鍵唯一性、單位與時區）
