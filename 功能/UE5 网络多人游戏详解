# UE5 网络多人游戏详解

以**《鸣潮》这类开放世界多人动作游戏**为背景，系统讲解 UE5 多人游戏的网络架构、底层复制原理、角色移动预测、技能同步、战斗判定以及网络优化。

以下以 UE5 传统复制系统（Generic Replication System）为主，补充 Replication Graph、Iris 和 GAS，结合 C++ 源码调用链、中文注释和高频面试题进行讲解。战斗案例属于通用工程设计示例，不代表《鸣潮》的实际内部实现。

---

# 一、UE5 网络多人游戏知识体系

建议优先掌握以下内容。

| 知识点 | 中文解释 | 面试重点 |
|---|---|---|
| Client-Server | 客户端与服务器架构 | ★★★★★ |
| Gameplay Framework | 多人游戏框架 | ★★★★★ |
| NetMode | 网络运行模式 | ★★★★★ |
| Role | 网络角色 | ★★★★★ |
| Authority | 网络控制权 | ★★★★★ |
| Ownership | 网络所有权 | ★★★★★ |
| Replication | 网络复制 | ★★★★★ |
| RepNotify | 属性复制回调 | ★★★★★ |
| RPC | 远程过程调用 | ★★★★★ |
| Client Prediction | 客户端预测 | ★★★★★ |
| Server Reconciliation | 服务器校正与客户端重演 | ★★★★★ |
| Network Smoothing | 网络平滑 | ★★★★★ |
| Lag Compensation | 延迟补偿 | ★★★★★ |
| GAS Prediction | 技能预测 | ★★★★★ |
| NetDriver | 网络驱动 | ★★★★ |
| NetConnection | 网络连接 | ★★★★ |
| ActorChannel | Actor 网络通道 | ★★★★ |
| Relevancy | 网络相关性 | ★★★★ |
| Dormancy | 网络休眠 | ★★★★ |
| Replication Graph | 复制图 | ★★★★ |
| Iris | 新一代网络复制系统 | ★★★★ |
| Session | 网络会话与房间 | ★★★★ |
| Seamless Travel | 无缝地图切换 | ★★★ |

星级表示面向 UE5 动作游戏客户端岗位的建议学习优先级。

---

# 二、UE5 的网络架构

## 2.1 Client-Server（客户端与服务器）

UE5 的标准多人游戏采用 **C/S 架构（Client-Server）和服务器权威模型（Server Authoritative）**。

假设有三名玩家组队挑战 Boss。

```mermaid
flowchart TB
    S["Server 服务器<br/>维护权威游戏世界"]

    A["客户端 A<br/>玩家 A"]
    B["客户端 B<br/>玩家 B"]
    C["客户端 C<br/>玩家 C"]

    A -->|移动、攻击请求| S
    B -->|移动、攻击请求| S
    C -->|移动、攻击请求| S

    S -->|权威状态复制| A
    S -->|权威状态复制| B
    S -->|权威状态复制| C
```

服务器负责维护权威游戏状态，各个客户端维护自己的游戏世界副本。客户端提交操作请求，服务器处理后将相关状态复制给客户端。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-overview-for-unreal-engine?utm_source=chatgpt.com)

### 客户端与服务器的职责

| 功能 | 客户端 | 服务器 |
|---|---|---|
| 玩家输入 | 采集 | 接收并校验 |
| 玩家移动 | 本地预测 | 权威模拟 |
| 技能释放 | 预测播放 | 校验与执行 |
| 攻击检测 | 可进行预测检测 | 权威判定 |
| 伤害计算 | 可预估表现 | 最终计算 |
| 血量修改 | 接收并展示 | 权威修改 |
| Boss AI | 表现与辅助模拟 | 决策与执行 |
| 掉落物 | 展示、交互请求 | 生成与归属判定 |
| 动画 | 播放 | 按逻辑需要更新 |
| 特效 | 播放 | 发送必要信息 |
| 摄像机 | 本地控制 | 通常不需要 |
| UI | 本地显示 | 提供必要数据 |

---

## 2.2 每个客户端都有一个独立的游戏世界

这是理解 UE 网络同步最重要的基础之一。

假设玩家 A、B 一起攻击 Boss。

```mermaid
flowchart TB
    subgraph Server["服务器 World"]
        SA["角色 A"]
        SB["角色 B"]
        SM["Boss<br/>HP = 800"]
    end

    subgraph ClientA["客户端 A World"]
        AA["角色 A<br/>自己"]
        AB["角色 B<br/>队友"]
        AM["Boss<br/>HP = 800"]
    end

    subgraph ClientB["客户端 B World"]
        BA["角色 A<br/>队友"]
        BB["角色 B<br/>自己"]
        BM["Boss<br/>HP = 800"]
    end

    SA --> AA
    SA --> BA
    SB --> AB
    SB --> BB
    SM --> AM
    SM --> BM
```

这里实际上存在三个 Boss 实例。

| 对象 | 所在位置 | 是否具有权威性 |
|---|---|---|
| ServerBoss | 服务器内存 | 有 |
| ClientA_Boss | 客户端 A 内存 | 无 |
| ClientB_Boss | 客户端 B 内存 | 无 |

它们拥有各自独立的内存地址。

```cpp
// 客户端 A 执行
Boss->Health -= 100;
```

这段代码只会修改客户端 A 自己内存中的 Boss 血量。

服务器和客户端 B 并不会因此发生变化。

正确的基本流程是：

1. 客户端 A 发送攻击请求。
2. 服务器执行攻击判定。
3. 服务器修改 Boss 血量。
4. 服务器复制 Boss 血量。
5. 客户端 A、B 更新血条。

**UE 网络同步的核心，就是维护多个独立游戏世界之间必要的状态一致性。**

---

## 2.3 UE5 使用帧同步还是状态同步？

UE5 常规多人游戏主要使用**服务器权威状态同步，配合客户端预测、移动重演和网络平滑**。

| 对比项 | 帧同步 | 状态同步 |
|---|---|---|
| 主要同步内容 | 输入指令 | 游戏状态 |
| 确定性要求 | 高 | 相对较低 |
| 服务器职责 | 分发输入或参与模拟 | 权威模拟和状态分发 |
| 客户端 | 根据输入模拟游戏 | 根据状态还原并预测 |
| 物理处理 | 需要考虑确定性 | 更容易接入复杂物理 |
| 中途加入 | 通常需要状态快照等机制 | 可以构建当前状态副本 |
| 常见场景 | RTS、部分格斗游戏 | MMO、FPS、开放世界动作游戏 |

UE 的 CharacterMovementComponent 虽然会发送移动输入并执行重演，但整个游戏世界通常仍采用状态复制架构。

---

# 三、UE5 的四种网络运行模式 NetMode

`ENetMode` 用于描述当前 World 的网络运行模式。

| 枚举 | 中文名称 | 是否有服务器逻辑 | 是否有本地玩家 |
|---|---|---|---|
| `NM_Standalone` | 单机模式 | 有 | 有 |
| `NM_ListenServer` | 监听服务器 | 有 | 有 |
| `NM_DedicatedServer` | 专用服务器 | 有 | 无 |
| `NM_Client` | 网络客户端 | 无权威服务器逻辑 | 通常有 | :chatgpt-content-reference{index="1"}


## 3.1 Standalone（单机模式）

游戏逻辑和游戏表现都在本地执行，不需要网络连接。

```cpp
if (GetNetMode() == NM_Standalone)
{
    // 当前是单机游戏
}
```

---

## 3.2 Listen Server（监听服务器）

一名玩家同时承担服务器和客户端的职责。

```mermaid
flowchart TB
    subgraph A["玩家 A 的电脑"]
        S["服务器逻辑"]
        P["本地玩家 A"]
        P <--> S
    end

    B["玩家 B"]
    C["玩家 C"]

    B <--> S
    C <--> S
```

例如玩家 A 创建房间，玩家 B、C 加入。

### 优点

- 无需额外部署专用游戏服务器。
- 开发及维护成本低。
- 适合小规模好友联机。

### 缺点

- 房主具有网络延迟优势。
- 房主设备需要承担服务器计算。
- 房主退出可能导致房间解散。
- 房主对运行环境具有更高控制能力。

---

## 3.3 Dedicated Server（专用服务器，DS）

独立运行的服务器进程，没有本地玩家，通常不进行画面渲染。

```mermaid
flowchart TB
    DS["Dedicated Server<br/>独立游戏服务器"]

    A["玩家 A"]
    B["玩家 B"]
    C["玩家 C"]

    A <--> DS
    B <--> DS
    C <--> DS
```

适合重视战斗公平性、持续运营和服务器权威性的多人游戏。

| 对比项 | Listen Server | Dedicated Server |
|---|---|---|
| 部署成本 | 低 | 较高 |
| 房主优势 | 存在 | 无本地房主优势 |
| 服务器稳定性 | 依赖房主 | 可独立维护 |
| 权威环境 | 玩家设备 | 服务端环境 |
| 渲染 | 需要 | 通常不需要 |
| 适用场景 | 好友联机 | 商业多人游戏 |

### C++ 常用写法

```cpp
void ACombatCharacter::PlayAttackEffect()
{
    // 专用服务器不需要播放视觉特效
    if (GetNetMode() == NM_DedicatedServer)
    {
        return;
    }

    // 播放刀光、粒子、音效
    SpawnAttackFX();
}
```

注意，DS 虽然不需要渲染画面，但战斗判定可能依赖骨骼变换，因此仍然可能需要计算动画和更新骨骼。

---

# 四、UE5 多人游戏框架 Gameplay Framework

这是 UE 网络面试中非常高频的知识点。

## 4.1 各个类分别存在于哪里？

假设使用专用服务器，两名玩家 A、B 在线。

| 类 | 服务器 | 客户端 A | 客户端 B | 主要职责 |
|---|---|---|---|---|
| GameInstance | 有 | 有 | 有 | 各自独立的全局数据 |
| GameMode | 有 | 无 | 无 | 游戏规则 |
| GameState | 有 | 有 | 有 | 全局游戏状态 |
| PlayerController A | 有 | 有 | 无 | 玩家 A 控制器 |
| PlayerController B | 有 | 无 | 有 | 玩家 B 控制器 |
| PlayerState A | 有 | 有 | 有 | 玩家 A 公共信息 |
| PlayerState B | 有 | 有 | 有 | 玩家 B 公共信息 |
| Character A | 有 | 有 | 有 | 玩家 A 角色 |
| Character B | 有 | 有 | 有 | 玩家 B 角色 |
| Boss | 有 | 有 | 有 | 怪物实体 |
| AIController | 通常有 | 通常无 | 通常无 | AI 决策 |
| HUD/UI | 无 | 有 | 有 | 本地界面 |

