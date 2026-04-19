# Getting Started

[中文](#中文) | [English](#english) | [日本語](#日本語)

---

## 中文

### 下载与安装

1. 前往 [Releases](https://github.com/zhangxuhan/game-performance-profiler/releases) 页面
2. 下载最新版本的 `.zip` 文件
3. 解压到任意目录
4. 双击 `Game Performance Profiler.exe` 运行

> **无需安装 Node.js 或其他依赖**，Electron 已打包所有运行时。

### 三种使用模式

#### 模式一：仿真数据演示

启动后默认进入仿真模式，内置模拟数据，适合首次体验和 UI 演示。

- 点击 **🎮 Start Simulation** 开启仿真
- FPS / 内存 / 函数耗时均为模拟数据
- 每 100ms 生成一帧数据（10Hz）

#### 模式二：Attach 进程

实时监控正在运行的游戏进程。

1. 点击 **🎯 Attach to Process**
2. 从进程列表中选择目标游戏
3. 右侧面板自动显示实时数据
4. 支持自动检测游戏进程（按内存占用排序）

> **注意**：FPS 通过 Windows PDH 计数器估算，精度有限。精确帧边界需要 DLL 注入方案（见 [Integration-Guide](./Integration-Guide)）。

#### 模式三：上传数据回放

分析已保存的性能数据。

1. 点击 **📤 Upload .prof File**
2. 选择 `.prof` / `.json` / `.jsonl` 文件
3. 使用播放控制：▶ 播放 / ⏸ 暂停 / ■ 停止
4. 支持变速回放（0.1x ~ 10x）

### 系统要求

| 项目 | 最低要求 |
|------|---------|
| 操作系统 | Windows 10 64-bit 及以上 |
| 内存 | 4 GB |
| 磁盘空间 | 200 MB |
| 网络 | 本地（无需联网） |

---

## English

### Download & Install

1. Go to the [Releases](https://github.com/zhangxuhan/game-performance-profiler/releases) page
2. Download the latest `.zip` file
3. Extract to any directory
4. Double-click `Game Performance Profiler.exe` to run

> **No Node.js or other dependencies required** — Electron bundles all runtimes.

### Three Usage Modes

#### Mode 1: Simulation Demo

On startup, simulation mode runs by default with built-in fake data, ideal for first-time experience and UI demos.

- Click **🎮 Start Simulation** to begin
- FPS / memory / function profiling are all simulated
- One frame generated every 100ms (10Hz)

#### Mode 2: Attach to Process

Monitor a running game process in real time.

1. Click **🎯 Attach to Process**
2. Select the target game from the process list
3. The right panel automatically shows real-time data
4. Auto-detects game processes (sorted by memory usage)

> **Note**: FPS is estimated via Windows PDH counters with limited accuracy. For precise frame boundaries, a DLL injection approach is needed (see [Integration-Guide](./Integration-Guide)).

#### Mode 3: Upload & Playback

Analyze saved performance data.

1. Click **📤 Upload .prof File**
2. Select a `.prof` / `.json` / `.jsonl` file
3. Use playback controls: ▶ Play / ⏸ Pause / ■ Stop
4. Variable speed playback (0.1x ~ 10x)

### System Requirements

| Item | Minimum |
|------|---------|
| OS | Windows 10 64-bit or later |
| RAM | 4 GB |
| Disk | 200 MB |
| Network | Local only (no internet required) |

---

## 日本語

### ダウンロードとインストール

1. [Releases](https://github.com/zhangxuhan/game-performance-profiler/releases) ページに移動
2. 最新版の `.zip` ファイルをダウンロード
3. 任意のディレクトリに解凍
4. `Game Performance Profiler.exe` をダブルクリックして実行

> **Node.jsやその他の依存関係のインストール不要** — Electronがすべてのランタイムをバンドルしています。

### 3つの使用モード

#### モード1：シミュレーションデモ

起動時、デフォルトでシミュレーションモードが動作します。内蔵の模擬データで初回体験やUIデモに最適。

- **🎮 Start Simulation** をクリックして開始
- FPS / メモリ / 関数プロファイリングはすべてシミュレーション
- 100msごとに1フレームデータを生成（10Hz）

#### モード2：プロセスにアタッチ

実行中のゲームプロセスをリアルタイムで監視。

1. **🎯 Attach to Process** をクリック
2. プロセスリストから対象ゲームを選択
3. 右パネルにリアルタイムデータが自動表示
4. ゲームプロセスを自動検出（メモリ使用量順）

> **注意**：FPSはWindows PDHカウンターにより推定されるため、精度に制限があります。正確なフレーム境界にはDLLインジェクションが必要です（[Integration-Guide](./Integration-Guide)参照）。

#### モード3：アップロードと再生

保存済みのパフォーマンスデータを分析。

1. **📤 Upload .prof File** をクリック
2. `.prof` / `.json` / `.jsonl` ファイルを選択
3. 再生コントロールを使用：▶ 再生 / ⏸ 一時停止 / ■ 停止
4. 可変速再生（0.1x ～ 10x）

### 動作要件

| 項目 | 最小要件 |
|------|---------|
| OS | Windows 10 64-bit以上 |
| メモリ | 4 GB |
| ディスク | 200 MB |
| ネットワーク | ローカルのみ（インターネット不要） |
