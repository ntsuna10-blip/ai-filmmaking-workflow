# 生成契約與模型指引

## 契約最小欄位

| 欄位 | 要記錄什麼 |
|---|---|
| `intent / keep / change` | 觀眾要讀到的動作與情緒；哪些像素、聲音和故事狀態要保留 |
| `mode / lineage / evidence` | 精確 checkpoint、版本、來源、授權；已知的預訓練、微調、蒸餾、偏好調校；證據是官方規格、作者示例或正式採納 |
| `inputs` | 連線中的原生提示、各參考用途、遮罩語義、時間碼與需保留的音軌 |
| `dependencies` | 一個必要基底，及匹配的 TE／VAE 等；選配項條件；訓練期的教師或標註工具另列，不預設下載 |
| `runtime` | 硬體、相容節點和版本、實際計算精度、記憶體、片長／尺寸條件；暫缺用 unknown |
| `acceptance / cost` | 主觀看片、保留區比對、失敗首現環節、總耗時／付費／重工 |

別把 PTQ、QAT、權重重新封裝、推論核心加速和訓練新能力視為同一件事。不同引擎的同一低位元檔名不證明同一原生核心；相同形狀也不證明 latent、embedding 或遮罩相容。

## 模型依藝術問題選用

- **美術與身份：**[FLUX.3 Klein 官方 Comfy 權重](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)可用作多參考美術精修；依 [BFL 擴詞規格](https://huggingface.co/black-forest-labs/flux-3-image-klein-pup/blob/main/system_prompts.json)選整體結果描述或支援的構圖欄位。精確辨認位置和角色條件；提示改寫器不等於必要文字編碼器。Krea 2 的風格與身份模式分開選；沒有公開訓練資訊的服務只按實測與公開契約描述。
- **人物與遮擋：**[SCAIL-2](https://github.com/zai-org/SCAIL-2)用真實而符合意圖的動作參考，與身份參考分開；[Comfy 重包](https://huggingface.co/Comfy-Org/SCAIL-2)依實際模板選一個相容權重。DPO、Relight、蒸餾配方不同，不盲疊。用 [SAM3 影片模板](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/utility_video_segment_sam3.json)做物件追蹤時，檢查多物件 ID、前後層及輪廓時序，不把自動 mask 當最終 alpha。
- **續鏡與原生音畫：**[MiniMax H3](https://github.com/MiniMax-AI/MiniMax-H3)的 FL2VA 和 Ref2VA 是不同輸入契約；CFG 蒸餾不等於少步蒸餾，重打包後仍需核對引擎實際行為。不要假定公開 checkpoint 有完整商用 API 的全部模組。[SANA Video 2.5](https://nvlabs.github.io/Sana/docs/sana_video25/)按正式模式拆畫面、環境音與配樂，匹配 base 或 few-step 的權重和排程；蒸餾教師不是部署先決條件。
- **局部修復與復原：**[Wan VACE](https://github.com/Wan-Video/Wan2.1)的控制影片、遮罩與參考圖是不同槽。只修有問題的區域，確認來源比例、幀率和音訊未被示例工作流悄悄覆蓋。[SeedVR2](https://iceclear.github.io/projects/seedvr2/)是影片復原，不是動作生成或萬用去閃爍。
- **聲音與配樂：**[ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)原生樂譜與 API 是不同於舊 ACE-Step 的路線；以實際錄音時間核對起音與回應，而非假設樂譜具樣本精度。[LTX-2.5](https://docs.ltx.io/open-source-model/reference/workflow-asset-compatibility)只在確有音訊驅動或控制缺口時使用對應模板，區分 Dev、Distilled、DFR 依賴。

### 按藝術缺口選原生控制

**先查發佈方，再看社群可重現案例。** 用 [MiniMax H3 上游](https://github.com/MiniMax-AI/MiniMax-H3)核對角色母圖、首尾格與控制條件的契約；[RunningHub 公開節點實作](https://github.com/HM-RunningHub/ComfyUI_RH_MinMaxH3)供比較實際相依和接線。社群能跑不是本機可跑或藝術採納。先確認缺口，直接採用符合需求的素材；只有可改善表演、畫質或連續性才做局部修復或二次生成。

**畫幅和片長要分開驗。** [Tela v0.5.21 ControlNet](https://github.com/sfumato-ai/tela/blob/v0.5.21/docs/cli.md#controlnet)會中央裁切引導，控制片短於輸出時沿用最後一格。這不表示輸出一定定格，也不是其他引擎的對齊規則。預演從目標畫幅輸出，查眼神、手與道具有無被裁掉；控制覆蓋到實際生成長度，剪輯仍保留自己的入出點與音樂拍點。替換較短片段後核對下鏡起點、未預期空隙及原聲同步。這是上游契約與製片檢查方法，不代表特定成片已通過驗收。

先分清楚哪張核准素材定義身份、哪個條件指定時間、哪段參考負責動作，以及哪個區域可改。能直接用既有綁定做出接觸、鏡頭或聲音，就交付實際可用的圖層；若控制圖只是送進生成模型，它仍只是引導，不能當作結果已經達成。

- **動勢或氣氛不對：**[Tela v0.5.20 的 Dials](https://github.com/sfumato-ai/tela/blob/v0.5.20/docs/cli.md)可調整相容模型對語意的偏向，並非固定角色身份、構圖或關節。Pins 應核對參考順序；`keyframe-until` 指去噪的 sigma 閾值，不是成片時間。
- **原畫面合格，只缺聲音：**若只是起音時點不對，先剪原分軌。確實缺新聲音時，[Tela v0.5.21 的 `--dub`](https://github.com/sfumato-ai/tela/blob/v0.5.21/docs/cli.md)可保留原視訊位元流或只輸出音訊；仍需推論，也不能修正原嘴型。
- **真的缺續接表演：**同版 `--extend` 可用多幀與影音錨點；硬、軟條件與取消音訊不是同一契約。剪輯保留已採納原段，只取新段，原速有聲驗證接點。不要把新功能存在當成必須升級，或把候選影像當新的身份母圖。

只引用固定版本的上游實作；不把這些控制寫成本機通過、任何模型皆相容或有保證的加速。

## 工作流來源與可移植性

1. 查 [Comfy 官方技能](https://github.com/Comfy-Org/comfy-cli/tree/main/comfy_cli/skills) 與 [官方模板](https://github.com/Comfy-Org/workflow_templates)，用實際版本和原生 API 讀回有效 graph，區分畫布 JSON 與 API JSON。
2. 試圖借 [RunningHub 多參考示例](https://www.runninghub.ai/post/2066386680499761154)的遮罩與參考分離方法時，只取所需節點，不能由社群展示宣稱本機資源適配。雲端提交前核對授權、素材能否外傳與實際費用；收據失聯先查歷史，不重送。
3. 在當前有需求的鏡頭實測，不另開無關作品；有品質或總成本收益才納入索引。發佈前獨立核對實際權重與服務條款，不使用模型家族總標籤做商用判定。

**中性示例：**某角色伸手按住玻璃杯，停半拍才抬頭。保留鏡軸、髮型、前景手指和原始台詞；只修手與杯緣交界。先查原片逐格定位，不重做整個表情。若需要跟蹤，就以握杯動作的短區段做遮罩，逐格保證手在杯緣之前。成功標準不是蒙版漂亮，而是觀眾原速能讀出碰到杯才停、停了才抬頭。

## 前鏡接續與有效參數

[Tela v0.5.20 的 storyboard 解析](https://github.com/sfumato-ai/tela/blob/v0.5.20/native/apps/tela/render.cpp#L2184-L2208)有三個應分開核對的情境：

| 需求 | 送件前查什麼 |
|---|---|
| 獨立鏡頭 | 沒有顯式首格時，第二鏡起可能預設接上上一鏡尾格；載入其他參考圖不會自動取消這項預設。只在不希望接續的鏡頭停用隱性連接。 |
| 已核准首格 | 保留具體首格來源。顯式 `first_frame=prev/chain` 優先於 `chain=false`；不想沿用時，須一併清除或改正顯式設定。 |
| 刻意續鏡 | 以獲准的前鏡及其實際尾格做接戲，仍另行保留身份母版。這個 storyboard 限制不能套到所有單鏡路線。 |

預設名不等於實際配置。把名稱展開到 checkpoint、VAE、LoRA、sigma／排程、精度、attention 與參考槽；例如 [同版 AnyFlow Ref2VA preset](https://github.com/sfumato-ai/tela/blob/v0.5.20/native/presets/anyflow2-ref2va.txt)應以該檔為準，不能由標籤推斷底模或是否開啟近似加速。ComfyUI 則沿選中的輸出回溯接線及旁路，不以未生效的 widget 為準。配置已正確就不改、不為驗證再送件。

把請求值、解析值、執行日誌與實際輸出分開記。用 [FFprobe](https://ffmpeg.org/ffprobe.html) 解碼格數和實際 PTS 核對剪輯範圍；若長度有差，先查此路線的時序規則，別只為配合請求欄位就裁掉收勢或重拍。

## Native previs inputs

- **MOSS draft 和 model-facing 不是同一種 JSON。** 只有左上原點 `abs/xyxy` 並附畫幅尺寸的草稿才送 [官方 compiler](https://github.com/OpenMOSS/MOSS-Image/blob/a8b4ca1e2b4b6e863fb9ba054addf084fa5a4484/skills/moss-image-prompt-enhancer/scripts/compile_prompt.py)，輸出中央原點的 `abs_centralized/yxyx`。Frustum 已編譯的輸出不再餵草稿 compiler。使用接收已編譯文字的已核實入口，保留確定性編譯與必要文字編碼，停用會改寫既定構圖的增強器，核對框順序、畫幅和實際條件截斷。
- **框不等於保身份。** [ComfyUI 官方 MOSS bbox 圖](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_moss_image_t2i_bboxes.json)的配置是框轉成文字條件及空白 latent，沒有模型端的角色身份圖輸入。若需要身份錨定，選真正消費核准參考的圖像編輯／生成路線，不能拿布局 JSON 充當圖像條件。
- **區分端點、軟引導及專用控制。** H3 FL2VA 用首尾狀態；Ref2VA 的參考影片不保證精確動作、接觸或鏡位。[Tela v0.5.20](https://github.com/sfumato-ai/tela/blob/v0.5.20/docs/cli.md) 的 ControlNet 是另外的模型與控制素材路線；H3 限 INT8/BF16 DiT，並有遮罩、切窗、快取等組合限制，不能直接疊到 INT4/NVFP4。缺有效輸入或覆蓋不足時改現役路徑，不用提示詞假裝已綁條件。

以上是原生介面與官方圖查核，不表示任何新增工作流已在正式作品通過藝術驗收。
