# 正式製片：可續接、低重工與安全退役

這章取自早期執行、資源與多代理研究仍有用的部分，不復活舊軟體架構或固定人員分工。

## 一個真正的製片入口

接案、修改和續作應對到同一份作品狀態；原生 API、CLI、MCP 或既有 GUI 都可以，但不能各自分出一個現役真相。**導演意圖 → 實際 payload → 執行回執 → 產物位元組 → 範圍化的藝術採納**，這條鏈比多寫一份設定更重要。

- 同一鏡頭和時間軸一次只有一個寫入者。其他代理可以審片、整理來源或提出另一版，不覆寫同一版本。
- 不用只看選單或工作流檔。保存真正發到服務的模式、模型、提示、時長、參考映射與授權邊界；出錯時讀實際回執，不從配置猜。
- 已送件但結果不明時，先讀原請求回執與執行歷史。只在確知沒有生成、費用或資料副作用才再次派送；回執遺失不等於工作沒有副作用。
- 輸出保存後核對實際 bytes、可播放、可讀的聲部與版次。區分候選、採納、拒絕、退役。採納只對被驗收的範圍與版次有效。

### 單鏡預檢如何交給剪輯

導演明確關掉一個效果，轉接器卻省略了那個選項，預設就可能改變畫面。先比對原始指定值與實際準備傳遞的參數陣列，保留 `off`、數字 `0` 和原生允許的空字串。已送件就鎖定原收據版本，版本不明或衝突時先找回收據。預設檔裡的值、可能繼承的值、引擎實際採用的值分開記，後者沒有執行證據就標未知。

下列原創 Python 範例（MIT）只回傳有落差的選項名稱。傳入明寫的單值選項和字串陣列，別傳拼接後的命令列。每個選項必須獨立佔一格，下一格為值。可重複選項、`--key=value`、裸旗標或值可能與選項同名時，改用工具原生解析結果。

```python
def scalar_gaps(expected, argv):
    """Check explicit single-value flags. Return names only."""
    gaps = []
    for flag, value in expected.items():
        indices = [i for i, word in enumerate(argv) if word == flag]
        if len(indices) != 1:
            gaps.append(flag)
            continue
        pos = indices[0] + 1
        if pos >= len(argv) or argv[pos] != str(value):
            gaps.append(flag)
    return gaps

assert scalar_gaps({"--effect": "off", "--offset": 0, "--pins": ""},
                   ["--offset", "0", "--pins", ""]) == ["--effect"]
```

剪輯端先核對父版雜湊和採納紀錄，再以唯讀方式列出影格範圍、關鍵影格、色彩、原音處理意圖及隔離候選位置。遇到候選與收據分兩次改名，第一步完成後仍可能中斷。若無法辨認完整配對，或採納狀態不明，保留父版和現存檔案，只開放檢視與規劃，停用寫入及撤回。

**有限技術觀察。** Windows 本機的離線預檢曾漏傳明示值。修正後，一組輸入的八項指定值都能逐一對上，仍有五項未知。另以 NTFS 上的短字串檔完成兩項檔案檢查，涵蓋同名拒寫、模擬收據改名失敗後清理、拒絕撤回已採納或越界的檔案，以及隔離撤回時保留父版。未驗證突發中斷復原、引擎實際相容性或成片效果。

**中斷後先找漏件。** 逐項核對清單，會漏掉本來就沒列入的檔案。由剪輯端獨立指定必要的檔名與角色，另從隔離目錄列出實際成員，排除封裝清單本身。比對這兩者和清單，包含這次輸出自己持有的局部編碼檔。不要用清單提供的任意路徑開檔。

下列原創 Python 範例（MIT）沿用唯讀診斷的成員檢查。解析清單時須先拒絕重複鍵。範例只比對名稱和角色，不檢查內容或授權。

```python
def exact_members(actual, manifest, required):
    """Match observed leaf names and declared roles without opening payloads."""
    names = list(actual)
    pairs = list(required)
    if not pairs or not isinstance(manifest, dict):
        return False
    if len(names) != len(pairs) or len(manifest) != len(pairs):
        return False
    if any(not isinstance(n, str) or not n or n in (".", "..")
           or n.endswith((" ", ".")) or any(c in n for c in ("/", "\\", ":", "\0"))
           for n in names):
        return False
    if len({n.casefold() for n in names}) != len(names):
        return False
    expected = dict(pairs)
    return (set(names) == set(manifest) == set(expected)
            and all(isinstance(meta, dict) and meta.get("role") == expected[n]
                    for n, meta in manifest.items()))

required = [("take.bin", "candidate"), ("record.txt", "receipt")]
manifest = {"take.bin": {"role": "candidate"}, "record.txt": {"role": "receipt"}}
assert exact_members(manifest.keys(), manifest, required)
partial = {"record.txt": manifest["record.txt"]}
assert not exact_members(partial.keys(), partial, required)
```

