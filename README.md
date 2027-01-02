# 文字PV工房

在瀏覽器裡製作日系 PV 風格的歌詞動畫。匯入影片、圖片或音樂，貼上歌詞，套用文字特效，再匯出成影片。檔案只在你的裝置上處理，不會上傳。

線上使用：https://rw0420-test.github.io/pv-text-studio/

## 功能

- 41 種文字動畫，分成交錯、位移、動感、抒情、風格五組
- 文字後面的圖形：水波、方框、菱形、圓環等 11 種
- 時間軸剪輯：分割、剪下、複製、貼上、刪除空隙、磁吸、滑鼠框選多句一起修改
- 貼上 LRC 或 SRT 會自動讀取時間，也能跟著音樂打點
- 文字走到人物後面（自動去背）、跟著畫面移動
- 匯出最高 1440p、60 fps
- 用 Google 帳號登入，把所有專案存到雲端，換裝置也能接著做
- 儲存多個專案，也能下載成專案檔再打開（影片、圖片和音樂檔案不會存進專案）

## 使用方式

需要透過網頁伺服器開啟，自動去背才能正常運作：

```
python3 -m http.server 8000
```

然後用電腦版 Chrome 或 Edge 開啟 http://localhost:8000 。

需要網路連線，用來載入 Google Fonts、onnxruntime-web 和 mp4-muxer。

## 檔案

| 檔案 | 內容 |
| --- | --- |
| `index.html` | 整個程式 |
| `firestore.rules` | Google 登入儲存專案用的 Firebase 存取規則，要貼到 Firebase 後台才會生效 |
| `seg-model.js`、`seg-model-lite.js` | 人物去背模型（U²-Net 小型版） |
| `seg-wasm.js`、`seg-wasm-gpu.js` | onnxruntime-web 1.17.3 的執行檔 |

## 快捷鍵

| 按鍵 | 動作 |
| --- | --- |
| 空白鍵 | 播放或暫停 |
| Ctrl+X / C / V | 剪下、複製、貼上 |
| Ctrl+D | 再製 |
| S | 在播放位置分割 |
| Q / W | 剪掉播放位置之前或之後 |
| Delete / Shift+Delete | 刪除，或刪除並補上空隙 |
| N | 開關磁吸 |
| Ctrl+Z / Ctrl+Shift+Z | 復原、重做 |

## 第三方元件

授權條款全文在 `THIRD_PARTY_LICENSES.txt`。

- [onnxruntime-web](https://github.com/microsoft/onnxruntime)（MIT）
- [U²-Net](https://github.com/xuebinqin/U-2-Net)（Apache 2.0）
- [mp4-muxer](https://github.com/Vanilagy/mp4-muxer)（MIT）
