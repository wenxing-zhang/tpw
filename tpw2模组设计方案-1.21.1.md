# tpw2 模组设计方案

| 项 | 值 |
|---|---|
| MOD 名称 | tpw2 |
| MODID | `tpw2` |
| 作者 | wenxing |
| 版本 | 1.1.0 |
| 目标平台 | Minecraft **1.21.1** / **NeoForge 21.1.200** |
| 包名 | `com.wenxing.tpw` |
| 许可证 | MIT |

---

## 1. 模组定位

提供轻量、全局共享的传送能力：坐标传送、玩家互传、回到先前位置、可管理的全局地标（Warp）。不添加方块/物品，纯服务端命令模组，客户端与服务端均需安装。

### 1.1 核心概念

| 概念 | 说明 |
|------|------|
| **地标（Warp）** | 全服共享的命名收藏点，含维度、坐标、朝向、创建者 |
| **先前位置（Back）** | 玩家最近一次成功传送前的位置，支持跨维度 |
| **冷却** | 传送类操作 1 秒冷却；管理类操作不计冷却 |

---

## 2. 命令规范

根命令：`/tpw`（仅玩家实体可执行，权限等级 0）

```
/tpw
├── <x> <y> <z>          坐标传送（当前维度，支持 ~ 相对坐标）
├── <玩家名>             传送到在线玩家（跨维度）
├── back                 回到先前位置（跨维度）
└── warp
    ├── <地标名称>       传送到地标（跨维度）
    ├── set <地标名称>   在当前位置设置/更新地标
    ├── del <地标名称>   删除自己的地标
    └── list             列出所有地标（最多显示 20 条）
```

### 2.1 行为细则

- **坐标传送**仅限当前维度；**玩家 / back / 地标**支持跨维度。
- **所有传送**均为直接传送，不做目标点安全检查，不修改世界。
- 传送成功后：清零速度、清空摔落距离，避免带伤落地或摔死。
- 无参执行 `/tpw` 显示完整用法；`/tpw warp` 显示地标子命令用法。
- 地标名称支持完整 Unicode（含中文），`greedyString` 解析，无需引号。
- 地标名称不能与保留字 `set` / `del` / `list` 同名（忽略大小写）。
- 地标名称长度上限 **32** 个 Unicode 码点。
- **查找、覆盖、删除**均忽略大小写（`TreeMap` + `CASE_INSENSITIVE_ORDER`）；首次写入时的大小写作为展示名保留。
- 创建/覆盖/删除仅允许创建者本人；无 OP 强改通道（按设计）。

### 2.2 Tab 补全

- 补全覆盖：在线玩家名、已有地标名、子命令关键字。
- 匹配规则：前缀匹配、忽略大小写。
- 中文前缀同样生效。
- 补全结果上限 **20** 条，避免刷屏。

---

## 3. 固定参数（硬编码，不开放配置）

| 参数 | 值 | 说明 |
|------|-----|------|
| `GLOBAL_WARP_LIMIT` | 1000 | 全服地标总量上限 |
| `TELEPORT_COOLDOWN_SECONDS` | 1 | 传送类冷却（秒） |
| `MAX_WARP_NAME_LENGTH` | 32 | 地标名最大码点数 |
| `LIST_DISPLAY_LIMIT` | 20 | `list` 单次最多展示条数 |
| `SUGGESTION_LIMIT` | 20 | Tab 补全最多建议条数 |

---

## 4. 权限模型

- 命令树 `requires`：执行者必须是 `ServerPlayer`。
- 不检查 OP / 权限节点（等价权限等级 0）。
- 地标写权限：仅创建者 UUID 可 `set` 覆盖或 `del` 删除自己的地标。
- 控制台 / 命令方块无法使用（无实体时命令不可见）。

---

## 5. 技术架构

### 5.1 类结构

```
com.wenxing.tpw
├── TpwMod                 @Mod 入口，MODID 常量
├── TpwCommandRegistrar    事件订阅：注册命令 / 玩家退出 / 服务器停止
├── TPWCommands            命令树、解析、传送执行、补全
├── WarpManager            SavedData：地标 + 先前位置持久化
└── Cooldowns              内存冷却表（按玩家 UUID）
```

### 5.2 数据流

```mermaid
flowchart TD
    A[玩家执行 /tpw ...] --> B{命令类型}
    B -->|传送类| C{冷却检查}
    C -->|冷却中| D[提示剩余秒数]
    C -->|可传送| E[写入 BackPoint]
    E --> F[teleportTo 目标]
    F --> G[清速度 / 摔落距离]
    G --> H[标记冷却]
    H --> I[发送成功消息]
    B -->|set/del/list| J[直接读写 WarpManager]
    J --> K[setDirty 落盘]
```

### 5.3 持久化

- 载体：`WarpManager extends SavedData`，挂载于主世界 `DimensionDataStorage`。
- 文件：`<world>/data/tpw_data.dat`。
- 内容：
  - `Warps[]`：Name / Owner UUID / Dimension / XYZ / YRot / XRot
  - `BackPoints[]`：Player UUID / Dimension / XYZ / YRot / XRot
- 加载容错：维度 ID 非法、缺 Owner/Player UUID 的条目直接跳过。
- 冷却表仅存内存，服务器停止或玩家退出时清理，不落盘。

### 5.4 关键 API（1.21.1 NeoForge）

| 用途 | API |
|------|-----|
| 命令注册 | `RegisterCommandsEvent` |
| 传送 | `ServerPlayer.teleportTo(ServerLevel, x, y, z, Set.of(), yaw, pitch)` |
| 速度/摔落 | `setDeltaMovement(Vec3.ZERO)` / `resetFallDistance()` |
| 存档 | `SavedData.Factory` + `computeIfAbsent` |
| 玩家退出 | `PlayerEvent.PlayerLoggedOutEvent` |
| 冷却时钟 | `Util.getMillis()` |

---

## 6. 模块职责说明

### 6.1 TPWCommands

- 构建 Brigadier 命令树；字面量优先于参数，保证 `back` / `warp` 不被玩家名分支抢占。
- 统一 `teleport()` 入口：冷却 → 记 Back → 传送 → 清状态 → 记冷却 → 反馈。
- 管理命令不走 `teleport()`，不产生冷却与 Back 写入。

### 6.2 WarpManager

- 地标键使用大小写不敏感 `TreeMap`，查询/覆盖/删除体验一致。
- `warps()` 对外返回 `unmodifiableMap` 防止外部误改绕过 `setDirty`。
- `findWarpKey()` 返回首次写入时的展示名，保证消息中的大小写稳定。

### 6.3 Cooldowns

- `HashMap<UUID, Long>`，键为玩家 UUID。
- `mark` / `remainingSeconds` / `remove` / `clear`。
- 玩家退出时 `remove`，避免长期运行服务器内存缓慢增长。

---

## 7. 资源与本地化

| 文件 | 用途 |
|------|------|
| `assets/tpw2/lang/zh_cn.json` | 简体中文 |
| `assets/tpw2/lang/en_us.json` | 英文 |

消息键前缀统一为 `commands.tpw.*`，覆盖用法、冷却、back、warp 管理与列表截断提示。

---

## 8. 构建与运行

```bash
# 编译
./gradlew compileJava

# 打包
./gradlew build
# 产物：build/libs/tpw2-NeoForge-1.21.1-1.1.0.jar

# 客户端试跑
./gradlew runClient
```

环境：Java 21，NeoForge 21.1.200，Parchment 2024.11.17。