表中假设相关角色均在网络相关范围内，并使用常规默认复制配置。GameInstance 不自动进行网络复制，PlayerController 默认只与自己的连接相关。[Epic Developer Community](https://dev.epicgames.com/documentation/fr-fr/unreal-engine/gameplay-framework-in-unreal-engine?utm_source=chatgpt.com)

---

## 4.2 GameInstance（游戏实例）

`UGameInstance` 生命周期通常贯穿整个游戏实例，可以跨地图存在。

适合存储：

- 本地用户登录信息。
- 房间搜索结果。
- 网络连接管理。
- 本地设置。
- 跨地图临时数据。

```cpp
UCLASS()
class UMyGameInstance : public UGameInstance
{
    GENERATED_BODY()

public:

    // 本地用户ID
    FString LocalUserId;

    // 当前选择的角色
    int32 SelectedCharacterId;
};
```

需要注意：

**客户端与服务器的 GameInstance 相互独立。**

客户端修改 GameInstance 中的数据，不会自动同步到服务器。

---

## 4.3 GameMode（游戏规则）

`AGameModeBase` 只存在于服务器。

负责：

- 玩家登录。
- 出生点选择。
- 角色生成。
- 游戏开始与结束。
- 胜负判断。
- 玩家死亡与复活。
- 副本规则管理。

```cpp
void AMyGameMode::PostLogin(
    APlayerController* NewPlayer)
{
    Super::PostLogin(NewPlayer);

    // 服务器处理新玩家加入
    UE_LOG(LogTemp, Log, TEXT("玩家加入游戏"));
}
```

客户端调用：

```cpp
GetWorld()->GetAuthGameMode();
```

在普通网络客户端上会得到空指针。

因此客户端 UI 需要显示副本剩余时间时，应当读取 GameState 中复制过来的数据。

---

## 4.4 GameState（全局游戏状态）

`AGameStateBase` 由服务器创建，可以复制到客户端。

适合存储所有玩家都需要知道的信息。

```cpp
UPROPERTY(Replicated)
int32 CurrentWave;

UPROPERTY(Replicated)
float DungeonEndTime;

UPROPERTY(Replicated)
bool bBossDefeated;
```

例如多人副本中的：

- 当前怪物波次。
- 剩余时间。
- 副本阶段。
- 团队积分。
- 战斗是否结束。

### 倒计时应该如何同步？

不建议服务器每帧同步剩余时间。

可以只同步结束时间。

```cpp
// 服务器设置副本结束时间
DungeonEndTime =
    GetServerWorldTimeSeconds() + 300.0;
```

客户端：

```cpp
// 根据同步后的服务器时间计算剩余时间
double RemainingTime =
    DungeonEndTime -
    GetServerWorldTimeSeconds();

RemainingTime = FMath::Max(0.0, RemainingTime);
```

`GameState` 提供了同步服务器世界时间的机制，适合倒计时等需求。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/game-mode-and-game-state-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

这种做法能够减少网络流量。

---

## 4.5 PlayerController（玩家控制器）

主要负责：

- 接收玩家输入。
- 控制 Pawn。
- 处理玩家私有交互。
- 客户端与服务器之间的 RPC 通信。
- 管理本地 UI 和摄像机。

```mermaid
flowchart TB
    subgraph S["服务器"]
        PCA["PlayerController A"]
        PCB["PlayerController B"]
        CA["Character A"]
        CB["Character B"]
        PCA -->|Possess| CA
        PCB -->|Possess| CB
    end

    subgraph A["客户端 A"]
        AP["PlayerController A"]
        AC["Character A"]
        AB["Character B"]
        AP --> AC
    end

    subgraph B["客户端 B"]
        BP["PlayerController B"]
        BC["Character B"]
        BA["Character A"]
        BP --> BC
    end

    PCA <--> AP
    PCB <--> BP
```

### 为什么客户端 A 看不到玩家 B 的 PlayerController？

因为默认情况下，PlayerController 只复制给自己的所属连接。

客户端 A 不需要知道玩家 B 的所有输入、私有操作和控制器状态。

如果要获取队友名称，可以通过：

```cpp
APlayerState* OtherPlayerState =
    OtherCharacter->GetPlayerState();

if (OtherPlayerState)
{
    FString Name =
        OtherPlayerState->GetPlayerName();
}
```

---

## 4.6 PlayerState（玩家状态）

PlayerState 用于保存需要跨角色生命周期存在的玩家状态。

例如玩家死亡后重新生成 Character，通常仍保留 PlayerState。

```cpp
UPROPERTY(Replicated)
int32 PlayerLevel;

UPROPERTY(Replicated)
int32 TeamId;

UPROPERTY(Replicated)
int32 KillCount;
```

常见数据分配：

| 数据 | 建议存放位置 |
|---|---|
| 玩家名称 | PlayerState |
| 玩家等级 | PlayerState |
| 队伍编号 | PlayerState |
| 击杀数量 | PlayerState |
| 输入信息 | PlayerController |
| 骨骼模型 | Character |
| 移动速度 | CharacterMovementComponent |
| 当前角色血量 | Character 或 GAS AttributeSet |
| 副本剩余时间 | GameState |
| 复活规则 | GameMode |

对于存在频繁切换角色、死亡复活的动作游戏，也可以将 ASC（Ability System Component，技能系统组件）放在 PlayerState 上，使部分技能和属性状态独立于 Character 存在。

---

# 五、玩家是如何加入游戏的？

## 5.1 Session（会话系统）

Session 在多人游戏中主要负责房间的创建、发现、加入与管理。

常见接口：

| 接口 | 作用 |
|---|---|
| `CreateSession` | 创建房间 |
| `FindSessions` | 搜索房间 |
| `JoinSession` | 加入房间 |
| `GetResolvedConnectString` | 获取连接地址 |
| `DestroySession` | 销毁会话 |
| `ClientTravel` | 客户端前往指定地址 |
| `ServerTravel` | 服务器带领客户端切换地图 |

以传统 Online Subsystem 为例，加入 Session 成功后，可以获取连接地址，再通过 `ClientTravel` 建立游戏连接。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/online-subsystem-session-interface-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

## 5.2 玩家进入游戏的主要流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant O as 会话或匹配服务
    participant S as 游戏服务器
    participant G as GameMode

    C->>O: 搜索、加入房间
    O-->>C: 返回服务器连接信息
    C->>S: ClientTravel 建立连接
    S->>G: PreLogin
    G->>G: 校验玩家是否允许进入
    S->>G: Login
    G->>G: 创建 PlayerController
    S->>G: PostLogin
    G->>G: HandleStartingNewPlayer
    G->>G: RestartPlayer
    G->>G: 生成 Pawn 并 Possess
    S-->>C: 复制角色与初始游戏状态
```

GameMode 的重要函数如下。

| 函数 | 中文解释 |
|---|---|
| `PreLogin` | 登录之前，判断玩家是否允许进入 |
| `Login` | 执行登录并创建控制器 |
| `PostLogin` | 登录成功后的处理 |
| `HandleStartingNewPlayer` | 处理新玩家进入游戏 |
| `RestartPlayer` | 启动角色生成流程 |
| `ChoosePlayerStart` | 选择出生点 |
| `SpawnDefaultPawnFor` | 创建默认 Pawn |
| `Possess` | 控制器占有 Pawn |
| `Logout` | 玩家离开 |

`PostLogin` 是官方明确指出可以安全地在对应 PlayerController 上调用复制函数的第一个位置。具体生成角色的时机还可能受观战、比赛状态、无缝切换等因素影响。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/game-mode-and-game-state-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 六、Authority、Role、Ownership 详解

这是 UE5 网络中最容易混淆的三个概念。

## 6.1 Authority（权威性）

表示当前 Actor 实例是否拥有该 Actor 的权威控制权。

```cpp
if (HasAuthority())
{
    // 当前Actor具有权威性
    // 常规复制角色的服务器逻辑
}
```

通常用于：

```cpp
void AEnemy::ApplyDamage(float Damage)
{
    if (!HasAuthority())
    {
        return;
    }

    // 只有权威端可以修改正式血量
    Health -= Damage;
}
```

### HasAuthority() 是否等于当前是服务器？

不完全相等。

客户端自己生成的一个不参与网络复制的本地 Actor，也可能具有 `ROLE_Authority`。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/actor-role-and-remote-role-in-unreal-engine?utm_source=chatgpt.com)

如果要判断当前 World 是否是网络客户端，应使用：

```cpp
GetNetMode() == NM_Client
```

---

## 6.2 Role（网络角色）

UE5 中常见的四种网络角色。

| 网络角色 | 中文名称 | 含义 |
|---|---|---|
| `ROLE_None` | 无网络角色 | 没有对应的网络角色 |
| `ROLE_SimulatedProxy` | 模拟代理 | 根据服务器状态进行模拟 |
| `ROLE_AutonomousProxy` | 自主代理 | 本地控制，支持预测 |
| `ROLE_Authority` | 权威角色 | 拥有权威状态 |

假设玩家 A 和 B 联机。

| Actor | 服务器 | 客户端 A | 客户端 B |
|---|---|---|---|
| Character A | Authority | AutonomousProxy | SimulatedProxy |
| Character B | Authority | SimulatedProxy | AutonomousProxy |
| Boss | Authority | SimulatedProxy | SimulatedProxy |

```cpp
switch (GetLocalRole())
{
case ROLE_Authority:
    // 权威逻辑
    break;

case ROLE_AutonomousProxy:
    // 自己控制的网络角色
    // 执行本地移动预测
    break;

case ROLE_SimulatedProxy:
    // 其他玩家、怪物等
    // 根据服务器状态进行模拟
    break;

default:
    break;
}
```

---

## 6.3 IsLocallyControlled（是否由本地控制）

对于 Pawn 或 Character，经常使用：

```cpp
if (IsLocallyControlled())
{
    // 处理本地控制逻辑
}
```

例如：

- 输入。
- 摄像机。
- 本地操作反馈。
- 本地技能预测。

注意，服务器控制的 AI Pawn 也可能返回 `true`。如果限定为本地玩家，还需要结合 `IsPlayerControlled()` 等条件。

### 三种判断的区别

| 判断 | 实际含义 |
|---|---|
| `HasAuthority()` | 当前 Actor 是否具有权威性 |
| `IsLocallyControlled()` | 当前 Pawn 是否由本地控制器控制 |
| `GetNetMode()` | 当前 World 的网络运行模式 |

监听服务器上的房主角色：

```cpp
HasAuthority()        // true
IsLocallyControlled() // true
```

普通客户端自己的角色：

```cpp
HasAuthority()        // false
IsLocallyControlled() // true
```

普通客户端看到的队友：

```cpp
HasAuthority()        // false
IsLocallyControlled() // false
```

---

## 6.4 Ownership（网络所有权）

Ownership 用于确定一个 Actor 归属于哪条客户端连接。

它直接影响：

- Server RPC 是否能够成功发送。
- Client RPC 应该发给哪个客户端。
- 仅拥有者属性复制。
- Actor 网络相关性。

典型的所有权关系如下。

```mermaid
flowchart TB
    NC["NetConnection<br/>玩家 A 的连接"]
    PC["PlayerController A"]
    CH["Character A"]
    W["Weapon 武器"]
    SK["SkillActor 技能对象"]

    NC --> PC
    PC -->|拥有| CH
    CH -->|拥有| W
    CH -->|拥有| SK
```

服务器创建武器时可以设置：

```cpp
FActorSpawnParameters Params;

// 将角色设置为武器的Owner
Params.Owner = this;

AWeapon* Weapon =
    GetWorld()->SpawnActor<AWeapon>(
        WeaponClass,
        GetActorTransform(),
        Params
    );
```

武器通过 Owner 链关联到 PlayerController，进而关联到拥有该玩家控制器的网络连接。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/actor-owner-and-owning-connection-in-unreal-engine?utm_source=chatgpt.com)

### 高频面试题：为什么客户端不能直接调用 Boss 的 Server RPC？

假设玩家攻击 Boss。

错误设计：

```cpp
// 客户端直接调用Boss的服务器RPC
Boss->ServerTakeDamage(100);
```

Boss 通常不存在属于玩家 A 的 Owning Connection，因此该远程调用会被丢弃。

正确设计：

```cpp
// 从玩家自己拥有的Character发起请求
MyCharacter->ServerRequestAttack();
```

服务器收到请求后再检测 Boss。

```mermaid
sequenceDiagram
    participant C as 客户端角色
    participant S as 服务器角色
    participant B as 服务器Boss

    C->>S: ServerRequestAttack
    S->>S: 校验攻击条件
    S->>S: 执行攻击检测
    S->>B: 调用伤害函数
    B->>B: 修改权威血量
    B-->>C: 属性复制
```

**Ownership 决定客户端能通过哪个对象向服务器发起操作，Authority 决定谁维护最终权威状态。**

---

# 七、Replication（网络复制）详解

Replication 是 UE5 网络多人游戏的核心机制。

主要包含：

1. Actor 创建与销毁复制。
2. 属性复制。
3. 移动复制。
4. 组件及子对象复制。
5. RPC 通信。

---

## 7.1 Actor 创建与销毁复制

假设服务器生成一个火球。

```cpp
AFireBall::AFireBall()
{
    // 开启Actor网络复制
    bReplicates = true;

    // 开启移动复制
    SetReplicateMovement(true);
}
```

服务器：

```cpp
if (HasAuthority())
{
    GetWorld()->SpawnActor<AFireBall>(
        FireBallClass,
        SpawnLocation,
        SpawnRotation
    );
}
```

```mermaid
sequenceDiagram
    participant S as 服务器
    participant A as 客户端 A
    participant B as 客户端 B

    S->>S: SpawnActor 创建火球
    S-->>A: 复制火球初始状态
    S-->>B: 复制火球初始状态

    A->>A: 创建本地火球副本
    B->>B: 创建本地火球副本

    S-->>A: 更新移动状态
    S-->>B: 更新移动状态

    S->>S: Destroy
    S-->>A: 通知销毁
    S-->>B: 通知销毁
```

客户端自行生成的普通本地 Actor 不会自动反向复制给服务器。

实际项目中，还可以使用客户端预测生成火球，随后与服务器生成的权威火球进行匹配，避免玩家感觉释放延迟。

---

## 7.2 属性复制 Replicated

假设需要同步角色血量。

### 头文件

```cpp
UCLASS()
class ACombatCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    ACombatCharacter();

    virtual void GetLifetimeReplicatedProps(
        TArray<FLifetimeProperty>& OutLifetimeProps
    ) const override;

    // 需要同步的属性
    UPROPERTY(Replicated)
    float Health = 1000.0f;
};
```

### CPP 文件

```cpp
#include "CombatCharacter.h"
#include "Net/UnrealNetwork.h"

