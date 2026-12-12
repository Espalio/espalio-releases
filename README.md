# Espalio 發行

這個 repo 只放 Espalio 的**已簽章發行套件**，不含原始碼。

## 下載

到 [Releases](https://github.com/Espalio/espalio-releases/releases/latest) 下載一鍵安裝檔 `espalio-setup-<版本>.exe`（Windows 10 1809 以上、64 位元，不需要系統管理員權限）。

請**只從這個位置下載**，不要從別人轉傳的連結或第三方下載站取得。

## 驗證

1. 到 Espalio 組織首頁（<https://github.com/Espalio>）核對安裝檔的 SHA-256，與下載檔案算出的值相同：

   ```powershell
   Get-FileHash -Algorithm SHA256 "$env:USERPROFILE\Downloads\espalio-setup-<版本>.exe"
   ```

2. 安裝程式啟動時會自己驗證安裝包簽章，並印出所用金鑰（`external-primary-2027` 或 `external-backup-2027`）；組織首頁列有這兩把金鑰的 key id 與公鑰。

安裝檔沒有程式碼簽章憑證，第一次執行時 Windows 可能顯示「Windows 已保護您的電腦」。確認 SHA-256 相符後，可按「其他資訊」→「仍要執行」。

## 自動更新

安裝後，平台與各零件會從本 repo 的 `*-channel` 發行檢查更新；只接受以上述金鑰簽章、且版本比現有新的套件。

## 使用說明

- [使用說明（Usage）](USAGE.md)：不用打指令的安裝、設定、更新、升級、退回與解除安裝。**從這裡開始。**
- [進階指南](USER-GUIDE.md)：指令版的安裝、從舊版（4.x）升級、退回與解除安裝，給進階使用者與排錯。
- [常見問題](FAQ.md)

## 條款

- [使用授權條款](EULA.md)：個人、非商業用途免費；商業使用須事先取得書面同意。
- [隱私聲明](PRIVACY.md)：不收集、不回傳您的資料。
- [第三方授權聲明](THIRD-PARTY-NOTICES.txt)

## 問題回報

請到 [Issues](https://github.com/Espalio/espalio-releases/issues)。Issues 是公開頁面，**請不要貼 API 金鑰、密碼或筆記內容**。
