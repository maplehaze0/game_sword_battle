# 稜晶戰車 / PRISM TREADS 專案記憶（2026-12-20 匯出）

## 專案概要
- 瀏覽器坦克射擊遊戲，canvas 2D + Web Audio，PeerJS 線上雙人合作，共 30 關。
- 起點：`wii-tanks-fixed-v19.html`（單一 HTML，約 8,100 行）。原版大量沿用 Wii Play Tanks，改版目標是做出自己的風格與名稱。
- 暫定名稱：稜晶戰車 / PRISM TREADS（標題已移除 "Wii"）。
- 溝通語言：繁體中文。

## GitHub
- 私人倉庫：https://github.com/maplehaze0/game_tank_battle（branch: main）
- 結構：index.html（最新版）、README.md（繁中）、screenshots/、versions/（舊版 v20、v21）。美術畫廊沒放進倉庫（110 MB 以上）。
- PR #1：把 index.html 拆成 css/（2 檔）與 js/00–27（28 檔），一般 script 標籤載入、共用全域、載入順序不能亂換、不需建置，雙擊 index.html 即可玩。新增檔案要在 index.html 底部加載入行。程式碼內容不變，五個關卡對照驗證一致。
- 也會用 Gemini 修改並自行推送；Claude 從 main 最新版開始，用 PR 交付，不直接推 main。

## 設計決策
- 分析提案文件：https://claude.ai/artifact/YBwR9Tueo6wfTsBpdtPu3T （11 個點子 + 砍除清單）
- 已選要做：2（TURN 中繼）、3（P2 開火預測／本地子彈模擬）、4、5（打擊停頓與手感）、6（武器模組改為真正升級）、7（合作復活）、8、10、11，以及砍除清單。
- 再討論：1（美術，後來已定案）、9（手把支援）。
- 美術：全程維持單一風格（偏好動漫感），不要每 5 關大換主題，改為隨關卡漸進調色和增加景物。背景不需太繁雜。
- 拒絕過的：畫廊 v2（只是換色、品質不足）。
- 最終選定：畫廊 v4 第 1 款「晶面低多邊形」（即 v3 第 7 款）。
- 其他需求：可破壞補給箱（一次性護盾、無敵、武器）；更多武器（冰凍投擲、穿牆彈、有限次延遲雷射），敵方也能用且要平衡；封面與主選單配合美術；更豐富的音效和 BGM；魔王戰簡化為單一魔王並會召喚；更好看的來襲火箭；開火不震螢幕；爆炸閃光溫和一點。

## 版本歷程
- v20：實作全部已選點子，含線上回送測試（除錯參數 ?nettest=host|guest）。程式有 Ext.* hook 與 EventExt。預設公用 TURN（Metered openrelay）尚未實測。
- v21：補給箱、8 種副武器（右鍵 / 左 Shift，彈藥有限）、4 種新敵人、單一魔王關、取消開火震動與擊殺閃屏、新火箭、分層音效 + 三段式動態 BGM + 音量滑桿、低多邊形封面與選單。
- v22：v21 + 遊戲內套用晶面低多邊形美術。`ART` 模組（「12.9 美術核心」）依關卡 0–29 在 6 組時段調色盤間內插（清晨→星夜→極光）；另有 WORLD / UNITS / FXL 區段。26 組自動測試全過。

## 尚未驗證
- 音效和 BGM 還沒有人實際聽過。
- 真實 PeerJS / TURN 雙機連線未測。

## 待決定
- 正式遊戲名稱
- TURN 伺服器要架在哪
- 手把支援（#9）

## 專案檔案（Claude 專案資料夾）
- tank-game/tank-game-v20.html、v21.html、v22.html；tank-game/v22-shots/；tank-game/menu-preview/
- tank-art-styles-v3/gallery-v3.html、tank-art-styles-v4/gallery-v4.html