ACombatCharacter::ACombatCharacter()
{
    // 开启Actor复制
    bReplicates = true;
}

void ACombatCharacter::GetLifetimeReplicatedProps(
    TArray<FLifetimeProperty>& OutLifetimeProps
) const
{
    Super::GetLifetimeReplicatedProps(
        OutLifetimeProps
    );

    // 注册需要进行网络复制的属性
    DOREPLIFETIME(ACombatCharacter, Health);
}
```

服务器修改：

```cpp
if (HasAuthority())
{
    Health -= 100.0f;
}
```

引擎会在符合复制条件的网络更新中，将属性变化发送给客户端。

### 属性复制的几个特点

- 标准属性复制方向是服务器到客户端。
- 客户端修改属性不会自动上传。
- 普通属性没有发生变化时，通常不需要发送该属性值。
- 可以针对不同客户端设置复制条件。
- 属性变化不一定立即发送。
- 客户端不保证收到每一次中间变化。

---

## 7.3 RepNotify（属性复制通知）

假设血量发生变化时，需要刷新 UI。

可以使用 `ReplicatedUsing`。

```cpp
UPROPERTY(ReplicatedUsing = OnRep_Health)
float Health = 1000.0f;

UFUNCTION()
void OnRep_Health(float OldHealth);
```

```cpp
void ACombatCharacter::OnRep_Health(float OldHealth)
{
    // 收到复制数据后触发

    UE_LOG(
        LogTemp,
        Log,
        TEXT("血量从 %f 变为 %f"),
        OldHealth,
        Health
    );

    // 更新本地血条
    RefreshHealthUI();
}
```

同时仍然需要注册属性：

```cpp
DOREPLIFETIME(ACombatCharacter, Health);
```

### 底层执行流程

```mermaid
flowchart TB
    A["服务器修改 Health"] --> B["进入网络复制更新"]
    B --> C["检查属性变化和复制条件"]
    C --> D["网络序列化"]
    D --> E["发送网络数据"]
    E --> F["客户端反序列化"]
    F --> G["更新客户端 Health"]
    G --> H["执行 OnRep_Health"]
    H --> I["刷新血条 UI"]
```

C++ 中服务器直接给属性赋值，通常不会自动调用自己的 `OnRep`。因此监听服务器房主的 UI 也需要通过公共处理函数等方式更新。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/replicate-actor-properties-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

推荐写法：

```cpp
void ACombatCharacter::SetHealth(float NewHealth)
{
    if (!HasAuthority())
    {
        return;
    }

    const float OldHealth = Health;

    Health = FMath::Clamp(
        NewHealth,
        0.0f,
        MaxHealth
    );

    // 服务器本地也处理状态变化
    HandleHealthChanged(OldHealth);
}

void ACombatCharacter::OnRep_Health(float OldHealth)
{
    // 客户端收到复制后处理
    HandleHealthChanged(OldHealth);
}
```

---

## 7.4 属性复制会同步每一次变化吗？

不会。

假设服务器在两次网络更新之间执行：

```cpp
Health = 900;
Health = 800;
Health = 700;
```

客户端完全可能只收到：

```text
1000 → 700
```

因此不能依赖 `OnRep_Health()` 的调用次数统计攻击次数。

更极端的情况：

```cpp
bIsAttacking = true;
bIsAttacking = false;
```

如果两次修改发生在一次有效复制之前，客户端可能根本看不到 `true`。

### 应该如何设计？

| 需求 | 推荐方式 |
|---|---|
| 当前血量 | 属性复制 |
| 当前是否死亡 | 属性复制 |
| 当前装备 | 属性复制 |
| 当前 Boss 阶段 | 属性复制 |
| 一次刀光 | RPC 或 GameplayCue |
| 一次爆炸 | RPC 或 GameplayCue |
| 必须保留的多次战斗记录 | 带序号的事件记录或复制数组 |
| 持续技能动作 | 复制技能状态、编号及开始时间 |

**属性复制适合表达当前状态，RPC 适合表达一次操作或事件。**

---

## 7.5 条件复制 Conditional Replication

有些数据只需要同步给特定玩家。

例如玩家自己的背包。

```cpp
DOREPLIFETIME_CONDITION(
    ACombatCharacter,
    InventoryData,
    COND_OwnerOnly
);
```

常用条件：

| 条件 | 中文解释 | 使用场景 |
|---|---|---|
| `COND_None` | 无额外限制 | 血量 |
| `COND_OwnerOnly` | 只同步给拥有者 | 背包、私有属性 |
| `COND_SkipOwner` | 跳过拥有者 | 已经本地预测的部分表现 |
| `COND_InitialOnly` | 初始复制时发送 | 固定初始化信息 |
| `COND_SimulatedOnly` | 只同步给模拟代理 | 远端角色数据 |
| `COND_AutonomousOnly` | 只同步给自主代理 | 特定自主代理数据 |
| `COND_Custom` | 自定义激活条件 | 特殊状态数据 |

例如：

```cpp
// 自己的背包仅自己接收
DOREPLIFETIME_CONDITION(
    AMyCharacter,
    Inventory,
    COND_OwnerOnly
);

// 已进行本地预测的部分表现数据跳过拥有者
DOREPLIFETIME_CONDITION(
    AMyCharacter,
    CosmeticAimOffset,
    COND_SkipOwner
);
```

注意，使用 `SkipOwner` 时需要考虑预测失败后的纠正方式。

---

## 7.6 ActorComponent 怎么进行网络复制？

例如战斗组件。

```cpp
UCombatComponent::UCombatComponent()
{
    // 默认开启组件复制
    SetIsReplicatedByDefault(true);
}
```

```cpp
void UCombatComponent::GetLifetimeReplicatedProps(
    TArray<FLifetimeProperty>& OutLifetimeProps
) const
{
    Super::GetLifetimeReplicatedProps(
        OutLifetimeProps
    );

    DOREPLIFETIME(
        UCombatComponent,
        CombatState
    );
}
```

同时组件所属的 Actor 也需要开启网络复制。

普通 UObject 则需要通过 Actor 或组件的复制子对象机制接入网络系统，单独添加 `UPROPERTY(Replicated)` 并不能让任意 UObject 自动独立联网。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/replicating-uobjects-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 八、RPC 远程过程调用详解

RPC 的全称是 Remote Procedure Call。

它允许在一台机器调用函数，让对应的远程实例执行函数。

## 8.1 三种最常用的 RPC

| 类型 | 中文名称 | 常见执行方向 |
|---|---|---|
| `Server` | 服务器 RPC | 客户端 → 服务器 |
| `Client` | 客户端 RPC | 服务器 → 所属客户端 |
| `NetMulticast` | 网络多播 RPC | 服务器 → 服务器及相关客户端 |

```mermaid
sequenceDiagram
    participant A as 客户端 A
    participant S as 服务器
    participant B as 客户端 B

    A->>S: Server RPC 攻击请求
    S->>S: 校验并执行攻击
    S-->>A: Client RPC 私有反馈
    S-->>A: Multicast 攻击特效
    S-->>B: Multicast 攻击特效
