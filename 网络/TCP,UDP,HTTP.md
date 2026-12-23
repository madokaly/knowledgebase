# TCP、UDP、HTTP 详解

对于 **UE5 游戏客户端开发、多人联机游戏、动作战斗系统、射击游戏网络同步**，TCP、UDP、HTTP 都是非常重要的基础知识，也是网络相关面试的高频考点。

尤其是以下几个问题，建议重点掌握。

- TCP 为什么可靠？底层是如何实现的？
- TCP 为什么需要三次握手、四次挥手？
- TCP 的粘包、拆包问题如何解决？
- TCP 的滑动窗口、流量控制、拥塞控制有什么区别？
- UDP 为什么适合实时战斗游戏？
- UDP 丢包、乱序、重复包如何处理？
- 如何基于 UDP 实现可靠传输？
- HTTP 和 TCP 有什么关系？
- HTTP、HTTPS、HTTP/2、HTTP/3 有什么区别？
- UE5 为什么能够在 UDP 上实现 Reliable RPC？

下面从底层原理开始，结合游戏开发场景进行讲解。

---

# 一、计算机网络分层模型

## 1. OSI 七层网络模型

网络通信被划分为不同层级，每一层负责处理不同的问题。

| 层级 | 名称 | 主要作用 | 常见协议或技术 |
|---|---|---|---|
| 7 | Application Layer（应用层） | 定义业务数据和通信规则 | HTTP、DNS、FTP |
| 6 | Presentation Layer（表示层） | 编码、格式转换、加密 | JSON、Protobuf、编码技术 |
| 5 | Session Layer（会话层） | 会话建立、维护、恢复 | 会话管理机制 |
| 4 | Transport Layer（传输层） | 进程之间的数据传输 | TCP、UDP |
| 3 | Network Layer（网络层） | IP 寻址、路由选择 | IP、ICMP |
| 2 | Data Link Layer（数据链路层） | 局域网帧传输 | Ethernet、Wi-Fi |
| 1 | Physical Layer（物理层） | 电信号、光信号传输 | 网线、光纤、无线电 |

实际互联网开发中，更常使用 TCP/IP 四层模型。OSI 的上三层功能通常由应用层及其相关库共同实现。

## 2. TCP/IP 四层模型

```mermaid
flowchart TD
    A["应用层<br/>HTTP、DNS、游戏自定义协议"]
    B["传输层<br/>TCP、UDP"]
    C["网络层<br/>IP"]
    D["网络接口层<br/>以太网、Wi-Fi"]

    A --> B
    B --> C
    C --> D
```

其中需要重点理解的是应用层、传输层和网络层。

| 协议 | 中文名称 | 所属层级 | 主要职责 |
|---|---|---|---|
| IP | 网际协议 | 网络层 | 将数据送往目标 IP |
| TCP | 传输控制协议 | 传输层 | 提供可靠、有序的字节流 |
| UDP | 用户数据报协议 | 传输层 | 提供独立的数据报传输 |
| HTTP | 超文本传输协议 | 应用层 | 定义请求和响应的业务语义 |

**TCP 和 UDP 是同一层的协议，HTTP 比它们高一层。**

HTTP/1.1 和 HTTP/2 通常运行在 TCP 上，HTTP/3 运行在基于 UDP 的 QUIC 上。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9293.html?utm_source=chatgpt.com)

## 3. 游戏中的网络协议关系

以一款类似《鸣潮》的多人动作游戏为例，下面是一种可行的网络架构。

```mermaid
flowchart TD
    A["UE5 游戏客户端"]

    A --> B["登录、商城、背包"]
    A --> C["聊天、好友、通知"]
    A --> D["移动、技能、战斗同步"]

    B --> E["HTTPS"]
    C --> F["WebSocket / 自定义长连接"]
    D --> G["游戏自定义协议"]

    E --> H["TCP + TLS<br/>或 QUIC"]
    F --> I["通常使用 TCP"]
    G --> J["UDP"]

    H --> K["IP 网络"]
    I --> K
    J --> K
```

| 游戏功能 | 常见协议选择 | 原因 |
|---|---|---|
| 账号登录 | HTTPS | 身份验证、加密通信 |
| 获取角色列表 | HTTPS | 请求响应模式简单 |
| 获取背包 | HTTPS | 低频查询 |
| 商城购买 | HTTPS | 方便实现事务和业务校验 |
| 聊天系统 | TCP / WebSocket | 需要可靠传输 |
| 好友通知 | TCP / WebSocket | 服务器主动推送 |
| 角色移动 | UDP | 高频、时效性强 |
| 战斗技能 | UDP + 可靠机制 | 兼顾实时性和可靠性 |
| 怪物同步 | UDP | 高频状态更新 |
| 语音通信 | UDP | 过期数据价值低 |
| 资源下载 | HTTPS | 完整性、缓存、断点续传 |

这是常见的工程设计示例，具体商业游戏可能采用不同实现。

---

# 二、TCP、UDP、HTTP 核心区别

先记住这张面试高频对比表。

| 对比项 | TCP | UDP | HTTP |
|---|---|---|---|
| 所属层 | 传输层 | 传输层 | 应用层 |
| 是否面向连接 | 是 | 否 | 取决于底层传输协议 |
| 是否可靠 | 是 | 自身不保证 | 通常依赖可靠传输 |
| 是否保证顺序 | 是 | 否 | 取决于版本和流 |
| 数据形式 | 字节流 | 数据报 | 请求、响应消息 |
| 是否有消息边界 | 否 | 有 | 有 |
| 是否自动重传 | 是 | 否 | 依赖底层及应用策略 |
| 是否有流量控制 | 有 | 无内置机制 | 取决于版本和底层 |
| 是否有拥塞控制 | 有 | 无内置机制 | 依赖底层传输 |
| 最小协议头 | 20 字节 | 8 字节 | 不固定 |
| 是否自带加密 | 否 | 否 | HTTPS 提供安全传输 |
| 典型场景 | 文件、聊天、可靠通信 | 游戏、语音、实时同步 | 登录、商城、Web API |

注意，TCP 的可靠性存在边界。连接持续失败时，TCP 可能最终报告错误，也无法保证对方业务逻辑一定执行成功。

---

# 三、TCP 详解（★★★★★）

## 1. 什么是 TCP？

TCP 全称为 Transmission Control Protocol，传输控制协议。

它具有以下核心特点。

- 面向连接（Connection-oriented）
- 可靠传输（Reliable Transmission）
- 有序传输（Ordered Delivery）
- 面向字节流（Byte Stream）
- 全双工通信（Full Duplex）
- 流量控制（Flow Control）
- 拥塞控制（Congestion Control）

TCP 的核心目标是让应用程序能够按照发送顺序读取完整、无重复的字节流。

即使网络过程中发生了丢包、乱序、重复传输，TCP 也会通过自身机制进行处理。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9293.html?utm_source=chatgpt.com)

## 2. TCP 报文头结构

TCP 数据由两部分组成。

- TCP Header（TCP 报文头）
- Payload（实际业务数据）

TCP 基础报文头为 20 字节，包含选项时最多为 60 字节。

| 字段 | 大小 | 作用 |
|---|---:|---|
| Source Port | 16 bit | 源端口 |
| Destination Port | 16 bit | 目标端口 |
| Sequence Number | 32 bit | 序列号 |
| Acknowledgment Number | 32 bit | 确认号 |
| Data Offset | 4 bit | TCP 报文头长度 |
| Reserved | 4 bit | 保留字段 |
| Flags | 8 bit | 控制标志 |
| Window Size | 16 bit | 接收窗口 |
| Checksum | 16 bit | 校验和 |
| Urgent Pointer | 16 bit | 紧急指针 |
| Options | 可变 | TCP 扩展选项 |
| Data | 可变 | 业务数据 |

其中面试最常问的是以下几个字段。

### Sequence Number（序列号）

用于标识当前数据在整个字节流中的位置。

假设客户端连续发送三段数据。

| 数据段 | 数据长度 | Seq 序列号 | 字节范围 |
|---|---:|---:|---|
| A | 100 | 1001 | 1001～1100 |
| B | 100 | 1101 | 1101～1200 |
| C | 100 | 1201 | 1201～1300 |

即使服务器先收到 C，再收到 B，也能够根据序列号进行排序。

**TCP 序列号以字节为单位。**

这是一个很容易回答错误的面试问题。

### Acknowledgment Number（确认号）

表示下一次期望接收的字节序列号。

例如服务器已经完整接收了 1001～1100 的数据。

服务器返回：

```cpp
ACK = 1101;
```

其含义为：

```cpp
// 1101 之前的连续字节已经收到
// 下一次期望接收从 1101 开始的数据
```

### Flags（控制标志）

| 标志 | 中文含义 | 作用 |
|---|---|---|
| SYN | 同步 | 建立连接、同步初始序列号 |
| ACK | 确认 | 确认号有效 |
| FIN | 结束 | 当前发送方向不再发送数据 |
| RST | 重置 | 异常终止或拒绝连接 |
| PSH | 推送 | 提示接收端尽快向应用交付数据 |
| URG | 紧急 | 紧急指针有效 |
| ECE | 拥塞回显 | ECN 拥塞通知 |
| CWR | 拥塞窗口已减小 | 响应拥塞通知 |

面试优先掌握 SYN、ACK、FIN、RST。

---

# 四、TCP 三次握手（★★★★★）

## 1. 什么是三次握手？

客户端和服务器在正式传输数据前，需要建立 TCP 连接，并同步双方的初始序列号。

假设：

- 客户端初始序列号为 100。
- 服务器初始序列号为 500。

```mermaid
sequenceDiagram
    participant C as 客户端 Client
    participant S as 服务器 Server

    Note over C: CLOSED
    Note over S: LISTEN

    C->>S: 第一次握手 SYN，Seq=100
    Note over C: SYN_SENT

    S->>C: 第二次握手 SYN+ACK，Seq=500，Ack=101
    Note over S: SYN_RECEIVED

    C->>S: 第三次握手 ACK，Seq=101，Ack=501

    Note over C,S: ESTABLISHED 连接建立

    C->>S: 发送业务数据
    S->>C: 返回业务数据
```

## 2. 第一次握手

客户端发送：

```cpp
SYN = 1;
Seq = 100;
```

客户端进入 `SYN_SENT` 状态。

主要作用：

- 请求建立连接。
- 告知服务器自己的初始序列号。
- 携带 MSS 等 TCP 协商选项。

## 3. 第二次握手

服务器返回：

```cpp
SYN = 1;
ACK = 1;

Seq = 500;
Ack = 101;
```

服务器进入 `SYN_RECEIVED` 状态。

主要作用：

- 确认客户端的连接请求。
- 告知客户端自己的初始序列号。
- 返回协商结果。

为什么 Ack 是 101？

因为 SYN 本身会占用一个序列号。

```cpp
100 + 1 = 101;
```

## 4. 第三次握手

客户端返回：

```cpp
ACK = 1;

Seq = 101;
Ack = 501;
```

客户端确认已经收到服务器的初始序列号。

服务器收到这个 ACK 后进入 `ESTABLISHED` 状态。

双方即可正常通信。

---

