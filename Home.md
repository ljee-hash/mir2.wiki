Welcome to the mir2 wiki!
https://docs.google.com/document/d/1ikeJVbNrdDLm_1qojdaQxA77WO9ahFdffqm14eH2_tU/edit?usp=sharing

## AutoPatcherAdmin — 老版本自动补丁发布器

* 依赖 `WinSCP` (v6.3.6)
* 干活流程：
  1. 扫本地的游戏客户端目录（`ClientTextBox`）拿到当前所有文件的 hash/size 列表
  2. 从远程服务器下载现有的补丁清单 `PList.gz`
  3. 对比两个列表，算出「哪些文件是新的/改了/删了」
  4. 把差异文件上传到远程 FTP/SFTP，同步更新 `PList.gz`
* 支持协议：FTP / SFTP（走 WinSCP，图形化 SFTP 库）
* 客户端启动时读 `PList.gz`，就知道该拉哪些更新 → 自动补丁

## AutoPatcherAdminV2 — 重写版

* 依赖 `SSH.NET`（Renci.SshNet, `PatchTransport.cs` 里明确用了）
* 同样是补丁发布器，但功能升级了一大截：
  * 抽象了 `IPatchTransport` 接口 → 可插拔的传输实现（SFTP / HTTP 等）
  * 加了 `_staging` 暂存目录 + 原子发布（`_compareResult`、`PublishCompleteDialog`）— 老版是「传一个改一个」中途挂了就烂尾，V2 是全部传完再切换
  * 内置**发布预览** (`_previewRows`) — 让 GM 先看清楚会传/删哪些文件，确认再执行
  * 重试机制 (`MaxRetries=3`, `RetryDelaySeconds=30`)
  * 并发上传 (`_liveConnections`, `_connectionCeiling`)
  * 可选文件压缩 (`CompressFilesCheckBox`)
  * 取消支持 (`CancellationTokenSource`)
  * 进度条组件 (`DgvProgressBarCell`)
