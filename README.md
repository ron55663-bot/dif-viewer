<img src="icons/icon-192.png" width="96" alt="SeeMo icon">

# 心模 SeeMo

**v1.7.2** · Designed by Ron Chen

SeeMo (心模, “heart model”; sounds like *see more*) — formerly *DIF Viewer & Converter / DIF 檢視轉檔器*.

**Open the tool / 開啟工具：** https://ron55663-bot.github.io/dif-viewer/

A single-page browser tool for viewing EnSite / ADAS 3D `.dif` heart models, converting them for EnSite X, and building chamber models from cardiac CT.
Files are processed only in your own browser and are never uploaded.

在瀏覽器裡開啟 EnSite / ADAS 3D 的 `.dif` 心臟模型、轉成 EnSite X 讀得進去的格式，也可以從心臟 CT 重組心腔模型。
檔案只在你自己的瀏覽器裡處理，不會上傳到任何地方。

## Features · 功能

| English | 中文 |
|---|---|
| Open `.dif` / `.xml` models with every volume listed | 開啟 `.dif` / `.xml` 模型，列出所有 Volume |
| Scar maps (e.g. `L10_39_59`) colored with the file's own color table | 依檔案內附的色階表顯示疤痕 map（例如 `L10_39_59`） |
| Adjustable color bar thresholds | 色條門檻可拖曳調整 |
| Per-volume show/hide and opacity | 每個 Volume 可單獨顯示、隱藏、調不透明度 |
| Single or dual (side-by-side) view, each with its own camera | 單視窗或左右雙視窗，各自旋轉縮放 |
| Orientation torso and AP / PA / LL / RL / LAO / RAO / SUP / INF presets | 方向人形與 AP / PA / LL / RL / LAO / RAO / SUP / INF 視角 |
| Ctrl + click on the model sets the rotation center | Ctrl + 點模型設為旋轉中心 |
| Annotations on the surface: line, circle, box, text, eraser, undo/redo | 貼在模型表面的標註：畫線、圓圈、框框、文字、橡皮擦、復原／重做 |
| PNG snapshot | 快照存成 PNG |
| Export: EnSite DIF 5.0, PLY (with colors), STL, VTK | 匯出：EnSite DIF 5.0、PLY（含顏色）、STL、VTK |
| Optional removal of patient name, ID and birth date on DIF export | 匯出 DIF 時可清空病人姓名、ID、生日 |
| Click a volume's color square to change its color (kept on export) | 點 Volume 的色塊可改顏色，匯出也用新顏色 |
| **v1.7.2** Measurement labels (ICE and CT slices) no longer overlap: each label sits beside its line and moves to a free spot when another label is already there | **v1.7.2** 量測數字（ICE、CT 切面）不再疊在一起：數字放在線段旁，撞到別的標籤會自動換位置 |
| **v1.7.1** The 3D preview on the CT page is now exactly the model that gets exported (same resolution and clean-up settings, same mesh); changing the resolution or clean-up option rebuilds the preview, and finer resolutions get more smoothing | **v1.7.1** CT 頁右上的 3D 預覽就是匯出的模型（同一組解析度與去雜訊設定、同一份網格）；改解析度或去雜訊選項會立即重算預覽，越精細平滑越多 |
| **v1.7.0** CT reconstruction now opens **MRI** (left-heart contrast MRA) and JPEG 2000–compressed DICOM; MRI intensities are rescaled to CT-like values and auto-detect segments LA (with pulmonary veins), LV and aorta | **v1.7.0** CT 重組可以讀 **MRI**（左心顯影 MRA）與 JPEG 2000 壓縮的 DICOM；MRI 亮度換成類似 CT 的數值，自動辨識切出 LA（含肺靜脈）、LV、主動脈 |
| **v1.6.1** CT auto-detect no longer joins structures across thin tissue ridges (e.g. the ridge between the LAA and the left superior PV): thin dark tissue next to fat/lung on the original CT blocks region growing, gap filling and hole filling; trabeculae inside chambers are still filled | **v1.6.1** CT 自動辨識不再越過薄的組織 ridge 把兩邊連起來（例如 LAA 與左上肺靜脈之間的 ridge）：原始 CT 上靠近脂肪／肺的薄暗組織，生長、補縫隙、補洞都不會越過；腔室內的肉柱仍照常補滿 |
| **v1.6.0** New **ICE** tab: open an ICE folder (ultrasound DICOM, recognised automatically; AVI/JPG copies skipped) — clip timeline sorted by time with video / still icons, “All” grid review, play / step / speed, wheel to step frames, zoom & pan, measure (mm from the DICOM scale), text, arrow, circle (all movable), undo, view tags (Home, AV, MV/LV, Septal, LAA, PVs, Oesophagus, Transseptal) and CSV export. With the patient's own CT added from “CT recon”, it also shows where the ICE fan sits in the 3D heart, 6-way manual alignment, and auto-traced chamber outlines with brush correction | **v1.6.0** 新增 **ICE** 分頁：開啟 ICE 資料夾（自動辨識超音波 DICOM，略過重複的 AVI／JPG）— 依時間排列的片段（影片／靜態圖示）、「全部」一覽、播放／逐格／速度、滾輪逐格、放大平移、測量（依 DICOM 比例尺顯示 mm）、文字／箭頭／圓圈（可拖曳搬移）、復原、切面標籤（Home、AV、MV/LV、中隔、LAA、肺靜脈、食道、穿刺）與 CSV 匯出。從「CT 重組」加入病人自己的 CT 後，還能在 3D 心臟上顯示扇形位置、6 向手動對齊，以及自動描腔室＋筆刷修正 |
| **v1.5.4** Auto-detect works on coronary CTs that don't include the aortic arch and on left-heart-only phases; the descending aorta is followed across slices where it touches the LA | **v1.5.4** 自動辨識支援沒掃到主動脈弓的冠狀動脈 CT、只有左心顯影的時相；降主動脈貼著 LA 的那幾層也能接起來 |
| **v1.5.3** Larger vertical brush-size slider; Alt + wheel (Option on Mac) changes the brush size | **v1.5.3** 筆刷大小調整桿改成直立加大；Alt＋滾輪（Mac 是 Option）調筆刷大小 |
| **v1.5.2** Auto-detect: the RA keeps its lower part (tricuspid / coronary sinus side) and the SVC; the aorta no longer takes dense contrast; the side panel opens in 3D mode and hides in CT mode | **v1.5.2** 自動辨識：RA 下半部（三尖瓣、冠狀竇那一側）和 SVC 不再被分給 RV／主動脈；主動脈不收很濃的顯影劑；左欄在 3D 模式自動展開、CT 模式自動收起 |
| **v1.5.1** Volume list shows each model's volume (ml); fixed the eraser error on measurements | **v1.5.1** 結構清單顯示每個模型的體積（ml）；修正橡皮擦刪除測量線時的錯誤 |
| **v1.4.0** Measure tool: drag on the model or click two points to show the straight-line distance (mm) | **v1.4.0** 測量工具：在模型上拖曳或點兩點，顯示直線距離（mm） |
| 中文 / English switch | 中英切換 |