```

---

## 8.2 Server RPC

例如玩家释放技能。

### 头文件

```cpp
UFUNCTION(Server, Reliable)
void ServerCastSkill(int32 SkillId);
```

### CPP

```cpp
void ACombatCharacter::ServerCastSkill_Implementation(
    int32 SkillId)
{
    // 服务器校验是否允许释放技能
    if (!CanCastSkill(SkillId))
    {
        return;
    }

    // 服务器实际执行技能
    ExecuteSkill(SkillId);
}
```

客户端调用：

```cpp
ServerCastSkill(1001);
```

服务器应该校验：

- 玩家是否拥有技能。
- 技能是否处于冷却。
- 能量是否足够。
- 是否处于死亡状态。
- 是否处于眩晕状态。
- 当前动作是否可以取消。
- 请求频率是否合理。
- 目标、方向、距离是否合法。

---

## 8.3 Client RPC

服务器通知特定客户端。

```cpp
UFUNCTION(Client, Reliable)
void ClientShowReward(int32 ItemId);
```

```cpp
void ACombatPlayerController::
    ClientShowReward_Implementation(int32 ItemId)
{
    // 只有对应玩家显示奖励界面
    ShowRewardUI(ItemId);
}
```

适合：

- 私有操作反馈。
- 技能释放失败提示。
- 任务奖励弹窗。
- 特定玩家的界面通知。

正式奖励数据仍应由服务器维护。

---

## 8.4 NetMulticast RPC

服务器通知相关客户端播放表现。

```cpp
UFUNCTION(NetMulticast, Unreliable)
void MulticastPlayHitFX(FVector HitLocation);
```

```cpp
void ACombatCharacter::
    MulticastPlayHitFX_Implementation(
        FVector HitLocation)
{
    if (GetNetMode() == NM_DedicatedServer)
    {
        return;
    }

    // 本地播放受击特效
    SpawnHitFX(HitLocation);
}
```

### 高频误区

客户端调用 NetMulticast 会发生什么？

```cpp
// 客户端调用
MulticastPlayHitFX(Location);
```

通常只在调用它的本地客户端执行，无法借此直接广播给其他玩家。

服务器调用 NetMulticast，才会向该 Actor 相关的客户端进行多播。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/remote-procedure-calls-in-unreal-engine?utm_source=chatgpt.com)

---

## 8.5 RPC 的执行规则

下面是最需要记住的情况。

| 调用位置 | RPC 类型 | Actor 所有权 | 执行结果 |
|---|---|---|---|
| 客户端 A | Server | 属于 A | 服务器执行 |
| 客户端 A | Server | 属于 B | 丢弃 |
| 客户端 A | Server | 无所属客户端 | 丢弃 |
| 服务器 | Server | 任意 | 服务器执行 |
| 服务器 | Client | 属于 A | 客户端 A 执行 |
| 服务器 | Client | 无所属客户端 | 服务器本地执行 |
| 服务器 | Multicast | 任意 | 服务器及相关客户端 |
| 客户端 A | Multicast | 任意 | 客户端 A 本地执行 |

---

## 8.6 Reliable 和 Unreliable

### Reliable（可靠 RPC）

```cpp
UFUNCTION(Server, Reliable)
void ServerEquipWeapon(int32 WeaponId);
```

引擎提供确认、重传和相应的顺序保证。

适合：

- 低频技能操作。
- 装备切换请求。
- 重要交互。
- 购买请求。
- 复活请求。

### Unreliable（不可靠 RPC）

```cpp
UFUNCTION(Server, Unreliable)
void ServerUpdateAim(FRotator Rotation);
```

允许丢失，不提供可靠重传保证。

适合：

- 高频瞄准方向更新。
- 可丢失的音效。
- 临时粒子特效。
- 有专门丢包恢复机制的移动数据。

| 对比项 | Reliable | Unreliable |
|---|---|---|
| 丢包重传 | 有 | 无自动可靠重传 |
| 顺序保证 | 同一 Actor 的可靠 RPC 有保证 | 不保证 |
| 网络开销 | 相对较高 | 相对较低 |
| 可能产生等待阻塞 | 会 | 不因自身可靠重传等待 |
| 适合每帧调用 | 不建议 | 仍需控制频率 |

### 为什么不能每帧使用 Reliable RPC？

```cpp
void AMyCharacter::Tick(float DeltaTime)
{
    // 严重不推荐
    ServerUpdatePosition(GetActorLocation());
}
```

假设每秒发送 60 次可靠 RPC，遇到网络丢包后，之前的可靠消息需要重传并确认，后续可靠消息可能排队等待。

严重情况下可能出现：

- 网络延迟持续增大。
- 可靠缓冲区溢出。
- 连接断开。

---

## 8.7 RPC 与属性复制有没有顺序保证？

这是一个高级面试题。

```cpp
Health = 0;

MulticastPlayDeath();
```

客户端执行：

```cpp
void AEnemy::MulticastPlayDeath_Implementation()
{
    // 此时Health是否一定已经等于0？
}
```

答案是**不一定**。

同时，两个不同属性的 `OnRep` 调用顺序也没有确定性保证。不同 Actor 之间的可靠 RPC 同样不能依赖全局调用顺序。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/replicated-object-execution-order-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

解决方案：

- 由死亡状态的 OnRep 驱动死亡表现。
- RPC 携带执行表现所需的数据。
- 将强相关数据放入同一个复制结构体。
- 引入状态版本号或事件序号处理依赖关系。

例如：

```cpp
USTRUCT(BlueprintType)
struct FCombatState
{
    GENERATED_BODY()

    UPROPERTY()
    float Health = 1000.0f;

    UPROPERTY()
    bool bIsDead = false;

    UPROPERTY()
    int32 StateVersion = 0;
};

UPROPERTY(ReplicatedUsing = OnRep_CombatState)
FCombatState CombatState;
```

---

# 九、UE5 底层网络复制源码原理

前面讲的是如何使用网络功能，下面进入引擎底层。

## 9.1 核心网络类

| 类 | 中文解释 | 主要职责 |
|---|---|---|
| `UNetDriver` | 网络驱动 | 管理网络收发与复制调度 |
| `UIpNetDriver` | IP 网络驱动 | 基于 IP 的网络通信 |
| `UNetConnection` | 网络连接 | 管理一个远程连接 |
| `UChannel` | 网络通道 | 管理逻辑通信通道 |
| `UActorChannel` | Actor 通道 | 管理特定 Actor 的复制 |
| `FObjectReplicator` | 对象复制器 | 处理对象属性等复制 |
| `FRepLayout` | 属性复制布局 | 描述复制属性及序列化处理 |
| `FOutBunch` | 待发送数据块 | 保存要发送的通道数据 |
| `FInBunch` | 接收数据块 | 保存收到的通道数据 |
| `FNetworkGUID` | 网络对象标识 | 跨机器标识网络对象 |

以下调用链重点针对传统 Generic Replication System。

## 9.2 NetDriver、Connection、Channel 的关系

```mermaid
flowchart TB
    W["UWorld"] --> N["UNetDriver"]

    N --> A["NetConnection A"]
    N --> B["NetConnection B"]

    A --> A1["ActorChannel<br/>角色 A"]
    A --> A2["ActorChannel<br/>角色 B"]
    A --> A3["ActorChannel<br/>Boss"]

    B --> B1["ActorChannel<br/>角色 A"]
    B --> B2["ActorChannel<br/>角色 B"]
    B --> B3["ActorChannel<br/>Boss"]

    A3 --> R["FObjectReplicator"]
    R --> L["FRepLayout"]
```

### NetDriver

服务器通常通过 NetDriver 管理多个客户端连接。

```cpp
// 概念示意
TArray<UNetConnection*> ClientConnections;
```

客户端通常拥有连接服务器的连接对象。

```cpp
UNetConnection* ServerConnection;
```

### NetConnection

代表一个网络连接。

负责管理：

- 网络数据收发。
- 数据包序号。
- 网络确认。
- 丢包与可靠消息重传。
- 网络通道。
- 连接带宽。
- 延迟统计。

### ActorChannel

负责一个 Actor 在特定网络连接上的复制。

例如同一个 Boss：

- 在玩家 A 的连接中有自己的 ActorChannel。
- 在玩家 B 的连接中有自己的 ActorChannel。

所以同一个 Boss 可以对不同玩家拥有不同的复制进度和复制内容。

---

## 9.3 服务器属性复制源码调用链

```mermaid
flowchart TB
    A["UWorld::Tick"] --> B["UNetDriver::TickFlush"]
    B --> C["ServerReplicateActors"]
    C --> D["收集需要考虑复制的Actor"]
    D --> E["遍历客户端连接"]
    E --> F["相关性与优先级判断"]
    F --> G["UActorChannel::ReplicateActor"]
    G --> H["FObjectReplicator"]
    H --> I["FRepLayout::ReplicateProperties"]
    I --> J["序列化到网络数据块"]
    J --> K["NetConnection 发送数据包"]
```

其中 `UNetDriver::ServerReplicateActors` 和 `UActorChannel::ReplicateActor` 是传统 Actor 复制流程的重要入口。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/detailed-actor-replication-flow-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 简化伪代码

```cpp
void ServerReplicateActors()
{
    // 收集本轮有资格更新的Actor
    BuildConsiderList();

    // 遍历所有客户端连接
    for (UNetConnection* Connection : Connections)
    {
        // 根据该客户端的情况筛选和排序
        BuildPriorityList(Connection);

        for (AActor* Actor : PriorityList)
        {
            // 是否与当前客户端相关
            if (!IsRelevant(Actor, Connection))
            {
                continue;
            }

            // 检查连接带宽
            if (IsConnectionSaturated(Connection))
            {
                break;
            }

            // 查找或创建Actor通道
            UActorChannel* Channel =
                FindOrCreateChannel(
                    Actor,
                    Connection
                );

            // 执行Actor复制
            Channel->ReplicateActor();
        }
    }
}
```

这是用于理解职责的简化伪代码，实际引擎还有休眠、连接更新预算、已有通道维护等分支。

---

## 9.4 引擎怎么知道属性发生了变化？

假设 Actor 有三个复制属性。

```cpp
UPROPERTY(Replicated)
float Health;

UPROPERTY(Replicated)
float Mana;

UPROPERTY(Replicated)
int32 Level;
```

传统轮询复制可以抽象理解为引擎维护历史比较状态，并记录哪些属性发生过变化。

| 属性 | 之前的值 | 当前值 | 是否变化 |
|---|---:|---:|---|
| Health | 1000 | 800 | 是 |
| Mana | 100 | 100 | 否 |
| Level | 10 | 10 | 否 |

本轮可能只需要实际序列化 Health 的变化。

```cpp
// 原理示意，非引擎真实源码
if (CurrentHealth != ShadowHealth)
{
    MarkPropertyDirty(HealthProperty);
}
```

实际实现还需要结合属性比较结果、每个连接的发送历史、确认状态和复制条件。

### Push Model（推送模型）

当存在大量很少变化的属性时，持续轮询比较会消耗 CPU。

Push Model 允许游戏逻辑主动标记属性变化。

```cpp
#include "Net/Core/PushModel/PushModel.h"

void AMyCharacter::SetHealth(float NewValue)
{
    if (!HasAuthority() || Health == NewValue)
    {
        return;
    }

    Health = NewValue;

    // 主动告诉复制系统该属性发生变化
    MARK_PROPERTY_DIRTY_FROM_NAME(
        AMyCharacter,
        Health,
        this
    );
}
```

对应属性需要使用 Push Model 参数注册，并正确配置项目中的推送复制支持。

---

## 9.5 为什么网络可以同步 Actor 指针？

假设服务器同步：

```cpp
UPROPERTY(Replicated)
AActor* CurrentTarget;
```

服务器和客户端内存地址不同。

例如：

| 机器 | Boss 内存地址（示意） |
|---|---|
| 服务器 | `0x1000` |
| 客户端 A | `0x3000` |
| 客户端 B | `0x5000` |

直接发送内存地址没有意义。

传统复制系统通过网络对象标识建立映射，可以抽象成：

| 网络标识 NetGUID | 服务器对象 | 客户端对象 |
|---|---|---|
| 101 | Character A | Character A 副本 |
| 102 | Character B | Character B 副本 |
| 103 | Boss | Boss 副本 |

服务器发送目标对应的网络标识，客户端解析为本地对象引用。

如果目标对象尚未复制到客户端，引用可能暂时无法解析，因此需要考虑对象初始化时序。

---

# 十、CharacterMovementComponent 角色移动网络同步

这是动作游戏网络开发中最重要的模块之一。

简称 CMC。

## 10.1 为什么不能等待服务器返回后再移动？

假设 RTT（Round Trip Time，网络往返延迟）为 100ms。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>C: 玩家按下 W
    C->>S: 发送移动请求
    Note over C,S: 上行约 50ms
    S->>S: 计算移动
    S-->>C: 返回移动结果
    Note over C,S: 下行约 50ms
    C->>C: 开始显示移动
```

