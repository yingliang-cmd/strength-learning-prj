🧭 IKIGAI 自我價值探索問卷

這是一個極簡、無伺服器（Serverless）、完全在瀏覽器本地運行的自我價值探索問卷應用程式，基於著名的 IKIGAI 框架 所設計。

應用程式只包含一個獨立的 index.html 文件，使用純 HTML、Vanilla JavaScript 和 Tailwind CSS (CDN) 構建，非常適合直接部署於 GitHub Pages。

💡 核心功能

無伺服器：所有資料處理和儲存都在瀏覽器本地完成，不會將任何資訊上傳到伺服器。

本地儲存：自動將填寫內容儲存於瀏覽器的 localStorage，防止資料遺失。

動態欄位：每個問題可動態新增或移除回答欄位（最少保留一項）。

導出功能：可隨時將已填寫的內容導出為 .txt 或 .json 文件。

響應式設計：介面優化，完美適應手機、平板和桌上型電腦。

🚀 部署與執行

1. 本地執行

您只需將 index.html 檔案下載到您的電腦，並用瀏覽器（如 Chrome, Edge, Firefox）開啟即可開始使用。

2. GitHub Pages 部署 (推薦)

由於這是一個單一 HTML 檔案，部署過程非常簡單：

將 index.html 上傳到您的 GitHub 儲存庫的根目錄。

進入儲存庫的 Settings -> Pages 頁面。

設定 Branch 為您的主分支（通常是 main），並選擇資料夾為 /(root)。

點擊儲存，等待數分鐘後即可透過您的 GitHub Pages 網址訪問。

延伸資源：NotebookLM：以問卷發現對應台灣大學學群 / 專業探索