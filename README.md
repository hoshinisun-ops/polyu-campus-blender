# 香港理工大學校園三維模型 · PolyU Campus

**Blender 5.3 · R8.29A Work · 靜態建模工作版 · CC BY-NC 4.0**

[下載 Blender 工作版（完整 ZIP · 443 MB）](https://github.com/hoshinisun-ops/polyu-campus-blender/releases/download/r8.29a-work/PolyU-Campus-R829A-Work.zip) · [分卷備用](https://github.com/hoshinisun-ops/polyu-campus-blender/tree/model-r829a-work) · [校園漫遊](https://polyu-campus-walk.hoshinisun.chatgpt.site) · [酒管學院接待前廳](https://polyu-campus-walk.hoshinisun.chatgpt.site/?view=work06) · [English](#english)

開啟 `PolyU-Campus-R829A-Work.blend` 時請勾選「載入介面」（Load UI）。頂部分頁 **全校园** 可俯瞰校園，**酒管内部** 直接進入接待前廳。數字鍵盤 0 可切換相機和自由視角。工作版只有一個場景、七個頂層集合和七個常用機位，共 4,348 個場景物件。此版保留材質及建築細節，移除了飛行動畫和已停用的舊版本。公開檔內的肖像和反射照片已換成色彩節點，不依賴外部字型。

若使用分卷，將 .001 至 .008 放入同一資料夾，用 7-Zip 開啟 .001 解壓。下文的幀號、飛行路線及字型適用於保留的舊版。

## R8.29A 飛行版（存檔）

[下載可編輯模型（ZIP）](https://github.com/hoshinisun-ops/polyu-campus-blender/releases/download/r8.29a/PolyU-Campus-R829A.zip) · [版本與檔案](https://github.com/hoshinisun-ops/polyu-campus-blender/releases) · [English](#english)

![賽馬會創新樓的弧形銀色外牆，背景為紅磚校舍與傍晚天空](docs/innovation.png)

*《BH60R7》影片畫面。公開模型可編輯，影片另經燈光處理及調色。*

從主校園上空俯瞰紅磡，沿入口寬階飛入大學廣場，掠過包玉剛圖書館、李嘉誠樓和賽馬會創新樓，再從 Z 座經天橋返回主校園。鏡頭穿過 P 座，最後在酒店及旅遊業管理學院上空回望校園。

這是個人製作的非官方建築視覺化作品。部分尺寸、室內陳設、燈光及周邊樓宇依影像推定，請勿用於測量、施工或導航。

## R8.29A 更新

沿紅磡站方向的平台進入校園，可查看包玉剛圖書館門廳、李嘉誠樓前場及 J 座圓牆兩側的通道。本版也收錄創新樓平台、X–Z 天橋、Z 座花園及 F 座至 U Garden 一帶的修訂。主場景有 6,266 個物件。

[保留的 R7 版本](https://github.com/hoshinisun-ops/polyu-campus-blender/releases/tag/r7)

## 開啟與探索

1. 下載上方的模型 ZIP，解壓後開啟 `PolyU-Campus-R829A.blend`。GitHub 的 **Code → Download ZIP** 只會下載說明、預覽及授權檔。
2. 建議使用 Blender 5.3.0。主場景為 `PolyU Campus | R8.29A`，開啟時停在第 226 幀的校園全景。按數字鍵盤 **0** 切換相機視角。
3. 將時間軸移至第 1 幀，按空格鍵預覽。場景較大，建議先用實體模式檢視。若播放緩慢，可直接輸入下表幀號。按 **F12** 試算單幀前，建議先降低輸出比例與取樣數。

| 幀號 | 取景 |
| ---: | --- |
| 226 | 校園全景 |
| 736 | 大學廣場與包玉剛圖書館 |
| 1201 | 賽馬會創新樓 |
| 1921 | X–Z 天橋 |
| 2207 | 林大輝廣場 |
| 3034 | 酒店及旅遊業管理學院入口 |
| 3600 | 回望主校園 |

主相機 `PolyU_R5C_Flight_60` 保留 1–3600 幀、60 fps 的連續路線。影片的額外六秒導覽、字幕、音樂及後期合成不在本包內。

### 備用下載

網絡不穩時，可分別下載 [model-r829a 分支的八個分卷](https://github.com/hoshinisun-ops/polyu-campus-blender/tree/model-r829a)，將同名的 `.001` 至 `.008` 放在同一資料夾，使用 7-Zip 開啟第一卷解壓。若只想取得說明及預覽，可使用 `git clone --single-branch --branch main https://github.com/hoshinisun-ops/polyu-campus-blender.git`。

## 公開版範圍

- 包含 6,443 個物件、4,644 組網格資料及 2,293 個材質。數量按整個檔案統計，包含重用資料及輔助物件。
- 保留榮譽廊展框，九張肖像及三張反射貼圖改用純色節點。需要自行加入圖片時，在著色器編輯器中尋找 `Replace with your own artwork` 或 `Reflection tint`。
- 內嵌兩款 Noto Sans CJK 字型。已移除內部工作記錄。使用 Blender 5.3.0 停用自動執行後重開，通過缺失檔案檢查。
- 解壓後可用 `sha256sum -c SHA256SUMS` 驗證模型。Windows 可執行 `Get-FileHash .\PolyU-Campus-R829A.blend -Algorithm SHA256`，與 [SHA256SUMS](SHA256SUMS) 比對。

## 授權與署名

原創模型及預覽圖採用 [CC BY-NC 4.0 姓名標示－非商業性](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hant) 授權。歡迎非商業分享與修改，請署名、附上來源與授權連結，並註明改動。商業用途請另行取得授權。詳見 [LICENSE](LICENSE) 和 [第三方聲明](NOTICE.md)。

> 香港理工大學校園三維模型 R8.29A · [hoshinisun-ops](https://github.com/hoshinisun-ops/polyu-campus-blender) · [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

發現模型偏差時，歡迎在 Issues 附上幀號、建築名稱及可公開的參考來源。

## English

**Static work edition.** [Download the model ZIP](https://github.com/hoshinisun-ops/polyu-campus-blender/releases/download/r8.29a-work/PolyU-Campus-R829A-Work.zip) and extract it. Alternatively, [download all eight parts](https://github.com/hoshinisun-ops/polyu-campus-blender/tree/model-r829a-work) and extract .001 with 7-Zip. Open the Work file with Load UI enabled. The 全校园 and 酒管内部 workspaces open on the campus and the SHTM reception. The single editable scene has seven camera views and no flight animation. Portrait and reflection photos are replaced by editable colors. [Online viewer](https://polyu-campus-walk.hoshinisun.chatgpt.site). The flight edition is archived below.

R8.29A revises the Hung Hom approach, library lobby, University Square, Block J, Innovation Tower, X–Z bridge, Block Z gardens and the approach to U Garden. [R7 remains available](https://github.com/hoshinisun-ops/polyu-campus-blender/releases/tag/r7).

An unofficial, editable Blender model of The Hong Kong Polytechnic University in Hung Hom. The 60-second camera flight travels through the main campus and returns to a wide view from the School of Hotel and Tourism Management. Dimensions, interiors, lighting and the surrounding city are approximate.

Download [the model archive](https://github.com/hoshinisun-ops/polyu-campus-blender/releases/download/r8.29a/PolyU-Campus-R829A.zip) under Releases. Extract it and open `PolyU-Campus-R829A.blend` in Blender 5.3.0. Start with Solid shading at frame 226. Scrub frames 1–3600 at 60 fps. The preview comes from the graded film. Portraits and photographic reflection maps have been replaced with editable color nodes. Audio, overlays and the film's end guide are excluded.

For interrupted downloads, get [all eight numbered parts](https://github.com/hoshinisun-ops/polyu-campus-blender/tree/model-r829a) and open the first with 7-Zip. To clone just the documentation, use `git clone --single-branch --branch main` with this repository's URL.

Credit [hoshinisun-ops](https://github.com/hoshinisun-ops/polyu-campus-blender), link to [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) and indicate changes when sharing. Noncommercial use only. Fonts and third-party rights are covered separately in [NOTICE.md](NOTICE.md).