玩家按下 W 后，需要等待约 100ms 才能看见角色移动。

对于动作游戏会产生明显的操作迟滞。

因此需要客户端预测。

---

## 10.2 Client Prediction（客户端预测）

玩家输入后，客户端立即执行本地移动模拟，同时把必要的移动数据发送给服务器。

```mermaid
sequenceDiagram
    participant C as 本地客户端
    participant S as 服务器
    participant O as 其他客户端

    C->>C: 接收玩家输入
    C->>C: 立即预测移动
    C->>C: 保存 SavedMove
    C->>S: ServerMovePacked

    S->>S: 根据输入重新模拟
    S->>S: 检查位置误差

    alt 误差在允许范围内
        S-->>C: 确认移动
    else 误差过大
        S-->>C: 返回权威纠正状态
        C->>C: 恢复并重放未确认移动
    end

    S-->>O: 复制角色移动状态
    O->>O: 模拟与网络平滑
```

---

## 10.3 CMC 底层源码调用链

### 自主代理客户端

```mermaid
flowchart TB
    A["TickComponent"] --> B["ClientUpdatePositionAfterServerUpdate"]
    B --> C["处理输入与加速度"]
    C --> D["ReplicateMoveToServer"]
    D --> E["创建 FSavedMove_Character"]
    E --> F["PerformMovement"]
    F --> G["记录移动结果"]
    G --> H["SavedMoves 队列"]
    H --> I["CallServerMovePacked"]
    I --> J["发送移动RPC"]
```

### 服务器

```mermaid
flowchart TB
    A["接收 ServerMovePacked"] --> B["解析移动数据"]
    B --> C["ServerMove_HandleMoveData"]
    C --> D["处理移动时间戳"]
    D --> E["MoveAutonomous"]
    E --> F["PerformMovement"]
    F --> G["检查客户端位置误差"]
    G --> H{"是否需要纠正"}
    H -->|否| I["确认移动"]
    H -->|是| J["生成纠正数据"]
```

UE5 使用打包移动数据的方式，通过 `CallServerMovePacked` 等接口压缩和传输移动信息，并且支持扩展自定义移动数据。不同 UE5 小版本内部调用细节可能有所变化。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine?utm_source=chatgpt.com)

---

## 10.4 FSavedMove_Character 是什么？

`FSavedMove_Character` 用于保存客户端已经执行过的移动记录。

可以概念化为：

```cpp
// 教学用简化结构
struct FMySavedMove
{
    // 移动时间戳
    float TimeStamp;

    // 移动时间长度
    float DeltaTime;

    // 输入加速度
    FVector Acceleration;

    // 起始位置
    FVector StartLocation;

    // 结束位置
    FVector EndLocation;

    // 起始速度
    FVector StartVelocity;

    // 是否跳跃、蹲伏等
    uint8 CompressedFlags;

    // 移动模式
    uint8 MovementMode;
};
```

客户端维护移动记录队列。

| 移动编号 | 时间戳 | 预测位置 | 状态 |
|---|---:|---:|---|
| M8 | 0.80 | 9.4m | 已确认 |
| M9 | 0.85 | 9.7m | 已确认 |
| M10 | 0.90 | 10.0m | 等待确认 |
| M11 | 0.95 | 10.3m | 等待确认 |
| M12 | 1.00 | 10.6m | 等待确认 |

实际引擎主要通过时间戳等信息匹配移动记录，这里的编号方便理解。

保存历史数据是为了在服务器纠正后重新模拟。

---

## 10.5 服务器校正与 Replay（移动重演）

假设：

- 客户端在 M10 时预测位置是 10 米。
- 服务器在 M10 时计算位置是 9.5 米。
- 客户端接到纠正消息时已经移动到了 M12。
- M11、M12 各移动了 0.3 米。

可以通过下面的步骤观察角色位置如何变化。



客户端恢复 M10 的权威状态，再重新模拟 M11 和 M12，示例中的最终位置为 **10.1 米**。实际重演还会重新计算速度、碰撞、加速度和移动模式等信息。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine?utm_source=chatgpt.com)

### 简化原理

```cpp
void ApplyServerCorrection(
    const FServerCorrection& Correction)
{
    // 1. 恢复服务器返回的权威位置
    SetActorLocation(Correction.Location);

    // 2. 恢复权威速度
    Velocity = Correction.Velocity;

    // 3. 恢复移动模式
    RestoreMovementMode(Correction.MoveMode);

    // 4. 删除已经确认的历史移动
    RemoveAcknowledgedMoves(
        Correction.TimeStamp
    );

    // 5. 重演剩余未确认移动
    for (const FMySavedMove& Move : SavedMoves)
    {
        RestoreInput(Move);

        PerformMovement(Move.DeltaTime);
    }
}
```

实际 CMC 有专门的状态恢复、移动准备和重演代码，不应在工程中直接用这段伪代码替换。

---

## 10.6 为什么 ServerMove 使用 Unreliable？

这是高频面试题。

因为移动数据发送频率很高。

如果每个移动数据包都使用 Reliable，一次丢包可能导致后续移动消息排队等待。

CMC 自身具有：

- 移动历史缓存。
- 移动记录确认。
- 部分旧移动补发。
- 移动合并。
- 服务器纠正。
- 客户端重演。

因此可以使用不可靠 RPC 配合专门设计的移动恢复机制。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine?utm_source=chatgpt.com)

---

# 十一、Network Smoothing（网络平滑）

## 11.1 为什么需要网络平滑？

假设：

- 客户端渲染帧率为 60 FPS。
- 远端角色有效状态更新频率为 10Hz。
- 每隔约 100ms 收到一次位置。

如果每次收到位置都直接将角色显示到新位置，就会产生明显跳动。

因此需要利用模拟和插值等方式平滑显示。

## 11.2 插值 Interpolation

已知两个位置：

- A 点位置为 10。
- B 点位置为 20。

线性插值公式：

\[
P(t)=A+(B-A)t
\]

其中：

- \(A\) 为起点。
- \(B\) 为终点。
- \(t\) 为插值比例，范围通常是 0～1。

| 插值比例 | 显示位置 |
|---:|---:|
| 0 | 10 |
| 0.25 | 12.5 |
| 0.5 | 15 |
| 0.75 | 17.5 |
| 1 | 20 |

```cpp
FVector SmoothPosition = FMath::Lerp(
    StartPosition,
    TargetPosition,
    Alpha
);
```

## 11.3 外推 Extrapolation

当最新网络数据还没有到达时，可以利用已有速度推测位置。

\[
P_{future}=P_{current}+V\Delta t
\]

```cpp
FVector PredictedPosition =
    LastPosition + LastVelocity * DeltaTime;
```

缺点是角色突然停止、转向或发生碰撞时，可能预测错误。

| 对比项 | 插值 | 外推 |
|---|---|---|
| 使用数据 | 已知状态之间 | 当前已知状态之后 |
| 平滑程度 | 通常较好 | 依赖运动规律 |
| 额外显示延迟 | 缓冲插值通常存在 | 可以减少 |
| 错误风险 | 相对较低 | 相对较高 |
| 适用情况 | 远端角色平滑 | 短时间缺少更新 |

---

## 11.4 UE5 的 CMC 如何平滑其他玩家？

模拟代理常见的处理流程：

```mermaid
flowchart TB
    A["收到服务器移动状态"] --> B["OnRep_ReplicatedMovement"]
    B --> C["应用网络移动信息"]
    C --> D["SimulatedTick"]
    D --> E["SimulateMovement"]
    E --> F["SmoothClientPosition"]
    F --> G["更新角色视觉表现"]
```

常见平滑模式：

| 模式 | 中文解释 |
|---|---|
| `Disabled` | 禁用平滑 |
| `Linear` | 线性平滑 |
| `Exponential` | 指数平滑 |
| `Replay` | 回放相关平滑模式，视版本而定 |

CMC 的模拟代理会依据最新移动数据继续进行简化模拟，并通过 `SmoothClientPosition` 等函数处理平滑。它的实现比简单的位置快照 Lerp 更复杂。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine?utm_source=chatgpt.com)

---

## 11.5 逻辑位置和视觉位置不一致，攻击检测用哪个？

这是动作游戏中特别重要的问题。

假设：

| 对象 | 位置 |
|---|---:|
| 服务器权威位置 | 9.5m |
| 客户端逻辑胶囊体 | 9.5m |
| 客户端平滑后的 Mesh | 10m |

此时角色模型可能还在移动到胶囊体对应的位置。

```mermaid
flowchart TB
    A["服务器权威位置<br/>9.5m"]

    B["客户端 Capsule<br/>逻辑位置 9.5m"]
    C["客户端 SkeletalMesh<br/>视觉位置 10m"]

    A -->|状态纠正| B
    B -->|平滑视觉偏移| C

    B --> D["移动、逻辑碰撞"]
    C --> E["动画、刀光、视觉表现"]
```

推荐按照用途区分。

| 功能 | 使用的状态 |
|---|---|
| 角色移动碰撞 | 逻辑胶囊体 |
| 是否站在地面 | 逻辑碰撞状态 |
| 最终攻击判定 | 服务器权威碰撞状态或经过校验的历史状态 |
| 刀光特效 | 当前视觉骨骼 |
| 攻击命中特效预测 | 客户端预测检测结果 |
| 最终扣血 | 服务器判定结果 |

尤其需要注意，CMC 对不同网络角色的纠正和平滑路径存在差异，不能假设自主代理的所有纠正都会自动进行同样的 Mesh 平滑。

---

# 十二、多人动作游戏的战斗同步

假设玩家操作角色释放一个三段连击技能。

技能包含：

- 起手动作。
- 第一段斩击。
- 第二段斩击。
- 第三段重击。
- 位移。
- 伤害。
- 受击。
- 击飞。
- 音效、刀光和镜头震动。

## 12.1 整体战斗同步架构

```mermaid
sequenceDiagram
    participant A as 攻击者客户端
    participant S as 服务器
    participant B as 队友客户端

    A->>A: 输入攻击
    A->>A: 本地预测播放动画
    A->>S: 请求释放技能

    S->>S: 校验技能和角色状态
    S->>S: 建立权威攻击实例
    S-->>A: 确认或拒绝技能
    S-->>B: 同步技能状态

    B->>B: 播放远端攻击动画

    S->>S: 到达攻击判定窗口
    S->>S: 武器轨迹检测
    S->>S: 计算伤害与受击

    S-->>A: 同步血量和命中结果
    S-->>B: 同步血量和命中结果

    A->>A: 命中特效、伤害数字
    B->>B: 受击动画、特效
```

## 12.2 什么内容需要同步？