## 5. 为什么需要三次握手？两次不行吗？

这是非常高频的面试题。

### 原因一：确认双方的初始序列号

TCP 是全双工通信，两个传输方向拥有独立的序列号。

双方都需要确认对方的初始序列号。

| 握手次数 | 完成的事情 |
|---|---|
| 第一次 | 客户端发送自己的初始序列号 |
| 第二次 | 服务器确认客户端序列号，同时发送自己的序列号 |
| 第三次 | 客户端确认服务器序列号 |

如果只有两次，服务器无法确定客户端是否收到了自己的初始序列号。

### 原因二：避免历史连接请求造成错误连接

假设发生以下情况。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant N as 网络
    participant S as 服务器

    C->>N: 发送旧 SYN
    Note over N: 网络拥塞，旧 SYN 滞留

    C->>S: 发起新的连接
    S->>C: SYN+ACK
    C->>S: ACK
    Note over C,S: 正常通信并关闭

    N->>S: 旧 SYN 延迟到达
    S->>C: SYN+ACK
    C->>S: RST，拒绝无效连接
```

如果服务器只经过两次握手就认为连接已经完全建立，延迟到达的历史 SYN 可能导致错误的连接状态。

三次握手可以降低这种历史重复连接请求带来的问题。这也是 TCP 标准明确指出的重要设计原因。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9293.html?utm_source=chatgpt.com)

## 6. 三次握手需要多少时间？

先理解一个非常重要的概念。

### RTT（Round Trip Time，往返时间）

表示数据从客户端发送到服务器，再由服务器返回客户端所经过的时间。

假设网络上下行对称。

| 单程延迟 | RTT |
|---:|---:|
| 10ms | 20ms |
| 25ms | 50ms |
| 50ms | 100ms |
| 100ms | 200ms |

在没有丢包等额外开销的情况下，普通 TCP 客户端通常经过约 **1 RTT** 就能发送第三次握手以及后续业务数据。

如果 RTT 为 100ms，那么仅建立 TCP 连接，客户端通常就需要等待约 100ms。

这也是游戏服务器往往会复用长期连接的原因之一。

## 7. 第三次握手可以携带数据吗？

可以。

第三次握手能够同时携带业务数据。

如果第三次握手丢失，服务器可能重新发送 SYN+ACK，客户端再回复 ACK。后续带有正确确认号的数据也可能完成握手。

---

# 五、TCP 四次挥手（★★★★★）

## 1. 四次挥手流程

TCP 是全双工通信，客户端和服务器都可以独立发送数据。

因此，两个方向可以分别关闭。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    Note over C,S: ESTABLISHED

    C->>S: 第一次 FIN
    Note over C: FIN_WAIT_1

    S->>C: 第二次 ACK
    Note over C: FIN_WAIT_2
    Note over S: CLOSE_WAIT

    S->>C: 剩余业务数据

    S->>C: 第三次 FIN
    Note over S: LAST_ACK

    C->>S: 第四次 ACK
    Note over C: TIME_WAIT
    Note over S: CLOSED

    Note over C: 等待 2MSL 后 CLOSED
```

## 2. 每一次挥手的作用

### 第一次挥手

客户端发送 FIN。

```cpp
FIN = 1;
```

表示客户端已经没有新的数据需要发送，但仍然可以接收服务器的数据。

### 第二次挥手

服务器返回 ACK。

表示服务器已经收到客户端的关闭请求。

此时服务器可能还有剩余数据需要发送，因此可以继续发送。

### 第三次挥手

服务器处理完所有剩余数据后发送 FIN。

表示服务器也完成了发送。

### 第四次挥手

客户端返回 ACK。

服务器收到确认后关闭连接，客户端进入 `TIME_WAIT` 状态。

## 3. 为什么建立连接需要三次，关闭连接通常需要四次？

建立连接时，服务器可以将以下两个操作合并。

- 确认客户端的 SYN。
- 发送自己的 SYN。

因此使用 SYN+ACK。

关闭连接时，服务器收到 FIN 后，可能还有业务数据没有发送完毕。

服务器需要先确认 FIN，等到数据发送完成后，再发送自己的 FIN。

所以典型过程为四次挥手。

如果服务器收到 FIN 时已经准备好关闭发送方向，也可以将 ACK 和 FIN 合并，此时可能只需要三个报文段。

---

## 4. 为什么需要 TIME_WAIT？

TIME_WAIT 是主动关闭连接的一方通常会进入的状态。

### 原因一：确保最后一个 ACK 能够得到补救

假设最后一次 ACK 丢失。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    S->>C: FIN
    C--xS: ACK 丢失

    Note over C: TIME_WAIT
    Note over S: 等待超时

    S->>C: 重新发送 FIN
    C->>S: 重新发送 ACK

    Note over S: 正常关闭
```

如果客户端立即销毁连接状态，就无法正常处理服务器重发的 FIN。

### 原因二：避免历史数据影响新连接

网络中可能存在尚未消失的旧报文。

如果立即复用完全相同的连接四元组，旧连接中的报文可能干扰新连接。

TCP 通过 TIME_WAIT 为历史报文提供过期时间。

### 2MSL 是什么？

MSL 全称 Maximum Segment Lifetime，最大报文段生存时间。

标准规定的 TIME_WAIT 等待时间为：

\[
TIME\_WAIT=2\times MSL
\]

具体系统的等待时间和相关优化策略可能有所不同。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9293.html?utm_source=chatgpt.com)

## 5. TIME_WAIT 和 CLOSE_WAIT 的区别

| 对比 | TIME_WAIT | CLOSE_WAIT |
|---|---|---|
| 常见出现位置 | 主动关闭方 | 被动关闭方 |
| 含义 | 等待旧报文过期 | 等待本地应用关闭连接 |
| 是否正常 | 正常 TCP 状态 | 正常 TCP 状态 |
| 大量出现的常见原因 | 高频建立、关闭连接 | 应用未及时关闭 Socket |
| 处理方向 | 连接复用、减少短连接 | 检查连接生命周期和资源释放 |

**面试重点：大量 CLOSE_WAIT 长时间堆积，通常优先检查应用程序是否忘记关闭连接。**

---

# 六、TCP 如何保证可靠传输（★★★★★）

TCP 的可靠性主要依赖以下机制。

| 机制 | 作用 |
|---|---|
| Sequence Number（序列号） | 排序、识别重复数据 |
| ACK（确认应答） | 告诉发送方已经接收的数据 |
| Checksum（校验和） | 检测传输错误 |
| Retransmission（重传） | 恢复丢失数据 |
| Sliding Window（滑动窗口） | 支持连续发送和确认 |
| Flow Control（流量控制） | 避免接收端处理不过来 |
| Congestion Control（拥塞控制） | 避免网络过载 |

## 1. 确认应答机制

客户端发送数据，服务器接收后返回 ACK。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: Seq=1001，长度100
    S->>C: ACK=1101

    C->>S: Seq=1101，长度100
    S->>C: ACK=1201

    C->>S: Seq=1201，长度100
    S->>C: ACK=1301
```

这是简化流程。实际 TCP 通常允许多个报文段在收到 ACK 前连续发送，也可能采用延迟确认。

## 2. 超时重传（Timeout Retransmission）

假设第二个数据段发生丢失。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: 数据 A
    S->>C: ACK

    C--xS: 数据 B 丢失

    Note over C: 等待重传超时 RTO

    C->>S: 重新发送数据 B
    S->>C: ACK
```

发送方会维护重传定时器。

如果等待超过 RTO（Retransmission Timeout，重传超时时间），仍然没有收到相应确认，就可以触发重传。

RTO 通常会参考：

- RTT（往返时间）
- SRTT（平滑往返时间）
- RTTVAR（往返时间变化程度）
- 时钟精度和最小超时限制

简化理解为：

\[
RTO\approx SRTT+4\times RTTVAR
\]

网络越不稳定，通常需要预留越大的等待空间。

## 3. 快速重传（Fast Retransmit）

如果每一次丢包都等到超时才进行重传，延迟可能很大。

TCP 可以通过重复 ACK 等信号提前发现可能的丢包。

假设每段数据长度为 100 字节。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: A，Seq=1001
    S->>C: ACK=1101

    C--xS: B，Seq=1101 丢失

    C->>S: C，Seq=1201
    S->>C: ACK=1101，重复1

    C->>S: D，Seq=1301
    S->>C: ACK=1101，重复2

    C->>S: E，Seq=1401
    S->>C: ACK=1101，重复3

    C->>S: 快速重传 B
    S->>C: ACK=1501
```

接收端虽然收到了 C、D、E，但由于 B 缺失，累计确认号仍然停留在 1101。

经典 TCP 快速重传算法在收到三个重复 ACK 后，可以触发快速重传。

现代 TCP 实现还可能使用其他丢包检测算法。[rfc-editor.org](https://www.rfc-editor.org/info/rfc5681/?utm_source=chatgpt.com)

## 4. SACK（Selective Acknowledgment，选择性确认）

普通累计 ACK 主要告诉发送方已经连续收到哪里。

如果出现多个数据段丢失，发送方不一定能立即判断哪些后续数据已经成功到达。

SACK 可以额外告知发送方已经收到的、不连续的字节范围。

例如：

| 数据段 | 接收状态 |
|---|---|
| A | 已收到 |
| B | 丢失 |
| C | 已收到 |
| D | 已收到 |
| E | 丢失 |
| F | 已收到 |

接收方可以通过 SACK 告诉发送方，C、D、F 已经收到。

发送方可以针对缺失的数据进行重传，减少不必要的带宽消耗。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc2018.html?utm_source=chatgpt.com)

---

# 七、TCP 滑动窗口（★★★★★）

## 1. 为什么需要滑动窗口？

假设没有滑动窗口。

客户端每发送一个数据包，都必须等待服务器确认后，才能继续发送下一个。

假设：

- 每次发送 1000 字节。
- RTT 为 100ms。

那么每秒最多完成约 10 次发送。

\[
吞吐量=\frac{1000}{0.1}=10000\ Bytes/s
\]

约为 10 KB/s。

即使实际网络带宽很高，也没有充分利用。

## 2. 滑动窗口原理

滑动窗口允许发送方在收到 ACK 之前连续发送多个数据段。

假设发送窗口允许同时存在 4 个尚未确认的数据段。

```mermaid
sequenceDiagram
    participant C as 发送方
    participant S as 接收方

    C->>S: 数据1
    C->>S: 数据2
    C->>S: 数据3
    C->>S: 数据4

    S->>C: 确认数据1、2

    Note over C: 窗口向前滑动

    C->>S: 数据5
    C->>S: 数据6

    S->>C: 确认数据3、4、5、6
```

发送窗口中的数据可以分成四种状态。

| 状态 | 含义 |
|---|---|
| 已发送、已确认 | 可以释放相应发送缓存 |
| 已发送、未确认 | 等待 ACK，必要时重传 |
| 未发送、允许发送 | 当前窗口还有可用空间 |
| 未发送、禁止发送 | 已超过当前窗口限制 |

随着 ACK 到达，窗口不断向前移动，因此叫作滑动窗口。

## 3. 窗口大小和吞吐量的关系

在窗口受限、忽略丢包及其他开销的情况下：

