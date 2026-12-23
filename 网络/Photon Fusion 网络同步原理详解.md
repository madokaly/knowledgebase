# Photon Fusion 网络同步原理详解

Photon Fusion 是 Photon 推出的实时多人游戏网络框架，主要应用于 Unity 游戏开发，适合多人动作游戏、射击游戏、赛车游戏、开放世界联机游戏等。

如果你已经了解了**帧同步、状态同步、客户端预测、服务器矫正、插值和外推**，那么理解 Fusion 会容易很多。

本文以 **Photon Fusion 2 的 Host Mode（主机模式）和 Server Mode（专用服务器模式）**为主，结合多人动作游戏和射击游戏，深入讲解它的底层同步原理、运行流程、战斗判定及工程实现。

---

# 一、Photon Fusion 的核心原理

Photon Fusion 在客户端-服务器模式下，采用的是一种基于固定逻辑帧的、具有客户端预测和回滚重演能力的**服务器权威状态同步架构**。

可以将其核心技术拆解为以下几个部分。

| 核心技术 | 中文名称 | 主要作用 |
|---|---|---|
| Tick | 网络逻辑帧 | 统一游戏逻辑的时间基准 |
| State Authority | 状态权威 | 决定游戏状态的最终结果 |
| Input Authority | 输入权威 | 决定谁提供操作输入 |
| Snapshot | 状态快照 | 保存某个 Tick 的游戏状态 |
| Input Buffer | 输入缓冲区 | 保存历史输入，支持重演 |
| Client-side Prediction | 客户端预测 | 降低本地操作延迟 |
| Reconciliation | 状态协调、预测纠正 | 使用服务器状态校正客户端 |
| Rollback | 回滚 | 恢复到过去的游戏状态 |
| Resimulation | 重新模拟、重演 | 重新执行历史输入 |
| Interpolation | 插值 | 平滑远端角色的表现 |
| Extrapolation | 外推 | 根据已知状态推测未来位置 |
| Lag Compensation | 延迟补偿 | 根据历史状态进行命中判定 |
| Delta Compression | 增量压缩 | 减少网络传输的数据量 |
| Interest Management | 兴趣管理 | 减少无关对象的同步 |

其中最重要的是下面五项。

**服务器权威 + 客户端预测 + 状态快照 + 回滚重演 + 远端插值。**