| 战斗内容 | 推荐同步方式 |
|---|---|
| 技能 ID | RPC 或技能状态复制 |
| 技能开始时间 | 属性复制 |
| 技能阶段 | 状态复制 |
| 技能释放方向 | 量化方向数据 |
| 技能目标 | 网络对象引用 |
| 技能位移 | CMC、Root Motion、Root Motion Source |
| 攻击伤害 | 服务器计算 |
| 血量 | 属性复制 |
| Buff | GAS 或复制容器 |
| 霸体状态 | GameplayTag 或状态复制 |
| 死亡状态 | 属性复制 |
| 刀光 | 本地播放 |
| 音效 | 本地或 GameplayCue |
| 摄像机震动 | 本地播放 |
| 伤害数字 | 已确认的伤害事件 |

一般不需要同步：

- 每一帧动画的全部骨骼位置。
- 每一个粒子的坐标。
- 每一帧刀光轨迹。
- 每一帧摄像机位置。

---

## 12.3 如何同步技能动画？

一种常用方案是同步技能运行状态。

```cpp
USTRUCT()
struct FRepSkillState
{
    GENERATED_BODY()

    // 技能ID
    UPROPERTY()
    int32 SkillId = 0;

    // 技能实例编号
    UPROPERTY()
    int32 AttackId = 0;

    // 服务器开始时间
    UPROPERTY()
    double ServerStartTime = 0;

    // 当前技能阶段
    UPROPERTY()
    uint8 Stage = 0;

    // 播放速度
    UPROPERTY()
    float PlayRate = 1.0f;
};
```

客户端收到技能状态后：

```cpp
void ACombatCharacter::OnRep_SkillState()
{
    AGameStateBase* GS =
        GetWorld()->GetGameState();

    if (!GS)
    {
        return;
    }

    // 获取估算的服务器当前时间
    const double ServerNow =
        GS->GetServerWorldTimeSeconds();

    // 技能已经执行了多久
    const double Elapsed =
        ServerNow - SkillState.ServerStartTime;

    // 换算为动画播放进度
    const float MontagePosition =
        FMath::Max(0.0, Elapsed)
        * SkillState.PlayRate;

    PlaySkillMontageAtTime(
        SkillState.SkillId,
        MontagePosition
    );
}
```

假设技能在服务器时间 10 秒开始，客户端收到消息时已经是 10.15 秒。

客户端可以从动画的 0.15 秒附近开始播放。

实际项目还需考虑 Montage Section、变速、暂停、取消以及资源是否加载完成。

这样可以避免每个客户端收到消息后都从第零帧播放，造成攻击阶段差异不断扩大。

---

## 12.4 如何同步近战攻击检测？

推荐采用服务器权威攻击窗口和武器轨迹检测。

```mermaid
flowchart TB
    A["服务器技能激活"] --> B["进入攻击窗口"]
    B --> C["获取上一帧武器位置"]
    C --> D["获取当前帧武器位置"]
    D --> E["Sphere Sweep 轨迹扫掠"]
    E --> F["检测命中目标"]
    F --> G["过滤重复命中"]
    G --> H["判断无敌、格挡、霸体"]
    H --> I["计算权威伤害"]
    I --> J["复制血量和受击结果"]
```

简化代码：

```cpp
void ACombatCharacter::CheckWeaponHit()
{
    // 最终攻击判定在权威端执行
    if (!HasAuthority())
    {
        return;
    }

    TArray<FHitResult> HitResults;

    FCollisionQueryParams Params;
    Params.AddIgnoredActor(this);

    // 获取当前武器Socket位置
    const FVector CurrentPosition =
        WeaponMesh->GetSocketLocation(
            TEXT("BladeTip")
        );

    // 扫掠上一帧和当前帧之间的轨迹
    GetWorld()->SweepMultiByChannel(
        HitResults,
        LastWeaponPosition,
        CurrentPosition,
        FQuat::Identity,
        ECC_GameTraceChannel1,
        FCollisionShape::MakeSphere(15.0f),
        Params
    );

    for (const FHitResult& Hit : HitResults)
    {
        AActor* Target = Hit.GetActor();

        if (!IsValid(Target))
        {
            continue;
        }

        // 防止同一攻击段重复命中
        if (HitActors.Contains(Target))
        {
            continue;
        }

        if (!CanDamageTarget(Target))
        {
            continue;
        }

        HitActors.Add(Target);

        // 服务器计算正式伤害
        ApplyCombatDamage(Target);
    }

    LastWeaponPosition = CurrentPosition;
}
```

这里展示的是单个采样点的简化方案，实际项目通常还需要：

- 刀根、刀身、刀尖多点采样。
- 高速旋转的弧线子步检测。
- 攻击窗口开始时初始化历史位置。
- 每一攻击段重新管理命中集合。
- 正确配置碰撞通道和阻挡规则。
- 服务器更新必要骨骼。
- 按战斗规则处理无敌帧、霸体及多段命中。

---

# 十三、Lag Compensation（延迟补偿）

## 13.1 为什么需要延迟补偿？

假设玩家攻击一个正在移动的 Boss。

| 时间 | 事件 |
|---|---|
| 10.00s | 客户端显示 Boss 在位置 A |
| 10.00s | 玩家挥刀 |
| 10.05s | 攻击请求到达服务器 |
| 10.05s | 服务器上的 Boss 已经移动到位置 B |

此时客户端看到自己命中了，但服务器按照当前状态检测却可能没有命中。

此外，客户端看到的远端角色还可能存在复制更新与视觉平滑带来的额外时间差。

---

## 13.2 Server Side Rewind（服务器历史回溯）

服务器可以保存一段时间内的历史碰撞状态。

```cpp
USTRUCT()
struct FHistoryFrame
{
    GENERATED_BODY()

    // 服务器历史时间
    double ServerTime;

    // 角色历史位置
    FVector Location;

    // 历史朝向
    FQuat Rotation;

    // 关键碰撞盒历史变换
    TArray<FTransform> HitBoxTransforms;

    // 历史战斗状态
    bool bInvincible;
};
```

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    participant H as 历史碰撞记录

    C->>C: 玩家发起攻击
    C->>S: 攻击请求及时间信息

    S->>S: 校验时间与攻击条件
    S->>H: 查询允许范围内的历史状态
    H-->>S: 返回历史碰撞数据
    S->>S: 重建历史判定环境
    S->>S: 执行攻击检测
    S->>S: 结算当前权威战斗结果
    S-->>C: 返回命中结果
```

### 历史帧插值

假设需要获取 10.025 秒的目标位置。

| 历史时间 | 位置 |
|---|---:|
| 10.000s | 100 |
| 10.050s | 110 |

插值比例：

\[
\alpha =
\frac{10.025-10.000}{10.050-10.000}
=0.5
\]

历史位置：

\[
P=100+(110-100)\times0.5=105
\]

### 为什么不能完全相信客户端上传的时间？

客户端时钟可能存在偏差，网络也会出现抖动。

服务器需要限制：

- 最大允许回溯时间。
- 攻击时间的合理范围。
- 当前技能的合法攻击窗口。
- 请求的连续性。
- 重复攻击请求。
- 历史目标是否处于可攻击状态。

### 动作游戏是否一定要做完整历史回溯？

不一定。

| 战斗类型 | 可考虑的处理方式 |
|---|---|
| PVE 普通近战 | 服务器判定配合适当容错 |
| 高速近战 | 历史轨迹、有限回溯 |
| 射线射击 | 历史碰撞回溯 |
| 实体飞行物 | 服务器模拟及预测表现 |
| 完美闪避 | 输入时间和无敌窗口校验 |
| 弹反 | 双方攻击、防御时间窗口匹配 |
| 强竞技 PVP | 更严格的时序校验与补偿规则 |

这些是项目层的设计选择。UE5 默认的 Actor 复制和 CMC 不会自动为所有战斗系统实现完整历史碰撞回溯。

---

# 十四、GAS 技能网络同步与预测

GAS 全称 Gameplay Ability System。

对于大型多人动作游戏，GAS 可以统一管理大量技能、属性、状态及相关网络逻辑。

## 14.1 GAS 重要组件

| 名称 | 中文解释 | 网络作用 |
|---|---|---|
| ASC | 技能系统组件 | 管理技能及相关状态复制 |
| GameplayAbility | 游戏技能 | 执行技能逻辑 |
| AbilitySpec | 已授予技能的规格记录 | 管理技能授予和实例信息 |
| GameplayEffect | 游戏效果 | 属性变化、Buff、Debuff |
| AttributeSet | 属性集合 | 血量、攻击力等属性 |
| GameplayTag | 游戏标签 | 状态和技能限制 |
| GameplayCue | 表现事件 | 音效、特效、命中表现 |
| PredictionKey | 预测键 | 关联预测与服务器结果 |

---

## 14.2 GAS 的四种网络执行策略

`EGameplayAbilityNetExecutionPolicy`

| 模式 | 中文名称 | 使用场景 |
|---|---|---|
| `LocalOnly` | 仅本地执行 | UI、纯本地表现 |
| `LocalPredicted` | 本地预测执行 | 普攻、闪避、技能 |
| `ServerOnly` | 仅服务器执行 | 权威结算、部分 AI 技能 |
| `ServerInitiated` | 服务器发起 | 服务器触发并通知所属客户端的技能 |

动作游戏玩家主动技能经常使用 `LocalPredicted`，使客户端能够先执行预测逻辑，再由服务器确认。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-gameplay-abilities-in-unreal-engine?utm_source=chatgpt.com)

```cpp
UGA_Dodge::UGA_Dodge()
{
    NetExecutionPolicy =
        EGameplayAbilityNetExecutionPolicy::
        LocalPredicted;

    InstancingPolicy =
        EGameplayAbilityInstancingPolicy::
        InstancedPerActor;
}
```

---

## 14.3 PredictionKey（预测键）原理

假设玩家释放闪避技能。

客户端不能等待服务器确认之后才播放闪避动画，否则操作手感会受到延迟影响。

```mermaid
sequenceDiagram
    participant C as 客户端 ASC
    participant S as 服务器 ASC

    C->>C: TryActivateAbility
    C->>C: 创建 PredictionKey
    C->>C: 本地预测激活闪避
    C->>C: 播放动画和预测效果

    C->>S: 发送技能激活请求与预测键

    S->>S: CanActivateAbility
    S->>S: 校验消耗、冷却、标签

    alt 激活成功
        S->>S: 执行权威技能
        S-->>C: 确认及复制权威状态
        C->>C: 清理对应预测记录
    else 激活失败
        S-->>C: 拒绝对应预测键
        C->>C: 撤销可回滚的预测效果
    end
```

PredictionKey 的主要作用：

1. 标识一组预测操作。
2. 将客户端预测与服务器处理结果关联。
3. 避免部分预测效果重复应用。
4. 在预测被拒绝时触发对应回滚。
5. 权威复制状态追上预测时，清理临时预测状态。

GAS 提供了针对预测拒绝和权威复制追上预测状态的委托机制。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/FPredictionKeyDelegates?utm_source=chatgpt.com)

### 注意

GAS 无法自动回滚任意自定义 C++ 副作用。

例如：

```cpp
// 本地直接生成了一个普通Actor
GetWorld()->SpawnActor<AActor>(...);

// 直接修改了自定义变量
ComboIndex++;

