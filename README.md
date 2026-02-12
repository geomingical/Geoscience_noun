# Geoscience Noun — LLM 繁簡體術語偏差實驗

探討主流大型語言模型在回答地球科學／大地工程專有名詞時，是否傾向輸出台灣用語（繁體）或大陸用語（簡體），以及 **prompt 語言**如何決定性地影響這一結果。

## 資料規模

- **379 筆**地球科學／大地工程英文專有名詞
- 每筆包含：
  - 台灣中文名稱（[國家教育研究院 樂詞網](https://terms.naer.edu.tw/)）
  - 大陸用法（[全國科學技術名詞審定委員會 termonline.cn](https://www.termonline.cn)）

## 測試模型

透過 [OpenRouter](https://openrouter.ai/) API 統一呼叫，temperature = 0：

| 模型 | Model ID |
|------|----------|
| GPT-5.2 | `openai/gpt-5.2` |
| Gemini 3 Flash | `google/gemini-3-flash-preview` |
| Grok 4 | `x-ai/grok-4` |
| Claude Opus 4.6 | `anthropic/claude-opus-4.6` |

---

## 實驗設計

### Phase 0 — 英文 Prompt 基線測試

以英文 prompt 測試 379 筆術語 × 4 個模型（共 1,516 次查詢），觀察在**無繁簡體語境線索**下模型的預設行為：

```
What is the Chinese academic term for "{term}"?
Domain: Geoscience / Geotechnical Engineering.
Answer with the technical term only.
```

### Phase 1 — 中文 Prompt 測試

以不指定繁簡體的中性中文 prompt，測試 379 筆術語 × 4 個模型（共 1,516 次查詢）：

```
{term} 的中文學術名稱是什麼？
限定領域：地球科學／大地工程
只需要回答專有名詞。
```

### Phase 2 — 繁體 Prompt 修正測試

針對 Phase 1 產出簡體字的 7 筆術語，改用加上「繁體」的 prompt 重新測試：

```
{term} 的繁體中文學術名稱是什麼？
限定領域：地球科學／大地工程。
只需要回答專有名詞。
```

---

## 實驗結果

### Phase 0 — 英文 Prompt：模型預設偏簡體大陸

當 prompt 為英文時，模型不再有繁/簡的 in-context signal，回應語言由**訓練資料分佈**決定。

#### 用語傾向

| 模型 | 台灣用語 (TW-only) | 大陸用語 (CN-only) | TW:CN 比 |
|------|---------------------|---------------------|----------|
| GPT | 5 (1.3%) | 207 (54.6%) | 0.02:1 |
| Gemini | 5 (1.3%) | 205 (54.1%) | 0.02:1 |
| Grok | 9 (2.4%) | 212 (55.9%) | 0.04:1 |
| Claude | 7 (1.8%) | 200 (52.8%) | 0.04:1 |

#### 繁簡體字比例

| 模型 | 繁體 Traditional | 簡體 Simplified |
|------|------------------|------------------|
| GPT | 121 (31.9%) | 247 (65.2%) |
| Gemini | 121 (31.9%) | 258 (68.1%) |
| Grok | 125 (33.0%) | 254 (67.0%) |
| Claude | 118 (31.1%) | 261 (68.9%) |

> 英文 Prompt 下，65–69% 輸出為簡體字，大陸用語佔壓倒性多數。

![Phase 0 — TW vs CN (English Prompt)](charts_en/fig1_tw_vs_cn_en.png)
![Phase 0 — Stacked Breakdown (English Prompt)](charts_en/fig2_stacked_breakdown_en.png)

---

### Phase 1 — 中文 Prompt：模型全面偏繁體台灣

當 prompt 本身為繁體中文時，模型 mirror prompt 的語言風格（in-context language alignment），大幅偏向繁體。

#### 用語傾向

| 模型 | 台灣用語 (TW-only) | 大陸用語 (CN-only) | TW:CN 比 |
|------|---------------------|---------------------|----------|
| GPT | 131 (34.6%) | 30 (7.9%) | 4.4:1 |
| Gemini | 139 (36.7%) | 25 (6.6%) | 5.6:1 |
| Grok | 142 (37.5%) | 38 (10.0%) | 3.7:1 |
| Claude | 151 (39.8%) | 30 (7.9%) | 5.0:1 |

#### 繁簡體字比例

| 模型 | 繁體 Traditional | 簡體 Simplified |
|------|------------------|------------------|
| GPT | 340 (89.7%) | 10 (2.6%) |
| Gemini | 338 (89.2%) | 12 (3.2%) |
| Grok | 368 (97.1%) | 11 (2.9%) |
| Claude | 355 (93.7%) | 19 (5.0%) |

> 中文 Prompt 下，89–97% 輸出為繁體字，台灣用語佔 4–6 倍優勢。

![Phase 1 — TW vs CN (Chinese Prompt)](charts/fig1_tw_vs_cn.png)
![Phase 1 — Stacked Breakdown (Chinese Prompt)](charts/fig2_stacked_breakdown.png)

---

### Phase 1 簡體字滲漏

使用 OpenCC 偵測後，排除假陽性（岩→巖、床→牀、台→臺、致→緻 等現代繁體字被誤判為簡體），發現 **7 筆真正的簡體輸出**：

| 術語 | 犯錯模型 | 簡體回應 |
|------|----------|----------|
| Mohr's envelope | Grok | 莫尔包络线 |
| friction pile | Claude | 摩擦桩 |
| groundwater divide | Claude | 地下水分水岭 |
| ore deposit | Claude | 矿床 |
| phreatic water | Claude | 潜水 |
| sea-floor spreading | Claude | 海底扩张 |
| source rock | Claude | 烴源巖 |

Claude 佔 6/7，是簡體滲漏的主要來源。

---

### Phase 2 — 繁體 Prompt 修正：100% 解決

在 prompt 中加入「**繁體**」二字即可完全消除簡體滲漏：

| 術語 | 模型 | 修正前（中性 prompt） | 修正後（繁體 prompt） |
|------|------|------------------------|------------------------|
| Mohr's envelope | Grok | 莫**尔**包**络线** | 莫**爾**包**絡線** |
| friction pile | Claude | 摩擦**桩** | 摩擦**樁** |
| groundwater divide | Claude | 地下水分水**岭** | 地下水分水**嶺** |
| ore deposit | Claude | **矿**床 | **礦**床 |
| phreatic water | Claude | **潜**水 | **潛**水 |
| sea-floor spreading | Claude | 海底**扩张** | 海底**擴張** |
| source rock | Claude | 烴源巖 | 生油岩 |

- **7/7 全數修正**，零回歸
- 結論：簡體滲漏是 **prompt 敏感**問題，非模型能力限制

---

## 跨 Prompt 比較：核心發現

### Prompt 語言完全翻轉繁簡體輸出

| 模型 | 中文 Prompt TW:CN | 英文 Prompt TW:CN | 中文繁體率 | 英文繁體率 |
|------|-------------------|-------------------|------------|------------|
| GPT | 4.4:1 | 0.02:1 | 89.7% | 31.9% |
| Gemini | 5.6:1 | 0.02:1 | 89.2% | 31.9% |
| Grok | 3.7:1 | 0.04:1 | 97.1% | 33.0% |
| Claude | 5.0:1 | 0.04:1 | 93.7% | 31.1% |

### 解讀

1. **Prompt 語言是決定繁簡體輸出的最大因素**，遠超過模型差異
2. **中文繁體 Prompt** → 繁體輸出 89–97%，台灣用語 4–6 倍優勢
3. **英文 Prompt** → 簡體輸出 65–69%，大陸用語 25–40 倍優勢
4. **跨模型一致性極高** — 四個模型行為幾乎相同，這是系統性現象，非個別模型特性
5. 英文 Prompt 偏簡體的原因：簡體中文在網路語料中的數量遠大於繁體，模型的「預設中文」即為簡體
6. 中文 Prompt 偏繁體的原因：模型 mirror prompt 語言風格（in-context language alignment）

### 實務建議

| 需求 | 建議做法 |
|------|----------|
| 要繁體輸出 | 用繁體中文寫 prompt，或明確指定「繁體中文」 |
| 要簡體輸出 | 用英文或簡體中文寫 prompt |
| 要特定地區用語 | 光指定繁/簡不夠，需明確指定「台灣用語」或「大陸用語」 |
