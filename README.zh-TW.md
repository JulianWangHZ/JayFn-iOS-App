<h1><img src="Jay/Jay/Assets.xcassets/AppIcon.appiconset/fn1.jpg" width="32" height="32" style="border-radius:8px; vertical-align:middle;" /> JayFN — 周杰倫專輯商城</h1>

<p>
  <img src="https://img.shields.io/badge/平台-iOS%2016%2B-blue?logo=apple" />
  <img src="https://img.shields.io/badge/Swift-5.9-orange?logo=swift" />
  <img src="https://img.shields.io/badge/UI-SwiftUI-purple" />
  <img src="https://img.shields.io/badge/架構-MVVM-green" />
  <img src="https://img.shields.io/badge/狀態-開發中-yellow" />
  <img src="https://img.shields.io/badge/授權-MIT-lightgrey" />
</p>

> English version → [README.md](./README.md)

一款以 SwiftUI 打造的 iOS 電商應用，專為瀏覽與收藏周杰倫從 2000 年首張同名專輯《杰倫》到 2022 年《最偉大的作品》的完整唱片目錄而設計。

---

## 目錄

- [功能特色](#功能特色)
- [架構設計](#架構設計)
- [專案結構](#專案結構)
- [畫面介紹](#畫面介紹)
- [技術堆疊](#技術堆疊)
- [環境需求](#環境需求)
- [快速開始](#快速開始)

---

## 功能特色

| 功能 | 說明 |
|---|---|
| **自訂底部導覽列** | 使用 `matchedGeometryEffect` 搭配 `UIBlurEffect` 毛玻璃圓形指示器，切換 Tab 時呈現流暢的滑動動畫 |
| **自動輪播 Banner** | 英雄區輪播展示所有專輯封面，每 10 秒自動切換，底部附圓點指示器 |
| **商品列表** | 首頁水平捲動精選列 + 完整 `LazyVGrid` 格狀商品總覽頁 |
| **商品詳情** | 滿版封面圖、五星評分展示、專輯介紹、數量選擇器及結帳按鈕 |
| **購物車** | 即時加入/移除商品、圖示角標顯示數量、總價即時計算、空購物車提示畫面 |
| **搜尋列** | 帶搜尋圖示與相機圖示的輸入框（視覺原型） |
| **安全區域適配** | 動態計算底部安全區域內距，同時支援瀏海機型與 Home 鍵機型 |

---

## 架構設計

本專案採用 **MVVM（Model-View-ViewModel）** 架構，並結合 SwiftUI 的響應式資料流：

```
┌────────────────────────────────────────────┐
│                  View 層                    │
│  ContentView  HomePageView  ProductDetails  │
│  CartView     ProductsView  Components      │
└────────────────┬───────────────────────────┘
                 │ @EnvironmentObject / @State
┌────────────────▼───────────────────────────┐
│           State / ViewModel 層              │
│        CartManager (ObservableObject)       │
└────────────────┬───────────────────────────┘
                 │
┌────────────────▼───────────────────────────┐
│                Model 層                     │
│      Product（Identifiable struct）         │
│      productList（靜態資料來源）             │
└────────────────────────────────────────────┘
```

### 關鍵設計決策

- **`@EnvironmentObject`**：`CartManager` 透過環境物件注入整個 View 階層，避免逐層傳遞 props 造成的耦合。
- **`@Published private(set)`**：對 `CartManager` 的屬性實施寫入存取控制，所有狀態變更只能透過 manager 內部方法進行，符合單一職責原則。
- **`matchedGeometryEffect` + `@Namespace`**：讓底部導覽列的毛玻璃圓形指示器在不同 Tab 之間平滑滑動，提供精緻的互動回饋。
- **`NavigationStack`**（iOS 16+）：取代舊版 `NavigationView`，提供更清晰的堆疊管理語義，為後續的 Deep Link 與程式化導航打下基礎。

---

## 專案結構

```
Jay/
├── Jay/
│   ├── JayApp.swift                  # App 進入點（@main）
│   ├── CartManager.swift             # ObservableObject — 購物車狀態與邏輯
│   ├── Models/
│   │   └── Product.swift             # Product 模型 + 靜態 productList
│   ├── View/
│   │   ├── ContentView.swift         # 根視圖：TabView + 自訂 TabBar
│   │   ├── HomePageView.swift        # 首頁：AppBar、搜尋、輪播、精選列
│   │   ├── ProductsView.swift        # LazyVGrid 商品目錄頁
│   │   ├── ProductDetailsView.swift  # 商品詳情頁（含加入購物車）
│   │   └── CartView.swift            # 購物車頁面（含總計與結帳）
│   ├── Components/
│   │   ├── ProductCardView.swift     # 可重用專輯卡片元件
│   │   ├── CartProductView.swift     # 購物車列表項目
│   │   ├── CartButton.swift          # 導覽列購物車圖示（附角標）
│   │   ├── PaymentButton.swift       # 結帳 CTA 按鈕
│   │   ├── SearchView.swift          # 搜尋輸入元件
│   │   └── imageSliderView.swift     # 自動輪播 Hero 輪播元件
│   └── Assets.xcassets/             # 顏色（jPrimary、jSecondary）+ 專輯圖片
├── JayTests/                         # 單元測試 Target
└── JayUITests/                       # UI 測試 Target
```

---

## 畫面介紹

| 首頁 | 商品詳情 | 購物車 |
|:---:|:---:|:---:|
| AppBar · 搜尋列 · 輪播 · 精選列 | 滿版封面 · 評分 · 描述 | 商品列表 · 總計 · 結帳 |

---

## 技術堆疊

| 技術 | 用途 |
|---|---|
| **SwiftUI** | 全 UI 層建構 |
| **Combine / @Published** | 透過 `ObservableObject` 實現響應式狀態傳遞 |
| **UIKit Interop** | 使用 `UIViewRepresentable` 包裝 `UIBlurEffect`，實現毛玻璃效果 |
| **NavigationStack** | iOS 16+ 導航堆疊管理 |
| **matchedGeometryEffect** | Tab 指示器滑動動畫 |
| **LazyVGrid** | 高效能商品目錄格狀佈局 |
| **Timer** | 圖片輪播自動切換 |

---

## 環境需求

- **Xcode** 15.0 以上
- **iOS 部署目標** 16.0 以上
- **Swift** 5.9 以上
- Apple 開發者帳號（裝置部署需要）

---

## 快速開始

### 1. 克隆專案

```bash
git clone https://github.com/JulianWangHZ/JayFn-iOS-App.git
cd JayFn-iOS-App
```

### 2. 用 Xcode 開啟

```bash
open Jay/Jay.xcodeproj
```

### 3. 設定簽名

1. 在 Project Navigator 選擇 **Jay** 專案
2. 前往 **Signing & Capabilities**
3. 在 **Team** 下拉選單選擇你的 Apple 開發者帳號
4. 確認 **Bundle Identifier** 唯一（例如 `com.yourname.jay`）

### 4. 在模擬器執行

選擇任一 **iPhone** 模擬器（建議 iPhone 15），按下 **⌘R** 即可啟動。

---

## 作者

**Julian Wang** — 以 SwiftUI 打造，獻給每一位杰倫的歌迷。

*「Find your favorite Jay's Album」*

---

## 授權

本專案採用 [MIT License](./LICENSE) 授權。
