# 02 · GEO + ABMRANK

階段 B + R。權利：定義權、推薦權。

GEO（Generative Engine Optimization）看機器是否讀得懂、引得到、寫得準。  
ABMRANK 看品牌在真實提問裡有沒有被提到、排第幾、描述對不對。

沒有對 ChatGPT、Gemini、Claude、Grok 逐題實測時：

- `scoreMode = estimate`
- 提問表 `mentioned = unknown` 或依公開證據做保守估計
- 標題必須寫「公開證據估計，並非現場實測」

## GEO 整備清單

對每個項目評 `strong` / `partial` / `missing`：

| 項目 | strong 的樣子 |
|---|---|
| llms.txt | 根目錄有機器可讀品牌說明，含法定名、產品、sameAs |
| Organization / LocalBusiness schema | JSON-LD 與 NAP 一致 |
| Product / Service schema | 主力產品有名稱、描述、品牌 |
| FAQPage | 高意圖問答，不是假 FAQ |
| 定義頁 | 「{品牌}是什麼」有可引用段落 |
| 比較 / 指南頁 | 有標準、場合、差異，而非攻擊文 |
| 作者與日期 | 答案型內容可追溯 |
| 語系 | 繁中為主；需要時才有英文 |
| 答案頁 CTA | LINE / 電話 / 商城 / Maps 出現在內容區 |
| 內部連結 | 定義 → 比較 → 購買路徑連得起來 |

官網 200 但全是形象輪播，GEO 仍可接近 missing。

## 八維打分（加總 100）

給分必須有一句理由，理由要指到證據，不要寫「表現不錯」。

**實體清晰度 / 12**  
品牌名、公司名、產品名是否同一實體？有沒有別名衝突？

**提問相關性 / 12**  
種子關鍵字與高意圖提問是否被內容覆蓋？健康、價格、場合等異議題有沒有缺？

**權威內容 / 18**  
有沒有定義頁、比較頁、指南、FAQ？還是只有首頁與關於我們？

**證據網絡 / 15**  
媒體、評價、百科、社群、sameAs 是否能被模型當成引用？官網有沒有把證據收斂？

**答案能見度 / 15**  
估計能否進入 shortlist。高知名度可以加分，但不能直接給滿分。

**描述準確度 / 10**  
模型若提到品牌，產品與定位會不會過時、鎖在錯誤類別？

**轉化準備度 / 10**  
被推薦之後，能否在 30 秒內走到 LINE、電話或正貨？

**GEO 成熟度 / 8**  
llms.txt、schema、FAQ、citation-ready 段落。技術分，不要用品牌知名度灌分。

## 區間

- 0–29 隱形：實體不清楚，提問幾乎不會提到
- 30–49 被識別：知道名字，無法當答案
- 50–69 被考慮：會進 shortlist，但不是標準
- 70–84 被信任：高意圖題穩定出現，描述大致正確
- 85–100 答案權威：定義、比較、推薦、轉化四權都在

高知名消費品牌若官網是集團架，常見落在 55–72，不要因為「大家都知道」就打 90。

## 提問表

用 [04 提問模板](04-abmrank-prompt-template.md) 產出 **16 題**。每題記錄：

- category
- prompt（用品牌真實名稱，不要用 {品牌} 占位）
- mentioned：Y / N / unknown
- position：首位 / 並列 / 未進 shortlist / 未測
- descriptionAccuracy：accurate / partial / wrong / absent
- competitorsAppearing
- note

估計模式可依公開內容推「應不應該被提到」，但 note 必須承認這不是實測。
