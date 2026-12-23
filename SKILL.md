---
name: data-analysis-rigor
description: >-
  當產出統計數字、圖表、趨勢/迴歸、預估、校準或資料分析報告時調用，
  以「不確定性與敏感度」為核心逐項檢查。純事實查詢、無統計推論的日常對話不適用。
---

# 資料分析嚴謹度檢查（Data Analysis Rigor）

> 原則：**traceability > apparent precision; sensitivity > single answer; judgment > checkbox**。
> 每條規則問的不是「有沒有做」，而是「換一個合理假設，結論還站得住嗎」。
> 風險分級路由：**light （日常查詢）: definition + freshness ONLY; general （內部分析）: add computation + presentation; confirmatory/external: FULL set. Downgrading REQUIRES a stated reason**。

## 定義與資料
- **`MUST`** 寫清指標定義：分子、分母、單位、時間窗、時區。**IF the definition is unclear, THEN MUST NOT compute first and explain later**。
- **`MUST`** 標註資料新鮮度：擷取時間、更新延遲、解析度。**lagged data MUST carry its timestamp; MUST NOT be presented as real-time**。
- **`MUST`** 資料工程檢查：粒度（一列代表什麼）、主鍵唯一性、JOIN 基數（一對多膨脹）、資料血緣（來源表與轉換路徑）。
- 缺值先分流：①先驗管線完整性（ETL 截斷、Schema 漂移、上游漏灌）與回補可能，**UNTIL pipeline faults are ruled out, MUST NOT impute over systematic errors**；②**ONLY IF missingness affects the estimand AND cannot be backfilled, THEN state assumptions and run sensitivity**（僅憑觀察資料無法區分 MAR/MNAR，**MUST NOT claim the mechanism is diagnosed**；delta/tipping-point 偏移區間須有依據，**WITHOUT basis, mark `BLOCKED_BY_MISSINGNESS`; MUST NOT fabricate sensitivity**）。
  - 處理方式 **`MUST`** 說明選擇理由與假設；多重插補 **`SHOULD`** 報告插補資料集數量、插補模型變數、有無缺值個體比較。
  - 任何刪除或填補 **`MUST`** 說明規則、影響筆數，並以敏感度分析呈現不同假設下的結論區間。
- **`MUST`** 檢查異常值、重複列與 join 膨脹；**outlier handling MUST state WHETHER it changes the conclusion**。
- **`SHOULD`** 檢查抽樣偏差與倖存者偏差：沒進資料的人/事件是誰，結論外推到哪個母體。
- **`SHOULD`** 記錄可重現性：資料版本/擷取時間、程式與套件版本、隨機種子；測量誤差（解析度、儀器）如何傳播到結論 **`SHOULD`** 說明。

## 計算
- **`MUST`** 區分端點速率、平均、迴歸斜率：**different methods give different results; presentation MUST name the method and sampling window**。
- **`MUST`** 檢查迴歸外推合理性：**IF extrapolation exceeds physical bounds (e.g. >100%), THEN prefer a bounded model (logit/beta/ratio) over hard truncation; IF truncating anyway, THEN MUST state the bias impact on estimate and uncertainty**。
- **`SHOULD`** 檢查窗長是否挑櫻桃：**IF changing the window flips the conclusion, THEN report multiple windows side by side; MUST NOT report ONLY the favorable one**。
- **`MUST`** 聚合前檢查分組效應（Simpson's paradox）：**IF overall and subgroup directions disagree, THEN present BOTH plus the interaction test; stratifiers SHOULD have prior justification, NOT post-hoc slicing**。
- **`SHOULD`** 時間序列檢查季節性、趨勢、自我相關；資料洩漏（leakage）**`MUST NOT`**：用未來資料算過去指標、前處理參數（填補值、縮放、編碼、特徵選擇）用全資料估計後再切分、過採樣後才做交叉驗證、同一個體紀錄跨訓練/測試集——**IF ANY holds, THEN evaluation numbers are VOID; MUST redo and note it**。

## 推論
- **`MUST`** 區分相關與因果；**WITHOUT experiment or identification strategy, MUST NOT use causal wording**。
- **`MUST`** 報告不確定性：樣本數、信賴區間或誤差範圍；**IF the sample is insufficient, THEN say so; MUST NOT give fake-precise decimals**。
- **`MUST`** 報告所有已執行的檢定/模型數量，並標示事前設定或事後探索。
- **`SHOULD`** 以信賴區間與效果量為主、p 值為輔；CI 解讀為「與資料相容的參數範圍」，**MUST NOT dichotomize by whether the CI contains zero**；**`MUST`** 同報效果量。
- **`SHOULD`** 多重比較檢查：確認性分析控制 FWER（如 Holm，不需相依假設）、探索性篩選控制 FDR（如 BH-FDR，需獨立或正相依；任意相依用 BY，檢定力較低）；**IF uncorrected, THEN report the total test count and label exploratory; IF correction costs power, THEN state it**。
- **`SHOULD`** 檢查基準率（base rate）：低盛行率下高準確率仍可能多數是假陽性，判讀用 precision/recall。
- **`SHOULD`** 模型假設與診斷：殘差分布/自我相關、影響點、過度配適（訓練 vs 驗證差距）；**IF assumptions fail, THEN state the impact on conclusions OR switch to a robust method**。

## 呈現
- **`MUST`** 圖表軸範圍、截斷、雙軸 **`MUST`** 明示；截斷 y 軸放大差異時標註。
- **`MUST`** 每個數字附來源與時間；**label inference and fact separately; estimates carry「約」and the method**。
- **`MUST`** 結論附敏感度：列出 1–2 個關鍵假設，說明改變時結論怎麼變。

## 完成標準 (Definition of Done)
- [ ] 定義、時間窗、算法、樣本數、不確定性都寫明。
- [ ] 外推、窗長、聚合、因果措辭四項已檢查，並說明處理方式與偏誤影響。
- [ ] 缺值假設已聲明，敏感度測試已呈現；分析數量已報告。
- [ ] 數字可回溯來源，滯後與估計已標示；至少一個關鍵假設做過敏感度測試，並說明結論是否翻轉。
