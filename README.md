# 拾光畫室 Atelier Shiguang

網址：https://patty3190.github.io/picklight_art/（英文版：網址後面加 `?lang=en`）

## 檔案
- `docs/index.html` 頁面內容（中文寫在標籤裡，英文寫在 `data-en="..."`）
- `docs/style.css` 樣式
- `docs/main.js` 生成式畫作、動畫、表單
- `docs/i18n.js` 中英文切換

## 更新網站
網站由 GitHub Pages 直接發佈 `main` 分支的 `docs` 資料夾。改完檔案後：

```bash
git add -A && git commit -m "更新網站" && git push
```

推上去後約 1 分鐘網站就會更新。