\[
吞吐量\approx\frac{窗口大小}{RTT}
\]

假设：

- 窗口大小为 64 KiB。
- RTT 为 100ms。

那么理论吞吐量约为：

\[
\frac{64}{0.1}=640\ KiB/s
\]

这说明即使网络带宽很高，如果窗口过小、RTT 过大，实际吞吐量依然会受到限制。

---

# 八、TCP 流量控制和拥塞控制（★★★★★）

这两个概念非常容易混淆。

## 1. 流量控制（Flow Control）

### 解决什么问题？

发送方发送速度过快，导致接收方处理不过来。

例如游戏服务器接收到大量客户端数据，但游戏线程因为卡顿，没有及时读取 Socket 接收缓存。

```mermaid
flowchart LR
    A["客户端<br/>发送数据"] --> B["服务器接收缓冲区"]
    B --> C["游戏线程<br/>读取数据"]
    B --> D["剩余空间减少"]
    D --> E["通知客户端减小发送窗口"]
    E --> A
```

TCP 接收端通过通告接收窗口 RWND（Receive Window）来控制发送方可以继续发送的数据量。

例如：

| 接收缓冲区容量 | 已使用 | 可用窗口示例 |
|---:|---:|---:|
| 10000 | 2000 | 8000 |
| 10000 | 6000 | 4000 |
| 10000 | 9000 | 1000 |
| 10000 | 10000 | 0 |

当接收窗口为 0 时，发送方通常暂停发送新的普通数据，并通过零窗口探测等机制了解窗口是否恢复。

---

## 2. 拥塞控制（Congestion Control）

### 解决什么问题？

客户端和服务器之间的网络出现拥塞。

例如：

- 路由器队列堆积。
- 网络带宽不足。
- 大量连接同时发送数据。
- 网络延迟突然增加。
- 数据包大量丢失。

发送方通过维护 CWND（Congestion Window，拥塞窗口）来限制网络中的在途数据量。

经典 TCP 拥塞控制包含四个重要机制。

### ① 慢启动（Slow Start）

刚建立连接时，发送方还不了解网络能够承受多大的流量。

先从相对较小的拥塞窗口开始发送，然后根据 ACK 的到达逐步增加。

在理想的简化模型中，每经过一个 RTT，拥塞窗口可以近似翻倍。

| RTT 轮次 | CWND 示例 |
|---|---:|
| 第1轮 | 1 MSS |
| 第2轮 | 2 MSS |
| 第3轮 | 4 MSS |
| 第4轮 | 8 MSS |
| 第5轮 | 16 MSS |

MSS 是 Maximum Segment Size，最大报文段数据大小。

这里从 1 MSS 开始仅用于演示，现代实现的初始窗口通常可以更大。

### ② 拥塞避免（Congestion Avoidance）

当拥塞窗口达到慢启动阈值 SSThresh 后，经典 Reno 算法会进入相对缓慢的线性增长阶段。

例如：

```cpp
// 简化示意，每个 RTT 增加约一个 MSS

16 → 17 → 18 → 19 → 20
```

避免发送速率增长过快，再次引发拥塞。

### ③ 快速重传（Fast Retransmit）

通过重复 ACK 等信号提前发现丢包并重传。

### ④ 快速恢复（Fast Recovery）

判断发生部分丢包时，适当减小拥塞窗口，并尽量维持已有的数据传输能力。

经典 Reno 中，快速重传和超时重传对应的窗口调整策略不同。现代常见拥塞控制算法还包括 CUBIC、BBR 等，具体增长规律也不同。

以上四种机制属于经典 TCP 拥塞控制体系。[rfc-editor.org](https://www.rfc-editor.org/info/rfc5681/?utm_source=chatgpt.com)

---

## 3. 流量控制与拥塞控制的区别

| 对比 | 流量控制 | 拥塞控制 |
|---|---|---|
| 保护对象 | 接收端 | 整个网络路径 |
| 解决问题 | 接收端处理不过来 | 网络承载能力不足 |
| 核心变量 | RWND | CWND |
| 主要依据 | 接收缓冲区可用空间 | ACK、丢包、RTT、拥塞信号 |
| 控制来源 | 接收端通告 | 发送端算法计算 |

实际发送能力同时受到两者限制。

\[
发送窗口=\min(rwnd,cwnd)
\]

如果已经有部分数据在网络中传输，那么允许继续发送的数据量可简化为：

\[
可发送量=\max(0,\min(rwnd,cwnd)-在途数据量)
\]

例如：

```cpp
// 接收窗口
RWND = 10000;

// 拥塞窗口
CWND = 6000;

// 已发送但尚未确认的在途数据
InFlight = 2000;

// 当前可继续发送的数据
Available = Min(RWND, CWND) - InFlight;

// 6000 - 2000 = 4000 字节
```

[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc5681.html?utm_source=chatgpt.com)

---

# 九、TCP 粘包和拆包问题（★★★★★）

这是游戏客户端 C++ 开发的重点面试题。

## 1. 为什么会出现粘包和拆包？

因为 TCP 是面向字节流的协议。

TCP 只负责传输连续字节，并不保留应用程序每一次 `Send()` 调用的业务消息边界。

例如客户端连续发送三条消息。

```cpp
Socket->Send("Login");
Socket->Send("Attack");
Socket->Send("Move");
```

以上为简化伪代码。

接收端可能出现以下情况。

### 情况一：符合业务预期

```cpp
Recv() → "Login"
Recv() → "Attack"
Recv() → "Move"
```

### 情况二：粘包

```cpp
Recv() → "LoginAttackMove"
```

多条业务消息被一次读取。

### 情况三：拆包

```cpp
Recv() → "Log"
Recv() → "in"
Recv() → "Attack"
Recv() → "Move"
```

一条业务消息需要多次读取才能获取完整。

### 情况四：粘包和拆包同时发生

```cpp
Recv() → "LoginAtt"
Recv() → "ackMo"
Recv() → "ve"
```

这些情况都属于正常的 TCP 字节流行为。

即使关闭 Nagle 算法，也无法保证一次 Send 对应一次 Recv。

---

## 2. 如何解决粘包和拆包？

常见有三种方案。

| 方案 | 原理 | 缺点 |
|---|---|---|
| 固定长度 | 每条消息固定大小 | 容易浪费带宽 |
| 特殊分隔符 | 通过换行符等识别消息结束位置 | 需要处理转义 |
| 长度字段 + 数据体 | 先读取长度，再读取对应数据 | 需要维护接收缓存 |

游戏自定义 TCP 协议中，比较常用的是 **消息头 + 消息体**。

## 3. 自定义消息头

例如定义以下业务协议。

| 字段 | 长度 | 作用 |
|---|---:|---|
| BodyLength | 4 字节 | 消息体长度 |
| MessageID | 2 字节 | 消息类型 |
| Body | 可变 | 消息数据 |

消息类型示例。

```cpp
enum class EMessageID : uint16
{
    Login       = 1001, // 登录
    Move        = 1002, // 移动
    Attack      = 1003, // 攻击
    Chat        = 1004, // 聊天
    GetBag      = 1005, // 获取背包
};
```

假设一条攻击消息如下。

| BodyLength | MessageID | Body |
|---:|---:|---|
| 12 | 1003 | 12 字节攻击数据 |

那么完整消息长度为：

\[
4+2+12=18\ Bytes
\]

接收端只要缓存的数据不足 18 字节，就继续等待后续数据。

## 4. UE5 C++ 拆包示例

下面使用大端字节序，示例重点展示接收缓冲区和消息解析过程。

```cpp
// TCP 持续接收的字节缓存
TArray<uint8> ReceiveBuffer;

// 消息头长度
constexpr int32 HeaderSize = 6;

// 限制单条消息的最大长度，防止异常长度导致内存问题
constexpr uint32 MaxBodySize = 1024 * 1024;

bool ParseMessages()
{
    int32 ReadOffset = 0;

    while (ReceiveBuffer.Num() - ReadOffset >= HeaderSize)
    {
        const uint8* Data =
            ReceiveBuffer.GetData() + ReadOffset;

        // 读取前4字节的消息体长度
        // 网络字节序采用大端序
        const uint32 BodyLength =
            (uint32(Data[0]) << 24) |
            (uint32(Data[1]) << 16) |
            (uint32(Data[2]) << 8)  |
             uint32(Data[3]);

        // 读取消息类型
        const uint16 MessageID =
            (uint16(Data[4]) << 8) |
             uint16(Data[5]);

        // 检查消息长度是否合法
        if (BodyLength > MaxBodySize)
        {
            ReceiveBuffer.Reset();
            return false; // 通知调用者关闭异常连接
        }

        const int32 TotalLength =
            HeaderSize + static_cast<int32>(BodyLength);

        // 数据还没有接收完整，等待下一次 Recv
        if (ReceiveBuffer.Num() - ReadOffset < TotalLength)
        {
            break;
        }

        // 获取完整消息体
        const uint8* Body = Data + HeaderSize;

        // 分发给对应的业务处理函数
        HandleMessage(MessageID, Body, BodyLength);

        // 移动读取位置，继续解析下一条消息
        ReadOffset += TotalLength;
    }

    // 统一移除已经处理的数据
    if (ReadOffset > 0)
    {
        ReceiveBuffer.RemoveAt(0, ReadOffset);
    }

    return true;
}
```

完整处理流程如下。

```mermaid
flowchart TD
    A["Socket 收到字节数据"] --> B["追加到接收缓存"]
    B --> C{"是否满足消息头长度"}
    C -->|否| D["等待更多数据"]
    C -->|是| E["读取消息长度和类型"]
    E --> F{"长度是否合法"}
    F -->|否| G["关闭异常连接"]
    F -->|是| H{"消息体是否完整"}
    H -->|否| D
    H -->|是| I["解析并分发消息"]
    I --> J["移动读取位置"]
    J --> C
```

实际商业项目还需要考虑：

- 环形缓冲区，减少频繁内存移动。
- `Send()` 部分发送问题。
- Socket 接收线程与游戏线程之间的数据传递。
- 消息反序列化和数据合法性校验。
- `HandleMessage` 中数据指针的生命周期。
- 断线重连和接收缓存上限。

---

# 十、TCP 为什么不适合部分实时战斗同步？

## 1. 队头阻塞（Head-of-Line Blocking）

这是游戏网络同步中非常重要的概念。

假设服务器每隔 50ms 向客户端发送一次怪物位置。

| 快照编号 | 发送时间 | 怪物位置 |
|---|---:|---:|
| 1 | 0ms | X=100 |
| 2 | 50ms | X=110 |
| 3 | 100ms | X=120 |
| 4 | 150ms | X=130 |
| 5 | 200ms | X=140 |
| 6 | 250ms | X=150 |

假设第二份快照所在的 TCP 数据段丢失，第三、第四、第五份快照已经到达。

TCP 为了保证字节流有序交付，必须等待缺失的字节被补齐。

```mermaid
sequenceDiagram
    participant S as 游戏服务器
    participant T as 客户端TCP
    participant G as 游戏逻辑

    S->>T: 快照1
    T->>G: 快照1

    S--xT: 快照2丢失
    S->>T: 快照3
    S->>T: 快照4
    S->>T: 快照5

    Note over T: 暂存后续数据
    Note over G: 仍然只能使用快照1

    S->>T: 重传快照2
    T->>G: 交付快照2、3、4、5
```

即使更新的位置已经到达客户端操作系统，游戏逻辑仍然可能无法读取这些数据。

这就是 TCP 的队头阻塞。

## 2. TCP 和 UDP 丢包交互演示

下面模拟同一组位置更新发生丢包时的情况。可以拖动时间轴，或者关闭第二份快照丢失的选项，观察两种传输方式的区别。







这里假设每份快照都包含完整位置，TCP 缺失的数据在 230ms 时得到补齐。实际重传时间由网络情况和协议实现决定。

对于实时游戏，新的位置快照通常可以覆盖旧的位置快照。因此，等待过期位置恢复有时会增加不必要的表现延迟。

---

# 十一、UDP 详解（★★★★★）

## 1. 什么是 UDP？

UDP 全称 User Datagram Protocol，用户数据报协议。

它具有以下特点。

- 无连接（Connectionless）
- 面向数据报（Datagram）
- 保留消息边界
- 不保证数据一定到达
- 不保证数据顺序
- 不保证数据不重复
- 不自动进行重传
- 没有内置的流量控制和拥塞控制
- 协议头开销较小

UDP 将大量传输策略交给上层协议决定。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc768.html?utm_source=chatgpt.com)

