# Integration Guide

[中文](#中文) | [English](#english) | [日本語](#日本語)

---

## 中文

### 两种接入方式

| 方式 | 精度 | 复杂度 | 说明 |
|------|------|--------|------|
| **WebSocket 推送** | 中 | 低 | 游戏主动推送数据到 Profiler |
| **Attach 进程** | 低 | 零 | Profiler 通过 PDH 被动采样 |

### UE4/UE5 集成

```cpp
// GamePerformanceProfiler.h
#include "WebSocketsModule.h"
#include "IWebSocket.h"

class APerformanceProfiler : public AActor
{
private:
    TSharedPtr<IWebSocket> WebSocket;
    int32 FrameCount = 0;
    
public:
    void BeginPlay() override
    {
        WebSocket = FWebSocketsModule::Get().CreateWebSocket("ws://localhost:8081");
        WebSocket->Connect();
    }
    
    void Tick(float DeltaTime) override
    {
        FrameCount++;
        float FPS = 1.0f / DeltaTime;
        float FrameTime = DeltaTime * 1000.0f;
        SIZE_T MemoryBytes = FPlatformMemory::GetStats().UsedPhysical;
        
        FString Json = FString::Printf(
            TEXT("{\"type\":\"frame\",\"data\":{"
                 "\"frame\":%d,"
                 "\"fps\":%.2f,"
                 "\"frameTime\":%.2f,"
                 "\"memory\":%llu}}"),
            FrameCount, FPS, FrameTime, (uint64)MemoryBytes
        );
        
        if (WebSocket->IsConnected()) {
            WebSocket->Send(Json);
        }
    }
};
```

**步骤**：
1. 在 `.Build.cs` 中添加 `WebSockets` 模块依赖
2. 在 `DefaultEngine.ini` 中添加 WebSocket 插件
3. 将 `APerformanceProfiler` Actor 放入场景

### Unity 集成

```csharp
using UnityEngine;
using WebSocketSharp;

public class PerformanceProfiler : MonoBehaviour
{
    private WebSocket ws;
    private int frameCount = 0;
    
    void Start()
    {
        ws = new WebSocket("ws://localhost:8081");
        ws.Connect();
    }
    
    void Update()
    {
        frameCount++;
        float fps = 1.0f / Time.deltaTime;
        float frameTime = Time.deltaTime * 1000.0f;
        long memoryBytes = System.GC.GetTotalMemory(false);
        
        string json = JsonUtility.ToJson(new {
            type = "frame",
            data = new {
                frame = frameCount,
                fps = fps,
                frameTime = frameTime,
                memory = memoryBytes
            }
        });
        
        if (ws.ReadyState == WebSocketState.Open) {
            ws.Send(json);
        }
    }
}
```

**步骤**：
1. 通过 NuGet 安装 `WebSocketSharp` 包
2. 将脚本挂载到任意 GameObject
3. 运行游戏前先启动 Profiler

### Named Pipe 接入（C++ 原生）

适用于 C++ 游戏引擎，无需 WebSocket 库：

```cpp
// 连接到 Profiler 的 Named Pipe
HANDLE hPipe = CreateFileW(
    L"\\\\.\\pipe\\game-profiler",
    GENERIC_WRITE, 0, NULL, OPEN_EXISTING, 0, NULL);

// 每帧发送数据
std::string json = fmt::format(
    "{{\"frame\":{},\"fps\":{:.2f},\"frameTime\":{:.2f},\"memory\":{}}}",
    frameCount, fps, frameTime, memoryBytes);

DWORD written;
WriteFile(hPipe, json.c_str(), json.size(), &written, NULL);
```

### 精确帧边界（DLL 注入方案）

PDH 采样无法获取精确的 GPU 帧边界。如需精确帧时间：

1. **Present Hook**：Hook `IDXGISwapChain::Present` 或 `Present1`
2. **帧时间戳**：在 Present 调用前后记录时间戳
3. **数据推送**：通过 Named Pipe 发送到 Profiler

> 此方案需要 DLL 注入，安全性由游戏开发者自行评估。

---

## English

### Two Integration Methods

| Method | Accuracy | Complexity | Description |
|--------|----------|------------|-------------|
| **WebSocket Push** | Medium | Low | Game actively pushes data to Profiler |
| **Attach Process** | Low | Zero | Profiler passively samples via PDH |

### UE4/UE5 Integration

```cpp
// GamePerformanceProfiler.h
#include "WebSocketsModule.h"
#include "IWebSocket.h"

class APerformanceProfiler : public AActor
{
private:
    TSharedPtr<IWebSocket> WebSocket;
    int32 FrameCount = 0;
    
public:
    void BeginPlay() override
    {
        WebSocket = FWebSocketsModule::Get().CreateWebSocket("ws://localhost:8081");
        WebSocket->Connect();
    }
    
    void Tick(float DeltaTime) override
    {
        FrameCount++;
        float FPS = 1.0f / DeltaTime;
        float FrameTime = DeltaTime * 1000.0f;
        SIZE_T MemoryBytes = FPlatformMemory::GetStats().UsedPhysical;
        
        FString Json = FString::Printf(
            TEXT("{\"type\":\"frame\",\"data\":{"
                 "\"frame\":%d,"
                 "\"fps\":%.2f,"
                 "\"frameTime\":%.2f,"
                 "\"memory\":%llu}}"),
            FrameCount, FPS, FrameTime, (uint64)MemoryBytes
        );
        
        if (WebSocket->IsConnected()) {
            WebSocket->Send(Json);
        }
    }
};
```

**Steps**:
1. Add `WebSockets` module dependency in `.Build.cs`
2. Add WebSocket plugin in `DefaultEngine.ini`
3. Place `APerformanceProfiler` Actor in your scene

### Unity Integration

```csharp
using UnityEngine;
using WebSocketSharp;

public class PerformanceProfiler : MonoBehaviour
{
    private WebSocket ws;
    private int frameCount = 0;
    
    void Start()
    {
        ws = new WebSocket("ws://localhost:8081");
        ws.Connect();
    }
    
    void Update()
    {
        frameCount++;
        float fps = 1.0f / Time.deltaTime;
        float frameTime = Time.deltaTime * 1000.0f;
        long memoryBytes = System.GC.GetTotalMemory(false);
        
        string json = JsonUtility.ToJson(new {
            type = "frame",
            data = new {
                frame = frameCount,
                fps = fps,
                frameTime = frameTime,
                memory = memoryBytes
            }
        });
        
        if (ws.ReadyState == WebSocketState.Open) {
            ws.Send(json);
        }
    }
}
```

**Steps**:
1. Install `WebSocketSharp` package via NuGet
2. Attach script to any GameObject
3. Start Profiler before running the game

### Named Pipe Integration (Native C++)

For C++ game engines without WebSocket dependency:

```cpp
// Connect to Profiler's Named Pipe
HANDLE hPipe = CreateFileW(
    L"\\\\.\\pipe\\game-profiler",
    GENERIC_WRITE, 0, NULL, OPEN_EXISTING, 0, NULL);

// Send data per frame
std::string json = fmt::format(
    "{{\"frame\":{},\"fps\":{:.2f},\"frameTime\":{:.2f},\"memory\":{}}}",
    frameCount, fps, frameTime, memoryBytes);

DWORD written;
WriteFile(hPipe, json.c_str(), json.size(), &written, NULL);
```

### Precise Frame Boundaries (DLL Injection)

PDH sampling cannot capture precise GPU frame boundaries. For accurate frame times:

1. **Present Hook**: Hook `IDXGISwapChain::Present` or `Present1`
2. **Frame Timestamps**: Record timestamps before and after Present calls
3. **Data Push**: Send to Profiler via Named Pipe

> This approach requires DLL injection; security assessment is the game developer's responsibility.

---

## 日本語

### 2つの統合方法

| 方法 | 精度 | 複雑さ | 説明 |
|------|------|--------|------|
| **WebSocketプッシュ** | 中 | 低 | ゲームがProfilerにデータを能動的にプッシュ |
| **プロセスアタッチ** | 低 | ゼロ | ProfilerがPDH経由で受動的にサンプリング |

### UE4/UE5統合

```cpp
// GamePerformanceProfiler.h
#include "WebSocketsModule.h"
#include "IWebSocket.h"

class APerformanceProfiler : public AActor
{
private:
    TSharedPtr<IWebSocket> WebSocket;
    int32 FrameCount = 0;
    
public:
    void BeginPlay() override
    {
        WebSocket = FWebSocketsModule::Get().CreateWebSocket("ws://localhost:8081");
        WebSocket->Connect();
    }
    
    void Tick(float DeltaTime) override
    {
        FrameCount++;
        float FPS = 1.0f / DeltaTime;
        float FrameTime = DeltaTime * 1000.0f;
        SIZE_T MemoryBytes = FPlatformMemory::GetStats().UsedPhysical;
        
        FString Json = FString::Printf(
            TEXT("{\"type\":\"frame\",\"data\":{"
                 "\"frame\":%d,"
                 "\"fps\":%.2f,"
                 "\"frameTime\":%.2f,"
                 "\"memory\":%llu}}"),
            FrameCount, FPS, FrameTime, (uint64)MemoryBytes
        );
        
        if (WebSocket->IsConnected()) {
            WebSocket->Send(Json);
        }
    }
};
```

**手順**：
1. `.Build.cs`で`WebSockets`モジュール依存を追加
2. `DefaultEngine.ini`でWebSocketプラグインを追加
3. `APerformanceProfiler`アクタをシーンに配置

### Unity統合

```csharp
using UnityEngine;
using WebSocketSharp;

public class PerformanceProfiler : MonoBehaviour
{
    private WebSocket ws;
    private int frameCount = 0;
    
    void Start()
    {
        ws = new WebSocket("ws://localhost:8081");
        ws.Connect();
    }
    
    void Update()
    {
        frameCount++;
        float fps = 1.0f / Time.deltaTime;
        float frameTime = Time.deltaTime * 1000.0f;
        long memoryBytes = System.GC.GetTotalMemory(false);
        
        string json = JsonUtility.ToJson(new {
            type = "frame",
            data = new {
                frame = frameCount,
                fps = fps,
                frameTime = frameTime,
                memory = memoryBytes
            }
        });
        
        if (ws.ReadyState == WebSocketState.Open) {
            ws.Send(json);
        }
    }
}
```

**手順**：
1. NuGetで`WebSocketSharp`パッケージをインストール
2. スクリプトを任意のGameObjectにアタッチ
3. ゲーム実行前にProfilerを起動

### 名前付きパイプ統合（ネイティブC++）

WebSocket依存のないC++ゲームエンジン向け：

```cpp
// Profilerの名前付きパイプに接続
HANDLE hPipe = CreateFileW(
    L"\\\\.\\pipe\\game-profiler",
    GENERIC_WRITE, 0, NULL, OPEN_EXISTING, 0, NULL);

// フレームごとにデータ送信
std::string json = fmt::format(
    "{{\"frame\":{},\"fps\":{:.2f},\"frameTime\":{:.2f},\"memory\":{}}}",
    frameCount, fps, frameTime, memoryBytes);

DWORD written;
WriteFile(hPipe, json.c_str(), json.size(), &written, NULL);
```

### 正確なフレーム境界（DLLインジェクション）

PDHサンプリングでは正確なGPUフレーム境界を取得できません。正確なフレームタイムが必要な場合：

1. **Presentフック**：`IDXGISwapChain::Present`または`Present1`をフック
2. **フレームタイムスタンプ**：Present呼び出しの前後でタイムスタンプを記録
3. **データプッシュ**：名前付きパイプでProfilerに送信

> このアプローチにはDLLインジェクションが必要です。セキュリティ評価はゲーム開発者の責任となります。
