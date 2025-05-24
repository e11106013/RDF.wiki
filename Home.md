這個專案「道路路名表 RDF 轉換」目的在將交通部所公布的全國道路路名資料，以**RDF（Resource Description Framework）**結構轉換，方便語意網（Semantic Web）應用與資料整合。專案內容以 Jupyter Notebook 實作，主要流程包含：

資料來源說明
原始資料取自交通部「道路路名表-總表」Excel 檔案（[官方下載連結](https://link.motc.gov.tw/DownloadFile)），內容包含全台主要道路之名稱、類型、行政區、交流道、匝道、長度等欄位。

資料處理
利用 Pandas 讀取並解析 Excel 檔案，對資料欄位進行說明與對應 RDF 屬性。

RDF 建模

以 rdflib 套件處理 RDF 資料結構
定義命名空間（Namespace），如 ex:、schema:、wd: 等
依據每一筆道路資料產生 RDF 三元組（triples），包含道路名稱、類別、所屬城市、交流道、匝道、長度等屬性
匯出為 Turtle 格式（.ttl）檔案
應用情境
轉換後之 RDF 資料可用於：

資料查詢（SPARQL）
與 Wikidata 或其他開放資料對接
城市規劃、智慧交通、地理資訊系統等應用
程式碼示範
Notebook 內含安裝、資料讀取、RDF 轉換、三元組輸出等完整範例，便於學習與實務應用。

專案特色

將結構化道路資料標準化為語意網格式
支援自動化資料處理與擴充
適合學術研究、政府開放資料應用、交通領域資訊整合
如需詳細操作說明、欄位對應或範例查詢，請參考本專案的 Jupyter Notebook 內容。