Fusion 官方的网络模拟机制围绕固定 Tick、状态快照、输入预测和重新模拟构建。[Network Simulation Loop & Ticks](https://doc.photonengine.com/fusion/v2/concepts-and-patterns/network-simulation-loop?utm_source=chatgpt.com)

---

# 二、Photon Fusion 的三种网络架构

Fusion 支持三种主要的多人联网架构，不同架构的同步原理存在较大区别。

## 2.1 Dedicated Server Mode（专用服务器模式）

```mermaid
flowchart TD
    S["Dedicated Server<br/>专用服务器<br/>负责权威游戏逻辑"]
    A["客户端 A"]
    B["客户端 B"]
    C["客户端 C"]

    A -->|操作输入| S
    B -->|操作输入| S
    C -->|操作输入| S

    S -->|权威状态快照| A
    S -->|权威状态快照| B
    S -->|权威状态快照| C
```

服务器独立运行一份游戏逻辑。

例如多人动作游戏中，服务器负责以下内容。

- 角色移动计算。
- 技能释放合法性验证。
- 怪物 AI。
- 攻击碰撞检测。
- 伤害计算。
- Buff 和 Debuff 管理。
- 死亡和复活。
- 物品掉落。
- 游戏胜负判定。

客户端负责以下内容。

- 采集玩家输入。
- 本地移动预测。
- 技能表现预测。
- 动画、特效、音效。
- 接收服务器状态。
- 预测纠正。
- 远端角色平滑显示。

### 优点

- 服务器权威性强。
- 方便统一战斗判定。
- 方便进行反作弊验证。
- 玩家退出不会直接导致服务器消失。
- 适合复杂的多人游戏。

### 缺点

- 需要额外的服务器部署成本。
- 服务器需要承担完整的游戏逻辑计算。
- 对服务器性能优化要求较高。

需要注意，Fusion 的 Dedicated Server 通常运行无图形界面的 Unity 游戏构建。Photon Cloud 提供联网相关服务，专用游戏服务器的运行环境需要开发者另行部署。[Server, Host & Shared Mode](https://doc.photonengine.com/fusion/v2/manual/network-topologies?utm_source=chatgpt.com)

---

## 2.2 Host Mode（主机模式）

由某一个玩家同时担任服务器和客户端。

```mermaid
flowchart TD
    H["玩家 A 的设备"]
    S["服务器逻辑<br/>权威状态与战斗计算"]
    A["本地客户端<br/>输入与画面表现"]
    B["玩家 B"]
    C["玩家 C"]

    H --> S
    H --> A
    A <-->|本地交互| S
    B <-->|输入与状态| S
    C <-->|输入与状态| S
```

例如四人联机打 Boss。

- 玩家 A 创建房间，成为 Host。
- 玩家 B、C、D 加入房间。
- 玩家 A 的设备负责运行 Boss AI。
- 玩家 A 的设备负责计算所有玩家的伤害。
- 其他玩家发送输入给玩家 A。
- 玩家 A 将最终状态同步给其他玩家。

### 优点

- 节省专用服务器成本。
- 适合小规模合作游戏。
- 和 Dedicated Server 使用类似的编程逻辑。
- 支持客户端预测、回滚、延迟补偿。

### 缺点

- Host 玩家具有网络延迟优势。
- Host 玩家可以篡改服务器逻辑。
- Host 性能和网络质量影响所有玩家。
- Host 退出需要处理 Host Migration（主机迁移）。

---

## 2.3 Shared Mode（共享权威模式）

不同玩家分别管理不同网络对象的状态。

```mermaid
flowchart TD
    P["Photon Cloud<br/>房间状态管理与数据转发"]
    A["玩家 A<br/>拥有角色 A 的状态权威"]
    B["玩家 B<br/>拥有角色 B 的状态权威"]
    C["玩家 C<br/>拥有角色 C 的状态权威"]

    A <-->|对象状态| P
    B <-->|对象状态| P
    C <-->|对象状态| P
```

假设玩家 A 控制角色 A。

- 玩家 A 自己计算角色 A 的移动。
- 玩家 A 更新角色 A 的网络属性。
- Photon 将状态同步给其他玩家。
- 其他玩家插值显示角色 A。

Shared Mode 中，网络对象的状态权威可以在满足条件时进行转移。

例如，玩家拿起地上的箱子，可以申请获得箱子的状态权威。

```csharp
// 请求获取当前网络对象的状态权威
Object.RequestStateAuthority();

// 释放当前网络对象的状态权威
Object.ReleaseStateAuthority();
```

Shared Mode 不采用前面两种模式的服务器输入预测和纠正流程，也不提供相同的内置服务器历史命中回溯机制。[NetworkObject - Syncing Unity GameObjects](https://doc.photonengine.com/fusion/v2/manual/network-object?utm_source=chatgpt.com)

---

## 2.4 三种架构对比

| 对比项 | Dedicated Server | Host | Shared |
|---|---|---|---|
| 状态权威 | 独立服务器 | 房主 | 分布在各个客户端 |
| 游戏服务器成本 | 高 | 较低 | 较低 |
| 客户端预测与权威纠正 | 支持 | 支持 | 不采用相同机制 |
| 内置服务器延迟补偿 | 支持 | 支持 | 不支持 |
| 防作弊能力 | 强 | 依赖房主可信度 | 较弱 |
| 房主退出影响 | 无 | 需要处理迁移 | 需要处理对象权威转移 |
| 竞技射击游戏 | 推荐 | 可用于休闲玩法 | 需谨慎 |
| 多人合作打怪 | 推荐 | 推荐 | 视玩法而定 |
| 社交休闲游戏 | 可以 | 可以 | 推荐 |

对于类似鸣潮的多人组队战斗玩法，如果需要严格统一伤害、怪物行为和奖励结算，我会优先考虑 Dedicated Server 架构。

---

# 三、Photon Fusion 的核心组件

在讲同步流程之前，需要先理解几个核心类。

## 3.1 NetworkRunner（网络运行器）

`NetworkRunner` 是 Fusion 网络运行的核心管理对象。

可以理解为整个网络会话的管理中心。

主要负责以下功能。

- 创建和加入房间。
- 维护网络连接。
- 管理玩家。
- 驱动网络 Tick。
- 采集和分发输入。
- 管理网络对象。
- 管理状态快照。
- 驱动预测和重新模拟。
- 提供延迟补偿查询。

常用 API 如下。

| API | 作用 |
|---|---|
| `Runner.StartGame()` | 开始网络游戏 |
| `Runner.Shutdown()` | 关闭网络会话 |
| `Runner.Spawn()` | 生成网络对象 |
| `Runner.Despawn()` | 销毁网络对象 |
| `Runner.Tick` | 当前模拟的逻辑帧 |
| `Runner.DeltaTime` | 每个逻辑帧的固定时间 |
| `Runner.LocalPlayer` | 当前本地玩家 |
| `Runner.IsServer` | 是否为服务器 |
| `Runner.IsClient` | 是否为客户端 |
| `Runner.IsForward` | 当前是否处于向前模拟阶段 |
| `Runner.IsResimulation` | 当前是否处于重新模拟阶段 |
| `Runner.LagCompensation` | 延迟补偿查询接口 |

---

## 3.2 NetworkObject（网络对象）

一个普通 Unity GameObject 添加 `NetworkObject` 后，便具备了参与 Fusion 网络复制的基础。

例如玩家角色。

```mermaid
flowchart TD
    A["Player"]
    A --> B["NetworkObject<br/>网络标识与权威"]
    A --> C["NetworkTransform<br/>位置旋转同步"]
    A --> D["PlayerMovement<br/>移动逻辑"]
    A --> E["PlayerCombat<br/>战斗逻辑"]
    A --> F["PlayerHealth<br/>生命值"]
    A --> G["Animator<br/>动画表现"]
```

NetworkObject 主要维护以下信息。

- NetworkId（网络对象唯一标识）。
- StateAuthority（状态权威）。
- InputAuthority（输入权威）。
- 网络行为组件。
- 网络状态数据。
- 对象的网络生命周期。

### 为什么需要 NetworkId？

假设服务器生成了一个怪物。

| 设备 | Unity 本地实例 | NetworkId |
|---|---|---|
| 服务器 | Monster_001 | 1001 |
| 客户端 A | Monster_052 | 1001 |
| 客户端 B | Monster_083 | 1001 |

虽然它们在不同设备上的 Unity 对象实例不同，但可以通过相同的网络标识确认它们代表同一个怪物。

---

## 3.3 NetworkBehaviour（网络行为组件）

类似 Unity 中的 `MonoBehaviour`，Fusion 的网络逻辑通常编写在 `NetworkBehaviour` 中。

```csharp
using Fusion;
using UnityEngine;

public class Player : NetworkBehaviour
{
    // 网络同步属性
    [Networked]
    public int HP { get; set; }

    // 网络对象生成并完成初始化
    public override void Spawned()
    {
        if (HasStateAuthority)
        {
            HP = 100;
        }
    }

    // 网络逻辑帧
    public override void FixedUpdateNetwork()
    {
        // 移动
        // 技能
        // 状态机
        // 战斗逻辑
    }

    // 渲染阶段
    public override void Render()
    {
        // 动画表现
        // UI 更新
        // 特效表现
    }
}
```

其中最重要的是三个生命周期函数。

| 方法 | 执行时机 | 主要用途 |
|---|---|---|
| `Spawned()` | 网络对象完成生成时 | 初始化网络对象 |
| `FixedUpdateNetwork()` | 网络逻辑 Tick | 游戏逻辑、预测、重演 |
| `Render()` | 当前帧模拟完成后 | 画面显示、动画、UI |

Fusion 会在参与模拟的对象完成逻辑更新后捕获对应 Tick 的状态快照。[NetworkBehaviour & \[Networked\] Properties](https://doc.photonengine.com/fusion/v2/manual/network-behaviour?utm_source=chatgpt.com)

---

# 四、State Authority 和 Input Authority

**这是理解 Fusion 最重要的概念之一，也是面试非常容易追问的地方。**

## 4.1 State Authority（状态权威）

表示谁拥有一个网络对象最终状态的决定权。

```csharp
if (HasStateAuthority)
{
    HP -= 10;
}
```

在 Dedicated Server 和 Host 模式下，服务器拥有所有网络对象的状态权威。

客户端即使修改了自己的网络属性，这些修改也可能在下一次接收服务器状态时被覆盖。

例如客户端自行修改血量。

```csharp
HP = 999999;
```

服务器权威血量依然为 100。

当权威状态再次同步到客户端时，本地错误状态会被恢复。

但服务器仍然需要验证输入、技能请求和 RPC 参数，状态权威本身无法自动解决所有作弊问题。

---

## 4.2 Input Authority（输入权威）

表示哪一个玩家负责提供该网络对象使用的输入。

例如玩家 A 操作自己的角色。

- 玩家 A 提供移动方向。
- 玩家 A 提供攻击输入。
- 玩家 A 提供闪避输入。
- 玩家 A 提供跳跃输入。

服务器使用这些输入计算权威结果。

```csharp
if (HasInputAuthority)
{
    // 当前角色由本地玩家控制
    // 可以启用本地相机、输入、操作 UI
}
```

---

## 4.3 Proxy（代理对象）

对于某个客户端，如果一个网络对象既没有本地输入权威，也没有本地状态权威，通常称为 Proxy。

假设存在玩家 A 和玩家 B。

| 网络对象 | 所在设备 | State Authority | Input Authority | 身份 |
|---|---|---|---|---|
| 玩家 A | 服务器 | 有 | 无 | 权威模拟对象 |
| 玩家 A | 客户端 A | 无 | 有 | 本地预测对象 |
| 玩家 A | 客户端 B | 无 | 无 | Proxy |
| 玩家 B | 服务器 | 有 | 无 | 权威模拟对象 |
| 玩家 B | 客户端 A | 无 | 无 | Proxy |
| 玩家 B | 客户端 B | 无 | 有 | 本地预测对象 |
| Boss | 服务器 | 有 | 通常无 | 服务器 AI |
| Boss | 客户端 A | 无 | 无 | Proxy |

以上按独立服务器模式举例。Host 自己控制的角色可以同时拥有状态权威和输入权威。

### 一个非常常见的错误

```csharp
public override void FixedUpdateNetwork()
{
    if (!HasStateAuthority)
        return;

    Move();
}
```

这样写会导致移动只在服务器执行，本地玩家失去这部分移动预测能力。

如果希望本地玩家也能预测移动，通常写成以下形式。

```csharp
public override void FixedUpdateNetwork()
{
    if (GetInput(out PlayerInputData input))
    {
        Move(input.MoveDirection);
    }
}
```

`GetInput()` 可以让服务器和输入权威客户端获取对应逻辑帧的输入，普通 Proxy 无法获取其他玩家的这些输入。[Player Input - OnInput & INetworkInput](https://doc.photonengine.com/fusion/v2/manual/input/player-input?utm_source=chatgpt.com)

---

# 五、Tick 网络逻辑帧原理

## 5.1 什么是 Tick？

Tick 是 Fusion 中推进游戏模拟的基本时间单位。

假设设置为 60 Tick/s。

那么每个 Tick 的时间为：

\[
\Delta t=\frac{1}{60}\approx16.67ms
\]

| Tick Rate | 每个 Tick 的时间 |
|---|---:|
| 20 Hz | 50 ms |
| 30 Hz | 33.33 ms |
| 60 Hz | 16.67 ms |
| 120 Hz | 8.33 ms |

例如角色速度为 6 m/s。

每个 Tick 移动距离为：

\[
6\times\frac{1}{60}=0.1m
\]

| Tick | 角色位置 |
|---|---:|
| 100 | 10.0 m |
| 101 | 10.1 m |
| 102 | 10.2 m |
| 103 | 10.3 m |
| 104 | 10.4 m |

对应代码如下。

```csharp
public override void FixedUpdateNetwork()
{
    if (GetInput(out PlayerInputData input))
    {
        Vector3 direction = new Vector3(
            input.MoveDirection.x,
            0,
            input.MoveDirection.y
        );

        // 限制最大移动输入长度
        direction = Vector3.ClampMagnitude(direction, 1f);

        // 使用网络固定时间步长
        transform.position +=
            direction * 6f * Runner.DeltaTime;
    }
}
```

这里假设对象挂载了适当配置的 `NetworkTransform`，并且暂时忽略碰撞。

实际动作游戏通常会通过角色控制器或自定义移动组件完成移动和碰撞处理。

---

## 5.2 Tick、FPS 和 Send Rate 的区别

这是三个独立的概念。

| 名称 | 中文 | 作用 |
|---|---|---|
| Tick Rate | 网络模拟频率 | 每秒执行多少次游戏逻辑 |
| FPS | 渲染帧率 | 每秒显示多少帧画面 |
| Send Rate | 网络发送频率 | 每秒发送多少次网络数据 |

例如一个游戏配置为：

- 模拟频率 60 Hz。
- 渲染频率 120 FPS。
- 服务器发送频率 30 Hz。

| 时间 | 逻辑 Tick | 渲染 | 服务器发送 |
|---|---|---|---|
| 0 ms | Tick 100 | 第 1 帧 | 发送 |
| 8.33 ms | — | 第 2 帧 | — |
| 16.67 ms | Tick 101 | 第 3 帧 | — |
| 25 ms | — | 第 4 帧 | — |
| 33.33 ms | Tick 102 | 第 5 帧 | 发送 |
| 41.67 ms | — | 第 6 帧 | — |
| 50 ms | Tick 103 | 第 7 帧 | — |

因此：

- 一个渲染帧可能没有执行网络模拟。
- 一个渲染帧可能执行多次网络模拟。
- 一个网络逻辑帧不一定发送网络数据。
- 收到权威状态后，一个渲染帧还可能执行多次历史重演。

Fusion 的 Tick Rate 和客户端、服务器发送频率都可以通过相关网络配置进行控制，具体限制与版本和运行模式有关。[Network Project Config Asset](https://doc.photonengine.com/fusion/v2/manual/network-project-config?utm_source=chatgpt.com)

---

## 5.3 Update、FixedUpdate 和 FixedUpdateNetwork 的区别

| 方法 | 驱动者 | 主要作用 | 是否参与 Fusion 重演 |
|---|---|---|---|
| `Update()` | Unity | 输入采集、普通逻辑 | 否 |
| `FixedUpdate()` | Unity | Unity 固定步长逻辑 | 否 |
| `FixedUpdateNetwork()` | Fusion | 网络游戏模拟 | 是，针对参与重演的对象 |
| `Render()` | Fusion | 网络状态的画面表现 | 否 |
| `LateUpdate()` | Unity | 相机跟随等 | 否 |

### 为什么不建议在 Update 中直接执行网络移动？

```csharp
void Update()
{
    transform.position +=
        moveDirection * speed * Time.deltaTime;
}
```

主要有以下问题。

- 不同客户端帧率不同。
- 每一帧使用的 DeltaTime 不同。
- 难以精确对应某个网络 Tick。
- Fusion 重演时不会按历史情况重新执行这些 Update。
- 服务器与客户端移动逻辑容易产生误差。

所以参与预测和纠正的核心逻辑，应放在 `FixedUpdateNetwork()` 或由它调用的模拟函数中。

---

# 六、Photon Fusion 完整网络同步流程

下面以玩家按下 W 键向前移动为例。

```mermaid
sequenceDiagram
    participant A as 客户端 A
    participant S as 服务器
    participant B as 客户端 B

    A->>A: 采集玩家输入
    A->>A: 保存 Tick 输入
    A->>A: 本地预测移动
    A->>S: 发送操作输入
    Note over A: 无需等待服务器即可移动

    S->>S: 验证输入
    S->>S: 执行权威移动计算
    S->>S: 生成状态快照

    S-->>A: 返回权威状态
    S-->>B: 同步玩家 A 的状态

    A->>A: 恢复权威状态
    A->>A: 重演后续输入
    A->>A: 平滑显示纠正结果

    B->>B: 缓存状态快照
    B->>B: 插值显示玩家 A
```

完整过程可以分为八步。

| 步骤 | 操作 |
|---|---|
| 1 | 客户端采集输入 |
| 2 | 客户端保存输入历史 |
| 3 | 客户端本地预测 |
| 4 | 客户端发送输入 |
| 5 | 服务器执行权威模拟 |
| 6 | 服务器同步状态快照 |
| 7 | 本地客户端纠正和重演 |
| 8 | 其他客户端插值显示 |

其中有一个非常重要的设计。

**同一个角色，在不同设备上可能使用完全不同的更新方式。**

| 设备 | 玩家 A 的更新方式 |
|---|---|
| 玩家 A 自己的客户端 | 预测 + 回滚重演 |
| 服务器 | 权威输入模拟 |
| 玩家 B 的客户端 | 快照插值 |
| 玩家 C 的客户端 | 快照插值 |

---

# 七、Input 输入同步机制

## 7.1 客户端发送什么数据？

在采用服务器权威移动的常规实现中，客户端主要上传玩家的操作意图。

例如：

```csharp
using Fusion;
using UnityEngine;

// 按键对应的位索引
public enum PlayerButton
{
    Jump = 0,
    Attack = 1,
    Dodge = 2,
    Skill = 3,
    Sprint = 4
}

// 网络输入结构体
public struct PlayerInputData : INetworkInput
{
    // 移动方向
    public Vector2 MoveDirection;

    // 视角方向
    public Vector2 LookDirection;

    // 所有按键状态
    public NetworkButtons Buttons;
}
```

假设玩家正在向前移动并释放攻击。

发送的逻辑数据可能如下。

| 字段 | 值 |
|---|---|
| 所属 Tick | 100 |
| MoveDirection | (0, 1) |
| LookDirection | (30, 0) |
| Attack | 按下 |
| Jump | 未按下 |
| Dodge | 未按下 |

其中输入和 Tick 的关联由 Fusion 管理。

服务器拿到输入后，根据自己的游戏规则计算移动和攻击。

这意味着客户端不能直接决定以下结果。

- 我移动到了哪个最终位置。
- 我是否穿过了墙体。
- 我的技能是否已经冷却完成。
- 我是否成功命中了敌人。
- 我造成了多少伤害。

---

## 7.2 OnInput 采集输入

Fusion 通过 `INetworkRunnerCallbacks.OnInput()` 收集网络输入。

```csharp
private PlayerInputData _input;

private void Update()
{
    // 采集移动方向
    _input.MoveDirection = new Vector2(
        Input.GetAxisRaw("Horizontal"),
        Input.GetAxisRaw("Vertical")
    );

    // 缓存短暂的按键输入，避免在两个 Tick 之间丢失
    if (Input.GetKeyDown(KeyCode.Space))
    {
        _input.Buttons.Set(PlayerButton.Jump, true);
    }

    if (Input.GetMouseButtonDown(0))
    {
        _input.Buttons.Set(PlayerButton.Attack, true);
    }

    // 持续按键直接保存当前状态
    _input.Buttons.Set(
        PlayerButton.Sprint,
        Input.GetKey(KeyCode.LeftShift)
    );
}

// Fusion 输入回调
public void OnInput(NetworkRunner runner, NetworkInput input)
{
    // 提交当前输入
    input.Set(_input);

    // 清除已经提交的一次性输入
    _input.Buttons.Set(PlayerButton.Jump, false);
    _input.Buttons.Set(PlayerButton.Attack, false);
}
```

以上是输入采集片段，省略了回调注册、其他接口实现以及 Runner 初始化。

### 为什么要在 Update 中缓存输入？

假设：

- 网络 Tick 为 30 Hz。
- 渲染为 120 FPS。
- 玩家快速点击了一次攻击按钮。

| 时间 | 玩家操作 | Fusion 输入采集 |
|---|---|---|
| 0 ms | 未按下 | 采集 |
| 8 ms | 按下攻击 | — |
| 16 ms | 松开攻击 | — |
| 25 ms | 未按下 | — |
| 33 ms | 未按下 | 采集 |

如果仅在 `OnInput()` 中读取瞬时按键状态，这次攻击可能完全丢失。

所以需要先缓存短暂输入，再等待 Fusion 消费。

官方同样建议对短暂按键、鼠标增量等输入进行累积处理。[Player Input - OnInput & INetworkInput](https://doc.photonengine.com/fusion/v2/manual/input/player-input?utm_source=chatgpt.com)

---

## 7.3 GetInput 消费输入

```csharp
public override void FixedUpdateNetwork()
{
    if (GetInput(out PlayerInputData input))
    {
        // 使用当前模拟 Tick 对应的输入
        SimulateMovement(input);

        // 处理技能输入
        SimulateCombat(input);
    }
}
```

这里的关键是：

`GetInput()` 获取的是**当前正在模拟的 Tick 所对应的输入**。

| 当前执行情况 | GetInput 获取的数据 |
|---|---|
| 客户端正在预测 Tick 105 | Tick 105 的本地输入 |
| 服务器正在模拟 Tick 100 | Tick 100 的客户端输入 |
| 客户端正在重演 Tick 102 | 历史 Tick 102 的输入 |
| 普通远端 Proxy | 获取失败 |

这也是 Fusion 能够完成回滚重演的基础。

---

# 八、客户端预测 Client-side Prediction

## 8.1 为什么需要客户端预测？

假设玩家的 RTT（网络往返延迟）为 100 ms。

如果完全等待服务器计算结果：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: 按下移动键
    Note over C,S: 约 50 ms
    S->>S: 计算移动
    S-->>C: 返回移动结果
    Note over C,S: 约 50 ms
    C->>C: 开始显示移动
```

玩家按下移动键后，需要等待约 100 ms，再加上模拟调度和发送等待时间，才能看到位置变化。

对于动作游戏，这种延迟会严重影响手感。

加入客户端预测以后：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>C: 按下移动键
    C->>C: 立即预测移动
    C->>S: 同时发送输入
    S->>S: 权威模拟
    S-->>C: 返回权威状态
    C->>C: 校正预测结果
```

本地玩家不需要等待网络往返就可以看到移动反馈。

---

## 8.2 客户端到底在预测什么？

这是很多人容易理解错误的地方。

Fusion 中本地角色的移动预测，主要依赖两类信息。

- 已知的历史游戏状态。
- 玩家已经产生的本地输入。

假设客户端已知：

```text
角色位置 = 10
角色速度 = 6 m/s
玩家输入 = 向前移动
逻辑帧间隔 = 1/60 s
```

那么可以计算：

\[
Position_{101}=10+6\times\frac{1}{60}
\]

\[
Position_{101}=10.1
\]

后续继续向前移动。

| Tick | 本地输入 | 预测位置 |
|---|---|---:|
| 100 | 向前 | 10.0 |
| 101 | 向前 | 10.1 |
| 102 | 向前 | 10.2 |
| 103 | 向前 | 10.3 |
| 104 | 向前 | 10.4 |

这里的向前输入是玩家已经实际产生的输入。

真正需要预测的是，**服务器未来处理相同输入时，会计算出什么游戏状态。**

因此本地角色移动预测通常具有较高的准确性。

---

## 8.3 为什么客户端 Tick 可以领先服务器？

Fusion 会根据网络情况，让预测客户端的模拟时间领先服务器一定数量的 Tick。

假设：

- Tick Rate 为 60 Hz。
- 单向网络延迟为 50 ms。
- 服务器当前处于 Tick 100。

50 ms 大约相当于三个 Tick。

客户端可能正在预测 Tick 103 或更靠后的 Tick，具体数量还会受到输入缓冲和网络抖动的影响。

| 同一现实时间下 | 所处逻辑 Tick |
|---|---:|
| 客户端本地预测 | 103 |
| 服务器当前模拟 | 100 |
| 客户端最近收到的服务器状态 | 97 |
| 客户端远端对象显示时间 | 95～96 |

以上数值为简化示例。

客户端提前产生 Tick 103 的输入，让输入有足够的时间传输到服务器。

当服务器推进到 Tick 103 时，就有机会直接使用这份输入。

Fusion 会根据网络延迟等情况管理客户端需要提前预测的 Tick 数量。[Network Simulation Loop & Ticks](https://doc.photonengine.com/fusion/v2/concepts-and-patterns/network-simulation-loop?utm_source=chatgpt.com)

这意味着在同一台客户端上，实际上可以同时存在三条时间线。

- **预测时间**，用于本地角色。
- **服务器权威时间**，用于最终游戏结果。
- **远端渲染时间**，用于显示其他玩家。

理解这三条时间线，是理解 Fusion 的关键。

---

# 九、Snapshot 状态快照

## 9.1 什么是状态快照？

Snapshot 表示某个逻辑 Tick 对应的游戏状态集合。

例如服务器在 Tick 100 完成游戏模拟后，得到以下状态。

| 属性 | 玩家 A | 玩家 B | Boss |
|---|---|---|---|
| Position | (10,0,0) | (20,0,0) | (15,0,0) |
| Velocity | (6,0,0) | (0,0,0) | (-3,0,0) |
| HP | 100 | 80 | 5000 |
| State | Run | Attack | Chase |
| SkillId | 0 | 1001 | 0 |
| Buff | 加速 | 无 | 霸体 |

这就可以理解为 Tick 100 的状态快照。

下一 Tick 又会产生新的状态。

```mermaid
flowchart LR
    A["Tick 100<br/>状态快照"] --> B["Tick 101<br/>状态快照"]
    B --> C["Tick 102<br/>状态快照"]
    C --> D["Tick 103<br/>状态快照"]
```

实际系统会根据网络组件、网络属性和相关性组织状态数据。

**生成快照并不意味着每一个 Tick 都会把整个游戏世界完整发送给所有客户端。**

---

## 9.2 `[Networked]` 的作用

```csharp
public class PlayerState : NetworkBehaviour
{
    // 生命值
    [Networked]
    public int HP { get; set; }

    // 体力
    [Networked]
    public float Stamina { get; set; }

    // 当前技能
    [Networked]
    public int SkillId { get; set; }

    // 当前动作状态
    [Networked]
    public int ActionState { get; set; }

    // 技能冷却
    [Networked]
    public TickTimer SkillCooldown { get; set; }

    // 上一次按键状态
    [Networked]
    public NetworkButtons PreviousButtons { get; set; }
}
```

这些属性可以参与 Fusion 的网络状态管理。

Fusion 通过 IL Weaving（中间语言织入）等机制，为网络属性生成相应的状态访问逻辑，使其能够与网络状态缓冲区集成。

从使用角度可以这样理解：

```mermaid
flowchart TD
    A["Networked 属性"]
    A --> B["网络状态缓冲区"]
    B --> C["状态快照"]
    B --> D["网络属性复制"]
    B --> E["预测状态恢复"]
    B --> F["历史重演"]
```

因此 `[Networked]` 的意义不仅在于网络传输，还在于让相关游戏状态能够参与预测和恢复。

---

## 9.3 为什么普通成员变量可能导致重演错误？

假设有以下代码。

```csharp
private int AttackCount;

public override void FixedUpdateNetwork()
{
    if (GetInput(out PlayerInputData input))
    {
        if (input.Buttons.IsSet(PlayerButton.Attack))
        {
            AttackCount++;
        }
    }
}
```

假设 Tick 100 的攻击执行了一次。

```text
AttackCount = 1
```

随后发生回滚，Tick 100 又重新模拟。

```text
AttackCount = 2
```

如果再次重演：

```text
AttackCount = 3
```

实际上玩家可能只攻击了一次。

原因是普通 C# 成员变量不会自动随着 Fusion 的网络状态一起恢复。

可以改为：

```csharp
[Networked]
public int AttackCount { get; set; }

[Networked]
public NetworkButtons PreviousButtons { get; set; }

public override void FixedUpdateNetwork()
{
    if (GetInput(out PlayerInputData input))
    {
        // 检测攻击按下的边沿
        if (input.Buttons.WasPressed(
                PreviousButtons,
                PlayerButton.Attack))
        {
            AttackCount++;
        }

        PreviousButtons = input.Buttons;
    }
}
```

这样攻击次数和上一帧按键状态都能随网络状态恢复。

### 哪些变量需要特别注意？

| 变量 | 是否建议纳入可恢复的模拟状态 |
|---|---|
| HP | 是 |
| 技能冷却 | 是 |
| 体力 | 是 |
| 连招段数 | 是 |
| 动作状态 | 是 |
| 技能开始 Tick | 是 |
| 移动速度 | 影响后续模拟时需要 |
| 上一 Tick 的按钮状态 | 是 |
| 当次攻击已命中目标记录 | 参与预测时需要可恢复 |
| 相机震动偏移 | 通常不需要 |
| UI 动画进度 | 通常不需要 |
| 特效对象引用 | 通常不需要 |

凡是会影响未来模拟结果的数据，要么能够从已恢复的状态重新推导，要么需要被正确保存和恢复。

---

# 十、Rollback 和 Resimulation 回滚重演

这是 Photon Fusion 网络同步中最核心的部分。

## 10.1 为什么会出现预测错误？

虽然客户端和服务器可以执行相同的移动逻辑，但是两者掌握的游戏世界信息可能不同。

例如：

- 客户端没有及时收到其他角色的位置。
- 客户端没有发现前方存在动态障碍物。
- 服务器判定角色已经受到控制。
- 服务器判定角色体力不足。
- 客户端和服务器物理计算出现误差。
- 输入数据出现丢失或延迟。
- 服务器判定玩家受到击退效果。

假设客户端预测：

\[
Position_{100}=10
\]

服务器实际计算：

\[
Position_{100}=9.5
\]

这时就需要进行纠正。

---

## 10.2 收到服务器位置 9.5，是直接拉回还是插值？

需要区分三个概念。

- 历史权威位置。
- 当前重新模拟后的逻辑位置。
- 当前画面显示的位置。

假设客户端已经预测到了 Tick 104，这时收到服务器 Tick 100 的权威状态。

客户端每 Tick 向前移动 0.1 米。

### 第一步，恢复服务器 Tick 100 的状态

客户端将旧的预测状态恢复为服务器提供的 9.5 米。

### 第二步，重新执行 Tick 101～104 的输入

重新计算得到：

\[
9.5+4\times0.1=9.9m
\]

### 第三步，处理画面平滑

当前逻辑位置已经变成 9.9 米，但之前画面显示的位置是 10.4 米。

可以通过表现层偏移逐渐消除这 0.5 米的误差。

下面可以拖动进度条，或者逐步观察恢复、重演和平滑的过程。







**最终应该使用重演后的当前位置 9.9 米进行当前逻辑计算。** 图中的画面平滑是便于理解的示例，实际表现取决于移动组件和项目采用的纠正策略。

---

## 10.3 回滚重演的底层实现原理

可以通过下面的伪代码理解 Fusion 的内部工作方式。

```csharp
// 收到服务器的权威状态
void OnReceiveServerSnapshot(Snapshot snapshot)
{
    // 保存当前客户端预测到的 Tick
    int predictedTick = currentTick;

    // 1. 恢复历史权威状态
    RestoreState(snapshot);

    currentTick = snapshot.Tick;

    // 2. 重新执行之后的历史输入
    while (currentTick < predictedTick)
    {
        currentTick++;

        // 从历史输入缓冲区取出输入
        InputData input =
            inputHistory[currentTick];

        // 重新模拟这个逻辑帧
        Simulate(input);

        // 保存新的预测状态
        SavePredictedState(currentTick);
    }
}
```

这是用于解释算法的简化伪代码，并非 Fusion 实际源码。

其核心数学关系为：

\[
S_{t+1}=F(S_t,I_{t+1},\Delta t)
\]

其中：

- \(S_t\) 表示当前游戏状态。
- \(I_{t+1}\) 表示下一 Tick 的输入。
- \(F\) 表示游戏模拟逻辑。
- \(\Delta t\) 表示固定时间步长。

服务器状态到达后，Fusion 以新的权威状态为基础，重新计算未来状态。

---

## 10.4 只有预测错误才会回滚吗？

**这是 Fusion 特别容易理解错误的地方。**

Fusion 的预测协调机制中，当新的权威快照被应用时，即使预测结果和服务器完全一致，也可能正常执行恢复和重新模拟。

例如：

| Tick | 客户端预测 | 服务器结果 |
|---|---:|---:|
| 100 | 10.0 | 10.0 |
| 101 | 10.1 | 10.1 |
| 102 | 10.2 | 10.2 |

虽然本次预测完全正确，Fusion 仍然可以使用最新权威状态作为基础，重新模拟后续尚未确认的逻辑帧。[Network Simulation Loop & Ticks](https://doc.photonengine.com/fusion/v2/concepts-and-patterns/network-simulation-loop?utm_source=chatgpt.com)

这意味着：

- 回滚重演是正常的网络模拟过程。
- 发生重演不等于发生预测错误。
- 发生重演也不等于画面一定会抖动。
- 只有最终计算结果出现差异时，才需要关注可见的位置纠正。

---

## 10.5 重演会不会非常消耗性能？

会。

假设：

- Tick Rate 为 60 Hz。
- RTT 为 100 ms。
- 每次应用快照时，平均需要重新模拟 6 个 Tick。
- 每秒应用 30 次新快照。

那么每秒可能需要执行：

\[
30\times6=180
\]

次额外的历史模拟。

再加上正常的 60 次向前模拟。

\[
180+60=240
\]

即每秒约执行 240 次相关的模拟逻辑。

这是一个简化的工作量估算，实际次数取决于预测跨度、快照处理频率、模拟对象范围和 Fusion 的调度。

因此以下操作需要特别注意。

- 大量物理检测。
- 寻路计算。
- 大量临时对象创建。
- 复杂骨骼计算。
- 遍历所有怪物。
- 大量 LINQ 查询。
- 大量 GC 分配。

高延迟环境下，预测范围越大，重演成本通常越高。

---

# 十一、如何避免重演导致特效和攻击重复执行？

这是实际项目中非常常见的问题。

假设有以下代码。

```csharp
public override void FixedUpdateNetwork()
{
    if (GetInput(out PlayerInputData input))
    {
        if (input.Buttons.WasPressed(
                PreviousButtons,
                PlayerButton.Attack))
        {
            PlayAttackSound();

            SpawnAttackEffect();

            ShakeCamera();
        }

        PreviousButtons = input.Buttons;
    }
}
```

如果该 Tick 执行多次：

- 攻击音效可能播放多次。
- 攻击特效可能生成多份。
- 相机可能重复震动。
- 伤害飘字可能重复出现。

这是因为音效、特效等外部表现无法自动随着网络状态恢复。

---

## 11.1 区分 Forward 和 Resimulation

```csharp
public override void FixedUpdateNetwork()
{
    if (!GetInput(out PlayerInputData input))
        return;

    bool attackPressed = input.Buttons.WasPressed(
        PreviousButtons,
        PlayerButton.Attack
    );

    PreviousButtons = input.Buttons;

    if (!attackPressed)
        return;

    // 游戏逻辑需要参与重新模拟
    SimulateAttack();

    // 仅在本地正常向前模拟时播放预测表现
    if (Runner.IsForward && HasInputAuthority)
    {
        PlayAttackSound();
        PlayAttackEffect();
    }
}
```

注意不要将整个游戏逻辑都放入 `Runner.IsForward` 判断中。

错误示例：

```csharp
if (Runner.IsForward)
{
    // 错误：重演时移动和技能逻辑无法重新计算
    Move();

    UpdateSkill();

    ReduceStamina();
}
```

这样会破坏重新模拟的正确性。

---

## 11.2 通过网络事件序号驱动表现

更完整的方案可以使用攻击序号。

```csharp
[Networked]
public int AttackSequence { get; set; }

// 仅用于表现层的本地记录
private int _lastPlayedSequence;

public override void Spawned()
{
    _lastPlayedSequence = AttackSequence;
}

public override void Render()
{
    if (AttackSequence > _lastPlayedSequence)
    {
        PlayAttackEffect();

        _lastPlayedSequence = AttackSequence;
    }
}
```

这里用于展示序号去重的基本思路。

实际项目还需要考虑预测被拒绝、序号回退、同一显示帧跨过多次攻击以及序号溢出等问题。重要的连续事件可以使用带唯一标识的事件缓冲区。

### 游戏逻辑和表现逻辑的推荐划分

| 操作 | 是否应该随预测重演 |
|---|---|
| 角色移动 | 是 |
| 技能状态计算 | 是 |
| 连招段数更新 | 是 |
| 体力消耗预测 | 是 |
| 冷却时间计算 | 是 |
| 攻击资格判断 | 是 |
| 播放音效 | 避免重复 |
| 创建视觉特效 | 避免重复 |
| 相机震动 | 避免重复 |
| 数据库写入 | 不应参与客户端重演 |
| 发放奖励 | 由权威端处理并保证幂等 |

---

# 十二、Interpolation 远端角色插值

## 12.1 为什么其他玩家需要插值？

假设服务器每秒发送 20 次状态。

意味着平均每 50 ms 收到一次其他玩家的位置。

| 时间 | 收到的位置 |
|---|---:|
| 0 ms | 0 |
| 50 ms | 1 |
| 100 ms | 2 |
| 150 ms | 3 |

而客户端运行在 120 FPS。

如果每次收到位置都直接设置：

```csharp
transform.position = receivedPosition;
```

那么远端玩家会呈现明显的跳动感。

在两个网络数据包之间，画面已经渲染了约六帧，但角色位置始终没有变化。

因此需要使用插值。

---

## 12.2 插值的数学原理

假设存在两个状态快照。

- 快照 A 的时间为 100 ms，位置为 10。
- 快照 B 的时间为 150 ms，位置为 15。
- 当前需要显示的时间为 120 ms。

计算插值比例：

\[
\alpha=\frac{120-100}{150-100}=0.4
\]

计算显示位置：

\[
P=P_A+(P_B-P_A)\alpha
\]

\[
P=10+(15-10)\times0.4=12
\]

得到以下结果。

| 渲染时间 | 插值比例 | 显示位置 |
|---|---:|---:|
| 100 ms | 0 | 10 |
| 110 ms | 0.2 | 11 |
| 120 ms | 0.4 | 12 |
| 130 ms | 0.6 | 13 |
| 140 ms | 0.8 | 14 |
| 150 ms | 1 | 15 |

对应 Unity 代码：

```csharp
// 位置线性插值
Vector3 renderPosition = Vector3.Lerp(
    previousPosition,
    nextPosition,
    alpha
);

// 旋转球面插值
Quaternion renderRotation = Quaternion.Slerp(
    previousRotation,
    nextRotation,
    alpha
);
```

---

## 12.3 为什么插值需要额外的延迟？

为了进行插值，客户端至少要拥有用于包围目标显示时间的两个快照。

假设客户端当前已经收到：

```text
Tick 100
Tick 101
Tick 102
Tick 103
```

那么可以选择显示 Tick 101.5 对应的状态。

这样就能够使用 Tick 101 和 Tick 102 进行插值。

即使 Tick 104 稍微晚到一些，也不会立刻导致显示中断。

```mermaid
flowchart LR
    A["Tick 100"] --> B["Tick 101"]
    B --> C["显示时间<br/>Tick 101.5"]
    C --> D["Tick 102"]
    D --> E["Tick 103<br/>最新收到"]
```

这种机制称为 Interpolation Buffer（插值缓冲区）。

Fusion 会根据网络情况调整远端对象显示的时间偏移和缓冲，以平衡画面平滑度与显示延迟。[Network Simulation Loop & Ticks](https://doc.photonengine.com/fusion/v2/concepts-and-patterns/network-simulation-loop?utm_source=chatgpt.com)

### 缓冲区大小的影响

| 缓冲大小 | 优点 | 缺点 |
|---|---|---|
| 较小 | 其他玩家显示延迟低 | 容易受到网络抖动影响 |
| 较大 | 画面更稳定 | 看到的位置更加滞后 |

这也是为什么射击游戏需要延迟补偿。

因为你在屏幕上看到的敌人，通常处于过去的某个状态。

---

# 十三、Extrapolation 外推

## 13.1 什么是外推？

插值依赖两个已知状态。

外推则根据已有的状态信息估算未来状态。

假设：

- 最后收到的位置为 10 米。
- 当前速度为 5 m/s。
- 已经过去 100 ms。
- 暂时没有收到新的快照。

可以估算：

\[
P=P_0+V\Delta t
\]

\[
P=10+5\times0.1=10.5m
\]

代码示例：

```csharp
Vector3 predictedPosition =
    lastPosition + lastVelocity * elapsedTime;
```

如果考虑加速度：

\[
P=P_0+V_0t+\frac{1}{2}at^2
\]

---

## 13.2 外推有什么问题？

假设对方玩家突然停止移动。

| 时间 | 外推位置 | 实际位置 |
|---|---:|---:|
| 0 ms | 10 | 10 |
| 100 ms | 10.5 | 10 |
| 200 ms | 11 | 10 |
| 300 ms | 11.5 | 10 |

外推时间越长，误差可能越大。

表现为：

- 撞墙后继续移动。
- 突然回弹。
- 瞬移。
- 攻击位置不准确。
- 角色穿过障碍物。

因此普通远端玩家通常优先采取快照插值。特定刚体、弹道物体或自定义移动系统可以根据需要使用有限外推，具体行为取决于组件和配置。

---

## 13.3 插值、外推和客户端预测的区别

| 对比项 | 插值 | 外推 | 本地客户端预测 |
|---|---|---|---|
| 输入数据 | 两个已知状态 | 已知状态、速度等 | 已知状态和本地操作 |
| 计算时间 | 过去两个状态之间 | 已知状态之后 | 未来的权威游戏状态 |
| 常用对象 | 远端玩家 | 运动规律稳定的对象 | 本地玩家 |
| 是否依赖玩家真实输入 | 通常不依赖 | 通常不依赖 | 依赖 |
| 准确性 | 较高 | 随外推时间下降 | 取决于模拟一致性 |
| 是否可能需要纠正 | 可能 | 是 | 是 |

---

# 十四、Lag Compensation 延迟补偿

这是 Photon Fusion 在射击游戏和动作游戏中非常重要的功能。

## 14.1 为什么直接使用服务器当前位置会打不中？

假设玩家 A 向玩家 B 射击。

- 玩家 B 的移动速度为 10 m/s。
- 玩家 A 看到的玩家 B 的状态，比服务器处理射击时早 100 ms。

那么位置差可能为：

\[
10\times0.1=1m
\]

| 时间基准 | 玩家 B 的位置 |
|---|---:|
| 玩家 A 开枪时看到的位置 | 10 m |
| 服务器处理射击时的位置 | 11 m |

玩家 A 明明瞄准了敌人的头部。

服务器使用当前碰撞盒进行射线检测，却发现射线没有命中。

```mermaid
sequenceDiagram
    participant A as 射手客户端
    participant S as 服务器
    participant B as 目标玩家

    B->>S: 持续移动
    S-->>A: 同步历史位置 10 m
    A->>A: 插值显示并瞄准目标
    A->>S: 发送开枪输入
    B->>S: 移动到 11 m
    S->>S: 当前碰撞盒检测可能未命中
    S->>S: 查询射手当时看到的历史碰撞盒
    S->>S: 历史射线命中
    S-->>A: 返回权威命中结果
```

解决方法就是服务器历史回溯。

---

## 14.2 Fusion 如何实现历史回溯？

Fusion 会记录一段时间内的 Hitbox（受击盒）历史状态。

例如：

| Tick | 头部位置 | 身体位置 |
|---|---|---|
| 100 | (10,1.8,0) | (10,1,0) |
| 101 | (10.1,1.8,0) | (10.1,1,0) |
| 102 | (10.2,1.8,0) | (10.2,1,0) |
| 103 | (10.3,1.8,0) | (10.3,1,0) |

当服务器收到开枪输入时：

1. 确定进行射击的玩家。
2. 根据 Fusion 维护的时间信息确定该玩家当时看到的远端状态。
3. 查找对应的历史 Hitbox。
4. 使用历史碰撞盒执行射线检测。
5. 根据服务器游戏规则验证命中。
6. 对当前权威游戏状态结算伤害。

Fusion 还支持 Sub-tick Accuracy（子逻辑帧精度），可以查询两个历史 Tick 之间插值后的碰撞盒状态。[Lag Compensation & Hitbox Queries](https://doc.photonengine.com/fusion/v2/manual/advanced/lag-compensation?utm_source=chatgpt.com)

---

## 14.3 HitboxRoot 和 Hitbox

Fusion 提供用于延迟补偿的专门碰撞组件。

```mermaid
flowchart TD
    A["Player"]
    A --> B["HitboxRoot<br/>管理全部受击盒"]
    B --> C["Head Hitbox<br/>头部"]
    B --> D["Chest Hitbox<br/>胸部"]
    B --> E["Arm Hitbox<br/>手臂"]
    B --> F["Leg Hitbox<br/>腿部"]
```

### HitboxRoot

负责管理一组 Hitbox，同时提供用于粗略碰撞筛选的包围范围。

### Hitbox

描述具体的可命中区域。

例如：

| 受击区域 | 伤害倍率示例 |
|---|---:|
| 头部 | 2.0 |
| 胸部 | 1.0 |
| 手臂 | 0.8 |
| 腿部 | 0.7 |

这些倍率需要由游戏自行配置。

---

## 14.4 Fusion 延迟补偿射线检测代码

```csharp
using Fusion;
using UnityEngine;

public class NetworkWeapon : NetworkBehaviour
{
    [SerializeField]
    private Transform firePoint;

    [SerializeField]
    private LayerMask hitMask;

    private void Fire()
    {
        // 服务器负责最终命中判定
        if (!HasStateAuthority)
            return;

        // 使用服务器认可的射击起点与方向
        Vector3 origin = firePoint.position;
        Vector3 direction = firePoint.forward;

        HitOptions options =
            HitOptions.IgnoreInputAuthority |
            HitOptions.SubtickAccuracy |
            HitOptions.IncludePhysX;

        // 按射手的历史视角执行延迟补偿查询
        bool hasHit = Runner.LagCompensation.Raycast(
            origin,
            direction,
            100f,
            Object.InputAuthority,
            out var hit,
            hitMask,
            options
        );

        if (!hasHit)
            return;

        // 历史角色受击盒
        if (hit.Hitbox != null)
        {
            Debug.Log("命中角色受击盒");

            // 根据命中部位计算伤害
            // 验证阵营、无敌和死亡状态
            // 由状态权威修改目标 HP
        }
        else
        {
            // 命中了环境碰撞体
            Debug.Log("命中场景");
        }
    }
}
```

### 三个重要的 HitOptions

| 参数 | 作用 |
|---|---|
| `IgnoreInputAuthority` | 忽略射手自身控制的相关 Hitbox |
| `SubtickAccuracy` | 使用历史 Tick 之间的精确插值状态 |
| `IncludePhysX` | 同时查询普通 Unity 物理碰撞体 |

需要特别注意：

**普通 Unity Collider 即使通过 IncludePhysX 参与检测，也不会自动获得历史回溯能力。**

例如：

- 静态墙体。
- 地面。
- 石头。

使用当前状态通常没有问题。

但是对于移动门、移动平台、动态掩体等，如果需要精确的历史状态，就需要额外设计历史碰撞数据。[Lag Compensation & Hitbox Queries](https://doc.photonengine.com/fusion/v2/manual/advanced/lag-compensation?utm_source=chatgpt.com)

---

## 14.5 客户端回滚和服务器回溯有什么区别？

这两个概念非常容易混淆。

| 对比项 | 客户端预测回滚 | 服务器延迟补偿回溯 |
|---|---|---|
| 英文 | Rollback / Resimulation | Lag Compensation |
| 发生位置 | 预测客户端 | 权威服务器 |
| 主要目的 | 修正客户端预测状态 | 还原攻击者当时看到的目标 |
| 恢复对象 | 可恢复的游戏模拟状态 | 历史 Hitbox 等查询数据 |
| 是否重新执行输入 | 是 | 通常不需要 |
| 是否改变历史游戏结果 | 否 | 通常只用于当前判定 |
| 典型应用 | 移动、技能预测 | 射击、近战命中 |

客户端回滚关注的是自己的预测是否准确。

服务器历史回溯关注的是玩家当时是否真正瞄准了目标。

---

# 十五、逻辑位置和视觉位置不一致时，攻击检测用哪个？

这是动作游戏网络同步中非常关键的问题。

假设：

| 位置类型 | 坐标 |
|---|---:|
| 客户端纠正后的逻辑位置 | 9.5 |
| 客户端当前视觉位置 | 10 |
| 服务器对应 Tick 的权威位置 | 9.5 |

角色画面还没有完全平滑回逻辑位置。

此时应该根据不同功能使用不同数据。

| 功能 | 推荐使用的位置 |
|---|---|
| 角色移动碰撞 | 当前模拟逻辑位置 |
| 墙体阻挡 | 当前模拟逻辑位置 |
| 技能距离验证 | 权威模拟位置及游戏规定的时间基准 |
| 本地攻击预测 | 本地预测模拟位置 |
| 服务器近战判定 | 权威攻击轨迹和选定时间基准的受击盒 |
| 射击命中判定 | 权威射击参数 + 历史 Hitbox |
| 角色模型显示 | 视觉平滑位置 |
| 相机跟随 | 平滑后的表现位置或专用相机位置 |
| 刀光特效 | 通常使用视觉模型的武器位置 |

工程上可以将其拆分为两个层级。

```mermaid
flowchart TD
    A["玩家网络对象"]
    A --> B["逻辑根节点<br/>预测与权威模拟"]
    B --> C["移动碰撞体"]
    B --> D["战斗逻辑"]
    B --> E["VisualRoot<br/>视觉偏移和平滑"]
    E --> F["角色模型"]
    E --> G["武器与特效"]
    E --> H["动画表现"]
```

例如：

```csharp
// 表现层平滑示意代码
private Vector3 visualOffset;

// 发生位置纠正时
void OnPositionCorrected(
    Vector3 previousRenderPosition,
    Vector3 correctedLogicPosition)
{
    // 保存视觉与逻辑之间的误差
    visualOffset =
        previousRenderPosition - correctedLogicPosition;
}

void UpdateVisual(float deltaTime)
{
    // 指数衰减，逐渐消除误差
    visualOffset *= Mathf.Exp(-15f * deltaTime);

    // 最终视觉位置
    visualRoot.position =
        logicRoot.position + visualOffset;
}
```

如果误差过大，例如角色被传送到另一个房间，则应直接重置视觉偏移，避免角色从墙壁中平滑穿过。

这套分离思路和 UE 的 CharacterMovementComponent 纠正胶囊体位置、平滑 Skeletal Mesh 表现有相似之处。

---

# 十六、动作游戏如何使用 Fusion 同步战斗系统？

下面以多人动作游戏的攻击、闪避、连招和受击为例。

## 16.1 技能释放同步

假设玩家按下技能键。

```mermaid
sequenceDiagram
    participant A as 本地玩家
    participant S as 服务器
    participant B as 其他玩家

    A->>A: 按下技能键
    A->>A: 预测技能条件
    A->>A: 播放起手动画和特效
    A->>S: 发送技能输入
    S->>S: 校验体力、冷却和控制状态

    alt 技能合法
        S->>S: 启动权威技能
        S-->>A: 确认技能状态
        S-->>B: 同步技能编号及开始 Tick
        B->>B: 根据技能时间播放动画
    else 技能非法
        S-->>A: 返回权威状态
        A->>A: 回滚技能状态并修正表现
    end
```

建议将技能以下数据作为核心网络状态。

```csharp
// 当前技能编号
[Networked]
public int SkillId { get; set; }

// 技能开始的逻辑帧
[Networked]
public int SkillStartTick { get; set; }

// 连招段数
[Networked]
public int ComboIndex { get; set; }

// 当前技能阶段
[Networked]
public int SkillPhase { get; set; }

// 体力
[Networked]
public int Stamina { get; set; }

// 冷却计时器
[Networked]
public TickTimer Cooldown { get; set; }

// 技能释放序号
[Networked]
public int SkillSequence { get; set; }
```

其他客户端可以根据技能 ID 和技能开始时间推导动画进度。

---

## 16.2 为什么同步技能开始 Tick？

假设：

- 技能开始 Tick 为 100。
- 当前要表现的 Tick 为 112。
- Tick Rate 为 60。

那么技能已经执行：

\[
\frac{112-100}{60}=0.2s
\]

即使客户端晚收到技能状态，依然可以直接从技能进行到 0.2 秒的位置开始表现。

如果技能持续时间为 1 秒：

\[
NormalizedTime=\frac{0.2}{1}=0.2
\]

可以将动画切换至约 20% 的进度。

```csharp
// 简化示例
float elapsedTime =
    (renderTick - SkillStartTick)
    * Runner.DeltaTime;

float normalizedTime =
    Mathf.Clamp01(elapsedTime / skillDuration);

animator.Play(
    animationHash,
    0,
    normalizedTime
);
```

对于远端代理，`renderTick` 应取与其快照插值一致的显示时间。对于本地预测角色，则根据本地预测时间计算。

实际项目通常在技能开始或需要纠正时设置动画进度，避免每帧重复调用 `Animator.Play()`。

---

## 16.3 技能冷却如何同步？

错误或低效的做法是每个 Tick 都同步剩余时间。

```csharp
[Networked]
public float CooldownRemaining { get; set; }

public override void FixedUpdateNetwork()
{
    CooldownRemaining -= Runner.DeltaTime;
}
```

这样属性每个 Tick 都发生变化。

更适合 Fusion 的方式是使用 `TickTimer`。

```csharp
[Networked]
public TickTimer SkillCooldown { get; set; }

public void TryCastSkill()
{
    // 技能还在冷却
    if (!SkillCooldown.ExpiredOrNotRunning(Runner))
        return;

    // 创建一个 5 秒冷却计时器
    SkillCooldown =
        TickTimer.CreateFromSeconds(Runner, 5f);

    StartSkill();
}
```

假设技能从 Tick 100 开始冷却，60 Tick/s，冷却持续 5 秒。

那么目标结束 Tick 为：

\[
100+5\times60=400
\]

只需要记录目标 Tick 400。

剩余冷却时间可以随时计算：

\[
RemainingTime=\max(0,400-CurrentTick)\times\Delta t
\]

`TickTimer` 的核心就是保存目标 Tick，从而避免每个模拟帧修改剩余时间。[TickTimer - Tick-Based Timers](https://doc.photonengine.com/fusion/v2/manual/fusion-types/ticktimer?utm_source=chatgpt.com)

同样的方式还可以用于：

- Buff 持续时间。
- 无敌时间。
- 霸体时间。
- 硬直时间。
- 连招窗口。
- 闪避取消窗口。
- 复活倒计时。

---

## 16.4 完整的预测攻击逻辑示例

下面展示一个简化的普通攻击系统。

```csharp
using Fusion;
using UnityEngine;

public class PlayerCombat : NetworkBehaviour
{
    [Networked]
    public int Stamina { get; set; }

    [Networked]
    public int AttackSequence { get; set; }

    [Networked]
    public int AttackStartTick { get; set; }

    [Networked]
    public TickTimer AttackCooldown { get; set; }

    [Networked]
    public NetworkButtons PreviousButtons { get; set; }

    public override void Spawned()
    {
        // 服务器初始化权威状态
        if (HasStateAuthority)
        {
            Stamina = 100;
        }
    }

    public override void FixedUpdateNetwork()
    {
        // 当前 Tick 有输入时处理新攻击
        if (GetInput(out PlayerInputData input))
        {
            bool attackPressed =
                input.Buttons.WasPressed(
                    PreviousButtons,
                    PlayerButton.Attack
                );

            // 保存上一帧输入状态
            PreviousButtons = input.Buttons;

            if (attackPressed)
            {
                TryAttack();
            }
        }

        // 已启动的攻击需要持续推进
        UpdateAttack();
    }

    private void TryAttack()
    {
        // 检查冷却
        if (!AttackCooldown.ExpiredOrNotRunning(Runner))
            return;

        // 检查体力
        if (Stamina < 10)
            return;

        // 以下逻辑同时支持客户端预测和服务器模拟
        Stamina -= 10;

        AttackSequence++;

        AttackStartTick = Runner.Tick.Raw;

        AttackCooldown =
            TickTimer.CreateFromSeconds(Runner, 0.5f);

        // 本地即时预测表现
        if (HasInputAuthority && Runner.IsForward)
        {
            PlayAttackAnimation();
        }
    }

    private void UpdateAttack()
    {
        if (AttackSequence == 0)
            return;

        int elapsedTicks =
            Runner.Tick.Raw - AttackStartTick;

        // 示例：攻击开始后第 8 Tick 产生伤害判定
        if (elapsedTicks == 8 && HasStateAuthority)
        {
            CheckAttackHit();
        }
    }

    private void CheckAttackHit()
    {
        // 服务器执行范围检测
        // 校验目标阵营
        // 校验无敌状态
        // 计算伤害并修改 HP
    }

    private void PlayAttackAnimation()
    {
        // 本地播放攻击动画
    }
}
```

这是教学用的核心逻辑片段，尚未包含完整的攻击取消、受击打断、攻击轨迹、远端动画和预测失败表现恢复等系统。

---

## 16.5 近战攻击如何进行网络判定？

假设玩家挥动一把长剑。

技能配置如下。

| 技能阶段 | 相对 Tick | 内容 |
|---|---|---|
| 前摇 | 0～7 | 播放挥刀准备动画 |
| 攻击有效期 | 8～14 | 检测武器碰撞 |
| 后摇 | 15～25 | 恢复动作 |
| 可取消窗口 | 18～25 | 允许闪避或衔接下一段 |

服务器可以根据技能时间计算当前是否处于攻击有效期。

```csharp
int elapsed =
    Runner.Tick.Raw - AttackStartTick;

if (elapsed >= 8 && elapsed <= 14)
{
    // 当前处于攻击有效期
    CheckWeaponCollision();
}
```

接下来执行：

1. 获取上一 Tick 的武器位置。
2. 获取当前 Tick 的武器位置。
3. 执行 Sphere Sweep（球形扫掠）或多个采样点检测。
4. 获取命中的目标。
5. 对目标进行命中去重。
6. 判断无敌、格挡、霸体等状态。
7. 计算伤害。
8. 更新目标权威血量。
9. 通知客户端播放受击表现。

Fusion 的内置延迟补偿 API 支持 Raycast、OverlapSphere、OverlapBox 等查询。如果需要完整的历史武器轨迹扫掠，需要结合历史数据和自定义检测算法实现。

### 为什么近战回溯比射击更复杂？

射击通常可以使用一个确定时间点的射线。

而近战攻击涉及：

- 攻击者移动。
- 攻击者旋转。
- 骨骼动画变化。
- 武器轨迹。
- 目标闪避。
- 格挡。
- 弹反。
- 无敌帧。
- 多个攻击有效 Tick。

如果直接完全回溯目标，很可能出现玩家已经闪避，却依然受到伤害的情况。

因此近战游戏通常需要额外设计公平性规则，例如限制回溯时间、结合防御输入时间检查无敌窗口，或者针对不同攻击类型采用不同的判定策略。

这些属于游戏战斗系统设计，Fusion 不会自动替项目决定。

---

# 十七、Networked 和 RPC 的区别

这是 Photon Fusion 开发中的高频面试问题。

## 17.1 Networked 状态同步

```csharp
[Networked]
public int HP { get; set; }
```

它描述的是一个持续存在的游戏状态。

例如：

- 血量为 80。
- 门已经打开。
- 玩家处于死亡状态。
- Boss 进入第二阶段。
- 玩家当前持有武器 1001。

新玩家加入游戏时，可以获得相关对象当前的网络状态。

---

## 17.2 RPC 远程过程调用

RPC 全称为 Remote Procedure Call。

表示通过网络请求另一个设备执行某个方法。

```csharp
[Rpc(
    RpcSources.InputAuthority,
    RpcTargets.StateAuthority
)]
public void RPC_RequestOpenDoor()
{
    // 服务器验证距离和钥匙条件

    if (!CanOpenDoor())
        return;

    // 将结果保存为持续存在的网络状态
    IsDoorOpen = true;
}

[Networked]
public NetworkBool IsDoorOpen { get; set; }
```

例如玩家申请开门。

RPC 用于传递开门请求。

`IsDoorOpen` 用于保存开门后的最终状态。

---

## 17.3 为什么不能所有东西都使用 RPC？

假设玩家 A 使用 RPC 打开了一扇门。

```csharp
RPC_PlayOpenDoorAnimation();
```

玩家 B 在线，收到 RPC，门打开了。

玩家 C 在五分钟后才加入游戏。

由于玩家 C 没有收到过去的 RPC，如果没有其他状态同步机制，他可能看到门依然关闭。

Fusion 的 RPC 不会自动成为可供后加入玩家恢复的持续网络状态。默认 RPC 使用可靠通道，但可靠传输也不代表历史事件会为新玩家永久保留。[Remote Procedure Calls in Unity](https://doc.photonengine.com/fusion/v2/manual/data-transfer/rpcs?utm_source=chatgpt.com)

---

## 17.4 三种主要数据传输方式对比

| 对比项 | Input | Networked | RPC |
|---|---|---|---|
| 主要内容 | 玩家操作 | 游戏状态 | 离散事件、请求 |
| 常见方向 | 客户端到服务器 | 状态权威到相关客户端 | 根据配置决定 |
| 支持预测重演 | 支持输入历史 | 支持状态恢复 | 不作为历史模拟输入重演 |
| 后加入玩家恢复 | 无须恢复旧输入 | 可获取当前状态 | 不自动恢复历史调用 |
| 典型用途 | 移动、跳跃、攻击 | HP、位置、技能状态 | 开门请求、聊天、交互 |
| 是否适合每 Tick 发送 | 适合 | 由变化情况决定 | 通常不适合高频调用 |

### 实际项目中如何选择？

| 游戏功能 | 推荐方式 |
|---|---|
| 角色移动 | Input + 网络移动组件 |
| 跳跃 | Input |
| 普通攻击 | Input + Networked |
| 技能释放 | Input + Networked |
| 角色血量 | Networked |
| Boss 阶段 | Networked |
| 技能冷却 | Networked TickTimer |
| 聊天 | RPC |
| 一次性交互请求 | RPC |
| 门是否打开 | Networked |
| 高频开枪表现 | 输入、网络事件序号等 |
| 伤害结果 | 权威 Networked 状态，必要时附加事件 |

---

# 十八、Fusion 如何减少网络带宽？

## 18.1 Delta Compression 增量压缩

假设 Tick 100 的状态如下。

| 属性 | Tick 100 | Tick 101 | 是否变化 |
|---|---:|---:|---|
| Position X | 10 | 10.1 | 是 |
| Position Y | 0 | 0 | 否 |
| Position Z | 5 | 5 | 否 |
| HP | 100 | 100 | 否 |
| MP | 50 | 50 | 否 |
| Level | 20 | 20 | 否 |

如果每次发送完整状态，就会产生大量重复数据。

使用增量更新后，可以主要传输相对于可用基准发生变化的数据。

概念上可以理解成：

```csharp
// 简化的增量同步伪代码
if (oldState.Position != newState.Position)
{
    WritePosition(newState.Position);
}

if (oldState.HP != newState.HP)
{
    WriteHP(newState.HP);
}
```

实际网络编码还需要处理基准状态、对象标识、丢包和数据压缩等问题。

Fusion 通过状态变化复制减少需要传输的数据量。[Eventual Consistency](https://doc.photonengine.com/fusion/v2/manual/data-transfer/eventual-consistency?utm_source=chatgpt.com)

---

## 18.2 AOI 兴趣区域管理

AOI 全称为 Area of Interest。

假设一个开放世界中存在：

- 100 个玩家。
- 1000 个怪物。
- 5000 个可交互对象。

如果每个客户端都需要接收全部对象的状态，网络带宽和 CPU 消耗会非常高。

可以让玩家只接收与自己相关的对象。

```mermaid
flowchart TD
    P["玩家 A"]
    P --> N["附近区域"]
    P --> M["中距离区域"]
    P --> F["远距离区域"]

    N --> N1["附近玩家<br/>高频同步"]
    N --> N2["当前战斗怪物<br/>高频同步"]
    M --> M1["远处玩家<br/>降低同步频率"]
    F --> F1["无关对象<br/>停止复制"]
```

Fusion 中可以使用相关接口管理玩家兴趣区域。

```csharp
// 示例：由服务器维护玩家的兴趣区域
Runner.AddPlayerAreaOfInterest(
    player,
    playerPosition,
    50f
);
```

使用时需要配合启用相应兴趣管理配置，并根据玩家移动持续更新。

需要注意，AOI 解决的是网络对象复制范围问题，服务器上的 AI 和物理是否降频，需要额外设计。

---

## 18.3 降低非关键对象的发送频率

假设项目采取以下策略。

| 网络对象 | 模拟频率 | 目标发送频率示例 |
|---|---:|---:|
| 当前战斗玩家 | 60 Hz | 60 Hz |
| Boss | 60 Hz | 30 Hz |
| 附近怪物 | 30～60 Hz | 15～30 Hz |
| 远处玩家 | 视情况而定 | 10 Hz |
| 远处怪物 | 视情况而定 | 5 Hz |
| 静态宝箱 | 按需处理 | 状态变化时 |

这些是项目设计示例，并非 Fusion 默认参数。

Fusion 2.1 提供 Send Priority 等能力，可以降低特定网络对象对相关玩家的发送频率。[NetworkObject - Syncing Unity GameObjects](https://doc.photonengine.com/fusion/v2/manual/network-object?utm_source=chatgpt.com)

---

## 18.4 网络数据量化

假设游戏不需要毫米以下的位置精度。

可以将浮点坐标转换为整数表示。

```csharp
// 将位置转换为厘米
int compressedX =
    Mathf.RoundToInt(position.x * 100f);

// 恢复为米
float positionX = compressedX / 100f;
```

例如：

| 原始位置 | 厘米整数 | 恢复位置 |
|---|---:|---:|
| 10.123456 | 1012 | 10.12 |
| 20.857123 | 2086 | 20.86 |

量化可以减少不必要的微小变化，并在配合合适的位宽编码和压缩机制时降低传输成本。

单纯从 `float` 转为 `int` 并不会自动让原始存储从 32 位变得更小。

---

# 十九、Fusion 如何处理丢包和弱网？

## 19.1 输入冗余 Input Redundancy

假设客户端每个 Tick 只发送当前输入。

```text
数据包 A：Input 100
数据包 B：Input 101
数据包 C：Input 102
```

如果数据包 B 丢失，服务器可能无法获得 Tick 101 的输入。

采用输入冗余后，可以在后续数据包中携带之前的输入。

| 数据包 | 携带的输入 |
|---|---|
| A | 98、99、100 |
| B | 99、100、101 |
| C | 100、101、102 |

即使数据包 B 丢失，只要数据包 C 及时到达，服务器仍有机会获得 Tick 101 的输入。

Fusion 支持冗余输入及增量压缩输入发送，并提供相应的输入接收缓冲配置。[Network Project Config Asset](https://doc.photonengine.com/fusion/v2/manual/network-project-config?utm_source=chatgpt.com)

---

## 19.2 如果服务器依然没有收到输入怎么办？

`GetInput()` 可能返回 false。

此时可以根据游戏需求设计输入丢失策略。

例如：

- 移动方向短时间沿用上一 Tick。
- 连续缺失超过一定时间后停止。
- 跳跃和攻击等瞬时输入禁止重复触发。
- 技能持续状态仍然正常推进。
- 持续严重丢包时执行断线处理。

```csharp
public override void FixedUpdateNetwork()
{
    if (GetInput(out PlayerInputData input))
    {
        LastMoveDirection = input.MoveDirection;

        MissingInputTicks = 0;

        Move(input.MoveDirection);

        ProcessButtons(input);
    }
    else if (HasStateAuthority)
    {
        MissingInputTicks++;

        // 短时间沿用之前的移动方向
        if (MissingInputTicks <= 3)
        {
            Move(LastMoveDirection);
        }
        else
        {
            Move(Vector2.zero);
        }

        // 不重复执行之前的攻击和跳跃
    }

    // 已启动的技能和计时器仍然需要更新
    UpdateSkillState();
}
```

这里的三 Tick 是示例策略，相关缓存状态需要根据项目的预测需求正确保存。

---

## 19.3 状态快照丢失怎么办？

假设服务器发送：

```text
Snapshot 100
Snapshot 102
Snapshot 104
Snapshot 106
```

其中 Snapshot 102 丢失。

如果后续快照能够被正确恢复，客户端可以使用其他可用快照继续进行状态协调和插值。

例如在 Snapshot 100 和 Snapshot 104 之间进行插值。

因此状态同步更关心客户端能否获得有效的新状态。

但这也意味着某些短暂发生、随后又消失的状态可能无法被观察到。

例如：

```csharp
IsAttacking = true;
IsAttacking = false;
```

如果两次变化都发生在网络发送之间，远端客户端可能完全没有观察到 `true`。

所以重要事件通常需要使用：

- 事件序号。
- 开始 Tick。
- 状态持续时间。
- 网络事件缓冲区。
- 必要的可靠 RPC。

---

# 二十、Fusion 如何同步物理系统？

物理同步是实时多人游戏中难度比较高的部分。

因为 Unity PhysX 物理模拟通常无法保证不同设备上的结果完全确定。

## 20.1 服务器权威物理

服务器负责计算：

- 刚体速度。
- 碰撞。
- 重力。
- 冲击力。
- 摩擦力。
- 弹跳。
- 物体旋转。

客户端接收物理状态并进行平滑显示。

### 优点

- 最终物理结果统一。
- 客户端计算压力较小。
- 容易管理复杂的物理对象。

### 缺点

- 本地推动箱子可能存在明显延迟。
- 高频物理交互的手感较差。

---

## 20.2 客户端物理预测

客户端提前模拟物理运动。

服务器返回权威状态后，客户端恢复并重新模拟有关物理状态。

需要考虑：

```text
Position        位置
Rotation        旋转
Velocity        线速度
AngularVelocity 角速度
Physics State   其他影响后续模拟的物理状态
```

物理重演明显比普通角色移动计算昂贵。

例如：

- 多个刚体堆叠。
- 多个物体同时碰撞。
- 关节系统。
- 高速刚体。
- 复杂载具。
- 布娃娃系统。

这些都可能放大预测误差与计算成本。

Fusion 支持可选的物理预测机制，具体实现依赖相应的物理组件和插件配置，普通 Rigidbody 不会仅因为存在 NetworkObject 就自动具备完整的回滚预测能力。[Network Simulation Loop & Ticks](https://doc.photonengine.com/fusion/v2/concepts-and-patterns/network-simulation-loop?utm_source=chatgpt.com)

---

## 20.3 动作游戏推荐的物理同步方式

| 物体类型 | 推荐策略 |
|---|---|
| 玩家角色 | 可预测的角色控制器 |
| Boss | 服务器权威运动 + 客户端表现 |
| 普通怪物 | 服务器权威运动 + 插值 |
| 可推动箱子 | 权威物理或有限物理预测 |
| 飞行道具 | 参数预测 + 权威碰撞 |
| 掉落物 | 权威落点和拾取状态 |
| 碎石、碎片 | 尽可能本地表现 |
| 布娃娃 | 关键状态同步 + 本地物理表现 |
| 武器刀光 | 本地表现 |
| 攻击碰撞盒 | 权威判定或受控预测 |

商业动作游戏通常会尽量控制必须参与网络重演的复杂物理对象数量。

---

# 二十一、Photon Fusion 和传统帧同步、状态同步有什么区别？

## 21.1 三种同步架构对比

| 对比项 | 传统确定性帧同步 | 普通服务器状态同步 | Fusion Server/Host |
|---|---|---|---|
| 核心同步数据 | 玩家输入 | 游戏状态 | 输入 + 权威状态快照 |
| 客户端模拟 | 通常模拟完整世界 | 按项目设计 | 预测相关对象 |
| 确定性要求 | 高 | 较低 | 无需全世界严格确定 |
| 客户端预测 | 可选 | 可选 | 框架内置支持 |
| 状态回滚 | 回滚帧同步支持 | 需要自行设计或框架支持 | 内置预测协调 |
| 远端玩家 | 输入驱动模拟 | 通常插值 | 通常插值 |
| 物理系统 | 需要确定性方案 | 可由服务器权威模拟 | 支持权威及可选预测 |
| 中途加入 | 需要恢复世界状态 | 相对容易 | 网络对象当前状态复制 |
| 服务器历史回溯 | 额外实现 | 额外实现 | 内置 Hitbox 查询 |

---

## 21.2 Fusion 到底属于帧同步还是状态同步？

**从最终权威数据和纠正机制来看，Photon Fusion Server/Host 属于状态同步架构。**

判断原因主要有以下几点。

1. 服务器生成并维护最终权威状态。
2. 客户端会接收服务器的状态快照。
3. 客户端预测状态可以被服务器覆盖。
4. 其他玩家通常通过网络状态进行插值显示。
5. 各个客户端不需要严格确定性地模拟整个游戏世界。

虽然 Fusion 也具有：

- 固定逻辑帧。
- 输入同步。
- 输入缓存。
- 回滚。
- 重演。

但这些技术同样可以应用于状态同步。

**是否使用固定 Tick 和回滚，无法单独作为区分帧同步与状态同步的依据。**

---

## 21.3 Photon Fusion 和 Photon Quantum 的区别

| 对比项 | Photon Fusion | Photon Quantum |
|---|---|---|
| 核心技术 | 状态复制与预测 | 确定性模拟与输入同步 |
| 主要开发方式 | Unity GameObject、Component | 确定性 ECS 模拟 |
| 数值计算 | 可以使用普通浮点数 | 使用确定性数学体系 |
| 物理 | 可结合 Unity 物理及相关网络组件 | 确定性物理 |
| 预测范围 | 可选择参与预测的对象 | 基于确定性世界模拟 |
| 状态纠正依据 | 权威状态快照 | 确认输入与确定性重演 |
| 典型适用方向 | 射击、多人合作、动作游戏 | 竞技、格斗、策略等确定性模拟玩法 |

---

# 二十二、Photon Fusion 和 UE5 网络同步的对应关系

考虑到你之前一直在学习 UE5 网络同步，可以将这两个框架进行对照。

| Photon Fusion | UE5 中相近的概念 |
|---|---|
| NetworkRunner | NetDriver、World 网络调度等功能的组合 |
| NetworkObject | 支持复制的 AActor |
| NetworkBehaviour | Actor、ActorComponent 中的网络逻辑 |
| `[Networked]` | `UPROPERTY(Replicated)` |
| `OnChangedRender` | `OnRep` 的部分表现用途 |
| State Authority | Authority |
| Input Authority | 本地控制权、Owning Connection 等概念 |
| Proxy | Simulated Proxy |
| FixedUpdateNetwork | 固定步长的网络模拟逻辑 |
| Input History | SavedMoves |
| Client Prediction | CharacterMovement 客户端预测 |
| Reconciliation | ClientAdjustPosition 等纠正机制 |
| Resimulation | SavedMove Replay |
| Render Interpolation | 网络平滑 |
| RPC | Server、Client、NetMulticast RPC |
| Interest Management | Network Relevancy、Replication Graph 等 |
| TickTimer | 基于逻辑帧或服务器时间的计时器 |
| Lag Compensation | 项目实现的服务器历史碰撞回溯 |

这里是功能上的类比，具体执行时机和底层数据结构并不完全相同。

### 两者的角色移动预测思路

UE5 CharacterMovementComponent：

```mermaid
flowchart TD
    A["采集移动输入"] --> B["本地预测移动"]
    B --> C["保存 SavedMove"]
    C --> D["ServerMovePacked"]
    D --> E["服务器执行移动校验"]
    E --> F["确认或纠正位置"]
    F --> G["重演未确认移动"]
```

Photon Fusion：

```mermaid
flowchart TD
    A["OnInput 采集输入"] --> B["保存 Input History"]
    B --> C["FixedUpdateNetwork 预测"]
    C --> D["发送输入到服务器"]
    D --> E["服务器权威模拟"]
    E --> F["返回状态快照"]
    F --> G["恢复状态并重新模拟"]
```

两者在本地移动预测方面具有非常相似的思想。

区别在于 Fusion 将 Tick 模拟、网络状态恢复和预测重演作为更通用的网络框架机制，可以用于角色移动、技能、状态机等不同系统。

UE5 传统 CharacterMovementComponent 的这部分机制主要专门服务于角色移动，其他玩法系统有各自的复制和预测方案，例如 GAS。

---

# 二十三、Photon Fusion 高频面试题及答案

## 1. Photon Fusion 的核心网络同步原理是什么？★★★★★

Fusion 在服务器模式中采用服务器权威状态同步。

客户端采集玩家输入并立即进行本地预测，服务器接收输入后执行权威模拟，并将状态快照同步给客户端。

客户端收到权威状态后恢复相应历史 Tick，再根据保存的输入重新模拟到当前预测 Tick。其他玩家通常通过快照插值进行平滑显示。

---

## 2. 为什么 Fusion 的客户端可以领先服务器运行？★★★★★

因为客户端需要提前生成未来 Tick 所使用的输入，为网络传输预留时间。

Fusion 根据网络延迟和输入缓冲情况调整客户端的预测跨度，使服务器运行到相应 Tick 时，尽可能已经收到了该 Tick 的输入。

---

## 3. 为什么 FixedUpdateNetwork 可能在一帧内执行多次？★★★★★

主要有三个原因。

- 当前渲染帧需要推进多个正常 Tick。
- 收到了服务器状态，需要重新模拟历史 Tick。
- 客户端渲染帧率低于网络模拟频率。

因此不能假设一次渲染帧只会触发一次网络逻辑。

---

## 4. 客户端预测错误后如何纠正？★★★★★

首先恢复服务器提供的历史权威状态，然后从输入缓冲区取出该状态之后的历史输入，重新模拟到当前预测时间。

游戏逻辑采用重新模拟后的状态，画面可以根据误差大小采取平滑或直接重置策略。

---

## 5. 为什么预测逻辑中的变量需要使用 Networked？★★★★★

因为 Fusion 在重演时会恢复网络状态，而普通成员变量不会自动回滚。

如果普通变量参与累加、技能状态推进或者连招计数，就可能在重复模拟后出现错误。

可以使用网络属性、可恢复的自定义状态或者从网络状态重新推导相关数据。

---

## 6. 如何避免攻击音效和特效重复播放？★★★★★

将模拟逻辑与表现逻辑分离。

游戏状态在 `FixedUpdateNetwork()` 中正常重演；一次性表现则通过 `Runner.IsForward`、`Render()`、事件序号、预测事件去重等方式控制。

如果服务器拒绝了预测，还需要处理对应的表现取消。

---

## 7. State Authority 和 Input Authority 的区别是什么？★★★★★

State Authority 拥有网络对象最终状态的决定权。

Input Authority 负责提供该网络对象使用的玩家输入。

在 Dedicated Server 模式中，玩家通常拥有自己角色的输入权威，服务器拥有角色的状态权威。

---

## 8. 为什么本地玩家使用预测，其他玩家使用插值？★★★★★

本地玩家拥有自己当前已经产生的操作输入，可以立即模拟游戏状态。

其他玩家的未来输入通常未知，如果直接预测对方的操作，很容易在突然转向、攻击、闪避时产生误差。

所以远端角色主要采用已经收到的状态快照进行插值。

---

## 9. Fusion 如何解决射击游戏中明明瞄准却打不中的问题？★★★★★

使用 Lag Compensation。

服务器维护历史受击盒数据，根据射手当时看到的远端游戏状态查询历史 Hitbox，并进行射线检测，最终由服务器验证并结算伤害。

---

## 10. 网络丢包会不会导致角色完全停止？★★★★☆

不一定。

Fusion 可以通过输入冗余、输入缓冲、状态缓冲和快照插值等方式降低丢包影响。

如果某一 Tick 的输入依然缺失，服务器可以根据游戏规则短时间沿用上一次移动输入，或者采取停止移动等策略。

---

## 11. 为什么 Fusion 不建议每帧通过 RPC 同步位置？★★★★★

因为位置属于持续变化的游戏状态。

使用高频 RPC 会增加事件调度、网络传输和可靠消息积压风险，同时缺少自然的快照恢复、状态插值以及中途加入状态重建能力。

位置通常使用网络移动组件、网络属性和输入预测系统进行同步。

---

## 12. Fusion 为什么不要求客户端与服务器完全确定性？★★★★★

因为服务器会持续提供权威状态。

客户端即使由于浮点误差、物理模拟或信息延迟产生偏差，也可以通过下一次权威状态恢复和重新模拟得到纠正。

不过模拟逻辑一致性仍然十分重要。误差越大，角色纠正越频繁，游戏体验就越差。

---

# 二十四、总结

最后可以把 Photon Fusion 的核心同步原理概括为下面这张图。

```mermaid
flowchart TD
    A["玩家输入 OnInput"]
    A --> B["输入历史缓冲区"]
    B --> C["本地客户端预测"]
    B --> D["服务器权威模拟"]

    D --> E["权威状态快照"]

    E --> F["本地玩家"]
    E --> G["远端玩家"]

    F --> H["恢复历史状态"]
    H --> I["重新执行历史输入"]
    I --> J["当前预测状态"]
    J --> K["本地表现平滑"]

    G --> L["快照缓冲区"]
    L --> M["远端插值显示"]

    D --> N["历史 Hitbox 缓冲区"]
    N --> O["延迟补偿与命中判定"]
```

如果是为了准备游戏客户端开发面试，建议重点掌握以下八个知识点。

| 优先级 | 知识点 | 重点理解内容 |
|---|---|---|
| ★★★★★ | State Authority | 谁决定最终游戏结果 |
| ★★★★★ | Client Prediction | 如何实现低延迟操作 |
| ★★★★★ | Rollback | 如何恢复历史游戏状态 |
| ★★★★★ | Resimulation | 如何重新执行历史输入 |
| ★★★★★ | Snapshot | 如何保存和复制游戏状态 |
| ★★★★★ | Interpolation | 如何平滑其他玩家 |
| ★★★★★ | Lag Compensation | 如何解决命中判定延迟 |
| ★★★★★ | Input / Networked / RPC | 不同游戏数据如何选择同步方式 |

**一句话记住 Fusion 的核心设计：自己操作靠预测，最终结果靠服务器，预测偏差靠重演，其他玩家靠插值，攻击判定靠权威验证与延迟补偿。**
