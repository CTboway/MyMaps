# MyMaps
一、此工具的300字簡介：
1. 「台灣旅遊景點互動地圖」是一款結合純 HTML、JavaScript 與 Leaflet.js 地圖引擎開發的輕量級旅遊規劃 Web App。整合全台熱門景點，提供「全台區域」（北部、中部、南部、東部、離島）與「主題類別」（自然、歷史、美食、親子、網美）等多維度交叉篩選及即時關鍵字搜尋，助使用者輕鬆探索各地秘境。
2. 系統內建明亮街景、衛星影像與深色模式三種地圖風格，並搭配客製化彩色標記與流暢的平移縮放動畫。點擊景點可開啟抽屜式詳情面板，檢視推薦評分、模擬天氣、開放時間與門票資訊，並支援一鍵跳轉 Google 地圖開啟導航與複製分享連結。
3. 此外，應用程式具備「我的收藏」功能，透過 Web Storage API 妥善儲存口袋名單，並支援將全套行程一鍵匯出為文字清單至剪貼簿。全站採用 RWD 響應式設計，電腦端呈現直覺的雙欄對照，手機端則提供列表與地圖雙模式切換，免安裝即可享受流暢優質的全台旅遊規劃體驗！

二、此工具的主要功能：
🗺️ 互動式地圖視覺化 (Interactive Map Engine)
Leaflet.js 地圖引擎：支援全台地圖的順暢拖曳、雙指/滾輪縮放與自動平移定位（FlyTo）。
客製化景點標記 (Custom Pins)：針對不同主題（如自然、美食、歷史等）設計專屬色彩與圖示標記，選中景點時具備動態光圈脈衝特效。
多樣化地圖圖層切換：提供「明亮街景」、「衛星影像」與「深色模式」三種風格，可依使用場景與時間一鍵切換。
🔍 多維度篩選與智慧搜尋 (Filtering & Smart Search)
區域快速過濾：一鍵切換「北部、中部、南部、東部、離島」等區域。
五大主題分類：支援「🌲 自然景觀」、「🏛️ 人文歷史」、「🍜 美食夜市」、「👨‍👩‍👧 親子休閒」、「📸 網美打卡」分類過濾。
即時關鍵字搜尋：輸入景點名稱、縣市或特色標籤，左側列表與地圖上的標記點會同步即時篩選與更新。
 📱 抽屜式景點詳情與實用導航 (Spot Details & Navigation)
豐富資訊卡片：點擊任何景點卡片或地圖標記即可打開滿版/抽屜式詳情頁面。
完整旅遊資訊：包含景點特色深度介紹、精準評分、總評論數、模擬即時天氣、門票價格、開放時間與精選主題標籤。
Google Maps 導航串接：提供「地圖導航」按鈕，點擊後自動開啟 Google 地圖並帶入景點座標與名稱進行路線規劃。
景點一鍵分享：可複製精心排版好的景點簡介文字至剪貼簿，便於傳送給同行好友。
💖 行程口袋名單與一鍵匯出 (Favorites & Itinerary Planner)
愛心一鍵收藏：點擊卡片上的愛心圖示，即可將景點納入個人口袋名單。
持久化本地儲存 (LocalStorage)：收藏資料會自動保留於瀏覽器中，重新整理或關閉網頁也不會遺失。
行程匯出功能：在收藏清單中，提供「複製行程清單（文字版）」按鈕，將所有預計前往的景點匯出為帶有順序、類別與地址的乾淨文字排版，方便張貼至 LINE 或 Notion。
📱 全平臺自適應響應式設計 (Fully Responsive Design - RWD)
桌面端雙欄配置：左側為景點搜尋與列表選單，右側為大螢幕滿版互動地圖，左右互相聯動聚焦。
行動端極致優化：手機介面下方提供「景點列表 / 全螢幕地圖」快速切換切換鈕，搭配手勢友好的側滑式抽屜，帶來如原生 App 般的操作體驗。