## 2. UDP 为什么不需要三次握手？

UDP 自身没有建立 TCP 式连接的过程。

客户端只要知道目标 IP 和端口，就可以发送数据报。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: 移动数据
    C->>S: 攻击数据
    S->>C: 怪物状态
    S->>C: 角色血量
```

但是，无连接不代表游戏不需要维护连接状态。

实际游戏往往会在 UDP 上层实现：

- 登录验证。
- 会话 ID。
- 连接握手。
- 心跳检测。
- 超时断开。
- 数据加密和身份认证。
- 可靠消息机制。

例如 UE5 的网络连接也会维护玩家连接状态和数据传输状态。

## 3. UDP 报文头结构

UDP 基础报文头只有 8 字节。

| 字段 | 大小 | 作用 |
|---|---:|---|
| Source Port | 2 字节 | 源端口 |
| Destination Port | 2 字节 | 目标端口 |
| Length | 2 字节 | UDP 报文总长度 |
| Checksum | 2 字节 | 校验和 |

对比 TCP。

| 对比项 | TCP | UDP |
|---|---:|---:|
| 基础报文头 | 20 字节 | 8 字节 |
| 序列号 | 有 | 无 |
| 确认号 | 有 | 无 |
| 滑动窗口 | 有 | 无 |
| 连接控制 | 有 | 无 |
| 自动重传 | 有 | 无 |

如果业务数据只有 40 字节，使用 IPv4，并忽略 IP 选项和其他额外开销。

TCP：

\[
20+20+40=80\ Bytes
\]

UDP：

\[
20+8+40=68\ Bytes
\]

不过，游戏使用 UDP 自定义可靠协议时，也需要加入自己的消息头、序列号、认证数据等开销。

---

# 十二、UDP 为什么适合实时游戏（★★★★★）

主要原因有以下四个。

## 1. 允许丢弃过期数据

假设服务器发送：

```cpp
Snapshot101.Position = 100;
Snapshot102.Position = 110;
Snapshot103.Position = 120;
```

如果 Snapshot102 丢失，而 Snapshot103 成功到达。

客户端仍然可以使用 Snapshot103 的位置进行更新。

```cpp
// 收到更新的位置快照
CurrentPosition = Snapshot103.Position;
```

游戏可以通过插值、外推等方式处理缺失的中间状态。

## 2. 不会因为底层严格有序交付而统一阻塞

假设客户端同时需要接收：

- 怪物位置。
- 玩家位置。
- 技能特效。
- Boss 血量。
- 场景天气。

如果某个怪物的位置更新丢失，其他独立数据仍然可以继续处理。

当然，若应用层自行实现全局可靠有序队列，也可能重新引入队头阻塞。

## 3. 可以为不同消息设计不同可靠性

| 消息类型 | 可靠性需求 | 推荐处理方式 |
|---|---|---|
| 玩家位置 | 可丢失旧状态 | 只保留最新有效快照 |
| 玩家朝向 | 可丢失旧状态 | 序列号过滤 |
| 动画参数 | 可丢失部分更新 | 状态覆盖 |
| 普通特效 | 可允许丢失 | 不可靠发送 |
| 技能释放请求 | 需要明确处理结果 | 可靠机制或输入冗余 |
| 死亡状态 | 必须最终正确 | 权威状态同步 |
| 装备切换 | 必须最终正确 | 可靠消息或持久状态同步 |
| 道具购买 | 必须避免重复结算 | 可靠通信 + 业务幂等 |

## 4. 可以自定义传输策略

游戏可以根据数据的重要程度决定：

- 是否重传。
- 重传多少次。
- 消息什么时候过期。
- 是否必须按顺序处理。
- 是否允许新数据覆盖旧数据。
- 是否需要更高发送优先级。

**UDP 对实时游戏最大的价值是允许应用层根据业务数据的时效性，自行决定传输策略。**

UDP 也会受到网络拥塞、排队、带宽和物理传播延迟的影响，并不保证每个数据包都比 TCP 更快到达。

---

# 十三、UDP 如何解决丢包、乱序和重复包（★★★★★）

## 1. 乱序问题

服务器按照以下顺序发送：

```cpp
100 → 101 → 102 → 103
```

由于网络路径和排队情况不同，客户端可能收到：

```cpp
100 → 102 → 101 → 103
```

如果直接使用接收顺序更新位置，就会产生回退。

| 到达顺序 | 快照编号 | 位置 |
|---|---:|---:|
| 第1次 | 100 | X=10 |
| 第2次 | 102 | X=30 |
| 第3次 | 101 | X=20 |
| 第4次 | 103 | X=40 |

玩家可能先向前移动，然后突然向后移动，再继续向前。

### 解决方案：序列号

为每一个快照增加一个递增序列号。

```cpp
struct FPositionSnapshot
{
    uint32 Sequence;     // 快照序列号
    float ServerTime;    // 服务器时间
    FVector Position;    // 角色位置
    FVector Velocity;    // 角色速度
};
```

接收时检查序列号。

```cpp
bool bHasReceivedSnapshot = false;
uint32 LastSequence = 0;

// 考虑 uint32 序列号回绕
bool IsNewerSequence(uint32 NewSeq, uint32 OldSeq)
{
    const uint32 Diff = NewSeq - OldSeq;

    return Diff != 0 && Diff < 0x80000000u;
}

void ReceiveSnapshot(const FPositionSnapshot& Snapshot)
{
    // 如果已经收到更新的数据，丢弃过期或重复快照
    if (bHasReceivedSnapshot &&
        !IsNewerSequence(Snapshot.Sequence, LastSequence))
    {
        return;
    }

    bHasReceivedSnapshot = true;
    LastSequence = Snapshot.Sequence;

    // 更新目标位置，供后续视觉平滑使用
    TargetPosition = Snapshot.Position;
}
```

这里采用最新快照覆盖策略，假设有效序列号之间的距离小于序列空间的一半。

如果使用快照插值缓冲区，部分晚到的快照仍然可能有价值，可以按照服务器时间插入缓冲区。

---

## 2. 重复包问题

假设客户端发送一次攻击请求。

```cpp
AttackID = 1001;
Damage = 100;
```

如果该请求重复到达两次，服务器直接执行：

```cpp
HP -= 100;
HP -= 100;
```

就会产生重复伤害。

### 解决方案：业务事件 ID 去重

```cpp
// 示例，仅展示事件去重逻辑
TSet<uint32> ProcessedAttackIDs;

void ProcessAttack(uint32 AttackID)
{
    // 已经处理过这次攻击
    if (ProcessedAttackIDs.Contains(AttackID))
    {
        return;
    }

    // 服务器检查攻击是否合法
    if (!ValidateAttack(AttackID))
    {
        return;
    }

    // 记录已经处理的攻击
    ProcessedAttackIDs.Add(AttackID);

    // 由服务器执行攻击判定和伤害计算
    ExecuteServerAttack();
}
```

实际项目还需要：

- 区分不同玩家和会话。
- 设置事件 ID 的有效范围。
- 清理过期记录，避免集合无限增长。
- 对多段攻击区分攻击实例和伤害段。
- 处理重复请求时返回已有处理结果。

---

## 3. UDP 丢包问题

针对不同类型的数据，可以使用不同方案。

### 方案一：直接丢弃

适用于位置、朝向等可以被新状态覆盖的数据。

```cpp
位置1 → 位置2丢失 → 位置3
```

直接使用更新的位置3。

### 方案二：冗余发送（Redundancy）

每次发送当前输入时，同时携带前几帧输入。

例如：

| 数据包 | 携带的输入 |
|---|---|
| Packet100 | Input98、99、100 |
| Packet101 | Input99、100、101 |
| Packet102 | Input100、101、102 |
| Packet103 | Input101、102、103 |

即使 Packet101 丢失，服务器依然可以从 Packet102 中获取 Input101。

```cpp
struct FPlayerInput
{
    uint32 FrameID;      // 输入帧编号

    FVector2D MoveAxis;  // 移动输入

    bool bAttack;        // 攻击
    bool bDodge;         // 闪避
    bool bJump;          // 跳跃
};

struct FInputPacket
{
    FPlayerInput CurrentInput;   // 当前帧
    FPlayerInput PreviousInput;  // 上一帧
    FPlayerInput OlderInput;     // 上上帧
};
```

服务器根据 FrameID 去重。

这种方案特别适合实时动作游戏的输入同步，可以降低等待丢包重传造成的额外延迟。

### 方案三：ACK + 超时重传

适用于必须送达的关键消息。

### 方案四：状态重新同步

即使某次血量变化的通知丢失，后续仍然通过权威血量状态进行修正。

例如：

```cpp
// 客户端当前显示
HP = 100;

// 服务器第一次扣血
HP = 80;  // 该次状态更新丢失

// 服务器第二次扣血
HP = 60;  // 成功同步

// 客户端直接修正为权威状态
HP = 60;
```

这也是状态同步中非常重要的设计思路。

---

# 十四、如何基于 UDP 实现可靠传输（★★★★★）

这是中高级游戏客户端岗位非常重要的一道面试题。

一般称为 Reliable UDP，可靠 UDP，简称 RUDP。

RUDP 是一类基于 UDP 构建可靠机制的协议设计，并没有统一规定所有项目必须使用的报文格式。

## 1. 基本架构

```mermaid
flowchart TD
    A["游戏业务层"] --> B["消息分类"]
    B --> C["可靠有序消息"]
    B --> D["可靠无序消息"]
    B --> E["不可靠最新状态"]

    C --> F["序列号、ACK、重传、排序"]
    D --> G["序列号、ACK、重传、去重"]
    E --> H["快照序列号、过期过滤"]

    F --> I["发送调度与拥塞控制"]
    G --> I
    H --> I

    I --> J["UDP Socket"]
