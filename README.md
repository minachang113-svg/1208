# 客家聲景 Hakka SoundLab

客語拼音對照、創作靈感與 AI 音樂 Prompt 單頁工作台。純 HTML/CSS/JavaScript，無建置步驟，收藏儲存在瀏覽器 localStorage。

## 本機預覽

直接開啟 `index.html`，或使用任何靜態檔案伺服器。

## Render 部署

若 Render Web Service 的 Environment 設為 Docker，專案根目錄的 `Dockerfile` 會以 Nginx 提供靜態頁面，並監聽 Render 使用的 `PORT` 預設值 `10000`。`nginx.conf` 設定 UTF-8 與靜態路由。

若改用 Render Static Site，Publish Directory 設為 `.`、不需 Build Command；也可使用倉庫中的 `render.yaml` Blueprint。Docker 與 Static Site 請擇一部署方式。

## 資料與轉寫說明

示範詞彙與拼音是介面原型資料，不是完整的腔調辭典；轉寫器只提供詞表式的實驗性替換與分行保留，不支援完整客語語音辨識或音系轉寫。正式公開前請由四縣、海陸等腔調的母語者逐項審訂。資料結構可在 `app.js` 的 `words` 陣列擴充。