三、此工具的使用技術：
⚡ 核心前端架構 (Core Frontend)
原生 HTML5 (Semantic Markup)：採用語意化 HTML 結構（如 <header>, <aside>, <main>），提升無障礙體驗與 SEO 友善度。
原生 JavaScript (ES6+ Vanilla JS)：
零框架依賴：不使用 React/Vue/Angular，直接採用原生 JS 操作 DOM 與事件處理，使應用程式載入速度達到極致（微秒級初始化）。
單向資料流與狀態管理：自訂輕量級 State（currentRegion, currentCategory, searchQuery, favoriteSpotIds），當狀態改變時即時同步更新左側景點清單與右側地圖 Pin 標記。
🎨 UI/UX 樣式與視覺系統 (Styling & Design System)
Tailwind CSS (v3 CDN)：
Utility-First 導向：靈活運用原子化 Class 快速建構自適應 (RWD) 排版與流暢的元件 UI。
客製化主題擴充 (Theme Extension)：透過 inline config 擴充專屬的藍綠色系品牌色（brand-50 到 brand-900）。
CSS3 視覺特效與動畫：
毛玻璃質感 (Glassmorphism)：使用 -webkit-backdrop-filter 與 backdrop-blur 打造現代感半透明浮動面板。
Keyframe 微動畫：自訂 @keyframes pulse-ring 脈衝光圈動畫，用於當前選中景點的地圖 Pin 標記。
隱藏式滾動條 (Custom Scrollbar)：針對 Webkit 核心優化側邊欄與抽屜視窗的極簡滾動條體驗。
🗺️ 地圖引擎與地理資訊 service (Mapping & GIS Stack)
Leaflet.js (v1.9.4 Engine)：
輕量級地圖庫：相較於 Google Maps JavaScript API，Leaflet 體積小（約 42KB）、載入極快且完全免費開源。
動態圖層管理 (L.layerGroup)：將所有景點標記統一由圖層組管理，可在大規模過濾條件改變時一次性清空與批量重新繪製，保持 60fps 高效能。
客製化圖示 (L.divIcon)：結合 Font Awesome 圖示與動態 CSS 類別，為不同類別（自然、美食、歷史等）生成色彩各異的向量圖示標記。
視角平移平滑化 (map.flyTo / map.fitBounds)：提供漸進式縮放與定位動畫，提升地圖操作的沈浸感。
多源地圖瓦片 API (Raster Tile APIs)：
CartoDB Voyager API：預設的明亮、質感乾淨街景圖層。
Esri World Imagery API：高解像度的全球衛星遙測影像。
CartoDB Dark Matter API：適合夜間使用的深色風格圖資。
💾 瀏覽器原生 API 整合 (Web Native APIs)
Web Storage API (localStorage)：將使用者的「我的收藏」與「行程口袋名單」以 JSON 格式持久化儲存於瀏覽器本機端，離線或重新整理頁面資料也不遺失。
Clipboard API / Direct DOM ExecCommand：支援將單一景點分享內容與整份排版好的行程清單一鍵複製至剪貼簿。
RequestAnimationFrame API：用於精確掌控抽屜式側滑選單 (Drawer) 與 Toast 提示訊息跳出時的渲染時機，確保 60fps 無卡頓動畫。
Google Maps Directions Protocol：透過外連 URL (https://www.google.com/maps/dir/?api=1&...) 原生帶入景點座標，無縫串接手機端 Google Maps App 路線規劃。
🌐 第三方雲端資源 (CDN & Media Assets)
Font Awesome 6.4.0：提供全站圖示支援（如導航、景點類型、愛心、評分星星、天氣圖示）。
Google Fonts API：載入 Noto Sans TC (思源黑體) 與 Inter 字型，確保跨作業系統（iOS, Android, Windows, macOS）的一致美觀字體呈現。
Unsplash Image CDN：靜態與動態景點展示圖片託管與即時縮圖載入。
💡 技術架構亮點總結
零安裝與即時部署：不需要 Node.js、npm 或 Vite 構建，下載 .html 檔案即可在任何瀏覽器、靜態伺服器（GitHub Pages、Netlify 等）直接運行。
極致響應式體驗 (Mobile-First RWD)：突破傳統地圖套件在手機端難以操作的痛點，透過 JS 視圖切換器（setMobileView）完美實現手機端「清單 / 全螢幕地圖」動態切換。
無伺服器成本 (Zero Backend Cost)：全前端運算與儲存，無須維護後端資料庫或支付 API 費用，極具維護性與擴充彈性。
