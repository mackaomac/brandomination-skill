---
name: brandomination
description: >
  Run 時刻智能（ABM AI）BRANDomination v3.0 from a website URL, brand name, or
  uploaded brand pack. First extract a brand dossier, then GEO plus ABMRANK,
  then competitor GEO/SEO, then Four Rights, BRAND-6, knowledge base, 180-day
  plan, and service recommendation. Triggers on website audit, brand upload,
  ABMRANK, GEO, 品牌答案主權, competitor analysis, or 180-day brand plan.
metadata:
  type: workflow
  version: "3.0"
  owner: 時刻智能（ABM AI）
  language: zh-Hant
  market: Taiwan
---

# BRANDomination Skill v3.0

由 **時刻智能（ABM AI）** 出具。目標：讓品牌在 Google + ChatGPT / Gemini / Claude / Grok 中被正確識別、描述、比較、推薦，並走到可完成的轉換。

預設語言：繁體中文。預設市場：台灣。概念測試模型：ChatGPT、Gemini、Claude、Grok。未經用戶要求，不要引入中國大陸 LLM。

禁止捏造營收、認證、客戶名、媒體、排名、測試分數。未知一律寫「未公開 / 待補」。沒有現場四模型實測時，分數必須標為估計（estimate）。

報告出具單位一律寫「時刻智能（ABM AI）」，禁止寫 A+PLUS 或 A+Plus。

## 何時使用

用戶提供以下任一輸入時立即執行，不要先閒聊：

- 官方網站 URL（優先）
- 品牌檔案（介紹頁、產品表、新聞稿、既有報告）
- 品牌名稱 + 市場 + 1–2 個種子關鍵字

若缺官網，問一次。若用戶要先用名稱繼續，把實體事實標為不完整，仍跑完整流程。

## 執行順序（不可跳）

四個階段必須依序完成，再給 BRAND-6 / 180 天 / 服務建議：

1. 品牌資訊檔案（Definition Right）
2. 完整 GEO + ABMRANK（Definition + Recommendation）
3. 競爭對手 GEO / SEO（Comparison Right）
4. 四大權利、BRAND-6、知識庫、180 天、服務建議（Conversion Right）

深度規範見 `references/`：

- [01 品牌資訊](references/01-intake-and-brand-profile.md)
- [02 GEO + ABMRANK](references/02-geo-abmrank-analysis.md)
- [03 競爭比較](references/03-competitor-seo-geo.md)
- [04 提問模板](references/04-abmrank-prompt-template.md)
- [05 知識庫七層](references/05-knowledge-base.md)
- [06 四大權利 / BRAND-6 / 180 天](references/06-four-rights-brand6-180.md)
- [07 服務等級](references/07-service-operating-system.md)

## 硬性規則

- 每個事實標註 verified / inferred / assumed / missing。
- 醫療、食品、金融、法律、教育宣稱放入 `regulatoryFlags`，不得自行發明健康或獲利承諾。
- 未測的 ABMRANK 題目寫 `mentioned: unknown`，不要假裝做過四模型實測。
- 輸出先給人類可讀的 Markdown 報告；若系統要求 JSON，鍵名必須與本技能一致。
- 精簡：每個說明 40–80 字。不要空話。

## ABMRANK 八維（加總 100）

| key | 中文 | 滿分 |
|---|---|---|
| entity_clarity | 實體清晰度 | 12 |
| prompt_relevance | 提問相關性 | 12 |
| authority_content | 權威內容 | 18 |
| evidence_network | 證據網絡 | 15 |
| answer_visibility | 答案能見度 | 15 |
| description_accuracy | 描述準確度 | 10 |
| conversion_readiness | 轉化準備度 | 10 |
| geo_maturity | GEO 成熟度 | 8 |

區間：0–29 隱形 / 30–49 被識別 / 50–69 被考慮 / 70–84 被信任 / 85–100 答案權威。

## 最低產出清單

- 品牌資訊檔案（法定名、產品、客群、轉換路徑、E-E-A-T、GEO 訊號、缺口）
- 核心關鍵字 1–4 個 + 延伸提問
- 八維分數與理由
- 16 題 ABMRANK 提問表
- GEO 整備表
- 4 家競爭對手
- P0 / P1 攻擊關鍵字
- 四大權利（定義 / 比較 / 推薦 / 轉化）
- 知識庫七層
- 180 天四階段
- 服務建議 PRO / STAR / DIAMOND，下一步指向時刻智能（ABM AI）

## 報告標題格式

```
# BRANDomination 報告 · {品牌}
出具：時刻智能（ABM AI）
日期：YYYY-MM-DD
分數：{n}/100 · {區間中文} · {estimate|live}
```
