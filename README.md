#🛡️ AI IT Ops Center Frontend

專為 IT 運維人員設計的 AI 助理前端介面，基於 Vue 3 與 Tailwind CSS 開發。提供類通訊軟體的對話介面，並整合即時系統監控儀表板，採用現代化、深色沉浸式的 UI 設計，完美對接後端的 ASP.NET Core AI Agent 服務。

🛠️ Tech Stack
Framework: Vue 3 (Composition API / `<script setup>`)
Build Tool: Vite
Styling: Tailwind CSS
UI/UX Design: 仿 LINE 經典通訊介面

Core Features
1.即時系統監控儀表板：頂部整合資料庫連線、API 回應率與快取狀態燈。
2.主動告警捷徑：模擬背景事件告警 Banner，提供「一鍵分析 Log」與「檢查資料庫狀態」快捷按鈕。
3.LINE 風格互動聊天室：
   支援流暢的對話滾動與載入中狀態。

   <img width="1890" height="870" alt="VUEFrontEnd" src="https://github.com/user-attachments/assets/a33ef1df-569b-47f9-897f-db96aaba090d" />

   內建安全確認按鈕，當 AI 提出高風險維運建議（如重啟服務）時，必須經由管理者二次確認才能觸發。
4.前後端分離架構：透過 CORS 與後端 ASP.NET Core API 進行 RESTful 數據互動。
