# 預覽診斷：day.id 含空白時，第二個 token 起的內容會進開發者回報

- 發現日期：2026-12-08
- 來源：修 CI「Desktop and engine」失敗（generalizeProblem 認不得 addr／stop links／help 訊息）時，code review 提出
- 檔案：`desktop/prototype/preview-diagnosis.cjs` 的 `generalizeProblem()`

## 內容

`generalizeProblem()` 用 `^Day (\S+)` 只把 `Day` 後的第一個 token 換成 `＊`。如果 `day.id` 含空白，第二個 token 以後的內容會留在輸出裡。白名單只檢查英文字母和非 ASCII 字元，數字與 ASCII 標點會直接放行，所以這些內容會進開發者回報。

## 目前證據

```js
generalizeProblem('Day 2 0912345678 stop 1 help.steps 至少要有 1 步')
// => 'Day 2 0912345678 stop 1 help.steps 至少要有 1 步'（原樣輸出）
```

這個問題在這次修正之前就存在。不過 1.2.9 加入的 stop links／help 訊息都用 `Day ${day.id} stop ${j}` 開頭，所以碰到的機會變多了。

## 建議下一步

- 把 `Day` 後、已知關鍵字（`stop`、`alt`、`color`、`的`、`缺` 等）之前的整段換成 `＊`，或改成只要 `day.id` 不是純數字就整段換掉。
- 補測試：`Day 2 0912345678 stop 1 …` 的輸出不能含 `0912345678`。