// 自己播放了独立特效
SpawnCustomEffect();
```

这些操作需要项目自行设计预测失败后的清理、恢复或匹配机制。

---

## 14.4 GAS 预测和 CMC 预测有什么区别？

| 对比项 | CMC 移动预测 | GAS 技能预测 |
|---|---|---|
| 预测对象 | 角色运动状态 | 技能和相关效果 |
| 核心标识 | 移动时间戳 | PredictionKey |
| 主要数据 | SavedMove | 预测操作及效果记录 |
| 服务器处理 | 重新模拟移动 | 校验并激活技能 |
| 预测失败 | 权威纠正、重演 | 拒绝、撤销对应预测效果 |
| 主要目标 | 移动手感 | 技能响应速度 |

例如一个突进技能通常需要两者配合。

- GAS 管理技能激活、消耗和冷却。
- CMC 管理突进位移及碰撞。
- 动画系统管理 Montage。
- GameplayCue 管理特效和音效。
- 服务器战斗系统负责最终攻击判定。

---

# 十五、多人游戏网络性能优化

假设一个区域有：

- 100 名玩家。
- 1000 只怪物。
- 大量技能对象。
- 大量掉落物。

如果每个对象都高频同步给所有客户端，服务器会面临巨大的 CPU 和带宽压力。

## 15.1 网络带宽估算

简化公式：

\[
Bandwidth \approx N \times F \times S
\]

其中：

- \(N\) 为需要更新的对象数量。
- \(F\) 为每秒有效更新次数。
- \(S\) 为每次平均发送字节数。

假设：

- 每个客户端有 1000 个相关 Actor。
- 每个 Actor 每秒更新 20 次。
- 每次平均发送 50 字节。

那么单个客户端的下行数据量约为：

\[
1000\times20\times50
=1,000,000\ Bytes/s
\]

约为 **1 MB/s，即 8 Mbps**。

100 名玩家的服务器总下行数据量约为 100 MB/s。

这还没有计算各种额外协议开销和重传成本。

因此需要进行网络优化。

---

## 15.2 Relevancy（网络相关性）

服务器仅向客户端同步与它相关的对象。

例如：

| 对象 | 是否需要同步 |
|---|---|
| 玩家面前的 Boss | 需要 |
| 身边的队友 | 需要 |
| 远处另一个区域的普通怪物 | 通常不需要 |
| 其他副本的怪物 | 不需要 |
| 自己的背包 | 仅自己需要 |
| 全局副本状态 | 全部参与者需要 |

UE 的相关性基于每个网络连接分别判断。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/actor-relevancy-in-unreal-engine?utm_source=chatgpt.com)

### 常用变量

```cpp
// 始终相关
bAlwaysRelevant = true;

// 只与拥有者相关
bOnlyRelevantToOwner = true;

// 使用Owner的网络相关性
bNetUseOwnerRelevancy = true;
```

以上是不同用途的配置示例，不应不加区分地同时开启。

### 设置网络剔除距离

```cpp
// UE默认距离单位为厘米
// 100米 = 10000厘米

SetNetCullDistanceSquared(
    FMath::Square(10000.0f)
);
```

需要注意，网络相关性和渲染可见性属于不同机制。

一个刚好被墙遮挡的敌人仍然可能需要网络同步，例如玩家可以听见它的声音，或者下一刻就会与其交战。

---

## 15.3 NetUpdateFrequency（网络更新频率）

```cpp
NetUpdateFrequency = 30.0f;
MinNetUpdateFrequency = 5.0f;
```

`NetUpdateFrequency` 影响 Actor 被考虑进行网络复制的频率。

它不保证客户端严格每秒收到指定次数的数据。

示例配置：

| Actor 类型 | 可作为调优起点的频率 |
|---|---:|
| 近距离玩家 | 30～60Hz |
| 战斗中 Boss | 20～30Hz |
| 普通战斗怪物 | 10～20Hz |
| 远距离怪物 | 2～5Hz |
| 掉落物 | 1～2Hz |
| 静态宝箱 | 休眠或事件驱动 |

具体数值取决于服务器 Tick、网络预算、战斗速度和目标平台。

### ForceNetUpdate

```cpp
Health = NewHealth;

// 要求尽快进入网络更新考虑
ForceNetUpdate();
```

它可以让 Actor 尽快被考虑复制，但不代表数据已经立即送达客户端。

---

## 15.4 Dormancy（网络休眠）

假设地图中有 10000 个宝箱，大部分时间没有变化。

如果服务器一直检查这些宝箱的复制属性，会造成不必要的 CPU 开销。

可以使用网络休眠机制。

```cpp
// 将Actor设置为网络休眠
SetNetDormancy(DORM_DormantAll);
```

宝箱被打开时：

```cpp
void ATreasureChest::OpenChest()
{
    if (!HasAuthority() || bOpened)
    {
        return;
    }

    // 修改复制属性前先刷新休眠状态
    FlushNetDormancy();

    bOpened = true;

    ForceNetUpdate();
}
```

如果 Actor 即将持续变化，可以将其恢复为 `DORM_Awake`。

需要注意，休眠对象应当在修改复制属性之前唤醒或刷新休眠状态。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/actor-network-dormancy-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 相关性和休眠的区别

| 对比项 | Relevancy | Dormancy |
|---|---|---|
| 核心问题 | 当前客户端是否需要该对象 | 对象是否需要持续检查更新 |
| 主要目的 | 减少不相关对象 | 减少稳定对象的复制计算 |
| 常见场景 | 远距离怪物 | 静态宝箱 |
| 是否可能保留客户端对象 | 取决于对象及通道策略 | 通常保留已存在的副本 |

---

## 15.5 数据量化 Quantization

例如同步位置时不一定需要很高的浮点精度。

UE 提供了网络量化类型：

```cpp
FVector_NetQuantize HitLocation;

FVector_NetQuantize10 TargetPosition;

FVector_NetQuantize100 PrecisePosition;

FVector_NetQuantizeNormal AttackDirection;
```

适合用于：

- 命中点。
- 技能方向。
- 目标位置。
- 投射物初始位置。

同时还可以使用：

- 位标记压缩多个布尔状态。
- 枚举代替长字符串。
- 技能 ID 代替完整技能配置。
- 增量复制代替完整列表复制。
- 事件驱动代替每帧同步。

---

## 15.6 FastArraySerializer（快速数组增量复制）

适合：

- 背包。
- 装备列表。
- Buff 列表。
- 任务列表。
- 技能列表。

假设背包有 1000 个物品，仅第 10 个物品数量发生变化。

可以使用 `FFastArraySerializer` 维护条目变化。

```cpp
USTRUCT()
struct FInventoryItem
    : public FFastArraySerializerItem
{
    GENERATED_BODY()

    UPROPERTY()
    int32 ItemId = 0;

    UPROPERTY()
    int32 Count = 0;
};
```

```cpp
USTRUCT()
struct FInventoryList
    : public FFastArraySerializer
{
    GENERATED_BODY()

    UPROPERTY()
    TArray<FInventoryItem> Items;

    bool NetDeltaSerialize(
        FNetDeltaSerializeInfo& DeltaParams)
    {
        return FastArrayDeltaSerialize<
            FInventoryItem,
            FInventoryList
        >(
            Items,
            DeltaParams,
            *this
        );
    }
};
```

```cpp
template<>
struct TStructOpsTypeTraits<FInventoryList>
    : public TStructOpsTypeTraitsBase2<FInventoryList>
{
    enum
    {
        WithNetDeltaSerializer = true
    };
};
```

修改物品时：

```cpp
FInventoryItem& Item = Inventory.Items[10];

Item.Count += 1;

// 标记该条目发生变化
Inventory.MarkItemDirty(Item);
```

删除物品时：

```cpp
Inventory.Items.RemoveAt(10);

// 标记数组结构发生变化
Inventory.MarkArrayDirty();
```

外层 `Inventory` 仍需作为复制属性注册。

---

# 十六、Replication Graph（复制图）

## 16.1 为什么需要 Replication Graph？

传统复制系统在大量 Actor 和大量客户端的情况下，需要执行很多连接相关的筛选工作。

假设：

- 100 个玩家。
- 10000 个网络 Actor。

如果采取最朴素的全量逐连接检查方式，每轮可能涉及：

\[
100\times10000=1000000
\]

次候选关系判断。

实际传统复制系统已有多种优化，这里用于说明规模增长带来的问题。

Replication Graph 可以通过持久化节点和预先组织的 Actor 列表，减少大量重复筛选。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/replication-graph-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

## 16.2 核心原理

```mermaid
flowchart TB
    R["Replication Graph"]

    R --> A["全局相关节点"]
    R --> B["空间网格节点"]
    R --> C["玩家私有节点"]
    R --> D["队伍节点"]

    A --> A1["GameState"]
    B --> B1["附近角色和怪物"]
    B --> B2["附近掉落物"]
    C --> C1["玩家私有数据"]
    D --> D1["队友状态"]