```

## 2. 自定义 UDP 报文头

例如设计一个简化结构。

```cpp
struct FGamePacketHeader
{
    uint32 Sequence;    // 当前数据包编号

    uint32 Ack;         // 已接收的最新数据包编号

    uint32 AckBits;     // 前32个包的接收状态

    uint16 MessageID;   // 消息类型

    uint16 Length;      // 业务数据长度
};
```

这些字段需要通过明确的网络序列化格式发送，不能直接假设 C++ 结构体内存布局跨平台一致。

## 3. ACK 确认机制

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: 可靠消息 Seq=100
    S->>C: ACK=100

    C--xS: 可靠消息 Seq=101 丢失
    C->>S: 可靠消息 Seq=102
    S->>C: ACK=102，标记101未收到

    Note over C: 检测到101可能丢失

    C->>S: 重新发送101对应的消息
    S->>C: 确认消息已收到
```

发送方需要保存尚未确认的可靠消息。

```cpp
struct FPendingMessage
{
    uint32 MessageSequence; // 可靠消息序列号

    TArray<uint8> Data;     // 待确认的数据

    double LastSendTime;    // 上一次发送时间

    int32 RetryCount;       // 重传次数
};
```

## 4. ACK Bits（确认位图）

如果每接收一个数据包都单独发送一条 ACK，可能增加额外带宽。

可以使用位图，在一次通信中确认多个历史数据包。

假设：

```cpp
Ack = 100;
```

约定 AckBits 的第 0 位表示 99 号包，第 1 位表示 98 号包，以此类推。

| 位编号 | 数据包编号 | 是否收到 |
|---:|---:|---|
| Bit0 | 99 | 1 |
| Bit1 | 98 | 1 |
| Bit2 | 97 | 0 |
| Bit3 | 96 | 1 |
| Bit4 | 95 | 1 |

那么：

```cpp
AckBits = 0b11011;
```

代表 99、98、96、95 已经收到，97 暂时没有收到。

发送方结合等待时间和后续确认信息，判断是否需要重传。

```cpp
bool IsPacketAcked(
    uint32 Sequence,
    uint32 Ack,
    uint32 AckBits)
{
    // 最新确认的数据包
    if (Sequence == Ack)
    {
        return true;
    }

    // 计算与最新确认包的距离
    const uint32 Diff = Ack - Sequence;

    // 已经超出位图表示范围
    if (Diff == 0 || Diff > 32)
    {
        return false;
    }

    // 检查对应的二进制位
    return (AckBits & (1u << (Diff - 1))) != 0;
}
```

注意，超出位图范围只能说明当前确认信息无法表示该包的状态，不能直接证明它一定丢失。

## 5. 超时重传

简化伪代码如下。

```cpp
void UpdateReliableMessages(double CurrentTime)
{
    for (auto& Pair : PendingMessages)
    {
        FPendingMessage& Message = Pair.Value;

        // 计算距离上次发送过去的时间
        const double Elapsed =
            CurrentTime - Message.LastSendTime;

        // 尚未到达重传时间
        if (Elapsed < CurrentRTO)
        {
            continue;
        }

        // 超过最大重试次数
        if (Message.RetryCount >= MaxRetryCount)
        {
            // 标记连接异常，稍后统一处理
            bConnectionFailed = true;
            break;
        }

        // 将同一条可靠消息重新加入发送队列
        QueueForResend(Message);

        Message.LastSendTime = CurrentTime;
        Message.RetryCount++;
    }
}
```

这段代码主要展示重传思路。完善的实现还需要：

- 动态计算 RTO。
- 重传退避。
- 拥塞控制和发送速率限制。
- 发送队列优先级。
- 数据包编号与业务消息编号分离。
- 接收端的消息去重。
- ACK 丢失处理。
- 序列号回绕。
- 超时断线。
- 乱序缓存上限。

---

# 十五、可靠传输一定要保证顺序吗？

不一定。

这是游戏网络设计中非常重要的知识点。

**可靠性（Reliability）和有序性（Ordering）是两个不同的概念。**

| 传输模式 | 可靠 | 有序 | 使用场景 |
|---|---|---|---|
| Reliable Ordered | 是 | 是 | 有严格依赖关系的指令 |
| Reliable Unordered | 是 | 否 | 相互独立的重要事件 |
| Unreliable | 否 | 否 | 临时特效、声音 |
| Unreliable Sequenced | 否 | 只接受更新序列 | 位置、朝向、实时状态 |

## 1. 可靠有序

例如：

```cpp
创建角色 → 初始化装备 → 使用装备
```

后面的操作依赖前面的操作。

如果前面的消息没有到达，后面的消息需要等待。

## 2. 可靠无序

例如：

```cpp
怪物A死亡事件
怪物B死亡事件
怪物C死亡事件
```

如果三个事件之间没有依赖，可以分别确认和处理。

怪物 A 的消息丢失，不需要阻塞怪物 B 和 C 的处理。

## 3. 不可靠有序更新

例如：

```cpp
位置100 → 位置101 → 位置102
```

客户端已经收到位置102，再收到位置101时，直接丢弃旧位置。

这里的有序表示过滤过期状态，不要求每一条消息都到达。

---

# 十六、UDP 的 MTU 和分片问题（★★★★）

## 1. MTU 是什么？

MTU 全称 Maximum Transmission Unit，最大传输单元。

常见以太网环境下，IP 层 MTU 为 1500 字节。

对于没有额外选项的 IPv4 UDP 数据报：

| 内容 | 大小 |
|---|---:|
| IPv4 Header | 20 字节 |
| UDP Header | 8 字节 |
| UDP Payload | 1472 字节 |
| 合计 | 1500 字节 |

因此：

\[
1500-20-8=1472\ Bytes
\]

IPv6 基础报文头为 40 字节，同样条件下：

\[
1500-40-8=1452\ Bytes
\]

实际路径还可能存在隧道、VPN、额外扩展头等因素，因此不能假设所有网络都支持 1472 字节的 UDP 业务数据。

## 2. 数据包过大会发生什么？

假设发送一个 4000 字节的 UDP 数据报。

某些 IPv4 网络环境中，可能被分成多个 IP 分片。

```mermaid
flowchart TD
    A["4000字节 UDP 数据报"] --> B["IP 分片1"]
    A --> C["IP 分片2"]
    A --> D["IP 分片3"]

    B --> E["接收端"]
    C --> F["分片丢失"]
    D --> E

    E --> G["无法完整重组"]
    F --> G
    G --> H["整个 UDP 数据报不可用"]
```

如果任意一个分片丢失，整个原始 UDP 数据报通常无法交付给应用程序。

部分网络还可能直接丢弃过大的报文。

因此 UDP 应用应尽量避免 IP 分片。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc8085.html?utm_source=chatgpt.com)

## 3. 为什么游戏常把 UDP 包控制在约 1200 字节？

1200 字节是一个常见的保守设计起点，可以给 IP、UDP、游戏协议头和其他网络封装预留空间。

它不是 UDP 的固定上限，也不是所有路径都能保证的绝对安全值。

游戏项目通常还会结合路径 MTU 探测、协议开销和平台要求确定具体限制。

---

# 十七、HTTP 详解（★★★★★）

## 1. 什么是 HTTP？

HTTP 全称 Hypertext Transfer Protocol，超文本传输协议。

它是应用层协议，主要规定：

- 客户端怎样发起请求。
- 服务器怎样返回响应。
- 如何描述资源。
- 如何表示操作类型。
- 如何传输身份验证信息。
- 如何定义错误状态。
- 如何控制缓存。

HTTP 的典型通信方式为 Request-Response（请求响应）。

```mermaid
sequenceDiagram
    participant C as 游戏客户端
    participant S as HTTP服务器
    participant D as 数据库

    C->>S: 请求获取玩家背包
    S->>D: 查询玩家道具
    D->>S: 返回道具数据
    S->>C: HTTP 200 + JSON
```

HTTP 是无状态应用层协议，各版本共享核心请求和响应语义。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9110.html?utm_source=chatgpt.com)

## 2. HTTP 和 TCP 有什么关系？

以传统 HTTP/1.1 为例。

```mermaid
flowchart TD
    A["游戏业务<br/>获取玩家背包"] --> B["HTTP 请求<br/>GET /api/bag"]
    B --> C["TCP<br/>可靠有序传输"]
    C --> D["IP<br/>寻址和路由"]
    D --> E["网络接口<br/>以太网或无线网络"]
```

可以这样理解：

- HTTP 决定发送的数据代表什么业务含义。
- TCP 决定如何可靠地传输这些字节。
- IP 决定如何将数据送往目标主机。

HTTP 请求携带的内容可以是 JSON、二进制数据、Protobuf、图片、文件等。

HTTP 并不强制使用 JSON。

---

# 十八、HTTP 请求和响应结构（★★★★★）

## 1. HTTP 请求报文

假设游戏客户端请求获取玩家背包。

```http
GET /api/player/bag HTTP/1.1
Host: game.example.com
Authorization: Bearer example_token
Accept: application/json

```

HTTP/1.1 请求通常包含以下部分。

| 部分 | 示例 | 作用 |
|---|---|---|
| 请求行 | GET /api/player/bag HTTP/1.1 | 方法、路径、版本 |
| 请求头 | Authorization | 身份验证等元数据 |
| 空行 | CRLF | 分隔头部与消息体 |
| 请求体 | JSON 等 | 携带业务数据，视请求而定 |

### POST 请求示例

```http
POST /api/player/login HTTP/1.1
Host: game.example.com
Content-Type: application/json
Content-Length: 31

{"account":"test","code":"123"}
```

## 2. HTTP 响应报文

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 39

{"code":0,"playerId":10001,"level":60}
```

上面展示的是 HTTP/1.1 文本报文形式，HTTP/2 和 HTTP/3 在网络上传输时使用二进制帧结构。

## 3. 常用 HTTP Header

| 请求头或响应头 | 作用 |
|---|---|
| Host | 指定目标主机 |
| Content-Type | 数据格式 |
| Content-Length | 消息体字节长度 |
| Authorization | 身份认证信息 |
| Accept | 客户端希望接收的数据格式 |
| Accept-Encoding | 支持的内容压缩方式 |
| Cache-Control | 缓存策略 |
| Cookie | 客户端携带的 Cookie |
| Set-Cookie | 服务器设置 Cookie |
| ETag | 资源版本验证标识 |
| Range | 请求资源的指定字节范围 |

其中游戏开发经常使用：

- Authorization 进行登录身份验证。
- Content-Type 定义业务数据格式。
- Range 实现资源断点续传。
- ETag 进行资源缓存验证。

---

# 十九、HTTP 常用请求方法（★★★★★）

| 方法 | 中文含义 | 常见用途 | 标准语义是否幂等 |
|---|---|---|---|
| GET | 获取 | 获取玩家信息 | 是 |
| POST | 提交 | 创建订单、领取奖励 | 通常否 |
| PUT | 整体替换或创建 | 更新完整配置 | 是 |
| PATCH | 局部修改 | 修改部分角色信息 | 不保证 |
| DELETE | 删除 | 删除指定资源 | 是 |
| HEAD | 获取响应头 | 查询资源大小 | 是 |
| OPTIONS | 查询通信选项 | 查询支持的方法 | 是 |

## 1. GET 和 POST 的区别

| 对比 | GET | POST |
|---|---|---|
| 主要用途 | 查询资源 | 提交和执行业务操作 |
| 参数位置 | 通常在 URL | 通常在请求体 |
| 默认语义 | 安全、幂等 | 不保证幂等 |
| 缓存 | 常用 | 满足特定条件也可缓存 |
| 是否适合大数据 | 通常不适合 | 适合 |
| 是否自带加密 | 否 | 否 |

### GET 示例

```http
GET /api/player/info?id=10001 HTTP/1.1
```

### POST 示例

```http
POST /api/shop/buy HTTP/1.1
Content-Type: application/json

