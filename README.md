# 倉頡練習

單檔為主的倉頡打字練習頁。打開就能打一篇短文，畫面上有組字區、即時字／分與準確度、目前這個字的解碼，以及標著倉頡字根的鍵盤。可切換速成。

## 打開

用瀏覽器直接打開 [index.html](index.html)，或打開 GitHub Pages 上的首頁。`ids.js` 要放在同一層，頁面才畫得出字的結構圖；打字本身不依賴它。不需要安裝。

GitHub Actions 工作流程 [`.github/workflows/pages.yml`](.github/workflows/pages.yml) 把這個資料夾原樣發佈：`index.html` 是首頁，`ids.js` 在旁邊。推上 `main` 會更新正式站；合併前，目前的預覽分支也會發佈同一套檔案。

帳號登入名稱是 `gmk1702`（`github.com/Michael-Koon/cangjie-type` 會轉到這個倉庫）。公開後的專案網址是 <https://gmk1702.github.io/cangjie-type/>。`michael-koon.github.io` 不會出現，因為 GitHub 使用者名稱已不是 Michael-Koon。

工作流程會自己建立 Pages，來源是 GitHub Actions。倉庫若仍是私人的，免費方案不能開 Pages，部署會失敗。要上線請到 Settings → General → Danger zone，把可見性改成 Public，不要改其他設定。改成公開之後，到 Actions 重跑「Deploy GitHub Pages」，或再推一次上面兩個分支。

請把系統輸入法留在英文，讓按鍵直接送出英文字母。這個頁面自己接收按鍵，對照內建碼表組字，不會呼叫作業系統的中文輸入法。

若是用本機檔案打開（網址以 `file:` 開頭），瀏覽器常會擋住 `fetch`。頁面會改走維基媒體的 JSONP 介面去讀文章。放到任何靜態網站上時，則直接用支援跨來源的 MediaWiki API。

## 怎麼打

- **倉頡**：依序按該字的倉頡字根。這個字的碼打滿就送出。
- **速成**：用同一套倉頡碼的首碼和尾碼。只有一碼的字，速成就是那一碼。解碼會把中間字根標成「不打」。
- 開啟「提示」時，組字區、解碼和鍵盤會標出下一鍵。
- 倒退鍵刪掉目前這個字已打的字根；目前沒有字根時，倒退回到上一個字。
- 這篇打完以後，按空白鍵或 Enter（或「下一篇」）換下一篇。組字進行中，空白鍵不會送出、也不會選字。
- `Esc` 或「重來」重新開始。切換倉頡／速成，或換一篇文章，也會重來。

速度是已完成字數除以經過的分鐘。準確度是正確按鍵除以正確與錯誤按鍵的合計。碼表沒有的字會在文中變淡並略過，不會把練習卡住。

## 文章從哪裡來

內建仍然是〈靜夜思〉、〈春曉〉和一段短句。頁面另外向[維基文庫](https://zh.wikisource.org/)要短文，來源是分類「唐詩三百首」，用完之後再從李白、杜甫、王維、白居易、孟浩然的作品裡抽。讀到的是頁面上的 `<poem>` 原文，不是自行編的句子。

介面是 MediaWiki API：`https://zh.wikisource.org/w/api.php`。匿名跨來源要帶 `origin=*`；直接開檔時改用 `callback=`。請勿高頻重抓。請求帶 `maxlag=5`，一次只取幾頁，而且只在隊列快用完時才再要。若 `maxlag` 或網路失敗，就留在內建短文，打完仍可換下一篇。

維基文庫頁面文字以 [創用 CC 姓名標示—相同方式分享 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hant) 授權。畫面上會連到該頁。唐人詩文本身多在公有領域。

## 解碼

提示開啟時，目前這個字會拆成兩件事：倉頡字根（打得出來的那一列），以及字的部件結構。結構用表意文字描述字串（IDS）。資料取自 [CHISE IDS](https://gitlab.chise.org/CHISE/ids)（森岡知彥與貢獻者），經 [cjkvi/cjkvi-ids](https://github.com/cjkvi/cjkvi-ids) 的 `ids.txt` 整理成練習碼表裡有的字，授權是 **GPL-2.0-or-later**。區域標記和拆不開的列沒有放進來。網路不通時，這一欄仍用頁面裡的倉頡字根，不另呼叫介面。

## 碼表

碼表收錄教育部《常用國字標準字體表》四千八百零八字的倉頡五代正碼，取材自 Rime `cangjie5.base`（《五倉世紀》，www.chinesecj.com，檔頭標示 GPL）。重碼用的 X／Z 前綴簡碼沒有放進這份練習表。
