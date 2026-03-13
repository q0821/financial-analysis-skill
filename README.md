# 📊 Financial Report Analysis Skill for Claude

> 專精於價值投資的財報分析 Skill，讓 Claude 成為你的專業財報分析師。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-Claude.ai-orange)](https://claude.ai)
[![Language](https://img.shields.io/badge/Language-繁體中文-blue)](README.md)

---

## ✨ 功能特色

- 🏦 **多市場支援**：台股、美股、港股、中概股
- 🏭 **產業別分析**：7 大產業類型，各有獨立評分標準
- 🚨 **財報地雷偵測**：9 項自動警示，揪出財務造假訊號
- 🏰 **護城河評估**：5 維度量化競爭優勢
- 📷 **截圖輸入**：支援財報截圖 OCR 解析
- ⚔️ **雙公司比較**：完整對比表格模板
- 📈 **巴菲特原則**：ROE、現金流、低負債、護城河核心導向

---

## 🗂️ 檔案結構

```
financial-analysis-skill/
├── SKILL.md                         # 主要分析流程與提示詞（Claude 讀取入口）
├── README.md                        # 本說明文件
├── LICENSE                          # MIT License
└── references/
    ├── industry-standards.md        # 各產業評分標準（7大類）
    └── compare-template.md          # 雙公司比較輸出模板
```

---

## 🚀 安裝方式

### 方法一：下載 .skill 檔安裝（推薦）

1. 至 [Releases](../../releases) 頁面下載最新 `financial-analysis-skill.skill`
2. 在 Claude.ai 中開啟設定 → Skills → 上傳 .skill 檔

### 方法二：手動複製 SKILL.md

1. 複製 `SKILL.md` 的內容
2. 在 Claude.ai 的 Skills 管理頁面新增 Skill，貼上內容
3. 將 `references/` 資料夾中的檔案一併加入（選擇性）

---

## 📖 使用方式

安裝後，直接在 Claude 對話中輸入：

```
分析台積電(2330)的財報
```

```
這間公司值得投資嗎？[附上財報截圖]
```

```
比較台積電和聯電的財務體質
```

```
幫我看看輝達(NVDA)的護城河
```

---

## 📊 分析框架

### 評分維度

| 維度 | 滿分 | 說明 |
|------|------|------|
| 獲利能力 | 10 | ROE、毛利率、淨利率、EPS 成長 |
| 現金流 | 10 | FCF、營業現金流、現金流量比率 |
| 財務健康度 | 10 | 負債比、流動比率、利息覆蓋率 |
| 估值 | 10 | P/E、P/B、PEG、EV/EBITDA |
| 護城河 | 15 | 品牌力、技術壟斷、網路效應、轉換成本、成本優勢 |

### 財報地雷偵測（9 項）

| 警示項目 | 觸發條件 |
|---------|---------|
| 應收帳款膨脹 | 成長率 > 營收成長率 × 1.5 |
| 存貨異常 | 存貨天數連續 3 年上升 |
| 現金流背離 | 淨利連續為正但 FCF 持續為負 |
| 業外依賴 | 業外收入占淨利 > 30% |
| 資金缺口 | 現金減少但有息負債增加 |
| 關聯人交易 | 關聯交易 > 營收 10% |
| 審計疑慮 | 審計師保留意見 |
| 股權稀釋 | 頻繁現增稀釋 EPS |
| 資本支出異常 | 資本支出佔比突然大幅上升 |

### 支援產業類型

- 🖥️ 科技 / 半導體
- 🏦 金融 / 銀行 / 保險
- 🏭 傳產 / 製造 / 汽車
- 🛒 零售 / 消費 / 食品
- ⚡ 公用事業 / REITs
- 💊 生技 / 醫療
- 🔄 週期性產業（鋼鐵、石化、面板、航運）

---

## 📋 輸出範例

```
### 📊 台積電（2330）財報分析報告

**分析日期**：2024-01-01
**資料來源**：2019-2023 年報
**所屬產業**：科技 / 半導體 → 使用半導體評分標準

---

#### ✅ 優勢亮點
- ROE 連續 5 年維持 25% 以上，遠優於產業平均
- 毛利率 53%，定價能力強，反映技術壟斷護城河
- FCF 穩定為正，5 年累計超過 1.5 兆台幣

#### ⚠️ 風險警訊
- 地緣政治風險（台海關係）對股價估值造成折價
- 先進製程資本支出龐大，需持續關注投資回報率

---

#### 📈 獲利能力評分：9/10
...（以下省略）

#### 🎯 綜合評分：8.5/10
**投資建議**：買入
```

---

## ⚖️ 免責聲明

本 Skill 提供的分析**僅供參考，不構成投資建議**。投資涉及風險，投資人應自行評估風險，並根據個人財務狀況做出決策。過去績效不代表未來表現。

---

## 🤝 貢獻

歡迎提交 Issue 或 Pull Request！

1. Fork 本 Repo
2. 建立 feature branch：`git checkout -b feature/add-new-industry`
3. 提交修改：`git commit -m 'Add: 新增OO產業評分標準'`
4. Push 並建立 PR

---

## 📄 License

[MIT License](LICENSE) © 2024 Jackie Yeh
