# C++ Core Engine

[中文](#中文) | [English](#english) | [日本語](#日本語)

---

## 中文

C++ 核心引擎（`src/core/`）是项目的基础层，提供零注入的高性能采样能力。

### 模块总览

| 模块 | 文件 | 职责 |
|------|------|------|
| **ProfilerCore** | ProfilerCore.h/cpp | 总调度器，管理所有子模块 |
| **ProcessProfiler** | ProcessProfiler.h/cpp | 进程发现、Attach、PDH采样 |
| **FrameTimeAnalyzer** | FrameTimeAnalyzer.h/cpp | 帧时间分布、毛刺检测、模式识别 |
| **MemoryAnalyzer** | MemoryAnalyzer.h/cpp | 内存追踪、泄漏检测、预算管理 |
| **GPUProfiler** | GPUProfiler.h/cpp | GPU指标追踪、瓶颈分析 |
| **AlertManager** | AlertManager.h/cpp | 性能告警生成、去重、确认 |
| **StatisticsAnalyzer** | StatisticsAnalyzer.h/cpp | 统计汇总、百分位计算 |
| **BenchmarkRecorder** | BenchmarkRecorder.h/cpp | 基准会话记录与对比 |

### ProcessProfiler — 零注入采样

通过 Windows PDH（Performance Data Helper）实现跨进程采样，无需 DLL 注入：

```cpp
// 进程发现
auto procs = profiler.EnumerateProcesses(L"game", 50);

// Attach 并开始采样
auto result = profiler.Attach(pid, SamplingMethod::PDH_Processor);
profiler.SetFrameCallback([](const RemoteFrameData& frame) {
    // 每帧回调
});
profiler.StartSampling();
```

**关键设计**：
- 环形缓冲区（600帧历史），O(1) 读写
- RAII 守卫 `ScopedProcessAttach`
- FPS 估算基于 CPU 调度间隔（非 GPU 帧边界）

### FrameTimeAnalyzer — 帧时间分析

```cpp
analyzer.SetTargetFPS(60.0);
analyzer.RecordFrame(frameNumber, frameTimeMs);
auto report = analyzer.GenerateReport();
// report.distribution — 帧时间分布直方图
// report.topSpikes — 最严重的10个毛刺
// report.pattern — 模式识别结果（稳定/周期性/突发/退化/混乱）
// report.smoothnessScore — 平滑度评分 0-100
```

**毛刺分类**：
| 级别 | 倍率 | 说明 |
|------|------|------|
| Minor | < 2x | 微小波动 |
| Moderate | 2-3x | 中等毛刺 |
| Severe | 3-5x | 严重卡顿 |
| Critical | > 5x | 极端掉帧 |

### MemoryAnalyzer — 内存分析

```cpp
analyzer.SetBudget({ .totalLimit = 512 * 1024 * 1024 });
auto id = analyzer.TrackAllocation(size, MemoryCategory::Texture, "UIAtlas");
analyzer.TrackDeallocation(id);
auto leaks = analyzer.DetectLeaks();
auto trend = analyzer.AnzealTrend();  // OOM预测
```

**内存类别**：Texture / Mesh / Audio / Animation / Script / Physics / Particle / UI / General / GPU / Temporary

### AlertManager — 告警系统

```cpp
AlertConfig config;
config.fpsCriticalThreshold = 30.0;
config.memoryWarningMB = 256;
manager.SetConfig(config);
manager.ProcessFrame(fps, frameTimeMs, memoryUsage, avgFps, stabilityScore);
```

**告警类型**：FPS_DROP / FRAME_TIME_SPIKE / MEMORY_LEAK / HIGH_MEMORY / STABILITY_ISSUE / THERMAL_THROTTLING

**去重机制**：5秒窗口内同类同级告警自动合并。

---

## English

The C++ core engine (`src/core/`) is the foundational layer, providing zero-injection high-performance sampling.

### Module Overview

| Module | Files | Responsibility |
|--------|-------|----------------|
| **ProfilerCore** | ProfilerCore.h/cpp | Master orchestrator, manages all sub-modules |
| **ProcessProfiler** | ProcessProfiler.h/cpp | Process discovery, attach, PDH sampling |
| **FrameTimeAnalyzer** | FrameTimeAnalyzer.h/cpp | Frame time distribution, spike detection, pattern recognition |
| **MemoryAnalyzer** | MemoryAnalyzer.h/cpp | Memory tracking, leak detection, budget management |
| **GPUProfiler** | GPUProfiler.h/cpp | GPU metric tracking, bottleneck analysis |
| **AlertManager** | AlertManager.h/cpp | Alert generation, deduplication, acknowledgment |
| **StatisticsAnalyzer** | StatisticsAnalyzer.h/cpp | Statistical summary, percentile computation |
| **BenchmarkRecorder** | BenchmarkRecorder.h/cpp | Benchmark session recording and comparison |

### ProcessProfiler — Zero-Injection Sampling

Cross-process sampling via Windows PDH (Performance Data Helper) — no DLL injection:

```cpp
// Process discovery
auto procs = profiler.EnumerateProcesses(L"game", 50);

// Attach and start sampling
auto result = profiler.Attach(pid, SamplingMethod::PDH_Processor);
profiler.SetFrameCallback([](const RemoteFrameData& frame) {
    // Per-frame callback
});
profiler.StartSampling();
```

**Key design**:
- Ring buffer (600-frame history), O(1) read/write
- RAII guard `ScopedProcessAttach`
- FPS estimation based on CPU scheduling intervals (not GPU frame boundaries)

### FrameTimeAnalyzer — Frame Time Analysis

```cpp
analyzer.SetTargetFPS(60.0);
analyzer.RecordFrame(frameNumber, frameTimeMs);
auto report = analyzer.GenerateReport();
// report.distribution — frame time distribution histogram
// report.topSpikes — worst 10 spikes
// report.pattern — pattern recognition result (Stable/Periodic/Burst/Degradation/Erratic)
// report.smoothnessScore — smoothness score 0-100
```

**Spike Classification**:
| Level | Multiplier | Description |
|-------|-----------|-------------|
| Minor | < 2x | Minor fluctuation |
| Moderate | 2-3x | Moderate spike |
| Severe | 3-5x | Severe stutter |
| Critical | > 5x | Extreme frame drop |

### MemoryAnalyzer — Memory Analysis

```cpp
analyzer.SetBudget({ .totalLimit = 512 * 1024 * 1024 });
auto id = analyzer.TrackAllocation(size, MemoryCategory::Texture, "UIAtlas");
analyzer.TrackDeallocation(id);
auto leaks = analyzer.DetectLeaks();
auto trend = analyzer.AnalyzeTrend();  // OOM prediction
```

**Memory Categories**: Texture / Mesh / Audio / Animation / Script / Physics / Particle / UI / General / GPU / Temporary

### AlertManager — Alert System

```cpp
AlertConfig config;
config.fpsCriticalThreshold = 30.0;
config.memoryWarningMB = 256;
manager.SetConfig(config);
manager.ProcessFrame(fps, frameTimeMs, memoryUsage, avgFps, stabilityScore);
```

**Alert Types**: FPS_DROP / FRAME_TIME_SPIKE / MEMORY_LEAK / HIGH_MEMORY / STABILITY_ISSUE / THERMAL_THROTTLING

**Deduplication**: Same-type same-severity alerts are automatically merged within a 5-second window.

---

## 日本語

C++コアエンジン（`src/core/`）はプロジェクトの基盤層であり、ゼロインジェクションの高性能サンプリングを提供します。

### モジュール概要

| モジュール | ファイル | 責務 |
|-----------|---------|------|
| **ProfilerCore** | ProfilerCore.h/cpp | マスターオーケストレータ、全サブモジュール管理 |
| **ProcessProfiler** | ProcessProfiler.h/cpp | プロセス検出、アタッチ、PDHサンプリング |
| **FrameTimeAnalyzer** | FrameTimeAnalyzer.h/cpp | フレームタイム分布、スパイク検出、パターン認識 |
| **MemoryAnalyzer** | MemoryAnalyzer.h/cpp | メモリ追跡、リーク検出、バジェット管理 |
| **GPUProfiler** | GPUProfiler.h/cpp | GPUメトリクス追跡、ボトルネック分析 |
| **AlertManager** | AlertManager.h/cpp | アラート生成、重複排除、確認 |
| **StatisticsAnalyzer** | StatisticsAnalyzer.h/cpp | 統計サマリー、パーセンタイル計算 |
| **BenchmarkRecorder** | BenchmarkRecorder.h/cpp | ベンチマークセッション記録と比較 |

### ProcessProfiler — ゼロインジェクションサンプリング

Windows PDH（Performance Data Helper）によるクロスプロセスサンプリング — DLLインジェクション不要：

```cpp
// プロセス検出
auto procs = profiler.EnumerateProcesses(L"game", 50);

// アタッチしてサンプリング開始
auto result = profiler.Attach(pid, SamplingMethod::PDH_Processor);
profiler.SetFrameCallback([](const RemoteFrameData& frame) {
    // フレームごとのコールバック
});
profiler.StartSampling();
```

**主要設計**:
- リングバッファ（600フレーム履歴）、O(1)読み書き
- RAIIガード `ScopedProcessAttach`
- FPS推定はCPUスケジューリング間隔に基づく（GPUフレーム境界ではない）

### FrameTimeAnalyzer — フレームタイム分析

```cpp
analyzer.SetTargetFPS(60.0);
analyzer.RecordFrame(frameNumber, frameTimeMs);
auto report = analyzer.GenerateReport();
// report.distribution — フレームタイム分布ヒストグラム
// report.topSpikes — 最も深刻な10個のスパイク
// report.pattern — パターン認識結果（安定/周期/バースト/劣化/不規則）
// report.smoothnessScore — スムーズさスコア 0-100
```

**スパイク分類**:
| レベル | 倍率 | 説明 |
|-------|------|------|
| Minor | < 2x | 軽微な変動 |
| Moderate | 2-3x | 中程度のスパイク |
| Severe | 3-5x | 重度のスタッター |
| Critical | > 5x | 極端なフレームドロップ |

### MemoryAnalyzer — メモリ分析

```cpp
analyzer.SetBudget({ .totalLimit = 512 * 1024 * 1024 });
auto id = analyzer.TrackAllocation(size, MemoryCategory::Texture, "UIAtlas");
analyzer.TrackDeallocation(id);
auto leaks = analyzer.DetectLeaks();
auto trend = analyzer.AnalyzeTrend();  // OOM予測
```

**メモリカテゴリ**: Texture / Mesh / Audio / Animation / Script / Physics / Particle / UI / General / GPU / Temporary

### AlertManager — アラートシステム

```cpp
AlertConfig config;
config.fpsCriticalThreshold = 30.0;
config.memoryWarningMB = 256;
manager.SetConfig(config);
manager.ProcessFrame(fps, frameTimeMs, memoryUsage, avgFps, stabilityScore);
```

**アラートタイプ**: FPS_DROP / FRAME_TIME_SPIKE / MEMORY_LEAK / HIGH_MEMORY / STABILITY_ISSUE / THERMAL_THROTTLING

**重複排除**: 同タイプ同重大度のアラートは5秒ウィンドウ内で自動マージ。
