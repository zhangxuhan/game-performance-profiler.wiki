# Alert System

[中文](#中文) | [English](#english) | [日本語](#日本語)

---

## 中文

性能告警系统覆盖 C++ 核心引擎和 Node.js 后端两层，自动检测性能异常。

### 告警类型

| 类型 | 触发条件 | 默认阈值 |
|------|---------|---------|
| `FPS_DROP` | FPS 突然下降 | 下降 ≥ 10 |
| `FRAME_TIME_SPIKE` | 帧时间毛刺 | ≥ 2x 平均帧时间 |
| `MEMORY_LEAK` | 内存持续增长 | ≥ 1 MB/帧 |
| `HIGH_MEMORY` | 内存使用过高 | Warning: 256MB / Critical: 512MB |
| `STABILITY_ISSUE` | 帧率不稳定 | 稳定性 < 70% |
| `THERMAL_THROTTLING` | 持续低帧率 | 3秒内 FPS < 35 |
| `FUNCTION_SPIKE` | 函数耗时异常 | ≥ 3x P95 |
| `HIGH_CPU` | CPU 使用率过高 | ≥ 90% |

### 告警严重级别

| 级别 | 说明 |
|------|------|
| `info` | 信息性提示 |
| `warning` | 性能下降警告 |
| `critical` | 严重性能问题 |

### 去重机制

5 秒窗口内，相同类型+相同级别的告警自动合并，避免告警风暴：

```javascript
const dedupKey = `${type}_${severity}`;
if (lastAlertTimes[dedupKey] && (now - lastAlertTimes[dedupKey]) < 5000) {
    return; // 跳过重复告警
}
```

### 告警 API

```bash
# 获取所有告警
GET /api/alerts

# 获取活跃告警
GET /api/alerts/active

# 获取告警统计
GET /api/alerts/stats

# 确认单个告警
POST /api/alerts/:id/acknowledge

# 确认全部告警
POST /api/alerts/acknowledge-all
```

### 自定义阈值

C++ 层通过 `AlertConfig` 配置：

```cpp
AlertConfig config;
config.fpsCriticalThreshold = 30.0;
config.fpsWarningThreshold = 45.0;
config.memoryWarningMB = 256;
config.memoryCriticalMB = 512;
config.frameTimeSpikeMultiplier = 2.0;
config.deduplicationWindowMs = 5000;
manager.SetConfig(config);
```

Node.js 层通过 `alertConfig` 对象配置（见 `server.js`）。

---

## English

The performance alert system spans both the C++ core engine and Node.js backend, automatically detecting performance anomalies.

### Alert Types

| Type | Trigger Condition | Default Threshold |
|------|------------------|-------------------|
| `FPS_DROP` | Sudden FPS drop | Drop ≥ 10 |
| `FRAME_TIME_SPIKE` | Frame time spike | ≥ 2x average frame time |
| `MEMORY_LEAK` | Sustained memory growth | ≥ 1 MB/frame |
| `HIGH_MEMORY` | Memory usage too high | Warning: 256MB / Critical: 512MB |
| `STABILITY_ISSUE` | Frame rate instability | Stability < 70% |
| `THERMAL_THROTTLING` | Sustained low FPS | FPS < 35 for 3 seconds |
| `FUNCTION_SPIKE` | Function duration anomaly | ≥ 3x P95 |
| `HIGH_CPU` | High CPU usage | ≥ 90% |

### Severity Levels

| Level | Description |
|-------|-------------|
| `info` | Informational notice |
| `warning` | Performance degradation warning |
| `critical` | Severe performance issue |

### Deduplication

Alerts of the same type + severity are merged within a 5-second window to prevent alert storms:

```javascript
const dedupKey = `${type}_${severity}`;
if (lastAlertTimes[dedupKey] && (now - lastAlertTimes[dedupKey]) < 5000) {
    return; // Skip duplicate
}
```

### Alert API

```bash
# Get all alerts
GET /api/alerts

# Get active alerts
GET /api/alerts/active

# Get alert statistics
GET /api/alerts/stats

# Acknowledge single alert
POST /api/alerts/:id/acknowledge

# Acknowledge all alerts
POST /api/alerts/acknowledge-all
```

### Custom Thresholds

C++ layer via `AlertConfig`:

```cpp
AlertConfig config;
config.fpsCriticalThreshold = 30.0;
config.fpsWarningThreshold = 45.0;
config.memoryWarningMB = 256;
config.memoryCriticalMB = 512;
config.frameTimeSpikeMultiplier = 2.0;
config.deduplicationWindowMs = 5000;
manager.SetConfig(config);
```

Node.js layer via the `alertConfig` object (see `server.js`).

---

## 日本語

パフォーマンスアラートシステムはC++コアエンジンとNode.jsバックエンドの両方にまたがり、パフォーマンス異常を自動検出します。

### アラートタイプ

| タイプ | トリガー条件 | デフォルト閾値 |
|--------|------------|--------------|
| `FPS_DROP` | FPS急降下 | 低下 ≥ 10 |
| `FRAME_TIME_SPIKE` | フレームタイムスパイク | ≥ 平均の2倍 |
| `MEMORY_LEAK` | メモリ持続増加 | ≥ 1 MB/フレーム |
| `HIGH_MEMORY` | メモリ使用量過多 | Warning: 256MB / Critical: 512MB |
| `STABILITY_ISSUE` | フレームレート不安定 | 安定性 < 70% |
| `THERMAL_THROTTLING` | 持続的低FPS | 3秒間FPS < 35 |
| `FUNCTION_SPIKE` | 関数所要時間異常 | ≥ P95の3倍 |
| `HIGH_CPU` | 高CPU使用率 | ≥ 90% |

### 重大度レベル

| レベル | 説明 |
|-------|------|
| `info` | 情報通知 |
| `warning` | パフォーマンス低下警告 |
| `critical` | 重大なパフォーマンス問題 |

### 重複排除

同じタイプ+重大度のアラートは5秒ウィンドウ内で自動マージし、アラートストームを防止：

```javascript
const dedupKey = `${type}_${severity}`;
if (lastAlertTimes[dedupKey] && (now - lastAlertTimes[dedupKey]) < 5000) {
    return; // 重複をスキップ
}
```

### アラートAPI

```bash
# 全アラート取得
GET /api/alerts

# アクティブアラート取得
GET /api/alerts/active

# アラート統計取得
GET /api/alerts/stats

# 個別アラート確認
POST /api/alerts/:id/acknowledge

# 全アラート確認
POST /api/alerts/acknowledge-all
```

### カスタム閾値

C++レイヤーは`AlertConfig`で設定：

```cpp
AlertConfig config;
config.fpsCriticalThreshold = 30.0;
config.fpsWarningThreshold = 45.0;
config.memoryWarningMB = 256;
config.memoryCriticalMB = 512;
config.frameTimeSpikeMultiplier = 2.0;
config.deduplicationWindowMs = 5000;
manager.SetConfig(config);
```

Node.jsレイヤーは`alertConfig`オブジェクトで設定（`server.js`参照）。