{
    "itemId": 1001,
    "count": 10
}
```

一个常见误区是认为 POST 比 GET 更安全。

POST 的参数通常不会显示在 URL 中，但普通 HTTP 下，请求体依旧可能是明文传输。

需要通过 HTTPS 等安全措施保护通信。

---

## 2. 什么是幂等性（Idempotency）？

幂等性表示同一个请求执行一次和执行多次，对服务器产生的预期最终效果相同。

例如：

```cpp
// 设置角色等级
Level = 60;
```

执行一次和执行十次，最终等级都是 60。

具有幂等性。

而：

```cpp
// 角色经验增加100
Exp += 100;
```

执行一次增加 100，执行十次增加 1000。

不具有幂等性。

HTTP 方法的幂等语义对于请求自动重试尤其重要。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9110.html?utm_source=chatgpt.com)

## 3. 游戏商城购买请求超时怎么办？

这是一个非常典型的商业项目面试问题。

假设客户端发送一次购买请求。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 商城服务器
    participant D as 数据库

    C->>S: 购买道具，OrderID=10001
    S->>D: 扣除100金币并发放道具
    D->>S: 事务成功
    S--xC: 响应未能送达

    Note over C: 请求超时

    C->>S: 使用相同OrderID重试
    S->>D: 查询历史订单
    D->>S: 订单已经完成
    S->>C: 返回原订单结果
```

处理方案：

1. 为每一次独立购买生成唯一订单号。
2. 客户端重试时使用相同订单号。
3. 服务器校验订单归属和请求参数。
4. 数据库对订单号设置唯一约束。
5. 扣款、发奖、保存订单结果采用一致的事务机制。
6. 重复请求返回已有订单处理结果。

**即使使用 TCP 或 HTTPS，也必须单独处理业务幂等性。**

TCP ACK 只能说明相应数据已经被对端 TCP 接收，无法证明服务器已经完成扣款、发奖或者数据库提交。

---

# 二十、HTTP 常见状态码（★★★★）

| 状态码 | 中文含义 | 游戏开发场景 |
|---|---|---|
| 200 | 请求成功 | 获取背包成功 |
| 201 | 资源创建成功 | 创建角色成功 |
| 204 | 成功但没有响应体 | 删除成功 |
| 206 | 部分内容 | 断点续传 |
| 301 | 永久重定向 | 资源地址迁移 |
| 302 | 临时重定向 | 临时下载地址 |
| 304 | 资源未修改 | 继续使用本地缓存 |
| 400 | 错误请求 | 参数格式错误 |
| 401 | 身份认证失败 | Token 无效或过期 |
| 403 | 禁止访问 | 玩家权限不足 |
| 404 | 资源不存在 | 接口或资源地址错误 |
| 408 | 请求超时 | 服务器等待请求超时 |
| 409 | 资源冲突 | 角色名重复等冲突 |
| 429 | 请求过多 | 请求频率受到限制 |
| 500 | 服务器内部错误 | 业务服务器异常 |
| 502 | 网关错误 | 上游服务响应异常 |
| 503 | 服务不可用 | 服务器维护或过载 |
| 504 | 网关超时 | 上游服务器处理超时 |

## HTTP 200 一定代表业务成功吗？

不一定。

例如：

```json
{
    "code": 10001,
    "message": "金币不足",
    "data": null
}
```

服务器可能返回 HTTP 200，但业务状态码表示购买失败。

客户端需要根据项目协议分别判断：

```cpp
// 第一层，网络通信是否成功
bNetworkSuccess;

// 第二层，HTTP 请求是否成功
HttpStatusCode;

// 第三层，业务操作是否成功
BusinessCode;
```

---

# 二十一、HTTP 无状态和长连接（★★★★★）

## 1. 什么是 HTTP 无状态？

HTTP 无状态表示协议本身不要求服务器记住上一次请求的业务上下文，当前请求需要具备足够的信息来解释其含义。

例如：

```cpp
请求1：玩家登录
请求2：获取背包
请求3：购买道具
```

服务器需要通过 Token、Cookie 或其他会话机制识别玩家身份。

## 2. Token 身份认证流程

```mermaid
sequenceDiagram
    participant C as 游戏客户端
    participant S as 登录服务器
    participant B as 业务服务器

    C->>S: 登录请求
    S->>S: 验证身份
    S->>C: 返回Token

    C->>B: 携带Token获取背包
    B->>B: 验证Token
    B->>C: 返回背包数据

    C->>B: 携带Token购买道具
    B->>B: 验证Token及权限
    B->>C: 返回购买结果
```

## 3. 什么是短连接？

每次请求建立连接，请求处理完成后关闭连接。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: TCP建立连接
    C->>S: 请求1
    S->>C: 返回结果1
    C->>S: 关闭连接

    C->>S: 重新建立连接
    C->>S: 请求2
    S->>C: 返回结果2
    C->>S: 关闭连接
```

缺点是频繁进行 TCP 建连、TLS 握手以及连接关闭。

## 4. 什么是长连接？

建立连接后，多次业务请求复用同一个底层连接。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: 建立TCP连接

    C->>S: 请求1
    S->>C: 返回结果1

    C->>S: 请求2
    S->>C: 返回结果2

    C->>S: 请求3
    S->>C: 返回结果3

    C->>S: 最终关闭连接
```

HTTP/1.1 默认支持持久连接，可以复用已有 TCP 连接。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9112.html?utm_source=chatgpt.com)

### HTTP 无状态与长连接矛盾吗？

完全不矛盾。

| 概念 | 描述 |
|---|---|
| HTTP 无状态 | 请求之间的业务语义是否依赖隐式会话上下文 |
| TCP 长连接 | 底层网络连接是否持续存在 |
| Token | 如何识别玩家身份 |
| Session | 服务端如何保存会话状态 |

它们解决的是不同层次的问题。

---

# 二十二、HTTP 和 HTTPS 的区别（★★★★★）

## 1. 什么是 HTTPS？

HTTPS 是使用安全传输机制的 HTTP。

对于传统 HTTP/1.1 和 HTTP/2，通常使用 TLS 对 TCP 上的数据进行保护。

TLS 全称 Transport Layer Security，传输层安全协议。

```mermaid
flowchart TD
    A["HTTP"] --> B["TCP"]
    C["HTTPS"] --> D["TLS 安全通信"]
    D --> E["TCP"]
    B --> F["IP"]
    E --> F
```

HTTPS 主要解决三个问题。

| 功能 | 作用 |
|---|---|
| Confidentiality（机密性） | 防止通信内容被直接读取 |
| Integrity（完整性） | 检测数据是否被篡改 |
| Authentication（身份认证） | 验证通信对端身份，通常验证服务器 |

## 2. HTTPS 建立连接流程

以 TCP 上的 TLS 1.3 常规完整握手为例。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: TCP 三次握手
    C->>S: ClientHello
    S->>C: ServerHello、证书、验证信息等

    Note over C: 验证证书和服务器身份
    Note over C,S: 建立安全通信所需的密钥

    C->>S: Finished
    C->>S: 加密HTTP请求
    S->>C: 加密HTTP响应
```

其中涉及：

- 数字证书。
- 身份认证。
- 密钥协商。
- 对称加密。
- 完整性保护。

HTTP/3 则使用集成 TLS 安全机制的 QUIC。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9110.html?utm_source=chatgpt.com)

## 3. HTTP 和 HTTPS 对比

| 对比项 | HTTP | HTTPS |
|---|---|---|
| 常用默认端口 | 80 | 443 |
| 数据加密 | 无 | 有 |
| 身份认证 | 默认无传输层认证 | 支持证书身份验证 |
| 完整性保护 | 无密码学完整性保护 | 有 |
| 建连开销 | 相对较小 | 首次连接需要安全握手 |
| 游戏登录使用 | 不推荐 | 推荐 |

需要注意，游戏客户端运行在玩家设备上，即使所有通信都经过 HTTPS 加密，服务器仍然需要校验玩家提交的操作是否合法。

---

# 二十三、HTTP/1.0、HTTP/1.1、HTTP/2、HTTP/3（★★★★★）

## 1. 核心对比

| 对比项 | HTTP/1.0 | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|---|
| 底层协议 | TCP | TCP | TCP | QUIC over UDP |
| 持久连接 | 默认关闭 | 默认支持 | 支持 | 支持 |
| 数据形式 | 文本报文 | 文本报文 | 二进制帧 | 二进制帧 |
| 多路复用 | 无 | 无真正流多路复用 | 支持 | 支持 |
| HTTP 头部压缩 | 无专用机制 | 无专用机制 | HPACK | QPACK |
| TCP 队头阻塞 | 有 | 有 | 有 | 不使用 TCP |
| 独立流交付 | 无 | 无 | 受 TCP 字节流限制 | 支持 |
| 安全传输 | 可使用 TLS | 可使用 TLS | 浏览器通常使用 TLS | QUIC 集成安全机制 | :chatgpt-content-reference{index="15"}


## 2. HTTP/1.1 的问题

假设游戏需要下载三个文件：

- 角色模型，10MB。
- 图标，10KB。
- 配置文件，5KB。

在同一个 HTTP/1.1 连接中，常规串行请求可能产生等待。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: 请求角色模型
    S->>C: 返回10MB模型

    C->>S: 请求图标
    S->>C: 返回10KB图标

    C->>S: 请求配置
    S->>C: 返回5KB配置
```

HTTP/1.1 虽然存在管线化机制，但响应仍然要求按请求顺序返回。

实践中可以通过多个 TCP 连接提高并发能力。

## 3. HTTP/2 多路复用

HTTP/2 引入了 Stream（流）和 Frame（帧）。

多个请求可以在同一条 TCP 连接中并发传输，不同流的数据帧可以交错发送。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: Stream1 请求模型
    C->>S: Stream3 请求图标
    C->>S: Stream5 请求配置

    S->>C: Stream1 模型部分数据
    S->>C: Stream3 完整图标
    S->>C: Stream5 完整配置
    S->>C: Stream1 剩余模型数据
