# 林雲貂 Yun-Tiao Lin｜個人學術網頁

國立清華大學跨院國際博士班學位學程（iPhD）博士候選人林雲貂的個人學術網頁。純靜態網站，不需要任何建置工具，由 GitHub Pages 直接提供。

- 中文／English 切換（網址加 `?lang=en` 可直接開英文版）
- 跟隨系統自動切換深色模式
- 每篇著作可展開摘要、BibTeX（展開時自動複製）
- 主色為清華紫 RGB(102, 8, 116)（`#660874`），點綴色為梅紅（`#b8467f`）

## 檔案

```
.
├── index.html          網站本體（CSS、JS 都寫在裡面）
├── avatar.svg          沒有照片時顯示的頭像
├── favicon.svg         梅花網站圖示
├── publications.bib    全部著作的 BibTeX
├── 404.html            找不到頁面
├── .nojekyll           讓 GitHub Pages 不經過 Jekyll
└── README.md
```

## 常見修改

### 放照片

把照片命名為 `photo.jpg`，放在根目錄（和 `index.html` 同一層），網站會自動換上。正方形、至少 400×400 像素效果最好。

### 加上 Email、Google Scholar、ORCID、GitHub、CV

在 `index.html` 最下方找到 `SITE_CONFIG`，填入即可；空白的不會顯示。

### 新增近況

在 `index.html` 搜尋 `id="newsList"`，在最上面加一行：

```html
<li><time datetime="2026-12">2026.12</time><span><span class="zh">中文內容</span><span class="en">English text</span></span></li>
```

較舊的項目加上 `class="more"`，會收進「更早的消息」。

### 新增著作

在「著作」區塊複製一個 `<li class="pub">…</li>` 修改內容：

- 摘要與 BibTeX 的 `id` 要和按鈕的 `data-open` 對應，且不能和其他篇重複
- 中文寫在 `class="zh"`，英文寫在 `class="en"`
- 同時更新 `publications.bib`

### 換顏色

修改 `index.html` 開頭 `:root { … }` 的 `--purple`（主色）與 `--plum`（點綴色）；深色模式的顏色在其下方的 `@media (prefers-color-scheme: dark)`。
