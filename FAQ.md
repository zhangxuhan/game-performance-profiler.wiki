# FAQ

[中文](#中文) | [English](#english) | [日本語](#日本語)

---

## 中文

### 一般问题

**Q: 支持哪些操作系统？**
A: 目前仅支持 Windows 10 64-bit 及以上。C++ 采样引擎依赖 Windows PDH API。

**Q: 需要安装 Node.js 吗？**
A: 不需要。Electron 版本已打包所有运行时，解压即用。

**Q: 采样对游戏性能有影响吗？**
A: PDH 采样开销极低（< 1% CPU）。仿真模式和文件回放对游戏无影响。

**Q: 支持移动端游戏吗？**
A: 当前不支持。Windows PDH 仅适用于桌面进程。

### Attach 相关

**Q: 为什么 Attach 后 FPS 不准确？**
A: PDH 采样通过 CPU 调度间隔估算 FPS，不是真实的 GPU 帧边界。精确帧时间需要 DLL 注入（见 [Integration-Guide](./Integration-Guide)）。

**Q: 为什么找不到我的游戏进程？**
A: 进程列表按内存占用排序，只显示占用较高的进程。尝试手动输入 PID。

**Q: 进程退出后会怎样？**
A: 自动检测进程退出，通知前端并切换到空闲状态。

### 数据相关

**Q: .prof 文件最大支持多大？**
A: 上传限制 50MB。大文件建议分段。

**Q: 支持哪些文件格式？**
A: `.prof` / `.json` / `.jsonl`，均为 JSON Lines 格式。

**Q: 历史数据会持久化吗？**
A: 当前仅内存存储，重启后数据丢失。计划 v2.0 增加 SQLite 支持。

### 告警相关

**Q: 告警太多怎么处理？**
A: 5秒去重窗口自动合并同类告警。可调整 `deduplicationWindowMs` 和各阈值。

**Q: 如何关闭某些告警？**
A: 调整 `AlertConfig` 中对应阈值为极端值（如设 `fpsCriticalThreshold = 0` 关闭 FPS 告警）。

---

## English

### General

**Q: Which OS is supported?**
A: Currently Windows 10 64-bit and later only. The C++ sampling engine depends on Windows PDH API.

**Q: Do I need to install Node.js?**
A: No. The Electron build bundles all runtimes — just extract and run.

**Q: Does sampling affect game performance?**
A: PDH sampling overhead is minimal (< 1% CPU). Simulation mode and file playback have no impact on the game.

**Q: Does it support mobile games?**
A: Not currently. Windows PDH only works with desktop processes.

### Attach

**Q: Why is the FPS inaccurate after attaching?**
A: PDH sampling estimates FPS from CPU scheduling intervals, not real GPU frame boundaries. For accurate frame times, DLL injection is needed (see [Integration-Guide](./Integration-Guide)).

**Q: Why can't I find my game process?**
A: The process list is sorted by memory usage and only shows high-usage processes. Try entering the PID manually.

**Q: What happens when the process exits?**
A: Process exit is automatically detected; the frontend is notified and switches to idle state.

### Data

**Q: What's the maximum .prof file size?**
A: Upload limit is 50MB. For larger files, split into segments.

**Q: Which file formats are supported?**
A: `.prof` / `.json` / `.jsonl`, all using JSON Lines format.

**Q: Is historical data persisted?**
A: Currently in-memory only; data is lost on restart. SQLite support is planned for v2.0.

### Alerts

**Q: Too many alerts — what can I do?**
A: The 5-second deduplication window automatically merges similar alerts. Adjust `deduplicationWindowMs` and thresholds.

**Q: How to disable specific alerts?**
A: Set the corresponding threshold in `AlertConfig` to an extreme value (e.g., `fpsCriticalThreshold = 0` to disable FPS alerts).

---

## 日本語

### 一般

**Q: どのOSに対応していますか？**
A: 現在Windows 10 64-bit以降のみ対応。C++サンプリングエンジンはWindows PDH APIに依存しています。

**Q: Node.jsのインストールは必要ですか？**
A: 不要です。Electronビルドはすべてのランタイムをバンドルしています。解凍して実行するだけ。

**Q: サンプリングはゲームパフォーマンスに影響しますか？**
A: PDHサンプリングのオーバーヘッドは極めて低い（< 1% CPU）。シミュレーションモードとファイル再生はゲームに影響しません。

**Q: モバイルゲームに対応していますか？**
A: 現在未対応。Windows PDHはデスクトッププロセスのみ動作します。

### アタッチ

**Q: アタッチ後のFPSが不正確なのはなぜ？**
A: PDHサンプリングはCPUスケジューリング間隔からFPSを推定しており、実際のGPUフレーム境界ではありません。正確なフレームタイムにはDLLインジェクションが必要です（[Integration-Guide](./Integration-Guide)参照）。

**Q: ゲームプロセスが見つからないのはなぜ？**
A: プロセスリストはメモリ使用量順で、使用量の高いプロセスのみ表示。PIDを手動入力してみてください。

**Q: プロセスが終了したらどうなりますか？**
A: プロセス終了を自動検出し、フロントエンドに通知してアイドル状態に切り替わります。

### データ

**Q: .profファイルの最大サイズは？**
A: アップロード制限は50MB。大きなファイルは分割を推奨。

**Q: 対応ファイル形式は？**
A: `.prof` / `.json` / `.jsonl`、すべてJSON Lines形式。

**Q: 履歴データは永続化されますか？**
A: 現在メモリ内のみ。再起動でデータ消失。v2.0でSQLite対応を予定。

### アラート

**Q: アラートが多すぎる場合どうすれば？**
A: 5秒重複排除ウィンドウが同種アラートを自動マージ。`deduplicationWindowMs`と閾値を調整してください。

**Q: 特定のアラートを無効にするには？**
A: `AlertConfig`の該当閾値を極端な値に設定（例：`fpsCriticalThreshold = 0`でFPSアラート無効）。