即使名稱、角色、收據雜湊都吻合，也只能說紀錄相符。媒體內容、目前的採納決策權與交易是否完成仍須分開判斷。若無法在同一寫入鎖內向可信來源確認目前版次與處分權，就只列出暫存、孤立檔或撤回中斷的狀態。外部聲明、時間戳和命令列旗標都不能授權移動檔案。

**補充觀察。** 另兩項無媒體 NTFS 契約使用短字串檔，完成同卷整包改名、辨認未發布暫存，以及模擬撤回中斷後的處理。移動僅在隔離契約內執行。正式診斷入口在隔離目錄缺席時回報未知，不建立目錄，並拒絕寫入旗標。未測真實斷電或對正式媒體執行恢復。

**交接時分開核對生成收據與成片座標。** 同一素材可以出現在多鏡。按完整提交 ID 去重，再問引擎終態能否連回這一筆。日誌只有順序、步數與輸出數量時，即使只剩一種配對，耗時仍列「推定」。把推定秒數、實測秒數、上游參考素材與合格成片總成本分欄。缺證據的欄位留空，勿將各鏡共用的素材重複加總。

改剪後先對齊版次、來源、幀率與時間基準。若收據明載同一段素材在鏡內和成片的等長區間，且逐格連續、沒有變速，才可在該區間內用兩個起點的差換算座標。舊事件落入後續替換區就標未知。只有整段範圍時，保留這段即可，別把起點當成確切的接觸格。僅憑舊腳本的時間常數也無法定位新剪輯裡的表情。

本次只讀接入保留上述證據層級。核對範圍限於既有紀錄、程式與命令列入口，未重跑歷史作業或複驗成片。

**收取終態時逐筆核對身分。** 比對送件回覆、歷史紀錄的鍵、佇列項目和每一則事件的工作 ID。事件缺 ID、終態互相矛盾、提交圖與執行圖無法對應時，保留未知。另核對輸出節點和實檔。即使檔案存在且有內容，還要分別確認能否解碼及是否採納。起訖時間缺一端或時鐘倒退，就留空該段耗時，別用客戶端時間補伺服器時間。

**把畫面上的接點綁到取樣時刻。** 同一輸出幀若改取另一個來源時刻，即使鏡位未動，原本的接點也可能滑開。時序、取景與色調分開控制。重排來源取樣或改裁切時，標記受影響的追蹤需要重算。只改色調時，另看受光與接縫。動作只在原有可用區間內求值，切點當格交給下一鏡。超出已知臂長的目標保留為不可達，避免硬拉肢體。

本機已讀回選用入口和控制清單。沒有呼叫在用引擎、取得正式終態、重算既有動作或渲染影格。

## 確定任務走工具，藝術決定留給導演

決定性工作優先讓現有工具做：版本比對、時間碼、遮罩格式、容器、雜湊、資源或日志。高能力模型用在角色動機、表演、跨感官理解和原因仍不明的問題。只有分支真的獨立，且能省重工或提高藝術品質，才委派其他代理；共享一份現況與原證據，不反覆轉述。保留實際的多模態審片，不能拿節省 token 替代它。

## 異質記憶體與成本

VRAM、系統可用 RAM、系統記憶體提交額度、處理程序及磁碟時序分開讀。查不出佔用是未知，不是零。卸載、預取、暖引擎、文字條件快取和唯讀權重映射要以當前 runtime 支援為準，SSD 分頁不是等效顯存。若移到另一環境或加上轉接層不能明顯改善真實交付，不搬。只在確有瓶頸時比較相同影片設定與採納門檻，別把單一推論速度當成成片成本。

### 原生工具與可續接的正式工單

只在工具串流完整後執行：核對實際宿主提供的工具名稱、參數、核准素材身分與有效生成條件。將結果回傳給原呼叫，保留失敗、未知與原生工作識別；「JSON 合法」不等於引用正確，也不等於已拍出所需表演。

分開記錄模型工具呼叫 ID、傳輸追蹤 ID、引擎工作 ID 與製片工單。逾時先查原工作與產物，不用新 ID 盲目重送。引擎回報完成後，把有權使用的媒體保存至既有資產目錄並確認實檔；暫存查不到不代表從未生成。原速同步觀片與藝術採納另記。

