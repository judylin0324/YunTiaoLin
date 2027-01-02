# 林雲貂 Yun-Tiao Lin｜個人學術網頁

國立清華大學跨院國際博士班學位學程（iPhD）博士候選人林雲貂的個人學術網頁。純靜態網站，不需要任何建置工具，由 GitHub Pages 直接提供。

- 中文／English 切換（網址加 `?lang=en` 可直接開英文版）
- 固定使用淺色，不受瀏覽器或系統深色模式影響，每位訪客看到的畫面相同
- 首屏下方有「重點一覽」，較長的說明點開才顯示（列印時會自動全部展開）
- 每篇著作可展開摘要、BibTeX（展開時自動複製）
- 主色為清華紫 RGB(102, 8, 116)（`#660874`），點綴色為梅紅（`#b8467f`）

## 檔案

```
.
├── index.html          網站本體（CSS、JS 都寫在裡面）
├── photo.jpg           個人照片（直式 3:4）
├── avatar.svg          找不到照片時顯示的頭像
├── favicon.svg         梅花網站圖示
├── publications.bib    全部著作的 BibTeX
├── sitemap.xml         給搜尋引擎的網站地圖
├── 404.html            找不到頁面
├── .nojekyll           讓 GitHub Pages 不經過 Jekyll
└── README.md
```

## 常見修改

### 換照片

把新照片命名為 `photo.jpg`，覆蓋根目錄（和 `index.html` 同一層）的原檔。直式 3:4、寬度約 720 像素效果最好。

### 修改重點一覽

在 `index.html` 搜尋 `class="key"`，共有四格，每格分為標籤（`k`）、重點（`v`）與補充（`n`）。有新論文或新獎項時，記得一併更新這裡。

### 加上 Email、Google Scholar、ORCID、GitHub、CV

在 `index.html` 最下方找到 `SITE_CONFIG`，填入即可；空白的不會顯示。換信箱時，`id="contact"` 的「聯絡」區也要一起改。

### 搜尋引擎看到的資料

標題、描述與分享預覽在 `index.html` 最上方；`application/ld+json` 是給 Google 看的個人與期刊論文資料。大幅更新內容後，把該段的 `dateModified` 與 `sitemap.xml` 的 `lastmod` 改成當天日期。`dateModified` 必須寫完整的日期、時間與時區（例如 `2027-01-02T09:00:00+08:00`），只寫日期會被 Google 判為無效；`lastmod` 只寫日期即可。標題另有一份在 `var titles`，要一起改。

### 新增近況

在 `index.html` 搜尋 `id="newsList"`，在最上面加一行：

```html
<li><time datetime="2026-12">2026.12</time><span><span class="zh">中文內容</span><span class="en">English text</span></span></li>
```

較舊的項目加上 `class="more"`，會收進「更早的消息」。

### 新增著作

在「著作」區塊複製一個 `<li class="pub" data-y="2026">…</li>` 修改內容：

- `data-y` 是顯示在左側的年份
- 摘要與 BibTeX 的 `id` 要和按鈕的 `data-open` 對應，且不能和其他篇重複
- 中文寫在 `class="zh"`，英文寫在 `class="en"`
- 同時更新 `publications.bib`

### 換顏色

修改 `index.html` 開頭 `:root { … }` 的 `--purple`（主色）、`--deep`（頁尾深紫）與 `--plum`（點綴色）。
