# 電影同好會

每週三早上電影團體的觀影紀錄。

## 檔案

- `index.html`:網頁本身,通常不用改。
- `movies.json`:所有電影資料,新增電影就改這個檔案。
- `photos/`:電影的照片放這裡。

## 新增一部電影

1. 把照片放進 `photos/` 資料夾,檔名用英文或數字,例如 `dune-1.jpg`。
2. 打開 `movies.json`,在 `movies` 陣列裡加一筆,多筆之間要用逗號隔開:

```json
{
  "title": "片名",
  "category": "科幻",
  "year": 2024,
  "watchedOn": "2026-12-09",
  "note": "心得與敘述",
  "links": [
    { "label": "影評", "url": "https://example.com/review" }
  ],
  "photos": ["photos/dune-1.jpg", "photos/dune-2.jpg"]
}
```

- `photos` 第一張當封面,其餘顯示成小縮圖。
- `year`、`category`、`note`、`links`、`photos` 都可以不填(`photos` 填 `[]`)。
- 連結只接受 `https://` 開頭的網址。
- 同一週看的電影會自動排在同一個「第 N 週」底下。

## 放上 GitHub Pages

1. 在 GitHub 建立新的 repository,設成 Public。
2. 把這個資料夾裡的檔案全部上傳(`index.html`、`movies.json`、`photos/`)。
3. 到 repository 的 Settings → Pages,Source 選 `main` 分支的根目錄,儲存。
4. 等一兩分鐘,網址是 `https://你的帳號.github.io/repository名稱/`。

之後每次新增電影,只要更新 `movies.json` 和 `photos/`,頁面就會跟著更新。

用滑鼠直接點開 `index.html` 會讀不到 `movies.json`,請用 GitHub Pages 網址檢視。
