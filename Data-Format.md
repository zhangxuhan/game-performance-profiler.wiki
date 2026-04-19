# Data Format

[中文](#中文) | [English](#english) | [日本語](#日本語)

---

## 中文

### .prof 文件格式

`.prof` 文件采用 **JSON Lines** 格式（每行一条 JSON 记录），支持 `.prof` / `.json` / `.jsonl` 扩展名。

### 帧数据结构

```json
{
  "frame": 1,
  "fps": 60.0,
  "frameTime": 16.67,
  "memory": 52428800,
  "profiles": [
    { "name": "Update", "duration": 4200 },
    { "name": "Render", "duration": 3100 },
    { "name": "Physics", "duration": 1500 },
    { "name": "Audio", "duration": 800 },
    { "name": "AI", "duration": 600 },
    { "name": "Networking", "duration": 300 },
    { "name": "GC", "duration": 200 }
  ]
}
```

### 字段说明

| 字段 | 类型 | 单位 | 说明 |
|------|------|------|------|
| `frame` | int | - | 帧序号（递增） |
| `fps` | float | FPS | 瞬时帧率 |
| `frameTime` | float | ms | 帧时间 |
| `memory` | int | bytes | 内存使用量 |
| `profiles` | array | - | 函数耗时列表 |
| `profiles[].name` | string | - | 函数名 |
| `profiles[].duration` | float | µs | 函数耗时 |

### 文件示例

```json
{"frame":1,"fps":60.0,"frameTime":16.67,"memory":52428800,"profiles":[{"name":"Update","duration":4200},{"name":"Render","duration":3100}]}
{"frame":2,"fps":58.5,"frameTime":17.09,"memory":52510720,"profiles":[{"name":"Update","duration":4500},{"name":"Render","duration":3200}]}
{"frame":3,"fps":61.2,"frameTime":16.34,"memory":52480000,"profiles":[{"name":"Update","duration":4100},{"name":"Render","duration":3000}]}
```

### 上传与回放

1. 通过 `POST /api/upload` 上传文件（最大 50MB）
2. 后端解析 JSON Lines，跳过格式错误的行
3. 通过 `POST /api/playback/start` 开始回放
4. 回放速度可调（0.1x ~ 10x）
5. 支持暂停 / 恢复 / 跳转

---

## English

### .prof File Format

`.prof` files use **JSON Lines** format (one JSON record per line), supporting `.prof` / `.json` / `.jsonl` extensions.

### Frame Data Structure

```json
{
  "frame": 1,
  "fps": 60.0,
  "frameTime": 16.67,
  "memory": 52428800,
  "profiles": [
    { "name": "Update", "duration": 4200 },
    { "name": "Render", "duration": 3100 },
    { "name": "Physics", "duration": 1500 },
    { "name": "Audio", "duration": 800 },
    { "name": "AI", "duration": 600 },
    { "name": "Networking", "duration": 300 },
    { "name": "GC", "duration": 200 }
  ]
}
```

### Field Reference

| Field | Type | Unit | Description |
|-------|------|------|-------------|
| `frame` | int | - | Frame number (monotonically increasing) |
| `fps` | float | FPS | Instantaneous framerate |
| `frameTime` | float | ms | Frame time |
| `memory` | int | bytes | Memory usage |
| `profiles` | array | - | Function profiling list |
| `profiles[].name` | string | - | Function name |
| `profiles[].duration` | float | µs | Function duration |

### File Example

```json
{"frame":1,"fps":60.0,"frameTime":16.67,"memory":52428800,"profiles":[{"name":"Update","duration":4200},{"name":"Render","duration":3100}]}
{"frame":2,"fps":58.5,"frameTime":17.09,"memory":52510720,"profiles":[{"name":"Update","duration":4500},{"name":"Render","duration":3200}]}
{"frame":3,"fps":61.2,"frameTime":16.34,"memory":52480000,"profiles":[{"name":"Update","duration":4100},{"name":"Render","duration":3000}]}
```

### Upload & Playback

1. Upload via `POST /api/upload` (max 50MB)
2. Backend parses JSON Lines, skipping malformed lines
3. Start playback via `POST /api/playback/start`
4. Adjustable playback speed (0.1x ~ 10x)
5. Supports pause / resume / seek

---

## 日本語

### .profファイル形式

`.prof`ファイルは**JSON Lines**形式（1行に1JSONレコード）を採用、`.prof` / `.json` / `.jsonl`拡張子をサポート。

### フレームデータ構造

```json
{
  "frame": 1,
  "fps": 60.0,
  "frameTime": 16.67,
  "memory": 52428800,
  "profiles": [
    { "name": "Update", "duration": 4200 },
    { "name": "Render", "duration": 3100 },
    { "name": "Physics", "duration": 1500 },
    { "name": "Audio", "duration": 800 },
    { "name": "AI", "duration": 600 },
    { "name": "Networking", "duration": 300 },
    { "name": "GC", "duration": 200 }
  ]
}
```

### フィールド説明

| フィールド | 型 | 単位 | 説明 |
|-----------|-----|------|------|
| `frame` | int | - | フレーム番号（単調増加） |
| `fps` | float | FPS | 瞬時フレームレート |
| `frameTime` | float | ms | フレームタイム |
| `memory` | int | bytes | メモリ使用量 |
| `profiles` | array | - | 関数プロファイリングリスト |
| `profiles[].name` | string | - | 関数名 |
| `profiles[].duration` | float | µs | 関数所要時間 |

### ファイル例

```json
{"frame":1,"fps":60.0,"frameTime":16.67,"memory":52428800,"profiles":[{"name":"Update","duration":4200},{"name":"Render","duration":3100}]}
{"frame":2,"fps":58.5,"frameTime":17.09,"memory":52510720,"profiles":[{"name":"Update","duration":4500},{"name":"Render","duration":3200}]}
{"frame":3,"fps":61.2,"frameTime":16.34,"memory":52480000,"profiles":[{"name":"Update","duration":4100},{"name":"Render","duration":3000}]}
```

### アップロードと再生

1. `POST /api/upload`でアップロード（最大50MB）
2. バックエンドがJSON Linesを解析、不正行をスキップ
3. `POST /api/playback/start`で再生開始
4. 再生速度調整可能（0.1x ～ 10x）
5. 一時停止 / 再開 / シーク対応
