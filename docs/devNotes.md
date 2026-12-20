# 開發筆記

給之後忘記細節的自己。

**不許在這放任何授權碼**

## 本機開發

1. 設定環境變數後，執行抓資料繳本，會產生`data/`內的資料檔

```
CWA_KEY = 自己的氣象署授權碼
MOENV_KEY = 自己的環境部授權碼
node scripts/fetchData.js
<!-- (目前為bash ver.。用PowerShell ver. 則在最上面兩行的最前面多加"$env:") -->
```

2. 用VScode的Live Server開`index.html`

## 部署與排程

- Pages來源：Settings → Pages → Source選GitHub Actions
- Secrets：CWA_KEY、MOENV_KEY(Settings → Secrets and variables → Actions)
- workflow檔: updateData.yml。
  - 觸發方式：排程、推到main、手動Run workflow
- data/ 裡的檔案：`observation`、`forecast-3d`、`uv`、`warning` 是部署時現抓的，不用commit；`suntime-YYYY`是手動放進repo的
- GitHub排程不準時，實際間隔可能長達數小時
  - 需要更準時的備案：外部服務呼叫`workflow_dispatch`(要建fine-grained token，只給Actions寫入權限，記得到期日)
- 部署偶爾失敗：網站會維持上一版。補救時按**Run workflow**開新的執行，別用Re-run jobs

## 每年要做的事

約每年**年中**操作一次

### 日出日落

詳見`tools/README.md`

1. 下載新年度(明年)[各縣市的日出日沒時刻PDF](https://www.cwa.gov.tw/V8/C/D/astronomy_data.html)
2. 執行`tools/pdf_to_json.py`
3. 檢查結果：縣市數22；每縣市365筆 (閏年366筆)

### 環境部授權碼更新

1. 到環境部開放資料平台取得新授權碼
2. Secrets內更新MOENV_KEY

## 除錯技巧

- 測警特報：把有警特報的json存到`data/`內，取名`warning.json`(測完得刪除)，可挑幾個縣市的`location[].hazards[].info的phenomena與significance`修改成不同種類；把`NOW_OVERRIDE`設為檔案內時間相對往前一點的整點，測完改回`null`
- 資料更新的顯示方式：`update_style`可切換不同寫法
- 縣市對不上資料：API用「臺」，非「台」；console會有`warn`

## 常見失誤

- GitHub Pages分大小寫，本機windows則不分；路徑不能用`/`開頭
- cron是5個欄位，多個時間用逗號：`7,37 * * * *`
- 前端不許放授權碼：上傳前搜尋授權碼前幾個字，找尋有無誤放檔案中，並用`git log -S "前8碼" --all`檢查歷史
- 抓資料失敗時整個流程會停，網站維持上一版

## 待辦

- 嘉義縣&嘉義市hover問題
- 手機版面
