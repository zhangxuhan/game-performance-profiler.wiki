# Backend API

[中文](#中文) | [English](#english) | [日本語](#日本語)

---

## 中文

后端服务基于 Node.js + Express + WebSocket，提供 REST API 和实时数据推送。

### WebSocket 端点

**地址**：`ws://localhost:8081`

| 消息类型 | 方向 | 说明 |
|---------|------|------|
| `welcome` | 服务端→客户端 | 连接建立确认 |
| `frame_update` | 服务端→客户端 | 实时帧数据推送 |
| `attach_status` | 服务端→客户端 | Attach 状态变更 |
| `alert` | 服务端→客户端 | 性能告警通知 |
| `playback_started/stopped/paused/complete` | 服务端→客户端 | 回放状态通知 |
| `simulation_control` | 客户端→服务端 | 控制仿真开关 |
| `attach_process` | 客户端→服务端 | Attach 到进程 |
| `detach_process` | 客户端→服务端 | 断开进程 |
| `acknowledge_alert` | 客户端→服务端 | 确认告警 |

### REST API

| 端点 | 方法 | 说明 |
|------|------|------|
| `/api/health` | GET | 健康检查 |
| `/api/frames/latest` | GET | 最新帧数据 |
| `/api/frames/history?limit=100` | GET | 帧历史数据 |
| `/api/stats` | GET | 统计摘要 |
| `/api/processes` | GET | 列出游戏进程 |
| `/api/attach` | POST | Attach 进程 |
| `/api/detach` | POST | 断开进程 |
| `/api/spawn-and-attach` | POST | 启动并 Attach |
| `/api/attach-status` | GET | Attach 状态 |
| `/api/named-pipe/start` | POST | 启动 Named Pipe |
| `/api/named-pipe/stop` | POST | 停止 Named Pipe |
| `/api/profiler/functions` | GET | 函数耗时统计 |
| `/api/alerts` | GET | 告警列表 |
| `/api/alerts/active` | GET | 活跃告警 |
| `/api/alerts/stats` | GET | 告警统计 |
| `/api/alerts/:id/acknowledge` | POST | 确认告警 |
| `/api/alerts/acknowledge-all` | POST | 全部确认 |
| `/api/upload` | POST | 上传 .prof 文件 |
| `/api/playback/start` | POST | 开始回放 |
| `/api/playback/stop` | POST | 停止回放 |
| `/api/playback/pause` | POST | 暂停回放 |
| `/api/playback/resume` | POST | 恢复回放 |
| `/api/playback/seek` | POST | 跳转帧 |
| `/api/simulation/toggle` | POST | 切换仿真 |

### 滑动窗口机制

后端保留最近 **1000 帧** 数据，超过自动丢弃最旧帧：

```javascript
frameHistory.push(latestFrameData);
if (frameHistory.length > 1000) {
    frameHistory = frameHistory.slice(-1000);
}
```

---

## English

The backend service is based on Node.js + Express + WebSocket, providing REST API and real-time data push.

### WebSocket Endpoint

**URL**: `ws://localhost:8081`

| Message Type | Direction | Description |
|-------------|-----------|-------------|
| `welcome` | Server→Client | Connection confirmation |
| `frame_update` | Server→Client | Real-time frame data push |
| `attach_status` | Server→Client | Attach status change |
| `alert` | Server→Client | Performance alert notification |
| `playback_started/stopped/paused/complete` | Server→Client | Playback status notification |
| `simulation_control` | Client→Server | Control simulation on/off |
| `attach_process` | Client→Server | Attach to process |
| `detach_process` | Client→Server | Detach from process |
| `acknowledge_alert` | Client→Server | Acknowledge alert |

### REST API

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/health` | GET | Health check |
| `/api/frames/latest` | GET | Latest frame data |
| `/api/frames/history?limit=100` | GET | Frame history |
| `/api/stats` | GET | Statistics summary |
| `/api/processes` | GET | List game processes |
| `/api/attach` | POST | Attach to process |
| `/api/detach` | POST | Detach from process |
| `/api/spawn-and-attach` | POST | Spawn and attach |
| `/api/attach-status` | GET | Attach status |
| `/api/named-pipe/start` | POST | Start named pipe |
| `/api/named-pipe/stop` | POST | Stop named pipe |
| `/api/profiler/functions` | GET | Function profiling stats |
| `/api/alerts` | GET | Alert list |
| `/api/alerts/active` | GET | Active alerts |
| `/api/alerts/stats` | GET | Alert statistics |
| `/api/alerts/:id/acknowledge` | POST | Acknowledge alert |
| `/api/alerts/acknowledge-all` | POST | Acknowledge all |
| `/api/upload` | POST | Upload .prof file |
| `/api/playback/start` | POST | Start playback |
| `/api/playback/stop` | POST | Stop playback |
| `/api/playback/pause` | POST | Pause playback |
| `/api/playback/resume` | POST | Resume playback |
| `/api/playback/seek` | POST | Seek to frame |
| `/api/simulation/toggle` | POST | Toggle simulation |

### Sliding Window Mechanism

The backend keeps the latest **1000 frames**; oldest frames are automatically discarded:

```javascript
frameHistory.push(latestFrameData);
if (frameHistory.length > 1000) {
    frameHistory = frameHistory.slice(-1000);
}
```

---

## 日本語

バックエンドサービスはNode.js + Express + WebSocketに基づき、REST APIとリアルタイムデータプッシュを提供します。

### WebSocketエンドポイント

**URL**: `ws://localhost:8081`

| メッセージタイプ | 方向 | 説明 |
|----------------|------|------|
| `welcome` | サーバー→クライアント | 接続確認 |
| `frame_update` | サーバー→クライアント | リアルタイムフレームデータプッシュ |
| `attach_status` | サーバー→クライアント | アタッチステータス変更 |
| `alert` | サーバー→クライアント | パフォーマンスアラート通知 |
| `playback_started/stopped/paused/complete` | サーバー→クライアント | 再生ステータス通知 |
| `simulation_control` | クライアント→サーバー | シミュレーション制御 |
| `attach_process` | クライアント→サーバー | プロセスにアタッチ |
| `detach_process` | クライアント→サーバー | プロセスからデタッチ |
| `acknowledge_alert` | クライアント→サーバー | アラート確認 |

### REST API

| エンドポイント | メソッド | 説明 |
|--------------|---------|------|
| `/api/health` | GET | ヘルスチェック |
| `/api/frames/latest` | GET | 最新フレームデータ |
| `/api/frames/history?limit=100` | GET | フレーム履歴 |
| `/api/stats` | GET | 統計サマリー |
| `/api/processes` | GET | ゲームプロセス一覧 |
| `/api/attach` | POST | プロセスにアタッチ |
| `/api/detach` | POST | プロセスからデタッチ |
| `/api/spawn-and-attach` | POST | 起動してアタッチ |
| `/api/attach-status` | GET | アタッチステータス |
| `/api/named-pipe/start` | POST | 名前付きパイプ開始 |
| `/api/named-pipe/stop` | POST | 名前付きパイプ停止 |
| `/api/profiler/functions` | GET | 関数プロファイリング統計 |
| `/api/alerts` | GET | アラート一覧 |
| `/api/alerts/active` | GET | アクティブアラート |
| `/api/alerts/stats` | GET | アラート統計 |
| `/api/alerts/:id/acknowledge` | POST | アラート確認 |
| `/api/alerts/acknowledge-all` | POST | 全確認 |
| `/api/upload` | POST | .profファイルアップロード |
| `/api/playback/start` | POST | 再生開始 |
| `/api/playback/stop` | POST | 再生停止 |
| `/api/playback/pause` | POST | 再生一時停止 |
| `/api/playback/resume` | POST | 再生再開 |
| `/api/playback/seek` | POST | フレームシーク |
| `/api/simulation/toggle` | POST | シミュレーション切替 |

### スライディングウィンドウメカニズム

バックエンドは最新の**1000フレーム**を保持し、最も古いフレームを自動的に破棄：

```javascript
frameHistory.push(latestFrameData);
if (frameHistory.length > 1000) {
    frameHistory = frameHistory.slice(-1000);
}
```