```

这样小文件不必一直等待大文件完成。

### HTTP/2 为什么仍有队头阻塞？

因为 HTTP/2 的多个流仍然运行在同一条 TCP 字节流上。

假设某个 TCP 数据段丢失，即使后面的 TCP 数据段包含其他 HTTP 流的数据，也无法绕过缺失的字节正常交付。

这是 TCP 传输层的队头阻塞。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9114.html?utm_source=chatgpt.com)

---

## 4. HTTP/3 和 QUIC

QUIC 是基于 UDP 实现的安全、多路复用传输协议。

它在 UDP 上构建了一系列机制：

- 连接管理。
- 可靠传输。
- 丢包检测与恢复。
- 拥塞控制。
- 流量控制。
- 独立的数据流。
- TLS 安全通信。
- 连接迁移。

```mermaid
flowchart TD
    A["HTTP/2"] --> B["TLS"]
    B --> C["TCP"]
    C --> D["IP"]

    E["HTTP/3"] --> F["QUIC<br/>可靠传输、多路复用、TLS"]
    F --> G["UDP"]
    G --> D
```

假设 HTTP/3 有三个独立流。

| 数据流 | 内容 | 传输状态 |
|---|---|---|
| Stream A | 模型文件 | 部分丢包 |
| Stream B | 图片文件 | 正常完成 |
| Stream C | 配置文件 | 正常完成 |

QUIC 可以让没有缺失数据的其他独立流继续向应用层交付数据。

发生丢包的流仍然需要进行恢复，同一流内部也仍然存在有序交付等待。另外，多个流可能共享拥塞控制和网络带宽，因此并非完全互不影响。[rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9114.html?utm_source=chatgpt.com)

---

# 二十四、HTTP 和 WebSocket 的区别（★★★★）

游戏开发经常会涉及 WebSocket。

## 1. HTTP 通信模式

通常由客户端发起请求，服务器返回响应。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: 有没有新消息？
    S->>C: 没有

    C->>S: 有没有新消息？
    S->>C: 没有

    C->>S: 有没有新消息？
    S->>C: 有一条好友消息
```

这种不断请求的方式称为 Polling（轮询）。

## 2. WebSocket 通信模式

WebSocket 建立连接后支持双向主动通信。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>S: 建立 WebSocket 连接
    S->>C: 连接成功

    S->>C: 好友上线
    S->>C: 公会消息
    C->>S: 发送聊天内容
    S->>C: 队伍邀请
```

## 3. 对比

| 对比项 | HTTP | WebSocket |
|---|---|---|
| 典型通信方式 | 请求响应 | 全双工消息 |
| 服务器主动发送 | 需要特定机制，如流式响应、SSE | 原生支持双向消息 |
| 是否可以复用连接 | 可以 | 可以 |
| 消息开销 | HTTP 头和帧 | 通常较小 |
| 常见底层 | TCP 或 QUIC | 通常为 TCP |
| 游戏使用场景 | 登录、商城、查询 | 聊天、通知、大厅 |

传统 WebSocket 使用 TCP，因此也可能受到 TCP 队头阻塞的影响。

---

# 二十五、UE5 游戏开发中的实际应用（★★★★★）

## 1. UE5 中常见网络相关类

| UE5 类或模块 | 中文作用 |
|---|---|
| `FSocket` | 底层 Socket 通信接口 |
| `ISocketSubsystem` | Socket 子系统 |
| `FTcpSocketBuilder` | 创建 TCP Socket |
| `FUdpSocketBuilder` | 创建 UDP Socket |
| `FUdpSocketReceiver` | 异步接收 UDP 数据 |
| `FUdpSocketSender` | 异步发送 UDP 数据 |
| `FHttpModule` | HTTP 请求模块 |
| `IHttpRequest` | HTTP 请求接口 |
| `IHttpResponse` | HTTP 响应接口 |
| `IWebSocket` | WebSocket 通信接口 |
| `UNetDriver` | 网络驱动 |
| `UNetConnection` | 网络连接管理 |
| `UActorChannel` | 传统 Actor 网络通道 |
| `UCharacterMovementComponent` | 角色移动及网络预测 |

UE 提供了 TCP、UDP Socket 构建和异步收发等相关接口。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Networking?utm_source=chatgpt.com)

## 2. UE5 HTTP 请求示例

例如向服务器请求获取玩家背包。

### Build.cs

```cpp
PrivateDependencyModuleNames.AddRange(
    new string[]
    {
        "HTTP",
        "Json",
        "JsonUtilities"
    }
);
```

### C++ 示例

```cpp
#include "HttpModule.h"
#include "Interfaces/IHttpRequest.h"
#include "Interfaces/IHttpResponse.h"

void RequestPlayerBag(const FString& Token)
{
    // 创建HTTP请求
    TSharedRef<IHttpRequest, ESPMode::ThreadSafe> Request =
        FHttpModule::Get().CreateRequest();

    // 设置服务器地址，示例域名
    Request->SetURL(
        TEXT("https://game.example.com/api/player/bag")
    );

    // 使用GET方法
    Request->SetVerb(TEXT("GET"));

    // 设置期望返回的数据格式
    Request->SetHeader(
        TEXT("Accept"),
        TEXT("application/json")
    );

    // 设置身份认证信息
    Request->SetHeader(
        TEXT("Authorization"),
        FString::Printf(TEXT("Bearer %s"), *Token)
    );

    // 绑定异步回调
    Request->OnProcessRequestComplete().BindLambda(
        [](FHttpRequestPtr HttpRequest,
           FHttpResponsePtr Response,
           bool bSucceeded)
        {
            // 网络层请求失败
            if (!bSucceeded || !Response.IsValid())
            {
                UE_LOG(
                    LogTemp,
                    Warning,
                    TEXT("网络请求失败")
                );

                return;
            }

            // 获取HTTP状态码
            const int32 StatusCode =
                Response->GetResponseCode();

            if (StatusCode == 200)
            {
                // 获取服务器返回的JSON字符串
                const FString JsonString =
                    Response->GetContentAsString();

                // 后续处理
                // 1. 反序列化JSON
                // 2. 检查业务状态码
                // 3. 更新背包数据
                // 4. 通知UI刷新
            }
            else
            {
                UE_LOG(
                    LogTemp,
                    Warning,
                    TEXT("HTTP请求失败，状态码 %d"),
                    StatusCode
                );
            }
        }
    );

    // 发起异步请求
    if (!Request->ProcessRequest())
    {
        UE_LOG(
            LogTemp,
            Warning,
            TEXT("HTTP请求启动失败")
        );
    }
}
```

---

## 3. UE5 UDP Socket 示例

### Build.cs

```cpp
PrivateDependencyModuleNames.AddRange(
    new string[]
    {
        "Sockets",
        "Networking"
    }
);
```

### 创建 Socket

```cpp
#include "Sockets.h"
#include "SocketSubsystem.h"
#include "Common/UdpSocketBuilder.h"
#include "IPAddress.h"

// 创建非阻塞UDP Socket
FSocket* Socket =
    FUdpSocketBuilder(TEXT("GameUDPSocket"))
    .AsNonBlocking()
    .WithReceiveBufferSize(1024 * 1024)
    .WithSendBufferSize(1024 * 1024);
```

### 发送 UDP 数据

```cpp
if (!Socket)
{
    return;
}

// 获取Socket子系统
ISocketSubsystem* Subsystem =
    ISocketSubsystem::Get(PLATFORM_SOCKETSUBSYSTEM);

// 创建目标网络地址
TSharedRef<FInternetAddr> ServerAddress =
    Subsystem->CreateInternetAddr();

bool bIsValid = false;

// 设置目标IP
ServerAddress->SetIp(
    TEXT("127.0.0.1"),
    bIsValid
);

// 设置目标端口
ServerAddress->SetPort(7777);

if (!bIsValid)
{
    return;
}

// 示例业务数据
TArray<uint8> Data = { 1, 2, 3, 4 };

int32 BytesSent = 0;

// 发送UDP数据报
const bool bSuccess = Socket->SendTo(
    Data.GetData(),
    Data.Num(),
    BytesSent,
    *ServerAddress
);

if (bSuccess && BytesSent == Data.Num())
{
    UE_LOG(
        LogTemp,
        Log,
        TEXT("UDP发送成功，字节数 %d"),
        BytesSent
    );
}
```

这里的 `SendTo()` 成功，仅代表本地发送操作成功，不能证明服务器已经收到数据。

使用完成后还需要正确释放 Socket。

```cpp
if (Socket)
{
    Socket->Close();

    ISocketSubsystem::Get(
        PLATFORM_SOCKETSUBSYSTEM
    )->DestroySocket(Socket);

    Socket = nullptr;
}
```

以上属于自定义 Socket 通信示例。使用 UE5 自带的多人游戏复制体系时，通常由引擎管理底层网络传输。

---

# 二十六、UE5 为什么使用 UDP 还能实现 Reliable RPC？

这是 UE5 多人游戏面试中的重点。

## 1. UE5 网络分层

以经典 IP 网络驱动和传统 Actor 复制体系为例，可以简化理解为：

```mermaid
flowchart TD
    A["Gameplay 游戏逻辑"]
    B["RPC / 属性复制"]
    C["ActorChannel 网络通道"]
    D["Bunch 消息组织与可靠性处理"]
    E["NetConnection 连接与数据包管理"]
    F["NetDriver 网络驱动"]
    G["UDP Socket"]
    H["IP 网络"]

    A --> B --> C --> D --> E --> F --> G --> H
```

这里的核心思想是：

UDP 负责底层数据报传输，UE5 在其上层实现连接维护、序列号、确认、可靠消息和重传等机制。

## 2. Reliable RPC（可靠远程过程调用）

```cpp
UFUNCTION(Server, Reliable)
void ServerUseSkill(int32 SkillID);
```

适合有较强可靠性需求、调用频率受到控制的操作。

例如：

- 请求使用重要技能。
- 装备切换。
- 确认进入副本。
- 提交关键交互操作。

如果可靠 RPC 没有得到确认，引擎会进行重传。在连接有效的前提下，同一个 Actor 上的可靠 RPC 保证调用顺序。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/remote-procedure-calls-in-unreal-engine?utm_source=chatgpt.com)

不要假设不同 Actor 之间的可靠 RPC 存在全局顺序保证。

## 3. Unreliable RPC（不可靠远程过程调用）

```cpp
UFUNCTION(NetMulticast, Unreliable)
void MulticastPlayHitEffect(
    FVector_NetQuantize HitLocation
);
```

适合：

- 临时特效。
- 非关键音效。
- 高频、可替代的数据更新。
- 拥有独立恢复机制的消息。

## 4. 为什么不能把所有 RPC 都设置成 Reliable？

例如客户端每帧调用一次：

```cpp
UFUNCTION(Server, Reliable)
void ServerUpdatePosition(FVector Position);
```

假设：

- 游戏运行在 60 FPS。
- 每秒发送 60 次可靠 RPC。
- 网络发生连续丢包。

可能导致：

1. 大量可靠消息等待确认。
2. 重传占用额外带宽。
3. 可靠消息队列积压。
4. 同一通道的后续可靠消息受到阻塞。
5. 过期的位置数据仍然需要处理。
6. 严重情况下可靠缓冲区溢出，导致连接断开。

所以高频位置同步通常需要更加专门的协议设计。

---

## 5. 为什么 UE5 的 ServerMove 使用 Unreliable？

UE5 的 CharacterMovementComponent，简称 CMC，是非常典型的例子。

其基本流程如下。

```mermaid
sequenceDiagram
    participant C as 本地玩家
    participant M as 客户端CMC
    participant S as 服务器CMC

    C->>M: 输入移动
    M->>M: 本地预测移动
    M->>M: 保存SavedMove

    M->>S: ServerMove 不可靠RPC
    S->>S: 模拟并验证移动

    alt 移动结果符合要求
        S->>M: 确认移动
        M->>M: 清理已确认移动
    else 移动误差过大
        S->>M: 返回位置纠正
        M->>M: 恢复权威位置
        M->>M: 重放未确认移动
    end
