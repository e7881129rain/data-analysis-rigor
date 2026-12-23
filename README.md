# data-analysis-rigor

一個給 AI Agent 使用的 Skill：在產出統計數字、圖表、趨勢／迴歸、預估或資料分析報告時，以「**不確定性與敏感度**」為核心逐項檢查。

> 原則：可追溯 > 看起來精確；敏感度 > 單一答案；判斷 > 打勾。

## English summary

An agent skill for statistical rigor: uncertainty- and sensitivity-first checks before any number is reported — metric definitions, data freshness, missing-data triage (no MAR/MNAR "diagnosis" from observed data alone), endpoint-rate vs regression-slope, extrapolation bounds, Simpson's paradox, data leakage (preprocessing parameters estimated on full data, oversampling before CV, same subject across train/test), correlation vs causation, confidence intervals without dichotomizing, multiple comparisons (Holm / BH / BY), base rates, and model diagnostics. Risk-tiered routing keeps light queries light; confirmatory or external analysis gets the full MUST set.

Install (Claude Code, personal level):

```bash
mkdir -p ~/.claude/skills/data-analysis-rigor
curl -o ~/.claude/skills/data-analysis-rigor/SKILL.md \
  https://raw.githubusercontent.com/e7881129rain/data-analysis-rigor/main/SKILL.md
```

Note: rule logic (conditions, negation, precedence) is written in English; context and examples are in Traditional Chinese. Full documentation below is in Chinese.

版本：2026-12-23（洩漏規則擴充、模型診斷、邏輯句英文化）

## 何時調用

| 調用 | 不調用 |
| --- | --- |
| 產出統計數字、圖表、迴歸、預估、校準、分析報告 | 純事實查詢 |
| 需要對外或確認性的分析結論 | 無統計推論的日常對話 |

## 風險分級路由

| 等級 | 情境 | 檢查範圍 |
| --- | --- | --- |
| 輕量 | 日常查詢 | 只查定義與新鮮度 |
| 一般 | 內部分析 | 加計算與呈現 |
| 完整 | 確認性／對外 | 全套 MUST |

降級須註明理由。

## 規則涵蓋範圍

- **定義與資料**：指標定義、新鮮度、資料工程檢查（粒度、主鍵、JOIN 基數、血緣）、缺值分流、異常值、抽樣偏差、可重現性
- **計算**：速率／平均／斜率區分、外推合理性、窗長、Simpson's paradox、時間序列與資料洩漏（前處理參數全資料估計、過採樣後交叉驗證、同一個體跨集）
- **推論**：相關 vs 因果、不確定性、分析數量、CI／效果量、多重比較、基準率、模型假設與診斷（殘差、影響點、過度配適）
- **呈現**：圖表軸、來源與時間、敏感度

## 設計取捨（與常見做法不同之處）

1. **缺值不「診斷」機制，而是分流後聲明假設。** 僅憑觀察資料無法區分 MAR 與 MNAR，故先排除管線故障，再聲明假設並做敏感度；無依據時標 `BLOCKED_BY_MISSINGNESS`，不硬產假敏感度。
2. **CI 不做二分判斷。** 解讀為「與資料相容的參數範圍」，並要求報告已執行的分析數量。
3. **多重比較給選擇條件。** 確認性用 Holm 控制 FWER；探索性用 BH（需獨立或正相依）或 BY。
4. **風險分級，避免 MUST 過多造成形式合規。**

詳見 [`docs/evidence.md`](docs/evidence.md)（規則與文獻對照）與 [`docs/pof-report.html`](docs/pof-report.html)（驗收報告）。

## 安裝

將 `SKILL.md` 放入你的 Agent 平台的 skills 目錄。以 Claude Code 為例（個人層級）：

```bash
mkdir -p ~/.claude/skills/data-analysis-rigor
curl -o ~/.claude/skills/data-analysis-rigor/SKILL.md \
  https://raw.githubusercontent.com/e7881129rain/data-analysis-rigor/main/SKILL.md
```

更新時重跑同一指令即可（只覆蓋 SKILL.md，不帶入 repo 的 .git 與 docs）。其他平台的路徑與載入方式依各平台文件而定。

## 已知限制

- **尚未做量化效果評估。** 目前的驗收是人工審查，沒有「有／無此 skill」的對照實驗。
- 規則數量與模型遵守率的關係，目前只有間接證據（見 `docs/evidence.md`），且來自與統計審查不同的任務。
- 完成標準仍為勾選式清單；模型自行勾選不等於實際執行。
- 缺少項目：事前檢定力／樣本數規劃。

## 建議的驗證方法

準備 20–30 個已知藏有錯誤的提示（Simpson 悖論資料、MNAR 缺值、未校正的大量檢定等），分別在「無 skill／有 skill」下執行，記錄錯誤被指出的比例並附信賴區間。

## 貢獻

歡迎 issue 與 PR。修改規則時請附上依據（文獻或可重現的失敗案例）。

## 授權

MIT，見 [LICENSE](LICENSE)。