## CT reconstruction · CT 重組（v1.2.0 – v1.5.0）

| English | 中文 |
|---|---|
| Open a DICOM CT folder (uncompressed), pick the series | 開啟 DICOM CT 資料夾（未壓縮），選擇序列 |
| Axial / coronal / sagittal views with zoom, pan, slice slider and arrow keys | 軸切、冠狀切、矢狀切，可放大、平移、滑桿或方向鍵換層 |
| Pick a structure and click its middle: the region is outlined in colour automatically | 選結構、點正中間，系統自動用顏色圈出範圍 |
| Chamber vs. vessel method chosen automatically | 心腔／血管方法自動判斷 |
| Fix the region: extra seeds, add brush, erase brush (also on the 3D model), undo/redo | 修正範圍：加種子點、加入筆刷、擦除筆刷（也可直接在 3D 上擦）、復原／重做 |
| “Generate 3D Geometry” builds the model; lock a finished structure to keep others out | 按「生成 3D Geometry」產生模型；做好的結構可鎖定，其他結構進不去 |
| 3D view with draggable XYZ axes linked to the CT crosshair; double-click jumps the CT there | 3D 有可拖曳的 XYZ 軸線，對應 CT 十字線；雙擊模型 CT 跳到該點 |
| Send to the 3D viewer and export DIF 5.0 for EnSite X | 送到 3D 檢視並匯出 EnSite X 用的 DIF 5.0 |
| **v1.3.0** Auto-detect LA, AO, RA, LV, RV and esophagus: review the seeds, then segment all at once, with gap filling | **v1.3.0** 自動辨識 LA、AO、RA、LV、RV、食道：先確認種子點，再一次切好，並自動填滿空隙 |
| **v1.3.0** New layout: vertical tool rail (Pan, Click add, Add / Erase brush), shortcuts, 2×2 or one-big-three-small views, collapsible left column | **v1.3.0** 新版面：左側直排工具（平移、點選加入、加入／擦除筆刷）、快捷鍵、2×2 或一大三小、左欄可收合 |
| **v1.3.0** Edit several structures, then generate all their 3D models at once | **v1.3.0** 可以連續修好幾個結構，最後一次生成 3D |
| **v1.5.0** More accurate auto-detect: the aorta is traced up from the descending aorta (PA and SVC stay out), chambers are searched only at heart level, uncertain LV/RV points are left for the competition, and esophagus tracking stops at the liver | **v1.5.0** 自動辨識更準：主動脈從降主動脈往上長（不會長進肺動脈、SVC），心腔只在心臟高度範圍內找，分不清的 LV／RV 點不硬分，食道追蹤碰到肝臟就停 |
| **v1.5.0** Fix: the structure list shows ml again after auto segmentation | **v1.5.0** 修正：自動切完後，結構清單恢復顯示 ml 數 |
| **v1.4.0** Measure on CT slices (drag) and on the 3D view (two points); rename “Other” structures (e.g. SVC, IVC, LAA) | **v1.4.0** 在 CT 切面（拖曳）和 3D（點兩點）上測量；「其他」結構可改名（例如 SVC、IVC、LAA） |

