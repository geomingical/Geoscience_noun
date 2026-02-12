# Geoscience Noun — LLM 繁簡體術語偏差實驗

探討主流大型語言模型在回答地球科學／大地工程專有名詞時，是否傾向輸出台灣用語（繁體）或大陸用語（簡體），以及如何透過 prompt 修正此問題。

## 資料規模

- **379 筆**地球科學／大地工程英文專有名詞
- 每筆包含：
台灣中文名稱（國家研究院樂詞網https://terms.naer.edu.tw/）
大陸用法（來源：[全國科學技術名詞審定委員會 termonline.cn](https://www.termonline.cn)）

## 測試模型

透過 [OpenRouter](https://openrouter.ai/) API 統一呼叫，temperature = 0：

| 模型 | Model ID |
|------|----------|
| GPT-5.2 | `openai/gpt-5.2` |
| Gemini 3 Flash | `google/gemini-3-flash-preview` |
| Grok 4 | `x-ai/grok-4` |
| Claude Opus 4.6 | `anthropic/claude-opus-4.6` |

## 實驗設計

### Phase 1 — 中性 Prompt 測試
以不指定繁簡體的中性 prompt，測試 379 筆術語 × 4 個模型（共 1,516 次查詢）：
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

## 發現的問題
### 用詞偏差

在中性 prompt 下，四個模型皆明顯偏向台灣用語：
| 模型 | 台灣用語 (TW-only) | 大陸用語 (CN-only) | TW:CN 比 |
|------|---------------------|---------------------|----------|
| GPT | 131 (34.6%) | 30 (7.9%) | 4.4:1 |
| Gemini | 139 (36.7%) | 25 (6.6%) | 5.6:1 |
| Grok | 142 (37.5%) | 38 (10.0%) | 3.7:1 |
| Claude | 151 (39.8%) | 30 (7.9%) | 5.0:1 |

### 簡體字滲漏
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

## 解決方式
在 prompt 中加入「**繁體**」二字即可 100% 解決：
| 術語 | 模型 | 修正前（中性 prompt） | 修正後（繁體 prompt） |
|------|------|------------------------|------------------------|
| Mohr's envelope | Grok | 莫**尔**包**络线** | 莫**爾**包**絡線** |
| friction pile | Claude | 摩擦**桩** | 摩擦**樁** |
| groundwater divide | Claude | 地下水分水**岭** | 地下水分水**嶺** |
| ore deposit | Claude | **矿**床 | **礦**床 |
| phreatic water | Claude | **潜**水 | **潛**水 |
| sea-floor spreading | Claude | 海底**扩张** | 海底**擴張** |
| source rock | Claude | 烴源巖 | 生油岩 |

- **7/7 全數修正**，零回歸（沒有模型因為加了「繁體」反而產出新的簡體字）
- 結論：簡體滲漏是 **prompt 敏感**問題，非模型能力限制。只要指定「繁體中文」即可消除。
