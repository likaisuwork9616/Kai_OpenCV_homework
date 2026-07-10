# OpenCV Video Effects Project

以 OpenCV 對約一分鐘的影片進行逐幀處理，加入多段影像特效、人臉偵測、原片比較、轉場、時間軸、中文創意亮點面板，以及原始音訊合併，產生一支新的加工影片。

> 本專案使用的原始影片版權屬於原權利人，僅供課堂學習與作業展示。原始影片與輸出影片不包含在 Git 儲存庫中。

## 專案亮點

- 五段時間式影像特效
- Haar Cascade 人臉偵測
- 人臉框座標平滑與短暫遺失容錯
- 右上角原始影片 Picture-in-Picture 比較
- 中文「創意亮點」資訊面板
- 特效名稱與 OpenCV 方法提示
- 閃白轉場、開頭淡入與結尾淡出
- 五段式影片時間軸
- 使用 FFmpeg 合併原始音訊

## 特效時間軸

| 時間 | 特效 | 主要方法 |
|---|---|---|
| 00:00–00:12 | 灰階 | `cv2.cvtColor` |
| 00:13–00:25 | 馬賽克 | `cv2.resize`、`INTER_NEAREST` |
| 00:26–00:38 | 漫畫 | `bilateralFilter`、`adaptiveThreshold` |
| 00:39–00:51 | 復古棕褐色 | `cv2.transform`、色彩矩陣 |
| 00:52–01:03 | 負片 | `cv2.bitwise_not` |

特效切換點位於 13、26、39、52 秒，切換時會套用閃白轉場。

## 專案結構

```text
opencv-video-effects/
├─ README.md
├─ requirements.txt
├─ .gitignore
├─ homework.ipynb
├─ video/
│  └─ mr_bean.mp4              # 自行放入，不提交 Git
├─ models/
│  └─ ...                      # 首次執行時自動下載
└─ output/
   ├─ mr_bean_chinese_highlights_silent.mp4
   └─ mr_bean_chinese_highlights_with_audio.mp4
```

## 安裝環境

建議使用 Python 3.10 以上版本。

### 1. 建立虛擬環境

Windows PowerShell：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Windows Command Prompt：

```bat
python -m venv .venv
.venv\Scripts\activate
```

macOS / Linux：

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. 安裝套件

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. 選用：註冊 Jupyter Kernel

```bash
python -m ipykernel install --user --name opencv-video-effects --display-name "Python (opencv-video-effects)"
```

## 準備影片

將原始影片放到：

```text
video/mr_bean.mp4
```

Notebook 也會嘗試尋找專案根目錄下的 `mr_bean.mp4`，但建議統一使用 `video/` 資料夾。

## 執行方式

啟動 Jupyter：

```bash
jupyter notebook
```

開啟 `homework.ipynb`，依序執行所有 Cell。主程式會：

1. 檢查影片與執行環境。
2. 逐幀套用特效和人臉偵測。
3. 產生無聲版本。
4. 使用 FFmpeg 將原始音訊合併到最終影片。
5. 在 Notebook 中顯示輸出結果。

## 輸出檔案

無聲版本：

```text
output/mr_bean_chinese_highlights_silent.mp4
```

含原始音訊的最終版本：

```text
output/mr_bean_chinese_highlights_with_audio.mp4
```

## 中文字型

中文面板使用 Pillow 繪製。程式會依作業系統尋找常見中文字型：

- Windows：Microsoft JhengHei、MingLiU、SimHei
- macOS：PingFang、STHeiti
- Linux：Noto Sans CJK、WenQuanYi Zen Hei

若程式顯示找不到中文字型，請先在作業系統安裝任一支援繁體中文的字型。

## 人臉偵測限制

目前使用 Haar Cascade，適合正面或接近正面的人臉。側臉、快速移動、模糊、遮擋或太小的人臉可能無法穩定偵測。程式透過座標平滑及短暫保留舊框降低抖動與閃爍。

## Git 使用說明

`.gitignore` 已排除：

- 虛擬環境
- 原始影片
- 輸出影片
- 自動下載的人臉模型
- Jupyter 暫存檔
- Python 快取檔

空的 `video/`、`models/`、`output/` 資料夾可使用 `.gitkeep` 保留在儲存庫中。

## 參考影片

老師提供的範例：<https://www.youtube.com/watch?v=Fszu0L1JtqM>
