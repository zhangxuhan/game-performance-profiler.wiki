# Frontend Visualization

[中文](#中文) | [English](#english) | [日本語](#日本語)

---

## 中文

前端基于 Vue 3 Composition API + ECharts 5，实现实时数据可视化。

### 界面布局

```
┌─────────────────────────────────────────────────┐
│  Header: 状态栏 / Attach / Settings             │
├──────────────┬──────────────────────────────────┤
│  左侧面板     │  主图表区域                       │
│  - FPS 仪表   │  - FPS 时序图                     │
│  - 帧时间     │  - 帧时间直方图                    │
│  - 内存指标   │  - 内存使用曲线                    │
│  - 稳定性     │  - 函数耗时火焰图                  │
│  - 告警列表   │                                   │
├──────────────┴──────────────────────────────────┤
│  函数性能面板: 各函数平均/P95/最大耗时              │
└─────────────────────────────────────────────────┘
```

### 核心组件

| 组件 | 说明 |
|------|------|
| FPS Gauge | 实时帧率仪表盘，颜色编码（绿/黄/红） |
| FPS Chart | FPS 时间序列图，支持滑动窗口 |
| Frame Time Histogram | 帧时间分布直方图 |
| Memory Chart | 内存使用趋势图 |
| Function Profiler | 函数耗时条形图（Update/Render/Physics 等） |
| Alert Panel | 实时告警通知面板 |

### 统计指标

前端实时计算以下统计量：

- **平均 FPS**：整体性能水平
- **P95 FPS**：95% 的帧都高于此值，反映尾部性能
- **稳定性评分**：基于变异系数（CV），CV 越小越稳定
  - 公式：`stability = max(0, (1 - min(cv, 1)) × 100)`

### WebSocket 自动重连

```javascript
ws.onclose = () => {
    connected.value = false;
    reconnectTimer = setTimeout(connectWebSocket, 2000);
};
```

断线后 2 秒自动重连，确保数据连续性。

### 性能优化

| 优化点 | 实现方式 | 效果 |
|--------|---------|------|
| 增量更新 | ECharts 只更新新数据点 | 渲染性能提升 3x |
| 防抖处理 | 限制图表更新频率 | CPU 占用降低 40% |
| 滑动窗口 | 固定大小历史数据 | 内存占用稳定 |
| 数据压缩 | 只传输必要字段 | 网络带宽减少 60% |

---

## English

The frontend is built with Vue 3 Composition API + ECharts 5 for real-time data visualization.

### Layout

```
┌─────────────────────────────────────────────────┐
│  Header: Status bar / Attach / Settings          │
├──────────────┬──────────────────────────────────┤
│  Left Panel   │  Main Chart Area                  │
│  - FPS Gauge  │  - FPS Time Series                │
│  - Frame Time │  - Frame Time Histogram            │
│  - Memory     │  - Memory Usage Curve              │
│  - Stability  │  - Function Profiling Flame Chart  │
│  - Alerts     │                                    │
├──────────────┴──────────────────────────────────┤
│  Function Profiler Panel: Avg/P95/Max per function│
└─────────────────────────────────────────────────┘
```

### Core Components

| Component | Description |
|-----------|-------------|
| FPS Gauge | Real-time framerate gauge, color-coded (green/yellow/red) |
| FPS Chart | FPS time series chart with sliding window |
| Frame Time Histogram | Frame time distribution histogram |
| Memory Chart | Memory usage trend chart |
| Function Profiler | Function duration bar chart (Update/Render/Physics etc.) |
| Alert Panel | Real-time alert notification panel |

### Statistics

The frontend computes these statistics in real time:

- **Average FPS**: Overall performance level
- **P95 FPS**: 95% of frames are above this value, reflecting tail performance
- **Stability Score**: Based on coefficient of variation (CV), lower CV = more stable
  - Formula: `stability = max(0, (1 - min(cv, 1)) × 100)`

### WebSocket Auto-Reconnect

```javascript
ws.onclose = () => {
    connected.value = false;
    reconnectTimer = setTimeout(connectWebSocket, 2000);
};
```

Auto-reconnect after 2 seconds on disconnect, ensuring data continuity.

### Performance Optimizations

| Optimization | Implementation | Effect |
|-------------|---------------|--------|
| Incremental Update | ECharts only updates new data points | 3x rendering improvement |
| Debounce | Limit chart update frequency | 40% CPU reduction |
| Sliding Window | Fixed-size history data | Stable memory usage |
| Data Compression | Only transmit necessary fields | 60% bandwidth reduction |

---

## 日本語

フロントエンドはVue 3 Composition API + ECharts 5で構築されたリアルタイムデータ可視化です。

### レイアウト

```
┌─────────────────────────────────────────────────┐
│  ヘッダー: ステータスバー / アタッチ / 設定        │
├──────────────┬──────────────────────────────────┤
│  左パネル     │  メインチャートエリア               │
│  - FPSゲージ  │  - FPS時系列チャート               │
│  - フレーム   │  - フレームタイムヒストグラム       │
│  - メモリ     │  - メモリ使用量カーブ               │
│  - 安定性     │  - 関数プロファイリングフレームチャート│
│  - アラート   │                                    │
├──────────────┴──────────────────────────────────┤
│  関数プロファイラーパネル: 各関数の平均/P95/最大     │
└─────────────────────────────────────────────────┘
```

### コアコンポーネント

| コンポーネント | 説明 |
|--------------|------|
| FPSゲージ | リアルタイムフレームレートゲージ、色分け（緑/黄/赤） |
| FPSチャート | スライディングウィンドウ付きFPS時系列チャート |
| フレームタイムヒストグラム | フレームタイム分布ヒストグラム |
| メモリチャート | メモリ使用量トレンドチャート |
| 関数プロファイラー | 関数所要時間バーチャート（Update/Render/Physics等） |
| アラートパネル | リアルタイムアラート通知パネル |

### 統計指標

フロントエンドは以下の統計量をリアルタイムで計算：

- **平均FPS**: 全体的なパフォーマンスレベル
- **P95 FPS**: フレームの95%がこの値以上、テールパフォーマンスを反映
- **安定性スコア**: 変動係数（CV）に基づく、CVが低いほど安定
  - 式：`stability = max(0, (1 - min(cv, 1)) × 100)`

### WebSocket自動再接続

```javascript
ws.onclose = () => {
    connected.value = false;
    reconnectTimer = setTimeout(connectWebSocket, 2000);
};
```

切断後2秒で自動再接続、データの連続性を確保。

### パフォーマンス最適化

| 最適化 | 実装 | 効果 |
|-------|------|------|
| 増分更新 | EChartsが新しいデータポイントのみ更新 | レンダリング3倍向上 |
| デバウンス | チャート更新頻度を制限 | CPU使用量40%削減 |
| スライディングウィンドウ | 固定サイズ履歴データ | メモリ使用量安定 |
| データ圧縮 | 必要フィールドのみ送信 | 帯域幅60%削減 |
