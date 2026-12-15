# Contributing｜貢獻指南

**不用會寫程式，不用克隆儲存庫。** 從 [Issues](https://github.com/ntsuna10-blip/ai-filmmaking-workflow/issues/new/choose) 回報一個實際製片問題、可重現差異或權利／來源更正。先搜尋同一問題或 [製片索引](references/production-index.tsv) 的英文 ID。可用自己的語言；若能附一行英文摘要更便於跨語協作，不作門檻。不要把客戶片、未獲授權畫面或完整工單貼進公開 Issue。

## What to submit｜交付最小有效增量

1. 問題與影響：觀眾看到／聽到什麼，或哪一步無法執行。指出現有檔、章節或 ID；原地修訂優先。
2. 改法與證據：提供可公開的最小案例、前後差異、基準版本／時間碼。能用合成或匿名摘要就不貼原片。標明「研究／上游文件」「技術可重現」「正式製片使用」「原速有聲藝術驗收」「真實觀眾回饋」中實際取得的證據；這些證據不可互相替代。正式採納可附上最少必要而經授權的收據。
3. 邊界與相依：平台、版本、模型、權重／授權、硬體限制、失效場景和回退；只列會改變決策的條件。來源沒有驗證時標為未知，未量測不報節省倍率。
4. 溯源與權利：原作者、原始連結、適用授權、修訂與來源在現有文件就地標示；需要集中致謝則更新 [NOTICE](NOTICE)。尊重適用上游授權，不移植權利不明內容。對上游缺陷優先連回已有議題或修正；公開報告不得帶私有證據，漏洞依上游私下通報管道。
5. 人類／AI 的實際貢獻：誰構思、驗證、編輯，AI 協助哪一部分、由誰實際查核。不要上傳私有完整提示詞。沒有真人同步影音觀察就不宣稱人類審片；沒有真實觀眾資料就不宣稱觀眾採納。

### 問題回報、內容納入與翻譯

單純回報問題不需要 DCO 或讓渡權利。維護者要納入投稿者的原創表達，先確認有權授權的人認可最終文字、公開範圍、署名及本庫適用授權。Issue 的選填勾選不涵蓋附件、客戶素材或第三方權利；維護者和 AI 不代簽 DCO。證據應標示是本人陳述、有限範圍審查，或可由公眾獨立查核；檔案雜湊不是藝術或權利證明。

翻譯沿用同一知識 ID，記原文版本、變動和校對狀態，不新增另一份索引。AI 協助時標明工具與實際影響、誰驗過哪些內容，以及未驗範圍。

## Mature upstream reuse｜成熟方案復用矩陣

| 上游與證據級別 | 採用決策 | 本庫只保留的差異／不引入 |
| --- | --- | --- |
| [Linux Kernel 提交規範](https://docs.kernel.org/process/submitting-patches.html)、[回歸處理](https://docs.kernel.org/process/handling-regressions.html)、[DCO 1.1](https://developercertificate.org/)；現行上游工程流程與正式聲明 | 適配最小變更、上游優先、真人簽署與回歸優先 | 保留製片證據及適用邊界；不搬核心維護者階層、郵件流程或機器人 |
| [Agent Skills 官方規格](https://agentskills.io/specification)；正式格式，非特定宿主驗證 | 直接沿用短入口、按需讀參考的原則；首期不加入安裝入口 | 一個公開索引；不同宿主的發現、遠端讀取或區段支援須另外實證 |
| [GitHub 原生模板](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates)；官方功能 | 直接復用 Issues 與 PR；有需求再開 Discussions、用 Releases | 只留兩個最小模板；無外掛、Actions、網站或排程 |
| [ComfyUI 官方 CLI 技能](https://github.com/Comfy-Org/comfy-cli/tree/main/comfy_cli/skills)、[工作流模板](https://github.com/Comfy-Org/workflow_templates)；官方實作／範例，不代表每個組合在本機已驗收 | 按現役缺口引用對應正式版本，產線已有相容路徑就用現役；上游缺陷回原專案 | 保留實際輸入契約、就地證據與版本限制；不搬全量技能、節點、權重或付費預設 |
| [Blender Studio《Sprite Fright》製片案例](https://studio.blender.org/projects/sprite-fright/pipeline/)；有作品的作者製片案例，非獨立比較 | 引用並適配前期迭代、鏡頭交接與成果可回溯 | 驗證戲劇收益，不要求 Blender Studio 伺服器、Git LFS 資產流程或其藝術風格 |
| [Morevna Project 開放動畫示範](https://morevnaproject.org/anime/demo/)；有正式公開作品的作者案例 | 引用跨工具動畫方法，不照搬資產或配樂 | 保留可移植的判斷；原頁標示的音樂例外及個別資產授權不推定適用全部 |
| [Creative Commons 相容清單](https://creativecommons.org/compatible-licenses/)、[OSI MIT](https://opensource.org/license/mit)、[SPDX 標記指引](https://spdx.dev/learn/handling-license-info/)；官方條款與標記 | 保留 CC BY 4.0／MIT 分類，引用上游實際授權 | SPDX 是標示不是授權。CC BY-SA、GPL 或社群模型的限制逐件核對，不因授權名稱相近而改標；CC 官方列的 BY-SA 4.0 → GPLv3 僅是特定情況的單向相容。無把握就只連來源，不收入素材或程式。 |

來源表不是成熟度排名。區分正式規格、公開實作、作者有作品案例、獨立驗證及未驗證研究；「能執行」不等於「作品好看」。若已有可用上游項目，優先引用或回饋，只記本庫證明有效的最小製片差異。沒有實際收益的替代系統不採用。

## How to submit｜問題、PR 與簽署

- Issue 提案不要求 Git 簽署；不方便操作 PR 的貢獻者可請維護者代整理。維護者先讓原貢獻者能確認文字、公開範圍與署名，再以已確認的權利提交；不冒簽、不替對方保證權利。對方若用公開留言交稿，須先同意內容可公開，不要把私訊轉貼為公開證據。
- 每個準備合併的提交，真人提交者須按 [DCO 1.1](https://developercertificate.org/) 確認有權提交，並以自己的身份加入 `Signed-off-by: 名稱 <email>`（CLI 可用 `git commit -s`；網頁可填在提交訊息末尾）。可用自己的 GitHub noreply 地址；簽署會留在公開提交歷史。DCO 是提交權利聲明，不是所有權轉讓，也不是安全認證。維護者只能代表自己簽；不替其他作者簽署。網頁或合併操作若產生新提交，合併前核對簽署與作者資料仍正確。
- 有實質 AI 協助時，在提交尾註或 PR 的持久紀錄寫 `Assisted-by: 工具／模型（用途）`，例如「整理引用；作者核對」。這是本庫透明慣例，不替代 DCO、人類審查或上游授權。若使用維護者代整理，PR 說明誰原始貢獻、誰能授權、誰簽署。
- 貢獻者保有自己的權利。原創文件、提示詞與索引編纂，以及原創程式範例與指定模板，依 [LICENSE](LICENSE) 的不同內容授權；保留既有作者和上游署名。不確定權利時先不要提交實質內容。新增治理文件及模板適用 LICENSE 所列文件授權。
- 支援改善、驗收、翻譯與來源更正，不接受大量未經驗證的 AI 生成文件。用一個可審閱 PR 修一個主問題；保持現有索引 ID、讀取方式與過往證據。
