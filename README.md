# 放學後的廣播室

30 秒原創校園有聲劇。音檔使用 Windows 中文語音合成，三段台詞從 00:00、00:10、00:20 開始。

## 本機示範

開啟 `index.html`。點選任一句台詞，播放器會跳到該段並播放。連續播放時，台詞會在對應時間自動標亮。網頁和音檔放在一起即可離線播放。

## GitHub Pages

1. 建立自己的公開 GitHub 儲存庫，例如 `classroom-audio-drama`。
2. 上傳這個資料夾**裡面的檔案**到 `main` 根目錄，保留 `audio/` 路徑。
3. 在 **Settings → Pages**，選 **Deploy from a branch → main → /(root) → Save**。
4. 等待部署成功，從 **Visit site** 開啟網站。

## 課堂說明

每個台詞按鈕用 `data-start` 存開始秒數。點按鈕時，程式會設定 `audio.currentTime`。播放中，`timeupdate` 事件會讓程式找出已到起點的最後一句並標亮。換音檔後，請依成品更新 `data-start` 和可見的時間標籤。
