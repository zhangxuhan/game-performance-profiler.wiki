# Architecture

[中文](#中文) | [English](#english) | [日本語](#日本語)

---

## 中文

### 四层架构设计

项目采用 **C++ 核心引擎 + 前后端分离 + 桌面封装** 的四层架构：

```
┌─────────────────────────────────────────────────┐
│         C++ 采样引擎层 (ProfilerCore)            │
│  ProcessProfiler · FrameTimeAnalyzer             │
│  MemoryAnalyzer · GPUProfiler · AlertManager     │
│  基于 Windows PDH，零注入跨进程采样               │
└─────────────────────────────────────────────────┘
                     ⬇ Named Pipe / Process Monitor
┌─────────────────────────────────────────────────┐
│         后端服务层 (Node.js Backend)              │
│  WebSocket Server · REST API · 数据处理          │
│  仿真数据生成 · 文件上传回放                      │
└─────────────────────────────────────────────────┘
                     ⬇ WebSocket Broadcast
┌─────────────────────────────────────────────────┐
│         前端展示层 (Vue 3 Frontend)               │
│  实时数据更新 · ECharts 图表渲染                  │
│  统计指标计算 · 告警通知                          │
└─────────────────────────────────────────────────┘
                     ⬇ Electron Shell
┌─────────────────────────────────────────────────┐
│         桌面封装层 (Electron 33)                  │
│  打包为单一可执行文件 · 跨平台支持                 │
└─────────────────────────────────────────────────┘
```

### 核心技术栈

| 组件 | 版本 | 作用 |
|------|------|------|
| **C++ (C++20)** | MSVC | 采样引擎核心，Windows PDH / PDH_GPU |
| **Vue 3** | - | 前端框架，Composition API |
| **ECharts 5** | - | 数据可视化引擎 |
| **Node.js** | - | 后端服务运行时 |
| **Electron** | 33 | 桌面应用封装 |
| **WebSocket (ws)** | - | 实时双向通信 |

### 数据流

```
游戏进程 → PDH采样 → ProcessProfiler → Named Pipe/进程监控
    → Node.js后端 → WebSocket → Vue前端 → ECharts渲染
```

---

## English

### Four-Layer Architecture

The project uses a **C++ core engine + frontend-backend separation + desktop packaging** four-layer architecture:

```
┌─────────────────────────────────────────────────┐
│         C++ Sampling Engine (ProfilerCore)       │
│  ProcessProfiler · FrameTimeAnalyzer             │
│  MemoryAnalyzer · GPUProfiler · AlertManager     │
│  Windows PDH-based, zero-injection sampling      │
└─────────────────────────────────────────────────┘
                     ⬇ Named Pipe / Process Monitor
┌─────────────────────────────────────────────────┐
│         Backend Service (Node.js)                │
│  WebSocket Server · REST API · Data Processing   │
│  Simulation Generator · File Upload & Playback   │
└─────────────────────────────────────────────────┘
                     ⬇ WebSocket Broadcast
┌─────────────────────────────────────────────────┐
│         Frontend Display (Vue 3)                 │
│  Real-time data · ECharts rendering              │
│  Statistics computation · Alert notifications     │
└─────────────────────────────────────────────────┘
                     ⬇ Electron Shell
┌─────────────────────────────────────────────────┐
│         Desktop Packaging (Electron 33)          │
│  Single executable · Cross-platform support      │
└─────────────────────────────────────────────────┘
```

### Core Tech Stack

| Component | Version | Purpose |
|-----------|---------|---------|
| **C++ (C++20)** | MSVC | Sampling engine core, Windows PDH / PDH_GPU |
| **Vue 3** | - | Frontend framework, Composition API |
| **ECharts 5** | - | Data visualization engine |
| **Node.js** | - | Backend service runtime |
| **Electron** | 33 | Desktop application packaging |
| **WebSocket (ws)** | - | Real-time bidirectional communication |

### Data Flow

```
Game Process → PDH Sampling → ProcessProfiler → Named Pipe/Process Monitor
    → Node.js Backend → WebSocket → Vue Frontend → ECharts Rendering
```

---

## 日本語

### 4層アーキテクチャ

プロジェクトは **C++コアエンジン + フロントエンド/バックエンド分離 + デスクトップパッケージング** の4層アーキテクチャを採用：

```
┌─────────────────────────────────────────────────┐
│         C++サンプリングエンジン (ProfilerCore)    │
│  ProcessProfiler · FrameTimeAnalyzer             │
│  MemoryAnalyzer · GPUProfiler · AlertManager     │
│  Windows PDHベース、ゼロインジェクションサンプリング│
└─────────────────────────────────────────────────┘
                     ⬇ 名前付きパイプ / プロセスモニタ
┌─────────────────────────────────────────────────┐
│         バックエンドサービス (Node.js)             │
│  WebSocketサーバー · REST API · データ処理        │
│  シミュレーション生成 · ファイルアップロード再生   │
└─────────────────────────────────────────────────┘
                     ⬇ WebSocketブロードキャスト
┌─────────────────────────────────────────────────┐
│         フロントエンド表示 (Vue 3)                │
│  リアルタイムデータ · EChartsレンダリング          │
│  統計計算 · アラート通知                          │
└─────────────────────────────────────────────────┘
                     ⬇ Electronシェル
┌─────────────────────────────────────────────────┐
│         デスクトップパッケージング (Electron 33)   │
│  単一実行ファイル · クロスプラットフォーム対応     │
└─────────────────────────────────────────────────┘
```

### コア技術スタック

| コンポーネント | バージョン | 目的 |
|---------------|-----------|------|
| **C++ (C++20)** | MSVC | サンプリングエンジンコア、Windows PDH / PDH_GPU |
| **Vue 3** | - | フロントエンドフレームワーク、Composition API |
| **ECharts 5** | - | データ可視化エンジン |
| **Node.js** | - | バックエンドサービスランタイム |
| **Electron** | 33 | デスクトップアプリケーションパッケージング |
| **WebSocket (ws)** | - | リアルタイム双方向通信 |

### データフロー

```
ゲームプロセス → PDHサンプリング → ProcessProfiler → 名前付きパイプ/プロセスモニタ
    → Node.jsバックエンド → WebSocket → Vueフロントエンド → EChartsレンダリング
```
