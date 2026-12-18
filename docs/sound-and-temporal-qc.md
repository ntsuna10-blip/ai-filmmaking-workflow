# 聲音、時間軸與時序畫質

## 聲音先做成可聽的表演

用三層資料交接：文字與語氣指導；實際口述／音樂資產；剪進影片的時間段。若導演要一個重音、吞話、停頓或讓角色等待，不只標「開口」而要標聲音事件、哪些音節入鏡、反應預期與前景／畫外聲的空間。音樂可以引發或阻礙角色行動，而不只是鋪底。

分開保存對白、環境、Foley、音樂。合格的原聲不因改畫面而重新合成。生成台詞與口型任務可先用一段必要的真實音訊作時間基準，再核對聽得到的起音、可見開口、切鏡與餘韻。ASR 能核對錯字與定位，不等於人聲可信、戲劇節奏成立或精確同步。自然的靜默是可接受的設計，不能把「波形有聲」等同必需聲部存在。

## 定義時間的方向

記幀率為分數，使用整數畫格或有明確取樣率的樣本數。剪輯以 `[in, out)` 記錄；分開保留「來源 → 成片」及「成片 → 所用來源」兩方向。凍結、反向、變速和疊化不必能單值雙向換算；在交疊範圍明記兩段來源與權重。不要把容器影格序號、編碼排序和實際呈現時間戳混為一談。保留採納的片段 SHA-256 和聲軌版本，變動旁路或音訊時要記錄變的是哪一條。

## 先找第一個壞掉的環節

| 現象 | 低成本區分 | 避免誤判 |
|---|---|---|
| 四周一直有黑邊 | 比較原尺寸、顯示比例與匯出裁切；檢查上游 padding 是否還原 | 不裁掉有意構圖 |
| 一幀黑閃／短暗帶 | 原速察覺，再逐格看受影響區域；用黑畫面偵測協助定位 | 全黑幀偵測看不到局部暗帶 |
| 動區域一塊跳色 | 固定同一物件區域，對照生成、VAE、還原、合成和輸出；看遮罩邊緣與分塊接縫 | 運鏡和景物移動能讓相鄰幀平均差變大 |
| 漸層呈階梯 | 分辨色深／轉碼、色彩管理與來源已有的色階 | 去閃爍不會修好量化色帶 |
| 時間上規律跳動 | 對照實際 chunk、overlap、tile、場景切點與模型日誌 | 不先禁用所有分塊 |
| 聲音聽起來慢一拍 | 對照剪輯映射、實際音軌起音、幀率／時間戳、音效與聲音剪輯點 | 頻譜不是台詞清楚或音畫同步的主觀證明 |

