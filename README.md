# 香港裝修法規與 MEP 技術手冊 (`hk-fitout-kb`)

一個專為香港商業辦公室（Office）與住宅（Residential）室內裝修工程（Builder & MEP / 風火水電）而設的靜態單頁知識庫（SPA），支援電腦左側固定導航欄與手機單手速查。

## 核心功能

- **44 筆實戰條文與工藝規範**：涵蓋屋宇署 (BD)、機電署 (EMSD)、消防處 (FSD)、水務署 (WSD)、環保署 (EPD)、勞工處 (LD)、大廈公約 (DMC)、Builder 工藝及 PM 實務 SOP。
- **智慧連動篩選（Smart Cascading Filter）**：一級分類（部門／主類）與二級分類（工種範疇）自動連動，僅顯示有效工種選項，支援多關鍵字空格搜尋及淡黃色高亮。
- **雙閱讀模式與一鍵複製**：支援「緊湊清單」與「完整展開」模式，每張卡片提供一鍵複製條文（適合工程報告、電郵或 WhatsApp）及官方政府連結直達。

---

## 香港室內裝修法規及指引總表（已核對版本）

> 所有條文區分三層效力：**法定強制要求 (must)**、**部門作業守則 (deemed-to-comply / should)** 與 **大廈管理處／業界慣例**。實際入則與施工請以官方最新 PDF 原文及認可人士（AP）／註冊承辦商（REW、RFSIC、LP、REA）最終確認為準。

| 範疇 | 核心法例 / 守則（已核對版本） | 主管部門 |
|---|---|---|
| **電力與氣體** | 《電力條例》Cap. 406 / Cap. 406E / Cap. 406G；**Wiring CoP 2025 Edition** (2025-12-31)；《氣體安全條例》Cap. 51 | EMSD |
| **能源效益** | 《建築物能源效益條例》Cap. 610；**BEC 2021 / 2024 Edition**（≥500 m² 或更換 ≥400A 電路 / ≥350 kW 冷水機，2 個月內交 Form EE4 / FOC） | EMSD |
| **供水系統** | 《水務設施條例》Cap. 102 / Cap. 102A；**Technical Requirements for Plumbing Works in Buildings (April 2026 Ed., CL 6/2026)** | WSD |
| **建築、排水與小型工程** | 《建築物條例》Cap. 123 / Cap. 123F / Cap. 123I / **Cap. 123N（187 項小型工程 MWCS）**；**FS Code 2011 (2024 Ed.)**；**BFA 2008**；《公眾衞生及市政條例》Cap. 132 | BD / FEHD |
| **消防與通風** | 《消防條例》Cap. 95 / Cap. 95A / Cap. 95B（RFSIC + 14 日內交 FS 251）；**FSD CoP Sept 2022 (13th Ed., CL 2/2022 & 2/2025)**；Cap. 123J / Cap. 502 / Cap. 572 | FSD / BD |
| **環保與職安健** | 《噪音管制條例》Cap. 400；《廢物處置條例》Cap. 354；《工廠及工業經營條例》Cap. 59I / 59W / 59AE；《職安健條例》Cap. 509（2023 修訂） | EPD / LD |
| **大廈管理與指引** | 《建築物管理條例》Cap. 344、大廈公契 (DMC)、商廈 Fit-out Manual、房屋署公屋／居屋指引、市建局 (URA)《樓宇復修實務指南》及 CIC／消委會指南 | DMC / 房署 / CIC |

---

## 專案結構

```text
hk-fitout-kb/
├── index.html          # 建築與工程顧問級（Spec Manual）響應式查閱介面
├── data.js             # 核心知識庫（window.KB_DATA，共 44 筆法規、工藝與 PM SOP）
└── README.md           # 專案說明與香港裝修法規版本總表
```
