# 製片流程｜AI Filmmaking Workflow

這是一套從藝術意圖出發的 AI 電影工作方法，不是新框架、模型排名或全量安裝清單。先確定觀眾要感受到什麼，再選能留下必要視聽證據的鏡頭與工具。

**給 AI 的單頁入口：[一次交給 AI 的製片手冊](docs/ai-production-runbook.md)。** 從工單到有聲成片、原生控制、驗收與續作，一頁可讀完。按缺口查 [英文 ID 製片索引](references/production-index.tsv)，並用 [可複製的工單](examples/shot-work-order.json) 開始。

- [從劇本到交付](docs/workflow.md)：五階段作法、根因診斷與驗收。
- [生成契約與模型指引](docs/generation-contracts.md)：輸入、權重、原生條件、相容性與一個完整例子。
- [導演語言與跨鏡連續性](docs/directing-and-continuity.md)：卡片、前後狀態、連續運鏡與接剪取巧。
- [聲音、時間軸與時序畫質](docs/sound-and-temporal-qc.md)：原聲、時間映射、閃爍與主觀驗收。
- [正式製片與可續接](docs/production-reliability.md)：原生執行回執、單一寫入者、以合格成片算成本。
- [生成條件、缺陷定位與驗收口徑](docs/shot-acceptance-and-bottlenecks.md)：有效分支檢查、保留原展演及空白驗收表。
- [H3 Ref2VA 週期性網紋修復](docs/h3-ref2va-periodic-grid.md)：匿名化實測、適用邊界與診斷順序。
- [藝術研究如何投入正式製片](docs/artistic-research-in-practice.md)：表演、觀眾、社群取用與持續工作。
- [可重用提示詞](prompts/director-toolkit.md)：導演、選型、生成、修復、驗收與交接。
- [公開權重參考表](references/minimum-weight-manifest.csv)：供對照工作流，不是安裝指令或本機盤點。空白欄表示未取得或不適用；`main` 不是不可變版本。Checkpoint 檔案大小不等於顯存佔用。

**導入順序：**先找已能解決問題的本機做法，再看官方模板和有作品示例的社群方法，最後才補確實缺少且有藝術價值的相依。發佈權利需依具體權重、各元件與服務條款另行核對；本庫不重發模型或第三方程式。

文件綜合公開來源和製片方法；表內不代表每種配置都已經在消費級 GPU 上驗證。公開稿不包含任何未公開作品、原始素材、帳戶或作業紀錄。