```

关键数据结构：

```cpp
FSavedMove_Character
```

它用于保存客户端历史移动信息。

简化理解：

```cpp
struct FMySavedMove
{
    float TimeStamp;      // 移动时间戳
    float DeltaTime;      // 该次移动的模拟时间

    FVector Acceleration; // 输入加速度

    FVector StartPos;     // 起始位置
    FVector EndPos;       // 结束位置

    uint8 CompressedFlags; // 跳跃等压缩标志
};
```

CMC 可以通过：

- SavedMoves 保存尚未确认的移动。
- 合并满足条件的移动记录。
- 重新提交必要的历史移动。
- 服务器确认已经处理的移动。
- 客户端修正并重放后续移动。

处理移动过程中的丢包和预测误差。

Epic 官方文档明确说明，ServerMove 使用不可靠 RPC 的原因包括高频调用可能造成可靠缓冲区溢出，以及 SavedMove 体系已经为移动丢失提供了恢复能力。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine?utm_source=chatgpt.com)

这也是游戏网络编程中非常值得学习的设计。

**底层消息允许丢失，业务系统仍然能够通过历史输入、状态确认和服务器纠正保证最终结果正确。**

---

# 二十七、多人动作游戏如何选择协议？

以一个类似《鸣潮》的多人 Boss 战为例。

## 1. 推荐的整体架构

```mermaid
flowchart TD
    A["UE5 游戏客户端"]

    A --> B["账号和业务通信"]
    A --> C["社交通信"]
    A --> D["实时战斗通信"]

    B --> E["HTTPS"]
    C --> F["WebSocket / TCP"]
    D --> G["UDP + 游戏网络协议"]

    E --> H["登录、商城、任务、背包"]
    F --> I["好友、聊天、队伍通知"]

    G --> J["可靠事件"]
    G --> K["实时状态"]
    G --> L["输入同步"]

    J --> M["技能确认、关键交互"]
    K --> N["位置、朝向、怪物状态"]
    L --> O["移动、攻击、闪避输入"]
```

## 2. 不同战斗数据的同步设计

| 数据 | 推荐方案 | 处理方式 |
|---|---|---|
| 玩家移动 | UDP | 输入预测、服务器纠正 |
| 远端玩家位置 | UDP | 快照插值 |
| Boss 位置 | UDP | 状态同步、插值 |
| Boss 朝向 | UDP | 最新状态覆盖 |
| 玩家攻击输入 | UDP + 输入冗余或可靠机制 | 去重和服务器校验 |
| 闪避输入 | UDP + 输入冗余 | 时间戳、历史输入 |
| 技能释放 | UDP + 可靠机制 | 预测、确认、拒绝 |
| 技能特效 | UDP 不可靠 | 允许部分丢失 |
| 伤害计算 | 服务器权威 | 服务器判定并同步结果 |
| 角色血量 | 权威属性同步 | 保证最终状态正确 |
| 角色死亡 | 持久状态复制 | 防止遗漏及处理中途加入 |
| 副本结算 | 可靠通信 | 服务端保存最终结果 |
| 任务奖励 | HTTPS 或可靠业务协议 | 事务和幂等控制 |

特别注意，技能输入、技能结果、技能表现是三个不同的数据层次，可以使用不同的可靠性策略。

例如：

```cpp
玩家按下攻击键
    ↓
本地预测播放攻击动画
    ↓
发送技能释放请求
    ↓
服务器校验攻击合法性
    ↓
服务器执行命中判定
    ↓
同步权威血量
    ↓
客户端播放受击特效
```

即使最后的受击特效消息丢失，也不应该影响已经结算的权威伤害结果。

---

# 二十八、TCP、UDP、HTTP 高频面试题及答案

## 1. TCP 和 UDP 有什么区别？★★★★★

TCP 面向连接，提供可靠、有序的字节流传输，拥有序列号、确认、重传、滑动窗口、流量控制和拥塞控制等机制。

UDP 无连接，面向数据报，保留消息边界，不保证可靠性和顺序，协议开销较小，应用层可以根据业务需要自行设计传输策略。

---

## 2. TCP 为什么需要三次握手？★★★★★

为了同步和确认双方独立的初始序列号，同时避免网络中延迟到达的历史连接请求造成错误连接。

两次握手无法让服务器确认客户端是否已经收到服务器的初始序列号。

---

## 3. TCP 为什么通常需要四次挥手？★★★★★

TCP 是全双工通信，两个方向可以独立关闭。

服务器收到客户端 FIN 后，可能还有数据需要发送，因此先回复 ACK，待剩余数据发送完成后再发送 FIN。

客户端最后返回 ACK。

---

## 4. TCP 如何保证可靠性？★★★★★

主要通过：

- 序列号。
- ACK 确认。
- 超时重传。
- 快速重传。
- 校验和。
- 乱序重组。
- 重复数据过滤。
- 滑动窗口及流量、拥塞控制。

---

## 5. TCP 为什么会发生粘包和拆包？★★★★★

TCP 是面向字节流的协议，不保存应用层消息边界。

发送方多次调用 Send，接收方可能一次 Recv 读取多条消息，也可能需要多次 Recv 才获得一条完整消息。

常用解决方案为长度字段、消息头、接收缓存和循环解析。

---

## 6. UDP 会发生粘包吗？★★★★★

UDP 自身保留数据报边界，正常情况下不会发生 TCP 字节流意义上的粘包。

但仍然可能出现：

- 接收缓冲区太小导致数据报被截断。
- IP 分片丢失。
- 应用层主动将多条业务消息合并进一个数据报。
- 数据报丢失或者重复。

---

## 7. TCP 流量控制和拥塞控制有什么区别？★★★★★

流量控制保护接收端，主要通过 RWND 控制。

拥塞控制保护网络路径，主要通过 CWND 控制。

实际允许发送的在途数据量受到两者较小值的限制。

---

## 8. 为什么动作游戏通常使用 UDP？★★★★★

因为动作游戏对实时性要求较高，大量位置、速度、朝向数据存在较短的有效期。

UDP 允许应用层跳过过期数据，独立处理不同消息，并根据业务需求实现可靠机制，减少 TCP 全局有序字节流带来的队头阻塞。

---

## 9. UDP 如何实现可靠传输？★★★★★

在 UDP 应用层增加：

1. 消息序列号。
2. ACK 确认。
3. 选择性确认或 ACK 位图。
4. 未确认消息缓存。
5. 超时重传。
6. 重复消息过滤。
7. 必要的乱序缓存。
8. 拥塞控制和发送调度。
9. 心跳与连接超时。

---

## 10. UDP 一定比 TCP 快吗？★★★★★

不一定。

UDP 减少了内置的连接建立、顺序等待和可靠恢复机制，但实际延迟仍然受到网络路径、带宽、排队、丢包和应用协议设计影响。

在无丢包且已经建立连接的情况下，两者的单次数据传播延迟可能十分接近。

---

## 11. TCP 已经可靠了，为什么游戏业务还需要 ACK？★★★★★

因为 TCP ACK 确认的是传输层字节接收情况。

游戏中的业务 ACK 可以确认：

- 服务器是否接受了攻击请求。
- 技能是否成功释放。
- 服务器处理到了哪一帧输入。
- 道具是否购买成功。
- 数据是否已经持久化。

两种确认机制具有不同的语义。

---

## 12. HTTP 和 TCP 是什么关系？★★★★★

HTTP 是应用层协议，定义请求、响应和资源操作语义。

TCP 是传输层协议，提供可靠有序的字节流。

HTTP/1.1 和 HTTP/2 通常基于 TCP，HTTP/3 基于运行在 UDP 上的 QUIC。

---

## 13. HTTP 是无状态的，为什么可以保持登录？★★★★

HTTP 请求可以携带 Token 或 Cookie。

服务器根据这些信息识别用户身份，并通过会话数据或令牌内容恢复业务上下文。

HTTP 无状态与用户登录状态可以同时存在。

---

## 14. HTTP/2 为什么没有彻底解决队头阻塞？★★★★★

HTTP/2 使用多路复用，解决了 HTTP/1.1 中一部分应用层请求等待问题。

但多个 HTTP/2 流仍然共享同一条 TCP 字节流，当 TCP 数据丢失时，后面的字节可能无法交付，导致其他流受到影响。

HTTP/3 通过 QUIC 的独立流机制缓解了这一问题。

---

## 15. UE5 为什么不将所有 RPC 设置为 Reliable？★★★★★

因为可靠 RPC 需要维护确认状态、发送缓存、重传及顺序关系。

高频可靠 RPC 在弱网环境下可能引起队列堆积、额外带宽消耗、消息阻塞，严重时导致可靠缓冲区溢出和连接断开。

因此高频移动、实时状态、非关键表现应根据业务需求选择不可靠传输，并配合预测、冗余、去重和状态恢复机制。

---

# 二十九、最后总结

建议按照下面的优先级进行面试复习。

| 知识点 | 面试重要程度 |
|---|---|
| TCP 和 UDP 区别 | ★★★★★ |
| TCP 三次握手 | ★★★★★ |
| TCP 四次挥手 | ★★★★★ |
| TIME_WAIT、CLOSE_WAIT | ★★★★ |
| TCP 可靠传输原理 | ★★★★★ |
| TCP 滑动窗口 | ★★★★★ |
| 流量控制和拥塞控制 | ★★★★★ |
| TCP 粘包和拆包 | ★★★★★ |
| TCP 队头阻塞 | ★★★★★ |
| UDP 丢包、乱序、重复包 | ★★★★★ |
| 基于 UDP 实现可靠传输 | ★★★★★ |
| MTU、MSS、IP 分片 | ★★★★ |
| HTTP 请求响应 | ★★★★ |
| HTTP 和 HTTPS | ★★★★★ |
| HTTP/2、HTTP/3、QUIC | ★★★★ |
| WebSocket | ★★★★ |
| UE5 Reliable、Unreliable RPC | ★★★★★ |
| UE5 ServerMove 和 SavedMove | ★★★★★ |
| 游戏业务幂等性 | ★★★★★ |

对于你准备的 **UE5 中高级动作游戏客户端岗位**，最值得深入掌握的是以下五个方向。

1. **TCP 可靠传输、滑动窗口、队头阻塞的底层原理。**
2. **UDP 自定义可靠协议、ACK 位图、重传、消息去重。**
3. **实时游戏中如何根据数据时效性选择可靠性策略。**
4. **UE5 的 NetDriver、NetConnection、ActorChannel、Reliable RPC。**
5. **客户端预测、服务器纠正、输入冗余、快照插值和弱网处理。**

最终需要形成一个核心认识：**传输可靠、业务执行成功、游戏状态最终正确、玩家操作体验流畅，是四个需要分别解决的问题。**
