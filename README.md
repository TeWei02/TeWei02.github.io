<div align="center">

<img src="assets/banner.svg" alt="TeWei02.github.io" width="100%"/>

</div>
<div align="center">

[![線上試用 Live Demo](https://img.shields.io/badge/線上試用-Live_Demo-0d4f5e?style=for-the-badge&logo=githubpages&logoColor=white)](https://tewei02.github.io/)

</div>
**Language:** [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-%E4%B8%AD%E6%96%87%E7%89%88-blue?style=flat-square)](README.md) [![English](https://img.shields.io/badge/English-English-blue?style=flat-square)](README.en.md)

# TeWei02.github.io

柯德瑋（Te-Wei Ko）的個人網站與作品集。摩登科技 Modern Tech 負責人，台南；研究主軸為情感運算、認知科學、互動設計與無障礙觸覺介面，關切的問題始終是同一件事：體驗本身如何被運算與重建。

## 線上試用

<https://tewei02.github.io/>

## 功能特色

- **作品展示**：精選專案附線上連結，可直接開啟試用。
- **文章與出版**：`articles/` 與 `publications/` 收錄文章與出版內容。
- **實測基準**：`benchmarks/` 公布自己量測的效能數字，包含對專案不利的結果。
- **服務頁面**：`services/` 說明可提供的服務內容。
- **深色／淺色主題**：一鍵切換。
- **雙語版面**：繁體中文 / English。
- **SEO**：Open Graph、Twitter Card、JSON-LD 結構化資料、`sitemap.xml` 與 `robots.txt`。
- **響應式單頁設計**：手機與桌面皆可流暢閱讀。

## 精選專案

- **Project H.O.L.O.**：多感官故事重建引擎（ModernReader）。
- **qbridge**：C++ / Python 量子計算模擬器。
- **sensory-shield**：神經多樣性友善的 Chrome 擴充功能。
- **iq-analysis-bot**：48 題互動式智力測驗，已上線 GitHub Pages。
- **wildstream-guardian**：河川水質監測平台（FastAPI）。
- **Real-time Packet Monitoring**：Python 流量統計系統。

## 快速開始

線上版直接開啟上方連結。本機預覽：

```bash
git clone https://github.com/TeWei02/TeWei02.github.io.git
cd TeWei02.github.io
python3 -m http.server 8000
```

再開啟 <http://localhost:8000>。推送到 `main` 分支即由 GitHub Pages 發布。

## 專案結構

```
TeWei02.github.io/
├── index.html        # 首頁（作品集單頁）
├── articles/         # 文章
├── publications/     # 出版內容
├── benchmarks/       # 實測基準資料與頁面
├── services/         # 服務頁面
├── css/              # 樣式
├── js/               # 前端邏輯
├── assets/           # README 橫幅等素材
├── sitemap.xml
├── robots.txt
├── LICENSE
├── README.md
└── README.en.md
```

## 技術棧

- HTML5 / CSS3 / Vanilla JavaScript
- CSS Custom Properties 主題權杖（深色 / 淺色）
- GitHub Pages 靜態託管

## 授權

MIT License，詳見 [LICENSE](LICENSE)。