## Use · 使用方式

1. Open the link above in Chrome or Edge. / 用 Chrome 或 Edge 開上面的網址。
2. Press “Open file” / “Open folder”, or drag a `.dif` / `.xml` file or a DICOM CT folder onto the page. The type is detected automatically: `.dif` / `.xml` → 3D model, DICOM CT → CT reconstruction. / 按「開啟檔案」「開啟資料夾」，或把 `.dif`／`.xml` 檔、DICOM CT 資料夾拖進頁面；系統自動判斷：`.dif`／`.xml` → 3D 模型，DICOM CT → CT 重組。
3. For CT, use an arterial-phase series with the whole heart opacified. / CT 請用整顆心臟都有顯影的動脈期序列。
4. To use offline, download `index.html` and open it directly; no install needed. / 要離線使用，下載 `index.html` 直接開啟即可，不需安裝。

## Notes · 注意事項

- This is not an Abbott or ADAS 3D product and is not a medical device. Check any converted file against the original ADAS 3D images before clinical use.
- 本工具不是 Abbott 或 ADAS 3D 的產品，也不是醫療器材。轉出的檔案用於臨床前，請先與 ADAS 3D 原圖核對。
- CT-derived models are approximate; verify against the CT before use. / CT 重組的模型是近似結果，使用前請對照 CT 確認。
- Do not commit patient files to this repository. / 請勿把病人檔案放進這個 repo。