用 [FFmpeg 濾鏡文件](https://ffmpeg.org/ffmpeg-filters.html)選合適的客觀探針，例如畫格黑度、裁切與局部訊號統計；先存候選時間區間，再由看片定位。若真的是色彩空間或轉換不一致，採可重複的 [OpenColorIO](https://opencolorio.readthedocs.io/en/latest/guides/using_ocio/using_ocio.html) 或既有調色流程，勿把生成式參考調色當成同一件事。

## 以原聲定位畫面接觸

碰撞聽起來早了一拍時，先標出**接觸開始**，別把按到底或收手當成同一瞬間。若原聲已成立，保留混音。用同源分軌的短聲紋在混音和交付聲軌的相近區間做互相關，將聲紋內的起音位置加回匹配起點。重複聲響有多個合理峰值、兩處定位不一致或時間原點不明時，先回原分軌與剪輯表，暫不移動表演。

聲音響起時正在顯示的畫格，和最接近目標時刻的畫格可能不同。先定下畫面預計比聲音早或晚多少。只動有問題的接觸段，讓前後姿態、停頓和後續反應留在原位。保留父版。接回原音時比對音訊封包的內容與時間，確認畫面 PTS 連續、局部編碼區間外的畫面封包未變，再原速有聲看接點。若改動破壞動作，退回父版。

**可執行範例**（原創 Python，沿用本庫 [MIT](../LICENSES/MIT.txt)）。傳入同一鏡內連續、按呈現順序排列的實際 PTS，包含已標記的接觸格，並包住起音和目標。以秒為單位填入每個 PTS 刻度的長度 `tick` 與音訊樣本零所在的剪輯時間 `audio_zero`。樣本均按單聲道的位置計數，立體聲也不用乘二。`intended_samples` 為刻意保留的聲畫間隔，正值表示畫面較晚。等距時保留兩格供選擇。函式只量差值，不會移動素材。

```python
# SPDX-License-Identifier: MIT
from fractions import Fraction


def contact_timing(cue, rate, tick, pts, contact, *, intended_samples, audio_zero=0):
    """Compare a marked picture contact with a sound cue. No media changes.

    pts: consecutive presentation timestamps from a single shot, in display order.
    tick: seconds per video tick. audio_zero: time of audio sample 0 in seconds.
    cue and intended_samples are per-channel sample counts. Positive means
    picture after sound for both intended_samples and the returned differences.
    """
    pts = tuple(pts)
    if any(type(n) is not int for n in (cue, rate, contact, intended_samples, *pts)):
        raise TypeError("Use integer sample indices, sample rate and PTS")
    if type(tick) not in (int, Fraction) or type(audio_zero) not in (int, Fraction):
        raise TypeError("Use exact seconds (Fraction or int)")
    if rate <= 0 or tick <= 0 or cue < 0 or len(pts) < 2:
        raise ValueError("Check the clocks, cue and shot window")
    if contact not in pts or any(a >= b for a, b in zip(pts, pts[1:])):
        raise ValueError("Need increasing display PTS including the marked contact")

    samples = {p: (p * tick - audio_zero) * rate for p in pts}
    target = cue + intended_samples
    for t in (cue, target):
        if not samples[pts[0]] <= t <= samples[pts[-1]]:
            raise ValueError("Do not extrapolate or reach across a cut")
    shown = max(p for p in pts if samples[p] <= cue)
    distance = min(abs(s - target) for s in samples.values())
    nearest = tuple(p for p, s in samples.items() if abs(s - target) == distance)
    delta = samples[contact] - cue
    error = delta - intended_samples
    return dict(shown_pts=shown, nearest_target_pts=nearest,
                picture_minus_sound_samples=delta, error_samples=error,
                error_ms=Fraction(error * 1000, rate))

for mark in (10, 1):
    r = contact_timing(1552, 48000, Fraction(1, 24), range(11), mark,
                       intended_samples=0)
    print(r["shown_pts"], r["nearest_target_pts"], r["error_samples"],
          round(float(r["error_ms"]), 2))
```

**去識別實例**　兩版沿用同一來源與聲軌，製片紀錄已逐格確認 24 fps 等距呈現，因此範例可把局部時間軸移到零點，用每格一個刻度表示。其他片段請傳入實際時間戳，尤其是可變幀率素材。

| 接觸標記（相對格） | 起音當下畫格 | 最接近目標的畫格 | 畫面晚於聲音（每聲道樣本） | 相差時間 |
|---|---|---|---|---|
| 修正前 10 | 0 | 1 | 18,448 | 384.33 ms |
| 修正後 1 | 0 | 1 | 448 | 9.33 ms |

原剪輯已局部改動表演並保留原音封包與時序。範例重現兩版接觸標記與同一聲音起點的差值。原有區段播放紀錄曾計入一次音訊丟棄，原因及可聽影響未定。數值只證明標記對時，沒有完整觀影或真人偏好結論。

## 公平的藝術對照

只比相同剪輯時段；避免顯示模型、成本、是否為新方案，並對齊播放的聲量／畫幅。分開評故事、人物、接觸連續性、影像穩定與聲音。破壞必要因果的技術缺陷即使總分高也不採納。不把工程測試、代理自評或一次播放成功寫成真實觀眾驗證。


## Native joint audiovisual review

For a local-only cut, keep the master read-only. Require a single inference context with interleaved picture and audio on the same presentation clock. Record original and delivered channels, sample rate, actual visual PTS and dropped intervals. Ask for time ranges and visible causes before sharing the synopsis. Verify the first missing reply and the return of the lead in context. No stereo decision survives a mono downmix.

- [OpenBMB streaming](https://github.com/OpenBMB/llama.cpp-omni) uses one-second audio chunks and can stack images. [Paired prefill](https://github.com/OpenBMB/llama.cpp-omni/blob/main/tools/omni/test/single_test_omni.cpp) accepts matching numbered WAV/JPG inputs and supports `--no-tts`. Reject missing visual partners. [Audio decode](https://github.com/OpenBMB/llama.cpp-omni/blob/main/tools/omni/audition.cpp) requests one channel at 16 kHz. High FPS cannot recover the stereo image.
- [Gemma4 Unified](https://github.com/huggingface/transformers/tree/main/src/transformers/models/gemma4_unified) uses 640-sample audio tokens at 16 kHz by default. A 40 ms token duration gives no measured lip-sync precision. Verify frame coverage after processing and channel binding before claiming temporal or spatial perception.

模型審片時，在既有驗收紀錄分開寫請求與**實際收到**的區段：來源版本、影格時間戳、音訊起點／範圍、聲道與缺漏。先理解整段因果，再為落腳、接觸或反應補讀必要時間。工具成功、單聲道下混、只返回診斷或零碎抽幀，都不能當成立體聲原速審片。把「實際看到／聽到」「對藝術的判斷」「要改哪一處」分開。[OpenAI 原生影音工具文件](https://developers.openai.com/api/docs/guides/tools-video-understanding)是能力參考；在本機讀檔的工具仍可能把選段送往遠端，素材沒有外送許可就使用已核准的本機路徑。

Keep narrative assistance separate from synchronized acceptance. If effective cadence, stereo binding or continuous perception is unverified, retain the candidate and pursue independent work without regenerating the film.
