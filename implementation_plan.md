# 純前端俄羅斯方塊遊戲開發計畫

這份計畫概述了如何使用純 HTML、CSS 和 JavaScript 開發一個具有現代感設計、音效與完整控制功能的俄羅斯方塊遊戲。

## User Review Required

> [!IMPORTANT]
> 請確認以下設計與技術選擇是否符合您的期待：
> 1. **音效實作**：為了不依賴外部音效檔案，我計畫使用瀏覽器內建的 **Web Audio API** 即時合成簡單的復古風格音效（包含移動、旋轉、消除行與遊戲結束的聲音）。
> 2. **畫面渲染**：遊戲畫面將使用 HTML5 `<canvas>` 進行渲染，以達到最佳效能與最靈活的繪圖效果。
> 3. **操作按鍵**：預設使用方向鍵（上：旋轉、下：軟降落、左：左移、右：右移）、空白鍵（硬降落直接到底）、Z 鍵與 X 鍵分別進行左右旋轉。

## Open Questions

> [!QUESTION]
> 1. 您希望將所有程式碼寫在單一的 `index.html` 中，還是分成 `index.html`、`style.css` 和 `script.js` 三個檔案，以利於未來維護？（計畫預設為分開三個檔案並放在 `c:\Users\administrtor\.gemini\123\tetris` 目錄下）。
> 2. 視覺風格方面，是否有偏好的顏色主題？（預設將採用現代感的暗色背景搭配霓虹發光效果）。

## Proposed Changes

所有的開發將會在專案目錄 `c:\Users\administrtor\.gemini\123\tetris` 下進行。

### 前端介面與樣式 (UI & Styling)

建立現代化、具吸引力的遊戲介面。

#### [NEW] `c:\Users\administrtor\.gemini\123\tetris\index.html`
- 建立遊戲的 HTML 骨架。
- 包含主遊戲畫布 (`<canvas>`)。
- 包含側邊欄，用於顯示：計分板、下一個方塊預覽、消除行數。
- 包含遊戲開始、重新開始按鈕與操作說明。

#### [NEW] `c:\Users\administrtor\.gemini\123\tetris\style.css`
- 使用暗色模式設計 (Dark Mode)，背景採用深黑色。
- 添加現代感設計，並讓畫面置中並具有響應式體驗。

### 遊戲邏輯與音效 (Game Logic & Audio)

實作完整的俄羅斯方塊規則與 Web Audio 音效。

#### [NEW] `c:\Users\administrtor\.gemini\123\tetris\script.js`
- **方塊定義**：定義七種方塊的形狀矩陣與顏色。
- **遊戲板 (Board)**：維護網格狀態，處理方塊的鎖定與消除。
- **控制邏輯 (Controls)**：監聽鍵盤事件。
- **遊戲迴圈 (Game Loop)**：使用 `requestAnimationFrame` 處理方塊的定時下落與畫面更新。
- **音效系統 (Audio System)**：使用 Web Audio API 建立移動、旋轉、硬降落與消除行時的短促音效。

## Verification Plan

### Manual Verification
- 在瀏覽器中開啟 `index.html`。
- **視覺測試**：確認遊戲版面置中，預覽方塊正確顯示。
- **控制測試**：按下方向鍵、空白鍵、Z/X 鍵確認控制邏輯正確。
- **音效測試**：確認各項操作皆有音效反饋。
