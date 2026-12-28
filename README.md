# jc02-ota

JC-02（boilon，ESP32-S3）小阿肥 / 小鈴的 OTA 韌體通道。

裝置從這個公開 repo 的 `main` 分支下載：

- `manifest.json`：兩台裝置目前的版本、檔案、SHA-256、大小
- `*.bin.b64`：韌體 app 映像的 base64 文字檔（裝置串流解碼）

裝置端安全設計：只接受比目前版本新的 manifest、寫入備用 OTA 槽、
SHA-256 與映像驗證都通過才切換開機槽、失敗保留舊版、開機自我檢查
失敗由 bootloader 回退舊版。

## 目前版本

- 小阿肥：`xiaoafei-v1.2+OTA`（`xiaoafei-v1.2-ota.bin.b64`）
- 小鈴：`xiaoling-v1.0+OTA`（`xiaoling-v1.0-ota.bin.b64`）

## 之後發新版的流程（阿登）

1. 編譯新版韌體（版本號必須比現行大，例如 v1.2 → v1.3；
   只改 `+OTA` 後綴不算新版，裝置會拒絕）。
2. `base64 -w 76 新版.bin > 新版.bin.b64`，算 SHA-256 與大小。
3. 更新 `manifest.json` 對應裝置的 version / file_b64 / sha256 / size。
4. 一起 push 到 `main`。裝置下次檢查更新就會看到
   （raw.githubusercontent 可能有幾分鐘 CDN 快取延遲）。