- [Model Context Protocol：工具規格](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) 說明工具結果與錯誤的表達；提示欄位不能創造去重保證。
- 版本例：[Tela v0.5.20](https://github.com/sfumato-ai/tela/tree/v0.5.20) 的請求追蹤 ID、[ComfyUI v0.47.0](https://github.com/Comfy-Org/ComfyUI/tree/v0.47.0) 的 prompt ID，均不能代替原生工作對帳。只引用上游行為，不加入安裝相依。

### 判斷快取與搬運是否真的節省時間

把語義工單、前綴／推論狀態與 GPU／RAM／磁碟的權重駐留分開。區分冷啟動、同程序命中與跨程序恢復，確認模型、權重、模板、介面和有效條件相容；看實際復用與重算量、恢復加剩餘預填時間，不把成功回應、檔案存在或快取來源命中當成少算。原生支援例：[llama.cpp 的 checkpoint 保存修正（Tough-Respawn）](https://github.com/ggml-org/llama.cpp/pull/26004)；不能外推其他引擎或所有模型。

DiT 階段計時可能包含運算、傳輸與等待。沿下一筆原本就必要的正式工作，先讀引擎回執，再視情況用 [NVIDIA Nsight Systems](https://docs.nvidia.com/nsight-systems/UserGuide/) 或 [Microsoft WPR](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options) 量測同一時間窗。分清真正暴露在關鍵路徑的等待與已重疊的搬運；不把並行區段相加、不把配置上限當駐留量。Windows 可同時查實體磁碟、專用與共享顯存、RAM／Commit、檔案 I/O 與換頁。[Tela Windows HostBudget 修正（PigHoush）](https://github.com/sfumato-ai/tela/pull/357) 僅用於問題與版本相符的路徑；發布修正不等於本機已提速。

不要另重拍來湊測量。只有觀眾可感的成品品質不下降、且同範圍合格成片的總成本有證據改善，才宣稱最佳化；不同鏡頭的耗時只能當線索。


#### 先找阻塞下一次運算的依賴

用原工單既有日誌與正式產片的必要觀測，確認實際工作程序、時間範圍與計時口徑。以 [Tela v0.5.20 的 H3 路徑](https://github.com/sfumato-ai/tela/blob/v0.5.20/native/src/models/h3/pipeline.cpp) 為例，DiT 報表合計 refiner 與各步計時，不能當作 GPU 純算術。若要歸因，找出「下一個 kernel 等哪個依賴最後就緒」，只計真正阻塞的區間；已重疊的搬運不算可回收時間。短追蹤只代表該窗，量測結束不能終止工作程序，也不接管別人的記錄。

[Tela v0.5.20 的 H3 Graph 判定](https://github.com/sfumato-ai/tela/blob/v0.5.20/native/src/models/h3/dit_graph.cpp) 排除串流 blocks，不以強制開啟繞過。釋放資源也不是探測忙碌的手段：先從原工作對帳、保存產物、確認可交接，才使用引擎原生釋放；可能等待中的釋放請求不能證明資源已空。上游修正應對照實際候選版本，例如 [Tela #387（Aatrox00，單次 CLI 的 codec 駐留）](https://github.com/sfumato-ai/tela/pull/387) 與 HostBudget 是不同問題，不需一起改。

快取要辨識命中的是什麼。[Basalt v0.7.3 文件](https://github.com/jesdga95/basalt/blob/v0.7.3/docs/running.md) 的完成行 hit 表示專家權重快取，不是已重用提示前綴。檢查既有工作下實際復用／新算的數量與總時間；不能用「目錄已存在」、設定已開或版本發布來宣稱節省。

#### 容量不等於顯存頻寬

分開記實體顯存、主機 RAM、唯讀權重存放、模型分散運算與外部記憶體。額外容量若只讓模型「載得進去」，不一定讓鏡頭更快。以每組權重實際到達、下一段運算開始與 GPU 暴露等待判斷；若搬運已被前段運算遮住，增加預讀不省時間，還可能擠掉常駐權重。DiT 權重、活躍 KV、停放狀態與 VAE 工作集要分開評估，優先用既有引擎的駐留與預讀。

[Cinderella-Man／VRAMShare 的作者測試](https://github.com/Cinderella-Man/vramshare/blob/9d7999715c2672b65571a2af1b3d181d58d79440/docs/results/amd.md)需區分「第二張 GPU 也做運算」和「同樣運算只換傳輸路徑」，不能將原型的結果當成 Windows 單卡擴容證據。[NVIDIA CUDA 13.5](https://docs.nvidia.com/cuda/archive/13.5.0/cuda-driver-api/cuda_driver_api/group__CUDA__TYPES.html)明示其中一項 I/O 記憶體註冊旗標在 Windows 不生效；[Innodisk CXL 擴充卡](https://www.innodisk.com/en/products/dram-modules/cxl/cxl-add-in-card)是產品例，不代表消費級工作站或現役生成引擎可當原生 VRAM 使用。除非有相符相容性與成片實證，外部記憶體仍列研究，不作部署依賴。

## 藝術價值優先的預算治理

- **硬性授權不是估算。** 逐池確認帳號、用途、期間、單位、餘額與硬上限 H。新增付費前，以可靠的本次費用上界檢查 `A + K + 本次上界 ≤ H`，每個適用的邊界都要成立。價格不明、無可執行上界或超出授權，只暫停該支出；保留最佳方案及所需差額，繼續不相依的授權工作。服務提醒、帳戶總餘額及取消請求不等於硬性攔截或退款已入帳。
- **完片預測不是付款上限。** 同一資源池的 `EAC = A + K + E`：A 是已確認發生的成本、K 是未入 A 的在途承諾、E 是尚未承諾的剩餘完成估計。改選方案時替換 E 的舊估，送件 E→K、結算 K→A，核對差額。若「剩餘」已包含 K，就不能再加一次。不混加點數、現金、Token、人時與 GPU 時數。未知不填零。
- **可調配置與藝術彈性。** 在既有授權內可直接選較強、較貴的方案，按全片的藝術需求與完片能力重配，不必先試便宜方案或證明會省錢。用原工單標記必要完成、藝術提升、創作探索或技術恢復；只在重大決策、承諾、驗收或預測變動時更新，不建第二帳本。用一行記觀眾收益、選擇理由、授權來源、完片預測與驗收條件。
- **純示意（同一點數池）。** H=1,000、A=350、K=150、E=300，EAC=800。把 E 內一鏡由 40 改成 100，EAC=860，不是 900；送件以 100 為已核實上界時，當下承諾檢查看 `350 + 150 + 100 = 600`。全片預測與當下授權檢查是兩件事。

方法參考 [FinOps Foundation：Budgeting](https://www.finops.org/framework/capabilities/budgeting/) 與 [Unit Economics](https://www.finops.org/framework/capabilities/unit-economics/)（CC BY 4.0），以及 [Causeway Pictures 的製片成本對帳示例](https://www.causewaypictures.com/post/film-budget-cost-tracking-committed-actual)。這裡的公式與用途是製片流程的適配，不是付款攔截功能或成片收益實測。

## 由正式工作累積經驗

先用原生功能做小範圍可觀察行動，對照使用前後的真實場面，再決定是否保存方法。從 [ASPIRE](https://research.nvidia.com/labs/gear/aspire/) 只借「感知執行、找失敗根因、驗證修法、跨任務復用」的閉環，從 [SayCan](https://say-can.github.io/) 只借「能說清目標不等於工具真能做到」的區分，不部署研究框架。每次學到的做法記適用邊界；一個成功樣本不能證明普遍有效。

## 早期一鍵開拍設計保留兩件事

關閉前端不代表取消生成。沿用持久的執行任務與取回方式，不能以 UI 正在顯示、某個 agent 在線或交付檔存在來判定產出完成。集中模型載入僅在工作獨立且有效條件相同時有意義；跨鏡身份、順序、表演與批准條件不同時，保留各自的原始輸入，不強行合併。

為初採與二採建立可追溯父子關係。明確區分實際二次去噪、只做放大、條件重建失敗、跳過和回退初採；只看 MP4 不可能證明哪一個發生。外部語音或影片服務若未文件化去重、原請求查詢或結果取回，回應遺失就標未知、不得自動重送。將估價和實扣分開；不要拿試聽音訊冒充已驗收的最終聲軌。

## 按需閱讀也要有證據

短入口說用途，完整參考按獨立決策單位分檔，原文用版本與精確位置回查。適用條件、禁忌、證據、停止與回退放在同一單元。Markdown 錨點只是定位；只有讀取工具實際回傳區段，才算局部擷取。

- **不需要模型卡時就不讀：**只挪既有畫面的原音起點，核對剪輯清單、音軌及驗收規則即可。
- **交叉例外必要時都讀：**同時使用運動遮罩與低顯存分段，便核對兩者屬於同一版本的相容性限制。不要為了固定只讀一卡漏掉禁忌。
- **原工單留一行：**這次做何決定、實際讀取的版本與範圍、回傳量（有才記）、改了哪個輸入或剪點。不為同一件工作另立帳本或重派。
- **省量的證據：**文件大小、工具回傳、實際邏輯輸入、服務端快取和計費用量分開記。重發的累計快照不能相加，沒有可比的實際用量不報 Token 節省率。必要視聽、推理和藝術探索仍完整保留。
