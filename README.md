# 資料結構統一風格教學圖卡專案（AI Week 12）

本專案透過 **Antigravity Agent** 搭配專案規範（`AGENTS.md`）與階段式工作流 Skills，產出風格高度一致的「**資料結構（Data Structures）**」A4 直式單頁教學圖卡。

整體採**分階段產出與人工確認**流程（`notes/` → `html/` → `png/`），先確保教學內容與結構正確，再透過固定 HTML/CSS 排版與統一畫風配圖輸出成高解析度 PNG。

---

## 資料夾結構

```text
AI week 12/
├── AGENTS.md                        # 專案全域規範（工作流紀律、統一色票、字體、筆觸與角色設定）
├── .agents/
│   └── skills/
│       ├── notes-to-html/
│       │   └── SKILL.md             # 階段二 Skill：將筆記轉為 A4 單頁 HTML（純 CSS + 幾何 SVG，無插圖）
│       └── html-to-png/
│           └── SKILL.md             # 階段三 Skill：生成統一畫風配圖並嵌合渲染為 A4 直式 PNG
├── notes/                           # 階段一：結構化教學筆記（Markdown）
│   ├── 01-stack.md                  # 堆疊（Stack）
│   ├── 02-queue.md                  # 佇列（Queue）
│   └── 03-heap.md                   # 堆積（Heap / Priority Queue）
├── html/                            # 階段二：一頁式網頁版圖卡（含幾何／線條 SVG、預留配圖區）
│   ├── 01-stack.html
│   ├── 02-queue.html
│   └── 03-heap.html
├── png/                             # 階段三：最終輸出的 A4 直式教學圖卡
│   ├── 01-stack.png
│   ├── 02-queue.png
│   └── 03-heap.png
└── references/                      # 風格參考圖與生成的配圖素材
    └── generated/                   # 由生圖工具產出的系列配圖素材
        ├── 01-stack-illu.jpg
        ├── 02-queue-illu.jpg
        └── 03-heap-illu.jpg
```

---

## 工作流程（三階段嚴格分步）

1. **階段一（`notes/`）**：依統一 7 段式架構（一句話定義、生活比喻、操作表格、Trace 範例、4 項應用、小結與 Next Up、視覺規劃）撰寫 `.md` 筆記並人工確認。
2. **階段二（`html/`）**：套用 `notes-to-html` Skill 生成單頁 A4 直式 HTML，包含純幾何／線條 SVG 流程圖與配圖預留區（不含插圖）。
3. **階段三（`png/`）**：套用 `html-to-png` Skill 生成日系粉彩手繪配圖，無縫嵌合至 HTML 後透過 Headless 瀏覽器渲染輸出為 A4 直式 PNG。

---

## 作品一覽

| 編號 | 主題 | 主題色 | 生活比喻與角色場景 | 筆記 | 網頁版 | 最終圖卡 |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: |
| **#01** | **堆疊（Stack）** | 暖陽黃 | 自助餐廳疊盤子（奶油黃小鳥） | [md](./notes/01-stack.md) | [html](./html/01-stack.html) | [png](./png/01-stack.png) |
| **#02** | **佇列（Queue）** | 寶寶藍 | `FIFO TEA` 飲料店排隊（寶寶藍小鳥＋店員鳥） | [md](./notes/02-queue.md) | [html](./html/02-queue.html) | [png](./png/02-queue.png) |
| **#03** | **堆積（Heap）** | 嫩葉綠 | 急診醫護站依緊急程度看診（嫩葉綠小鳥＋醫護鳥） | [md](./notes/03-heap.md) | [html](./html/03-heap.html) | [png](./png/03-heap.png) |

---

## 統一視覺風格特色

* **日系粉彩手繪風（嚴禁純黑 `#000000`）**：以奶油紙色 `#FFF9EB` 搭配水彩紙紋為底，文字與輪廓線統一使用暖咖啡灰（`#594D43`／`#6E6155`）。
* **手繪筆觸與水彩暈染**：HTML 透過 SVG `feTurbulence` 濾鏡模擬柔邊色鉛筆框線與雲朵斑駁水彩漸層，同時維持繁體中文與複雜度符號清晰銳利。
* **系列吉祥物**：由同畫風的圓滾滾粉彩小鳥系列貫穿三張圖卡，呈現一致且生動的視覺識別。