```

其中队伍节点等可以根据项目需求自定义。

例如玩家位于开放世界网格中的某个区域，服务器只需要重点收集：

- 当前区域 Actor。
- 周围区域 Actor。
- 全局相关 Actor。
- 自己的私有 Actor。
- 必要的队伍 Actor。

从而减少每个连接需要检查的候选集合。

---

# 十七、Iris 新一代网络复制系统

Iris 是 UE5 提供的新一代复制系统，面向更高玩家数量和更复杂的网络世界。

| 对比项 | 传统 Replication | Replication Graph | Iris |
|---|---|---|---|
| 核心机制 | Actor 和 Channel 复制 | 节点组织候选 Actor | 网络复制状态与数据驱动处理 |
| 主要优化方向 | 通用复制 | 大规模 Actor 筛选 | 状态处理、过滤、优先级和序列化 |
| 空间管理 | 常规相关性判断 | 网格等自定义节点 | Filter 过滤机制 |
| 优先级 | Actor 网络优先级 | 可结合节点策略 | Prioritizer |
| 网络数据 | 属性复制布局 | 延用传统复制基础 | 量化复制状态等机制 |

Iris 的主要概念：

- Replication Bridge（复制桥接）。
- Replication State（复制状态）。
- NetSerializer（网络序列化器）。
- NetObject Filter（网络对象过滤器）。
- Prioritizer（优先级计算器）。
- Quantization（数据量化）。

Iris 会维护网络复制状态的量化副本，以降低复制系统对游戏运行对象的直接依赖。当前 Epic 文档仍将其列为需要主动启用的系统，具体成熟度和功能支持应按项目引擎版本评估。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/iris-replication-system-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

对于 UE5 客户端面试，建议先掌握传统复制系统的完整流程，再学习 Iris 的架构变化。

---

# 十八、UE5 中如何测试多人网络游戏？

## 18.1 PIE 多人测试

在编辑器 Play 的多人设置中，可配置：

| 参数 | 建议测试配置 |
|---|---|
| Number of Players | 2～3 |
| Net Mode | Play As Client |
| Run Under One Process | 初期可以开启 |
| Network Emulation | 开启弱网测试 |

`Play As Client` 可以用于测试连接专用服务器的客户端行为。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/play-in-editor-multiplayer-options-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

建议至少分别测试：

1. 单机模式。
2. Listen Server。
3. Dedicated Server。
4. 多进程客户端。
5. 高延迟和丢包环境。
6. 中途加入和断线重连。

---

## 18.2 网络调试命令

常用控制台命令包括：

```text
stat net
```

查看网络统计信息。

```text
p.NetShowCorrections 1
```

显示角色移动纠正情况。

```text
Net PktLag=50
```

模拟数据包延迟。

```text
Net PktLoss=5
```

模拟 5% 丢包。

恢复：

```text
Net PktLag=0
Net PktLoss=0
p.NetShowCorrections 0
```

具体命令可用性取决于 UE 版本和构建配置。还可以直接通过编辑器 Network Emulation 设置模拟网络延迟、抖动和丢包。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-network-emulation-in-unreal-engine?utm_source=chatgpt.com)

### 推荐测试环境

| 网络环境 | RTT 示例 | 丢包示例 |
|---|---:|---:|
| 理想网络 | 10ms | 0% |
| 普通网络 | 50ms | 0% |
| 一般移动网络 | 100ms | 1% |
| 较差网络 | 150ms | 3% |
| 极差网络 | 250ms | 5% |
| 极端压力测试 | 400ms | 10% |

重点观察：

- 角色是否频繁拉回。
- 闪避是否出现延迟。
- 技能是否重复播放。
- 血量是否异常恢复。
- 是否出现客户端命中但服务器未命中。
- 远端角色是否瞬移。
- 可靠 RPC 是否出现积压。

---

## 18.3 Unreal Insights 网络分析

可以使用 Networking Insights 查看实际网络数据。

启动参数示例：

```text
-trace=net -NetTrace=1 -tracehost=localhost
```

可以分析：

- 每个数据包大小。
- 每个 Actor 的网络消耗。
- 哪些属性占用带宽。
- 哪些 RPC 发送频率过高。
- 数据包收发时间。
- 大量对象复制产生的流量峰值。

Networking Insights 的 Packet Content 面板可以展开数据包，查看其中复制的对象、属性和 RPC。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/networking-insights-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 十九、UE5 网络多人游戏高频面试题及答案

## 1. UE5 的网络同步原理是什么？★★★★★

UE5 标准多人游戏采用服务器权威的 C/S 架构。

服务器维护权威游戏世界，客户端通过拥有的 Actor 发送操作请求。服务器校验并执行游戏逻辑，通过 Actor 复制、属性复制、移动复制和 RPC 将必要信息同步给客户端。

为了降低延迟带来的操作迟滞，本地角色使用客户端预测、服务器校正和移动重演，远端角色使用状态模拟和网络平滑。

---

## 2. GameMode 和 GameState 有什么区别？★★★★★

GameMode 只存在于服务器，负责游戏规则、角色生成、复活和胜负判定。

GameState 由服务器维护，可以复制到客户端，负责保存副本阶段、比赛时间和团队积分等公共游戏状态。

---

## 3. PlayerController 和 PlayerState 有什么区别？★★★★★

PlayerController 负责玩家输入、控制 Pawn 和私有交互，在服务器和所属客户端存在。

PlayerState 用于保存玩家名称、队伍、积分等需要让其他玩家知道的数据，通常复制给所有客户端，并且可以跨 Pawn 死亡和重新生成保留。

---

## 4. Authority 和 Ownership 有什么区别？★★★★★

Authority 描述 Actor 的权威控制权。

Ownership 描述 Actor 与某个玩家连接的归属关系。

例如玩家自己的 Character 在客户端具有网络所有权，但权威状态通常仍然由服务器维护。

---

## 5. 为什么客户端调用 Server RPC 没有反应？★★★★★

优先检查：

- Actor 是否开启网络复制。
- Actor 是否属于当前客户端。
- 对应的 Owning Connection 是否已建立。
- Actor 是否已经完成必要的网络初始化。
- 如果通过组件调用，组件是否开启复制。
- RPC 声明和 `_Implementation` 是否正确。
- 调用时对象是否已经销毁或连接断开。

最常见的问题之一是客户端直接通过自己不拥有的 Boss、宝箱或场景对象调用 Server RPC。

---

## 6. Replication 和 RPC 有什么区别？★★★★★

属性复制维护持续状态，RPC 表达一次远程操作。

例如死亡状态应该使用属性复制，死亡瞬间的爆炸特效可以使用 RPC。

新加入的玩家可以通过初始属性复制知道敌人已经死亡，但不会自动收到过去执行过的多播 RPC。

---

## 7. 属性复制是可靠的吗？★★★★★

属性复制具有让客户端最终获得当前权威状态的机制，但不保证每一次中间赋值都被客户端观察到。

具体属性更新的数据块可以丢失，引擎会结合复制历史和后续更新等机制帮助状态收敛。

因此血量适合属性复制，每次攻击事件需要另外设计。

---

## 8. Reliable RPC 一定按顺序执行吗？★★★★★

同一 Actor 上连续发送给同一接收端的可靠 RPC 具有顺序保证。

不同 Actor 之间没有全局 RPC 顺序保证，可靠 RPC 与不可靠 RPC 混合也不能依赖严格顺序。

---

## 9. 为什么不能直接每帧同步角色 Transform？★★★★★

直接同步 Transform 会带来：

- 网络带宽浪费。
- 网络延迟造成操作迟滞。
- 远端角色画面跳动。
- 客户端位置可信度不足。
- 碰撞计算不一致。
- 缺少移动的预测、确认和重演机制。

标准角色移动优先使用 CharacterMovementComponent 的网络移动体系。

---

## 10. 客户端预测失败后如何处理？★★★★★

服务器返回对应移动时间戳的权威位置、速度和移动模式等状态。

客户端恢复该历史时刻的权威状态，删除已确认的移动记录，重新执行尚未确认的 SavedMove，得到新的当前预测状态。

视觉表现根据角色类型和纠正策略进一步处理。

---

## 11. 为什么移动 RPC 使用 Unreliable？★★★★★

因为角色移动数据频率很高，可靠重传可能导致消息排队。

CMC 有自主设计的移动历史、确认、旧移动补发、移动合并、服务器纠正和重演机制，可以在允许数据包丢失的情况下维持移动状态。

---

## 12. 如何解决多人动作游戏命中不同步？★★★★★

可以组合使用：

- 客户端预测攻击表现。
- 服务器权威攻击窗口。
- 服务端武器轨迹检测。
- 碰撞体历史记录。
- 有限时间回溯。
- 攻击实例编号。
- 命中去重。
- 攻击距离及时间容错。
- 权威伤害与受击状态复制。

具体方案取决于 PVE、PVP 和战斗公平性要求。

---

## 13. 如何同步技能动画？★★★★★

同步技能 ID、攻击实例编号、服务器开始时间、技能阶段和播放速度。

客户端根据同步的服务器时间计算当前动画进度，再播放对应的 Montage。

如果使用 GAS，还可以结合 ASC 的 Montage 复制机制和技能预测机制处理。

---

## 14. 如何优化大量网络 Actor？★★★★★

优先从以下方向优化：

1. 关闭不必要的 Actor 复制。
2. 使用网络相关性减少候选对象。
3. 降低低优先级对象更新频率。
4. 使用网络休眠。
5. 使用条件复制。
6. 使用量化和位压缩。
7. 使用 FastArraySerializer。
8. 合理使用 Push Model。
9. 使用 Replication Graph 或评估 Iris。
10. 使用 Networking Insights 定位实际瓶颈。

---

## 15. 如果让你设计一个多人动作游戏战斗系统，你会怎么设计？★★★★★

可以这样回答：

> 我会采用服务器权威的状态同步架构。移动层使用 CharacterMovementComponent 的客户端预测、服务器校正和移动重演机制，技能层使用 GAS 的 LocalPredicted 和 PredictionKey。
>
> 客户端负责及时响应玩家输入，预测播放技能动画、位移和特效。服务器负责校验技能释放条件、攻击窗口、命中目标、伤害和状态变化。
>
> 对于高速近战攻击，服务器使用骨骼采样和 Sweep 轨迹检测，并通过攻击实例编号进行命中去重。对于高延迟环境，根据玩法需要加入有限历史回溯和时间窗口补偿。
>
> 网络数据方面，持续状态通过属性复制，临时表现通过 RPC 或 GameplayCue，背包和 Buff 等列表使用增量复制。大世界则结合网络相关性、休眠、更新频率和复制图控制带宽与服务器 CPU 开销。

---

# 二十、建议重点阅读的 UE5 网络源码

如果目标是中高级 UE5 动作游戏客户端开发，建议按照下面的顺序阅读引擎源码。

| 优先级 | 源码文件 | 核心内容 |
|---|---|---|
| 1 | `Actor.h / Actor.cpp` | Role、Owner、Replication |
| 2 | `ActorReplication.cpp` | Actor 网络复制相关实现，具体文件按版本查找 |
| 3 | `NetDriver.cpp` | 网络驱动和复制调度 |
| 4 | `NetConnection.cpp` | 数据包、通道、网络连接 |
| 5 | `DataChannel.cpp` | ActorChannel 与网络数据块 |
| 6 | `DataReplication.cpp` | 对象复制器 |
| 7 | `RepLayout.cpp` | 属性比较和网络序列化 |
| 8 | `CharacterMovementComponent.cpp` | 移动预测、服务器校正、重演 |
| 9 | `Character.cpp` | 角色移动 RPC 和状态处理 |
| 10 | `AbilitySystemComponent.cpp` | GAS 技能系统网络机制 |
| 11 | `AbilitySystemComponent_Abilities.cpp` | 技能激活和预测 |
| 12 | `GameplayPrediction.h` | PredictionKey |
| 13 | `FastArraySerializer.h` | 数组增量复制 |
| 14 | `ReplicationGraph.cpp` | 大规模 Actor 复制优化 |

具体源码文件划分随 UE5 版本存在变化，优先根据类名和函数名进行搜索。

---

# 二十一、整体知识总结

最后将 UE5 整套网络架构串联起来。

```mermaid
flowchart TB
    A["玩家输入"]

    A --> B["PlayerController"]
    B --> C["Character"]

    C --> D["CMC 移动预测"]
    C --> E["GAS 技能预测"]

    D --> F["ServerMovePacked"]
    E --> G["技能激活请求"]

    F --> H["服务器权威模拟"]
    G --> H

    H --> I["移动与碰撞"]
    H --> J["攻击与伤害判定"]
    H --> K["游戏状态更新"]

    I --> L["NetDriver 网络复制"]
    J --> L
    K --> L

    L --> M["相关性、休眠、优先级"]
    M --> N["NetConnection"]
    N --> O["ActorChannel"]
    O --> P["属性复制与RPC"]

    P --> Q["本地玩家纠正与重演"]
    P --> R["远端角色模拟与平滑"]
    P --> S["动画、特效、UI更新"]
```

对于 UE5 多人动作游戏客户端开发，最值得深入研究的是以下五个模块。

| 学习顺序 | 核心模块 | 需要深入掌握 |
|---|---|---|
| 第一阶段 | 网络基础 | NetMode、Role、Authority、Ownership |
| 第二阶段 | 网络复制 | Replication、RPC、OnRep、NetDriver |
| 第三阶段 | 角色移动 | SavedMove、ServerMovePacked、Replay、Smoothing |
| 第四阶段 | 战斗同步 | GAS 预测、技能动画、攻击检测、历史回溯 |
| 第五阶段 | 网络优化 | Relevancy、Dormancy、FastArray、Replication Graph、Iris |

**其中第三、第四阶段是《鸣潮》类多人动作游戏客户端开发最需要深入掌握的部分，也是区分普通 UE Gameplay 开发和中高级战斗客户端开发的重要知识点。**
