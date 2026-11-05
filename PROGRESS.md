# PROGRESS
> 一行：只放現況與接下來；歷史在 docs/DEVLOG.md，規則在 權限整合.md。

## 當前游標
**2026-10-21：註冊完成畫面改成醒目「還差一步」三步驟提示，已 commit 並 push（9dd2523）**
- 使用者反映原本「去信箱驗證」小字每個人都略過；綠勾加「已送出」讓人以為完成
- 信箱驗證維持開啟：審核時靠 Email 認人，關掉會被冒用同事信箱（詳 DEVLOG 2026-10-21）
驗證：預覽檔在瀏覽器開過，版面正常

## 接下來
**等用戶**：無
**待做**：
1. commit／push：首頁 ZHBOARD 卡片＋後台 ZHBOARD 權限欄；上線後給員工 zhboard 權限、給設計師、總務 erp admin
2. 各工具（ELSA、Worker、OREO…）自己的登入頁也區分「信箱未驗證」，目前只有 Portal 首頁有
3. 權限整合.md §5 既有待辦：ELSA 前端沒檢查 is_active；pricemana、auth-reset 未整合 tool_roles

## 怎麼跑、怎麼驗收
純靜態 HTML，直接開檔即可。推上 GitHub main 後由 GitHub Pages 自動發布：
https://curtis0000.github.io/STANDO-Portal/ （通常 30 秒內生效）
資料庫變更：寫進 `supabase/migrations/`，再用 Supabase MCP 或 Dashboard SQL Editor 套用。

## 已知取捨與未做
- 管理頁「未驗證信箱」判斷用 `=== null`，migration 沒套時欄位是 undefined 不會誤標
- 停用帳號擋不到工廠關卡（獨立名單），要擋請把工廠關卡設「（無權限）」

## 近期紀錄
- 2026-11-05：首頁加 ZHBOARD 卡片；後台加 ZHBOARD 權限欄（owner／user）；權限整合.md §3 加列
- 2026-11-04：後台表格表頭與暱稱欄釘住，表格在自己框內捲
- 2026-11-04：後台 ERP 權限選單加 admin（owner／admin／user 三級）；首頁 ERP 卡文字改主檔
- 2026-10-20：註冊頁加再輸入密碼；後台加 ELSA 客戶版欄（6bba67e～a9977d4）
- 2026-10-15：首頁下架 CHEF 卡片（c302b25）
- 2026-10-15：首頁加 STANDO ERP 概念圖卡片（b72e3ad）
- 2026-09-23：註冊／登入／管理頁信箱驗證引導修正（a2e7390）
- 2026-09-13：資安清理，收回未登入呼叫權限函式（78e010a）
- 2026-09-13：讀取一律要求有該工具角色；管理頁 ELSA 欄標 2.0／3.0（ab28ef1）
- 2026-09-13：管理頁集中管理工廠關卡角色與待開通區（54d2a8b）

## 環境快照
靜態 HTML + supabase-js v2（CDN）；Supabase 專案 jpzgueafidiwmdosivxa；GitHub Pages（main 分支根目錄）
