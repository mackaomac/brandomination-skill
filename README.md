# 時刻智能（ABM AI）BRANDomination Skill v3.0

把品牌做成 AI 願意引用的標準答案。這份技能包給 Grok、Claude、Cursor 或其他代理使用，也可當顧問作業手冊。

## 內容

| 檔案 | 用途 |
|---|---|
| `SKILL.md` | 主技能。丟給代理後依四階段執行完整 BRANDomination |
| `references/01-intake-and-brand-profile.md` | 品牌資訊檔案欄位與證據規則 |
| `references/02-geo-abmrank-analysis.md` | GEO 整備與 ABMRANK 八維打分 |
| `references/03-competitor-seo-geo.md` | 四家對手比較與攻擊關鍵字 |
| `references/04-abmrank-prompt-template.md` | 16 題提問模板 |
| `references/05-knowledge-base.md` | 知識庫七層 |
| `references/06-four-rights-brand6-180.md` | 四大權利、BRAND-6、180 天 |
| `references/07-service-operating-system.md` | PRO / STAR / DIAMOND 與提案節奏 |
| `BRANDomination-Skill-v3.0.md` | 上述全部合併成一個 Markdown |

## 安裝

**Grok**  
在對話上傳 `SKILL.md`，需要細節時再上傳對應 `references/`。或把整個資料夾放到專案 skills 目錄。

**Claude**  
複製資料夾到 `.claude/skills/brandomination/`（保留 `SKILL.md` 檔名）。

**Cursor**  
複製到 `.cursor/skills/brandomination/` 或專案內 `skills/brandomination/`。

**ChatGPT / 其他**  
先上傳 `SKILL.md`，分析進行到該階段再補 references。不要一次貼上全部長文，以免稀釋主流程。

## 使用方式

對代理說：

> 用 BRANDomination v3.0 分析 https://www.example.com，市場台灣。

代理必須依序產出：品牌資訊 → GEO/ABMRANK → 競爭比較 → 四大權利 / BRAND-6 / 180 天 / 服務建議。

## 規則

- 出具單位：時刻智能（ABM AI）
- 預設繁體中文、台灣市場
- 禁止捏造事實；未知寫「未公開 / 待補」
- 沒有 ChatGPT / Gemini / Claude / Grok 現場實測時，ABMRANK 只能是估計

版權與方法論歸時刻智能（ABM AI）。可內部使用與客戶交付；轉售或改掛其他出具單位需取得授權。
