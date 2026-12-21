AI網頁: https://shopping-ai-five.vercel.app

整合會員系統、購物車邏輯與第三方支付功能的完整全端電商網站。

## 🚀 核心功能
* **會員驗證系統**：整合 Firebase Auth，實作註冊、登入與狀態持久化。
* **商品動態管理**：根據分類篩選商品，並實作響應式 UI。
* **完整購物流程**：包含購物車增刪改查、結帳前自動進行登入檢查。
* **第三方支付串接**：後端 Node.js 處理綠界 (ECPay) AIO 支付簽章，實作真實金流跳轉。
* **訂單持久化**：付款後自動將訂單資訊寫入 Firestore，供使用者查詢。

## 🛠 使用技術
* **前端**：JavaScript , HTML5, CSS, SweetAlert2 (彈窗 UI)
* **後端**：Node.js, Express (處理金流簽章與 API 路由)
* **資料庫/雲端服務**：Firebase Firestore, Firebase Authentication
* **金流 API**：綠界科技 (ECPay) SDK

## 📁 專案架構
- `/index.html` - 前端主要介面
- `/JavaScript.js` - 前端邏輯 (含 Firebase 互動與結帳流程)
- `/server.js` - Node.js 後端伺服器 (金流處理)
- `/images` - 商品圖片資源
- `/Logo` - 商場圖片

## 🧪 測試環境資訊
專案已串接 **綠界支付測試環境**，可進行模擬付款：
* **執行方式**：請確保已執行 `node server.js` 以啟動金流 API。
* **測試帳號**：`stagetest3` / `test1234`
* **測試統一編號**： `00000000`
* **測試卡號**：`4311-9522-2222-2222`
* **有效日期**：填寫大於今日之日期 (如 12/30)
* **安全碼**：`222`



