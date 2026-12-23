# 一、什么是渲染缓冲区（Buffer）？

在游戏渲染过程中，GPU 需要保存大量中间数据，例如：

- 模型有哪些顶点、三角形？
- 屏幕上哪个物体距离摄像机更近？
- 当前像素对应的物体是什么颜色？
- 当前物体的法线、金属度、粗糙度是多少？
- 哪些角色需要描边？
- 当前像素相对于上一帧移动了多少？
- 哪张画面正在显示，哪张画面正在绘制？

这些数据都需要有相应的存储空间。

**Buffer（缓冲区）就是渲染过程中用于存储、传递和复用数据的内存资源。**

通常由 CPU 创建或管理，由 GPU 在渲染过程中读取和写入。

需要注意，图形学中经常把各种渲染数据统称为 Buffer，但在 DirectX、Vulkan 等底层图形 API 中，Buffer 和 Texture（纹理）通常属于不同的资源类型。

例如：

- Vertex Buffer 通常是线性内存资源。
- Depth Buffer 通常是二维深度纹理。
- GBuffer 通常由多张二维渲染目标纹理组成。

另外，Buffer 和 GPU 硬件中的 L1、L2 Cache（高速缓存）也是两个不同的概念。

---

# 二、游戏开发中常用的 Buffer 总结

以下按照 UE5 游戏客户端开发和图形学面试的复习优先级排列。

| 英文名称 | 中文名称 | 核心作用 | 重要程度 |
|---|---|---|---|
| Depth Buffer / Z-Buffer | 深度缓冲区 | 判断物体前后遮挡关系 | ★★★★★ |
| Stencil Buffer | 模板缓冲区 | 像素标记、区域限制、描边 | ★★★★★ |
| Color Buffer | 颜色缓冲区 | 保存渲染颜色 | ★★★★★ |
| GBuffer | 几何缓冲区 | 保存延迟渲染所需的材质属性 | ★★★★★ |
| Framebuffer | 帧缓冲 | 组织一组渲染输出目标 | ★★★★★ |
| Front Buffer | 前缓冲区 | 提供当前显示的画面 | ★★★★★ |
| Back Buffer | 后缓冲区 | 存放准备提交显示的画面 | ★★★★★ |
| Vertex Buffer | 顶点缓冲区 | 保存模型顶点数据 | ★★★★★ |
| Index Buffer | 索引缓冲区 | 保存顶点连接关系 | ★★★★★ |
| Constant Buffer | 常量缓冲区 | 保存矩阵、光照参数等 | ★★★★ |
| Shadow Map | 阴影贴图 | 保存光源视角的深度 | ★★★★★ |
| Velocity Buffer | 速度缓冲区 | 保存屏幕空间运动信息 | ★★★★★ |
| History Buffer | 历史缓冲区 | 保存之前帧的渲染结果 | ★★★★ |
| Custom Depth / Stencil | 自定义深度与模板 | 角色描边、透视、高亮 | ★★★★★ |
| Hi-Z / HZB | 层次深度缓冲区 | 遮挡剔除、加速深度查询 | ★★★★★ |
| Structured Buffer | 结构化缓冲区 | 保存大量结构化 GPU 数据 | ★★★★ |

---

# 三、一帧画面中 Buffer 的工作流程

以 UE5 桌面端延迟渲染为背景，假设正在渲染一个开放世界动作游戏，场景中存在角色、怪物、建筑物和技能特效。

```mermaid
flowchart TD
    A["CPU 准备渲染数据"] --> B["Vertex Buffer<br/>顶点缓冲"]
    A --> C["Index Buffer<br/>索引缓冲"]
    A --> D["Constant Buffer<br/>常量缓冲"]

    B --> E["顶点处理与光栅化"]
    C --> E
    D --> E

    E --> F["Depth PrePass<br/>深度预渲染"]
    F --> G["Depth Buffer<br/>深度缓冲"]
    G --> H["Hi-Z<br/>层次深度"]

    E --> I["Base Pass<br/>基础渲染阶段"]
    G --> I
    I --> J["GBuffer<br/>材质属性"]
    I --> K["Velocity Buffer<br/>运动信息"]

    J --> L["延迟光照计算"]
    G --> L
    M["Shadow Map<br/>阴影贴图"] --> L

    L --> N["Scene Color<br/>场景颜色"]
    N --> O["透明物体与技能特效"]
    O --> P["屏幕后处理"]
    K --> P
    Q["History Buffer<br/>历史数据"] --> P

    P --> R["Back Buffer<br/>后缓冲"]
    R --> S["Present<br/>提交显示"]
    S --> T["屏幕显示"]
```

这是便于理解的数据依赖示意图。实际 UE5 会根据 Nanite、Lumen、渲染路径、运动矢量输出设置等调整各个阶段的执行顺序和资源布局。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/graphics-programming-overview-for-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 四、Depth Buffer（深度缓冲区）★★★★★

## 4.1 什么是深度缓冲区？

Depth Buffer 又叫 Z-Buffer。

主要用于解决三维物体的遮挡问题。

假设摄像机前方存在三个物体：

| 物体 | 距离摄像机的视空间深度 |
|---|---:|
| 玩家角色 | 2 米 |
| 石墙 | 5 米 |
| 怪物 | 8 米 |

如果三个物体投影到屏幕上的同一个位置，那么最终应该显示玩家角色。

GPU 如何知道哪个物体应该显示？

依靠深度测试（Depth Test）。

假设屏幕分辨率为 1920 × 1080，在不考虑 MSAA 的情况下，深度缓冲区可以理解为一个二维数组。

```cpp
// 简化理解，实际由 GPU 管理
float DepthBuffer[1080][1920];
```

每个位置记录对应屏幕采样点的深度信息。

---

## 4.2 深度测试的执行过程

假设采用传统深度值表示方式：

- 0 表示近裁剪面。
- 1 表示远裁剪面。
- 数值越小，物体越近。
- 初始深度清除为 1。

现在依次绘制怪物、玩家、石墙。

| 绘制顺序 | 当前物体 | 新深度 | 原深度 | 测试结果 | 更新后深度 |
|---|---|---:|---:|---|---:|
| 初始化 | 无 | — | 1.0 | — | 1.0 |
| 第一次 | 怪物 | 0.8 | 1.0 | 通过 | 0.8 |
| 第二次 | 玩家 | 0.2 | 0.8 | 通过 | 0.2 |
| 第三次 | 石墙 | 0.5 | 0.2 | 失败 | 0.2 |

最终显示玩家。

对应的简化伪代码：

```cpp
void DrawFragment(int X, int Y, float NewDepth, Color NewColor)
{
    // 读取当前屏幕位置已有的深度
    float OldDepth = DepthBuffer[Y][X];

    // 传统 Z，数值越小代表距离越近
    if (NewDepth < OldDepth)
    {
        // 更新深度缓冲区
        DepthBuffer[Y][X] = NewDepth;

        // 更新颜色缓冲区
        ColorBuffer[Y][X] = NewColor;
    }
    else
    {
        // 当前片元被遮挡，不输出颜色
    }
}
```

这里的深度值是便于演示的假设值。

**真实透视投影产生的深度值通常是非线性的，距离 8 米并不意味着深度值就是 0.8。**

---

## 4.3 Depth Test 和 Depth Write 的区别

这是非常高频的面试问题。

| 功能 | 中文名称 | 作用 |
|---|---|---|
| Depth Test | 深度测试 | 判断当前片元能否通过深度比较 |
| Depth Write | 深度写入 | 决定是否更新深度缓冲区 |

两个功能可以分别控制。

| 渲染对象 | 深度测试 | 深度写入 |
|---|---|---|
| 不透明建筑 | 开启 | 开启 |
| 不透明角色 | 开启 | 开启 |
| Masked 树叶、头发 | 通常开启 | 通常开启 |
| 半透明玻璃 | 通常开启 | 通常关闭 |
| 半透明技能特效 | 通常开启 | 通常关闭 |
| 普通屏幕 UI | 通常关闭 | 关闭 |
| 特殊透视效果 | 按需求设置 | 按需求设置 |

### 为什么透明物体通常关闭深度写入？

假设摄像机前方有两层玻璃。

- 红色玻璃距离 3 米。
- 蓝色玻璃距离 5 米。
- 两者透明度均为 50%。

如果先绘制红色玻璃，并且写入深度缓冲区，那么蓝色玻璃绘制时就可能因深度测试失败而消失。

但实际上，我们应该能够透过红色玻璃看到蓝色玻璃。

因此，传统 Alpha 混合通常采用：

1. 先绘制不透明物体，写入深度。
2. 半透明物体按照从远到近排序。
3. 开启深度测试。
4. 关闭深度写入。
5. 进行颜色混合。

混合公式为：

\[
C_{out}=C_{src}\alpha+C_{dst}(1-\alpha)
\]

其中：

- \(C_{src}\)：当前透明物体颜色。
- \(C_{dst}\)：颜色缓冲区已有颜色。
- \(\alpha\)：当前透明物体的不透明度。

透明物体相互穿插时，普通物体级排序仍可能产生错误，需要更复杂的透明渲染方案。

---

## 4.4 为什么深度缓冲区是非线性的？

经过透视投影和透视除法后，传统深度可以表示为：

\[
d=\frac{f}{f-n}-\frac{fn}{(f-n)z}
\]

其中：

- \(n\)：近裁剪面距离。
- \(f\)：远裁剪面距离。
- \(z\)：正值表示的视空间深度。
- \(d\)：写入深度缓冲区的设备深度。

假设：

\[
n=0.1,\quad f=1000
\]

计算结果如下。

| 实际视空间深度 | 传统 Z | Reversed-Z |
|---:|---:|---:|
| 0.1 米 | 0.000000 | 1.000000 |
| 0.2 米 | 0.500050 | 0.499950 |
| 1 米 | 0.900090 | 0.099910 |
| 10 米 | 0.990099 | 0.009901 |
| 100 米 | 0.999100 | 0.000900 |
| 1000 米 | 1.000000 | 0.000000 |

可以发现：

从 0.1 米到 1 米，传统深度值就已经使用了约 90% 的数值范围。

剩下的 999 米只能使用剩余约 10% 的数值范围。

这就容易导致远距离深度精度问题，尤其是使用定点深度格式时。

---

## 4.5 Z-Fighting（深度冲突）

假设地面上存在两个非常接近的平面。

| 物体 | 实际视空间深度 |
|---|---:|
| 地面 | 100.000 米 |
| 地面装饰 | 100.001 米 |

由于深度缓冲区精度有限，两个平面可能被量化成相同或非常接近的深度值。

最终表现为：

- 地面闪烁。
- 两个模型表面交替显示。
- 摄像机移动时出现条纹。
- 远距离贴花闪烁。

### 常用解决方式

- 适当增大 Near Clip Plane（近裁剪面）。
- 避免两个模型表面完全重合。
- 使用 Depth Bias（深度偏移）。
- 使用更高精度的深度格式。
- 使用 Reversed-Z 配合浮点深度。
- 使用合适的 Decal（贴花）方案。

---

## 4.6 UE5 为什么使用 Reversed-Z？

Reversed-Z 即反向深度。

| 对比项 | 传统 Z | Reversed-Z |
|---|---|---|
| 近裁剪面 | 0 | 1 |
| 远裁剪面 | 1 | 0 |
| 深度清除值 | 1 | 0 |
| 常见比较方式 | Less / LessEqual | Greater / GreaterEqual |
| 越近的物体 | 数值越小 | 数值越大 |

UE 的投影矩阵约定通常为近裁剪面映射到 1，无穷远映射到 0。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FSceneViewProjectionData?application_version=5.8\&utm_source=chatgpt.com)

当采用无限远透视投影时，反向深度可以简化为：

\[
d=\frac{n}{z}
\]

例如：

```cpp
// UE 常见反向深度的简化逻辑
float OldDepth = DepthBuffer[Y][X];

// 越大越近
if (NewDepth >= OldDepth)
{
    DepthBuffer[Y][X] = NewDepth;
    ColorBuffer[Y][X] = NewColor;
}
```

### 为什么反转后能够提高精度？

浮点数具有一个特点：

**越接近 0，能够表示的相邻数值间隔通常越小。**

Reversed-Z 将远距离的深度映射到接近 0 的区域，利用浮点数在这个区域更密集的表示能力，抵消透视投影带来的部分非线性精度损失。

因此，Reversed-Z 配合浮点深度能够显著改善远距离精度。仅仅反转固定精度的整数深度，并不会获得同样的收益。[NVIDIA Technical Blog](https://developer.nvidia.com/blog/visualizing-depth-precision/?utm_source=chatgpt.com)

对于大型开放世界游戏，这一点尤其重要。

---

# 五、Early-Z、Late-Z 和 Hi-Z ★★★★★

这三个概念都和深度缓冲区有关，但分别解决不同的问题。

## 5.1 Late-Z（后期深度测试）

也就是常说的传统深度测试流程。

```mermaid
flowchart TD
    A["光栅化产生片元"] --> B["执行 Pixel Shader<br/>纹理采样、材质计算"]
    B --> C{"深度测试"}
    C -->|通过| D["写入颜色和深度"]
    C -->|失败| E["丢弃输出"]
```

存在的问题是，即使物体最后完全被遮挡，GPU 也可能已经完成了昂贵的像素着色计算。

例如石墙后面有 100 只怪物。

怪物材质可能涉及：

- 角色皮肤着色。
- 法线贴图。
- 金属度计算。
- 受击闪白效果。
- 溶解效果。

如果最终全部被墙挡住，那么之前的部分计算就浪费了。

---

## 5.2 Early-Z（提前深度测试）

Early-Z 尽可能将深度测试提前到 Pixel Shader 执行之前。

```mermaid
flowchart TD
    A["光栅化产生片元"] --> B{"提前深度测试"}
    B -->|失败| C["提前剔除<br/>减少像素着色计算"]
    B -->|通过| D["执行 Pixel Shader"]
    D --> E["按需完成测试与写入"]
```

### 优点

- 减少无效 Pixel Shader 执行。
- 减少纹理采样。
- 降低 GPU 计算压力。
- 减少 Overdraw（过度绘制）的着色成本。

### 哪些操作可能影响 Early-Z？

- `discard` 或 `clip()`。
- 修改输出深度 `SV_Depth`。
- 某些 UAV 写入及其他 Shader 副作用。
- 需要特殊深度或模板操作的渲染状态。

这些操作可能限制提前测试或提前写入的优化，具体取决于 GPU、图形 API 和 Shader 行为。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/sm5-attributes-earlydepthstencil?utm_source=chatgpt.com)

### Early-Z 剔除的是片元还是像素？

严格来说，深度测试作用于光栅化产生的候选片元所覆盖的采样点。

- 非 MSAA 时，通常一个像素对应一个深度采样点。
- MSAA 时，一个像素可能对应多个深度采样点。
- Early-Z 能够提前淘汰未通过测试的覆盖样本，并在条件允许时跳过对应的像素着色工作。
- Late-Z 同样判断覆盖样本，只是判断发生得更晚。

所以面试中通常可以回答为**剔除被遮挡的片元**。进一步讨论底层实现时，需要补充逐采样点测试和 GPU 成组执行 Shader 的情况。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3d11/d3d10-graphics-programming-guide-rasterizer-stage-rules?utm_source=chatgpt.com)

---

## 5.3 Depth PrePass（深度预渲染）

Depth PrePass 是引擎主动执行的一次额外渲染。

先只绘制物体深度，尽量不执行昂贵的材质着色。

```mermaid
flowchart TD
    A["第一次绘制 Depth PrePass"] --> B["提前填充深度缓冲"]
    B --> C["第二次绘制 Base Pass"]
    C --> D{"提前深度测试"}
    D -->|被遮挡| E["跳过部分材质计算"]
    D -->|可见| F["计算材质并写入 GBuffer"]
```

### 优缺点

| 优点 | 缺点 |
|---|---|
| 提前建立完整或部分深度信息 | 增加绘制工作 |
| 提高 Early-Z 的有效性 | 增加顶点处理成本 |
| 减少复杂材质的无效计算 | 增加部分深度读写 |
| 有利于后续深度相关效果 | 对低遮挡场景收益可能有限 |

**Early-Z 是 GPU 的执行优化机制，Depth PrePass 是引擎安排的渲染阶段。**

在 UE 的渲染流程中，PrePass 的常见目的之一就是初始化深度信息，降低后续 Base Pass 的着色成本。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/graphics-programming-overview-for-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 5.4 Hi-Z（Hierarchical Z-Buffer，层次深度缓冲）

普通深度缓冲区需要逐个位置读取深度。

Hi-Z 将深度信息按照不同分辨率分层保存，形成深度金字塔。

| 层级 | 分辨率示例 |
|---|---|
| Mip 0 | 1024 × 1024 |
| Mip 1 | 512 × 512 |
| Mip 2 | 256 × 256 |
| Mip 3 | 128 × 128 |
| Mip 4 | 64 × 64 |
| …… | …… |
| Mip 10 | 1 × 1 |

假设使用传统 Z，下面是一个 4 × 4 的深度缓冲。

| | | | |
|---:|---:|---:|---:|
| 0.1 | 0.2 | 0.7 | 0.6 |
| 0.2 | 0.3 | 0.5 | 0.8 |
| 0.4 | 0.3 | 0.2 | 0.1 |
| 0.5 | 0.6 | 0.3 | 0.4 |

每个 2 × 2 区域保存最远深度，即使用 Max 归约。

得到下一层：

| | |
|---:|---:|
| 0.3 | 0.8 |
| 0.6 | 0.4 |

再下一层：

| |
|---:|
| 0.8 |

### 为什么保存最远深度？

假设某个怪物包围盒投影完全落在左上角区域。

- 该区域已有最远深度为 0.3。
- 怪物最近深度为 0.7。

由于：

\[
0.7>0.3
\]

说明怪物最近的位置都比该区域最远的已记录遮挡表面更远，可以保守地判定怪物被完全遮挡。

反过来，如果测试无法证明完全遮挡，就需要保留物体或进一步测试。

对于保存最远深度的保守遮挡金字塔：

- 传统 Z 使用 Max。
- Reversed-Z 使用 Min。

具体 HZB 也可能根据用途保存最近深度或同时保存两种深度。

### 常用场景

- Occlusion Culling（遮挡剔除）。
- GPU Driven Rendering（GPU 驱动渲染）。
- Nanite 可见性判断。
- SSR（屏幕空间反射）的加速查询。
- 屏幕空间射线步进。

UE 的 HZB 遮挡剔除会利用经过分层处理的场景深度检查物体包围范围。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/visibility-and-occlusion-culling?application_version=4.27\&utm_source=chatgpt.com)

### Early-Z、PrePass、Hi-Z 对比

| 对比项 | Early-Z | Depth PrePass | Hi-Z |
|---|---|---|---|
| 本质 | 提前深度测试 | 额外深度渲染阶段 | 层次化深度数据 |
| 主要执行者 | GPU 硬件 | 引擎组织 GPU 绘制 | GPU 硬件或引擎算法 |
| 常用粒度 | 片元、采样点或块 | 场景几何体 | 屏幕区域、物体包围范围 |
| 核心目的 | 减少着色计算 | 提前建立深度 | 快速判断区域遮挡 |

---

# 六、Stencil Buffer（模板缓冲区）★★★★★

## 6.1 什么是模板缓冲区？

Stencil Buffer 用于保存屏幕位置上的整数标记。

常见格式为 8 位无符号整数。

\[
2^8=256
\]

可表示 0～255。

可以将它理解为一张记录区域分类的二维表。

```cpp
uint8 StencilBuffer[1080][1920];
```

例如在动作游戏中，我们约定：

| Stencil 值 | 对应对象 |
|---:|---|
| 0 | 普通背景 |
| 1 | 玩家角色 |
| 2 | 敌方怪物 |
| 3 | 友方角色 |
| 4 | 可交互物体 |
| 5 | 掉落装备 |
| 6 | 当前锁定目标 |

假设屏幕中的标记如下：

| | | | | | |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 | 0 |
| 0 | 0 | 1 | 1 | 0 | 0 |
| 0 | 0 | 0 | 0 | 2 | 2 |
| 0 | 0 | 0 | 2 | 2 | 2 |

后处理阶段可以根据这些标记决定哪些区域需要特殊处理。

例如：

```cpp
if (StencilValue == 1)
{
    // 玩家角色使用蓝色描边
}

if (StencilValue == 2)
{
    // 怪物使用红色描边
}
```

---

## 6.2 模板测试原理（Stencil Test）

模板测试通过比较已有模板值和指定参考值，决定当前覆盖样本能否继续参与渲染。

常见参数如下。

| 参数 | 中文解释 |
|---|---|
| Ref | 模板参考值 |
| ReadMask | 读取掩码 |
| WriteMask | 写入掩码 |
| Comp | 比较方式 |
| Pass | 模板和深度测试都通过时的操作 |
| Fail | 模板测试失败时的操作 |
| ZFail | 模板通过但深度失败时的操作 |

简化比较逻辑：

```cpp
// 当前渲染设置的参考值
uint8 Reference = 2;

// 从模板缓冲区读取到的值
uint8 Stencil = StencilBuffer[Y][X];

uint8 ReadMask = 0xFF;

// Equal 比较模式
bool bPass =
    (Reference & ReadMask) == (Stencil & ReadMask);
```

常用比较方式：

| 比较方式 | 作用 |
|---|---|
| Always | 永远通过 |
| Never | 永远失败 |
| Equal | 相等时通过 |
| NotEqual | 不相等时通过 |
| Less | 小于时通过 |
| Greater | 大于时通过 |

模板测试还可以修改模板缓冲区。

| 操作 | 含义 |
|---|---|
| Keep | 保持原值 |
| Zero | 写入 0 |
| Replace | 使用参考值替换 |
| IncrSat | 自增，到上限停止 |
| DecrSat | 自减，到下限停止 |
| Invert | 按位取反 |

模板测试失败、深度测试失败、全部通过这三种情况都可以设置不同的模板操作。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_depth_stencilop_desc?utm_source=chatgpt.com)

---

## 6.3 模板缓冲区的常用用途

### ① 角色描边

传统的模型外扩描边可以分两次绘制。

第一次绘制：

- 正常绘制角色。
- 将角色区域的模板值写入 1。

第二次绘制：

- 绘制沿法线外扩后的模型。
- 设置模板测试为 `NotEqual 1`。
- 只在角色原始轮廓之外输出描边颜色。

最终获得模型外围描边。

### ② 局部后处理

例如：

- 只有敌人显示红色。
- 只有玩家受到特殊滤镜影响。
- 锁定目标高亮。
- 交互物品显示发光轮廓。

### ③ 镜子与传送门

先把镜子或传送门的区域写入模板缓冲区。

然后仅允许指定模板区域显示另一个摄像机的渲染结果。

### ④ UI 遮罩

利用模板测试限制部分 UI 内容的绘制范围，例如圆形头像、滚动列表等。

---

## 6.4 Depth Buffer 和 Stencil Buffer 的区别

| 对比项 | Depth Buffer | Stencil Buffer |
|---|---|---|
| 中文 | 深度缓冲区 | 模板缓冲区 |
| 保存数据 | 深度值 | 整数标记 |
| 核心作用 | 判断前后遮挡 | 判断区域、分类 |
| 常用精度 | 16、24、32 位 | 8 位 |
| 数据来源 | 几何投影、Shader 深度输出 | 渲染状态与模板操作 |
| 应用 | 遮挡、深度检测 | 描边、遮罩、区域限制 |

二者经常组合为同一个深度模板资源。

例如：

```cpp
D24_UNORM_S8_UINT
```

表示：

- D24：24 位深度。
- S8：8 位模板。
- 合计 32 位，即每个采样点 4 字节。

---

# 七、GBuffer（几何缓冲区）★★★★★

这是延迟渲染中最重要的概念之一。

## 7.1 为什么需要 GBuffer？

传统前向渲染在绘制物体时直接计算光照。

```mermaid
flowchart LR
    A["模型"] --> B["材质计算"]
    B --> C["光照计算"]
    C --> D["输出颜色"]
```

延迟渲染将材质信息收集和光照计算拆分开。

```mermaid
flowchart TD
    A["绘制场景中的不透明物体"] --> B["计算材质属性"]
    B --> C["写入 GBuffer"]

    C --> D["读取法线、基础色、粗糙度等"]
    E["Depth Buffer"] --> F["重建空间位置"]
    F --> G["统一进行光照计算"]
    D --> G
    H["灯光与阴影"] --> G
    G --> I["Scene Color"]
```

**GBuffer 的核心作用是保存屏幕空间中可见表面的材质和几何属性，供后续光照及其他渲染阶段使用。**

Epic 的延迟渲染说明也将 GBuffer 属性输出和后续光照计算划分为不同阶段。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/post-process-materials-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 7.2 GBuffer 里面保存什么？

常见数据如下。

| 数据 | 中文名称 | 作用 |
|---|---|---|
| Base Color | 基础颜色 | 描述材质固有颜色 |
| World Normal | 世界空间法线 | 计算光照方向 |
| Metallic | 金属度 | 区分金属与非金属反射 |
| Roughness | 粗糙度 | 控制高光扩散程度 |
| Specular | 镜面反射参数 | 控制非金属等材质反射属性 |
| Ambient Occlusion | 环境光遮蔽 | 描述局部环境遮蔽 |
| Shading Model ID | 着色模型编号 | 决定采用哪类着色计算 |
| Custom Data | 自定义材质数据 | 皮肤、布料、次表面等特殊参数 |

深度和运动矢量通常也属于延迟渲染会用到的屏幕空间资源，但可以独立存储。

以传统 UE 延迟渲染布局为例，可以这样理解：

| 纹理 | 可能存储的内容 |
|---|---|
| GBuffer A | 世界空间法线、附加参数 |
| GBuffer B | 金属度、镜面反射、粗糙度、着色模型 |
| GBuffer C | 基础颜色、AO 等 |
| GBuffer D | 特殊材质自定义数据 |
| GBuffer E | 预计算阴影等可选数据 |

实际通道布局会随 UE 版本、平台、材质系统、Substrate 和项目配置改变，不能将这张表作为所有 UE5 项目的固定布局。

---

## 7.3 举例理解 GBuffer

假设正在渲染一把金属长剑。

屏幕坐标为 `(960, 540)` 的位置正好对应剑身。

GPU 可能记录以下数据：

```cpp
struct FGBufferData
{
    // 基础颜色，银灰色
    float3 BaseColor = float3(0.8, 0.8, 0.8);

    // 当前表面的世界空间法线
    float3 WorldNormal = float3(0, 0, 1);

    // 金属材质
    float Metallic = 1.0;

    // 表面比较光滑
    float Roughness = 0.15;

    // 镜面反射参数
    float Specular = 0.5;

    // 环境光遮蔽
    float AO = 1.0;

    // 着色模型
    uint ShadingModelID = DEFAULT_LIT;
};
```

此时仅知道剑身的材质属性。

接下来，需要读取光源信息：

```cpp
// 简化的延迟光照伪代码

// 读取当前屏幕位置对应的材质信息
FGBufferData GBuffer = ReadGBuffer(UV);

// 读取深度
float Depth = ReadSceneDepth(UV);

// 根据深度重建世界坐标
float3 WorldPosition = ReconstructWorldPosition(UV, Depth);

// 获取观察方向
float3 V = normalize(CameraPosition - WorldPosition);

// 获取光照方向
float3 L = normalize(LightPosition - WorldPosition);

// 获取表面法线
float3 N = GBuffer.WorldNormal;

// 计算光照
float3 Color = EvaluateBRDF(GBuffer, N, L, V);

// 输出光照结果
return Color;
```

---

## 7.4 为什么 GBuffer 通常不直接存储世界坐标？

因为可以利用深度和屏幕坐标重建世界坐标，从而减少显存占用和带宽消耗。

正常渲染过程：

\[
P_{clip}=P_{projection}P_{view}P_{world}
\]

反过来，使用逆视图投影矩阵进行还原。

\[
P_{world}=VP^{-1}P_{ndc}
\]

完成齐次除法后即可获得对应位置。

简化 HLSL 示例，假设采用 DirectX 风格的深度和 UV 约定：

```hlsl
float3 ReconstructWorldPosition(
    float2 UV,
    float DeviceDepth,
    float4x4 InverseViewProjection)
{
    // UV 从 [0,1] 转换到 [-1,1]
    float2 NDC = UV * 2.0 - 1.0;

    // 根据坐标约定翻转 Y
    NDC.y = -NDC.y;

    // 构造齐次坐标
    float4 Position = float4(NDC, DeviceDepth, 1.0);

    // 乘以逆 VP 矩阵
    float4 WorldPosition =
        mul(InverseViewProjection, Position);

    // 齐次除法
    return WorldPosition.xyz / WorldPosition.w;
}
```

实际 UE Shader 还需要处理视口偏移、矩阵约定、Translated World Space（平移世界空间）及时间抖动等问题。

### 为什么要节省世界坐标？

假设使用 RGB32F 保存 XYZ：

\[
1920\times1080\times12
\approx23.73\text{ MiB}
\]

仅仅一张世界位置纹理，在 1080P 下就需要约 23.73 MiB。

在 4K 下则需要约 94.92 MiB。

使用已有的深度信息进行重建，可以节省这部分资源。

---

## 7.5 GBuffer 如何一次写入多张纹理？

使用 MRT（Multiple Render Targets，多渲染目标）。

一次绘制中，Pixel Shader 可以同时输出多个结果。

```hlsl
struct FPSOutput
{
    // 第一张渲染目标，保存法线
    float4 GBufferA : SV_Target0;

    // 第二张渲染目标，保存材质参数
    float4 GBufferB : SV_Target1;

    // 第三张渲染目标，保存基础颜色
    float4 GBufferC : SV_Target2;
};

FPSOutput MainPS()
{
    FPSOutput Out;

    // 法线从 [-1,1] 编码到 [0,1]
    Out.GBufferA = float4(
        WorldNormal * 0.5 + 0.5, 1.0);

    // 写入金属度、粗糙度等参数
    Out.GBufferB = float4(
        Metallic, Roughness, Specular, 1.0);

    // 写入基础颜色和环境遮蔽
    Out.GBufferC = float4(BaseColor, AO);

    return Out;
}
```

这是教学用的通道分配示例。

**MRT 使一个 Pixel Shader 可以同时向多个颜色附件输出不同的数据。**

因此，GBuffer 的每张纹理不需要分别重新绘制一遍整个场景。

---

## 7.6 GBuffer 的优缺点

| 优点 | 缺点 |
|---|---|
| 材质计算与光照计算分离 | 占用大量显存 |
| 适合大量动态光源 | 消耗大量显存带宽 |
| 可复用材质数据 | 半透明材质处理困难 |
| 便于实现 SSAO、SSR 等效果 | MSAA 实现成本较高 |
| 可对可见表面集中进行光照处理 | 材质属性受存储布局限制 |

### 为什么延迟渲染不擅长透明物体？

假设同一个屏幕位置存在三层物体：

- 第一层是玻璃。
- 第二层是烟雾。
- 第三层是角色。

常规 GBuffer 每个采样点通常只能保留一组表面材质属性。

它无法直接同时记录这三层物体各自的法线、粗糙度和颜色，并完整计算出透明混合结果。

因此，UE 的常规延迟渲染路径中，透明物体通常使用单独的透明渲染阶段进行处理。

---

# 八、Color Buffer（颜色缓冲区）★★★★★

## 8.1 什么是颜色缓冲区？

颜色缓冲区负责保存渲染得到的颜色数据。

可以简单理解为：

```cpp
struct FColor
{
    uint8 R;
    uint8 G;
    uint8 B;
    uint8 A;
};

FColor ColorBuffer[1080][1920];
```

例如：

```cpp
ColorBuffer[540][960] = {255, 0, 0, 255};
```

表示该位置保存一个红色结果。

但真实游戏渲染过程中，颜色通常会涉及 HDR 浮点格式。

---

## 8.2 常见颜色缓冲区格式

| 格式 | 每像素大小 | 常见用途 |
|---|---:|---|
| R8 | 1 字节 | 单通道遮罩 |
| RG8 | 2 字节 | 双通道数据 |
| RGBA8 | 4 字节 | 普通颜色纹理、部分渲染目标 |
| RGB10A2 | 4 字节 | 高精度颜色输出 |
| R11G11B10F | 4 字节 | HDR 颜色数据 |
| RG16F | 4 字节 | 运动矢量等 |
| RGBA16F | 8 字节 | HDR 场景颜色和后处理 |
| RGBA32F | 16 字节 | 高精度计算 |

---

## 8.3 为什么游戏需要 HDR Color Buffer？

普通的 UNORM 颜色通常限制在：

\[
[0,1]
\]

但真实光照的亮度范围可能远远超过 1。

例如：

| 物体 | 假设的线性亮度 |
|---|---:|
| 普通石头 | 0.3 |
| 白色衣服 | 0.8 |
| 发光武器 | 5 |
| 爆炸中心 | 20 |
| 太阳 | 1000 |

如果直接限制在 `[0,1]`，那么发光武器、爆炸和太阳都可能被截断为相同的最大亮度。

因此，游戏通常先使用 HDR（高动态范围）颜色缓冲区保存光照计算结果。

然后经过：

```mermaid
flowchart TD
    A["HDR Scene Color<br/>高动态范围场景颜色"] --> B["曝光调整"]
    B --> C["Bloom 等后处理"]
    C --> D["Tone Mapping<br/>色调映射"]
    D --> E["颜色输出转换"]
    E --> F["显示设备"]
```

以动作游戏中的技能爆炸为例，Bloom（泛光）可以利用高亮区域的数据进行模糊和合成，使技能产生明显的光晕效果。

---

## 8.4 Scene Color 和 Base Color 的区别

| 对比项 | Base Color | Scene Color |
|---|---|---|
| 中文 | 材质基础颜色 | 场景颜色 |
| 是否包含动态光照 | 通常不包含 | 通常包含 |
| 是否包含阴影结果 | 通常不包含 | 可以包含 |
| 是否包含自发光结果 | 通常独立处理 | 可以包含 |
| 主要用途 | 光照输入 | 后处理、场景合成 |

例如一件白色衣服：

- Base Color 始终可以是白色。
- 在红色灯光下，Scene Color 可能是红色。
- 在阴影区域，Scene Color 可能是暗灰色。

---

# 九、Framebuffer、Front Buffer、Back Buffer ★★★★★

这三个概念特别容易混淆。

## 9.1 Framebuffer（帧缓冲）

Framebuffer 在不同图形 API 中有不同的具体表达方式。

从渲染概念上，可以将它理解为一组用于接收当前渲染结果的附件。

```mermaid
flowchart TD
    A["Framebuffer<br/>帧缓冲"] --> B["Color Attachment 0<br/>颜色附件"]
    A --> C["Color Attachment 1<br/>其他材质属性"]
    A --> D["Depth Attachment<br/>深度附件"]
    A --> E["Stencil Attachment<br/>模板附件"]
```

例如：

```cpp
// 概念性示例
struct FFrameBuffer
{
    Texture2D* ColorTexture;

    Texture2D* NormalTexture;

    Texture2D* DepthStencilTexture;
};
```

并且 Framebuffer 可以用于离屏渲染，例如：

- 小地图。
- 后视镜。
- 角色预览。
- 场景拍照。
- 阴影贴图。
- 后处理。
- 传送门。

---

## 9.2 Front Buffer（前缓冲区）

概念上用于提供当前正在显示的画面。

例如显示器当前正在显示第 100 帧。

## 9.3 Back Buffer（后缓冲区）

用于存储正在准备提交显示的新画面。

例如 GPU 正在完成第 101 帧。

---

## 9.4 为什么需要双缓冲？

如果 GPU 和显示设备同时访问同一张正在显示的画面，GPU 又在扫描显示过程中修改内容，就可能发生画面撕裂。

例如：

- 屏幕上半部分为第 100 帧。
- 屏幕下半部分为第 101 帧。

双缓冲通过分离绘制目标和显示目标，减少这种冲突。

```mermaid
sequenceDiagram
    participant GPU
    participant A as 缓冲区 A
    participant B as 缓冲区 B
    participant Screen as 显示系统

    Screen->>A: 显示第 100 帧
    GPU->>B: 绘制第 101 帧
    GPU->>Screen: Present 提交

    Screen->>B: 显示第 101 帧
    GPU->>A: 绘制第 102 帧
    GPU->>Screen: Present 提交

    Screen->>A: 显示第 102 帧
```

现代图形 API 通常通过 Swap Chain（交换链）管理这些缓冲资源，`Present()` 会将画面提交给显示系统。实际过程可能涉及桌面合成器、翻转队列和独立翻转等机制。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/for-best-performance--use-dxgi-flip-model?utm_source=chatgpt.com)

需要注意，**双缓冲本身不保证消除画面撕裂**，还需要结合 VSync（垂直同步）、VRR（可变刷新率）或其他显示策略。

---

## 9.5 三缓冲（Triple Buffering）

增加一个可用的缓冲资源，使 GPU 有机会在上一帧等待显示时继续渲染。

| 对比项 | 双缓冲 | 三缓冲 |
|---|---|---|
| 缓冲数量 | 2 | 3 |
| 显存占用 | 较低 | 较高 |
| GPU 等待显示的可能性 | 较高 | 通常较低 |
| 帧率稳定性 | 取决于同步策略 | 某些情况下更好 |
| 输入延迟 | 取决于队列 | 队列积压时可能增加 |

对动作游戏而言，帧率和输入延迟都很重要。

如果 GPU 和显示队列中积压了两帧，在 60 FPS 下，仅两帧的排队时间就可能达到约：

\[
2\times16.67=33.34ms
\]

这会影响玩家对闪避、弹反和攻击操作的响应感受。

---

# 十、Vertex Buffer（顶点缓冲区）★★★★★

## 10.1 保存哪些数据？

Vertex Buffer 主要保存模型的顶点属性。

```cpp
struct FVertex
{
    FVector3f Position;  // 顶点位置

    FVector3f Normal;    // 顶点法线

    FVector2f UV;        // 纹理坐标

    FVector3f Tangent;   // 切线

    FColor Color;        // 顶点颜色
};
```

对于骨骼动画模型，还可能包含：

```cpp
struct FSkeletalVertex
{
    FVector3f Position;

    FVector3f Normal;

    FVector2f UV;

    // 影响该顶点的骨骼索引
    uint8 BoneIndices[4];

    // 每根骨骼对应的权重
    float BoneWeights[4];
};
```

实际商业项目中通常会压缩法线、切线、权重等数据，并根据需要支持更多骨骼影响数量。

## 10.2 工作流程

```mermaid
flowchart TD
    A["CPU 加载模型资源"] --> B["创建 Vertex Buffer"]
    B --> C["GPU 读取顶点属性"]
    C --> D["Vertex Shader"]
    D --> E["骨骼蒙皮、坐标变换"]
    E --> F["图元装配与光栅化"]
```

在传统渲染路径中，Vertex Shader 会根据模型矩阵、观察矩阵和投影矩阵处理顶点。

\[
P_{clip}=P\times V\times M\times P_{local}
\]

GPU Skinning（GPU 骨骼蒙皮）也可以在顶点着色器或独立的计算着色阶段完成。

---

# 十一、Index Buffer（索引缓冲区）★★★★★

## 11.1 为什么需要索引缓冲区？

假设使用两个三角形组成一个正方形。

共存在四个顶点：

| 顶点 | 坐标 |
|---|---|
| V0 | (0, 0) |
| V1 | (1, 0) |
| V2 | (1, 1) |
| V3 | (0, 1) |

如果不使用索引：

```cpp
Vertex Vertices[] =
{
    V0, V1, V2,  // 第一个三角形

    V0, V2, V3   // 第二个三角形
};
```

需要保存六份顶点数据。

如果使用索引缓冲区：

```cpp
Vertex Vertices[] =
{
    V0, V1, V2, V3
};

uint16 Indices[] =
{
    0, 1, 2,

    0, 2, 3
};
```

只需要保存四份顶点数据和六个索引。

## 11.2 显存对比

假设每个顶点为 48 字节。

不使用索引：

\[
6\times48=288\text{ Bytes}
\]

使用索引：

\[
4\times48+6\times2=204\text{ Bytes}
\]

节省约 29.2%。

### 核心优点

- 减少重复顶点数据。
- 减少显存占用。
- 减少顶点读取带宽。
- 有机会通过顶点处理结果缓存减少重复计算。

Vertex Buffer、Index Buffer 都属于传统图形管线中非常基础的输入资源。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-resources-buffers-intro?utm_source=chatgpt.com)

### 面试追问：一个立方体只有八个角，为什么经常需要 24 个顶点？

因为顶点包含多种属性：

- Position（位置）。
- Normal（法线）。
- UV（纹理坐标）。
- Tangent（切线）。

立方体同一个角上的三个面虽然共享空间位置，但面法线和 UV 可能不同。

因此，一个具有独立面法线和 UV 的立方体通常需要：

\[
6\times4=24\text{ 个顶点}
\]

以及：

\[
12\times3=36\text{ 个索引}
\]

---

# 十二、Constant Buffer（常量缓冲区）★★★★

Constant Buffer 在 UE 和部分其他图形系统中也经常对应 Uniform Buffer（统一缓冲区）的概念。

主要负责向 Shader 提供一批共享参数。

## 12.1 常见数据

```hlsl
cbuffer ViewBuffer : register(b0)
{
    // 摄像机观察矩阵
    float4x4 ViewMatrix;

    // 投影矩阵
    float4x4 ProjectionMatrix;

    // 摄像机世界位置
    float3 CameraPosition;

    // 游戏运行时间
    float Time;
};

cbuffer ObjectBuffer : register(b1)
{
    // 当前物体世界矩阵
    float4x4 WorldMatrix;

    // 物体颜色
    float4 ObjectColor;
};
```

## 12.2 为什么需要 Constant Buffer？

假设一个模型有十万个顶点。

这些顶点可能共享：

- 同一个世界变换矩阵。
- 同一个摄像机。
- 同一个时间参数。
- 同一组材质参数。

如果每个顶点都保存一份世界矩阵，就会造成大量浪费。

Constant Buffer 可以让大量 Shader 调用共享这些数据。

## 12.3 按更新频率分类

| 类型 | 更新频率 | 保存内容 |
|---|---|---|
| Per Frame | 每帧 | 时间、全局环境参数 |
| Per View | 每个视图 | 摄像机矩阵、视口信息 |
| Per Material | 材质参数变化时 | 颜色、粗糙度等 |
| Per Object | 每个物体或相关数据更新时 | 世界矩阵等 |

现代 UE 渲染也会使用 GPU Scene、结构化缓冲等方式组织大量物体的数据，减少逐物体更新和绑定成本。

---

# 十三、Structured Buffer（结构化缓冲区）★★★★

Structured Buffer 适合保存大量同类型的结构化数据。

例如，一万只怪物的渲染实例数据。

```hlsl
struct FMonsterInstance
{
    float3 Position;      // 怪物位置

    float Scale;          // 缩放

    float4 Rotation;      // 旋转四元数

    float4 Color;         // 实例颜色
};

// GPU 读取的结构化缓冲区
StructuredBuffer<FMonsterInstance> MonsterBuffer;
```

Vertex Shader 可以通过实例 ID 获取对应数据。

```hlsl
float4 MainVS(
    float3 LocalPosition : POSITION,
    uint InstanceID : SV_InstanceID) : SV_Position
{
    // 获取当前实例
    FMonsterInstance Data = MonsterBuffer[InstanceID];

    // 简化演示，省略旋转
    float3 WorldPosition =
        LocalPosition * Data.Scale + Data.Position;

    // 投影到裁剪空间
    return mul(
        ViewProjection,
        float4(WorldPosition, 1.0));
}
```

如果需要 GPU 对数据进行修改，则可以使用：

```hlsl
RWStructuredBuffer<FMonsterInstance> MonsterBuffer;
```

### 常用场景

- GPU Instancing（GPU 实例化）。
- GPU 粒子系统。
- 大规模怪物渲染。
- Compute Shader（计算着色器）。
- GPU 遮挡剔除。
- GPU Driven Rendering。
- 骨骼矩阵数据。

### Constant Buffer 和 Structured Buffer 的区别

| 对比项 | Constant Buffer | Structured Buffer |
|---|---|---|
| 数据特点 | 小规模共享参数 | 大规模结构化数组 |
| 常用用途 | 矩阵、全局参数 | 实例、粒子、骨骼 |
| Shader 访问 | 通常只读 | 可只读或通过 RW 读写 |
| 数据组织 | 常量寄存器布局规则 | 按结构体步长访问 |

---

# 十四、Shadow Map（阴影贴图）★★★★★

Shadow Map 的核心原理是**从光源视角记录深度，再从摄像机视角判断物体是否被遮挡**。

## 14.1 第一次渲染

将光源看成摄像机，从光源角度渲染场景。

保存光源能够看到的最近表面深度。

## 14.2 第二次渲染

从玩家摄像机角度正常绘制场景。

对当前像素进行以下操作：

1. 获取当前像素世界坐标。
2. 转换到光源裁剪空间。
3. 获取对应阴影贴图 UV。
4. 读取 Shadow Map 深度。
5. 比较当前表面与已记录表面的光源空间深度。

假设统一使用正值线性光源深度：

| 对象 | 距离光源的深度 |
|---|---:|
| 建筑屋顶 | 5 米 |
| 建筑下方地面 | 8 米 |

当前地面深度大于阴影贴图记录的屋顶深度，说明光线被屋顶遮挡。

```hlsl
// 使用相同深度空间进行比较
float ShadowDepth = SampleShadowMap(UV);

float CurrentDepth = CalculateLightDepth(WorldPosition);

// 偏移用于缓解自阴影精度问题
float Bias = 0.001;

bool IsShadow =
    CurrentDepth > ShadowDepth + Bias;

float Visibility = IsShadow ? 0.0 : 1.0;
```

实际项目中的比较方向和 Bias 单位取决于阴影资源使用的深度编码。

### Depth Buffer 和 Shadow Map 的区别

| 对比项 | Depth Buffer | Shadow Map |
|---|---|---|
| 观察视角 | 玩家摄像机 | 光源 |
| 保存内容 | 摄像机看到的表面深度 | 光源看到的表面深度 |
| 用途 | 解决物体遮挡 | 判断光线遮挡 |
| 结果 | 哪个表面可见 | 哪个表面处于阴影 |

UE5 还提供 Virtual Shadow Maps（虚拟阴影贴图），利用虚拟化和分页机制管理高分辨率阴影数据。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

---

# 十五、Velocity Buffer（速度缓冲区）★★★★★

也叫 Motion Vector Buffer（运动矢量缓冲区）。

主要保存当前表面在屏幕空间中相对于上一帧的位移信息。

## 15.1 为什么需要 Velocity Buffer？

假设角色正在高速冲刺。

| 帧 | 屏幕坐标 |
|---|---|
| 上一帧 | (500, 300) |
| 当前帧 | (530, 310) |

则屏幕空间位移为：

\[
V=(530,310)-(500,300)
\]

\[
V=(30,10)
\]

说明这个表面点在两帧之间向右移动了 30 个像素，向下移动了 10 个像素。

实际存储时可能采用 UV、NDC 或经过编码的数值。

## 15.2 如何计算运动矢量？

```hlsl
// 当前帧物体变换
float4 CurrentClip = mul(
    CurrentViewProjection,
    mul(CurrentWorld, LocalPosition));

// 上一帧物体变换
float4 PreviousClip = mul(
    PreviousViewProjection,
    mul(PreviousWorld, LocalPosition));

// 透视除法
float2 CurrentNDC =
    CurrentClip.xy / CurrentClip.w;

float2 PreviousNDC =
    PreviousClip.xy / PreviousClip.w;

// 屏幕空间运动矢量
float2 Velocity =
    CurrentNDC - PreviousNDC;
```

需要注意：

运动来源既可能是物体运动，也可能是摄像机运动。

即使角色完全静止，只要摄像机移动，角色在屏幕上的位置也会改变。

实际计算还要正确处理时间抖动、坐标约定及运动矢量编码。

## 15.3 骨骼动画如何计算运动矢量？

假设角色站在原地挥剑。

虽然 Actor 的世界坐标没有发生变化，但是：

- 手臂发生旋转。
- 剑身快速移动。
- 衣服发生形变。
- 头发发生摆动。

如果只根据 Actor 的 Transform 计算运动矢量，结果可能接近零。

因此还需要计算上一帧蒙皮后的顶点位置。

```cpp
// 当前帧骨骼蒙皮位置
CurrentPosition =
    SkinVertex(Vertex, CurrentBoneMatrices);

// 上一帧骨骼蒙皮位置
PreviousPosition =
    SkinVertex(Vertex, PreviousBoneMatrices);
```

再分别投影到当前帧和上一帧的屏幕空间。

这也是高速挥剑、角色头发、布料和顶点动画容易出现时间抗锯齿拖影的重要原因之一。

## 15.4 常见用途

| 技术 | 作用 |
|---|---|
| Motion Blur | 运动模糊 |
| TAA | 时间抗锯齿 |
| TSR | 时间超分辨率 |
| DLSS | 深度学习超采样 |
| Temporal Reprojection | 时间重投影 |
| 部分时域降噪算法 | 复用历史采样结果 |

UE 的 TSR 会利用深度、运动信息以及历史数据进行时间重建。半透明材质的运动矢量输出也会影响重建效果。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/temporal-super-resolution-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 十六、History Buffer（历史缓冲区）★★★★★

History Buffer 主要用于保存前面帧的渲染数据。

可以保存：

- 历史颜色。
- 历史深度。
- 历史光照。
- 历史反射。
- 历史 AO。
- 历史采样置信度等附加信息。

## 16.1 TAA 如何使用历史缓冲区？

假设当前帧某个角色像素的位置为：

\[
P_{current}=(530,310)
\]

运动矢量为：

\[
V=(30,10)
\]

那么上一帧对应位置为：

\[
P_{previous}=P_{current}-V
\]

\[
P_{previous}=(500,300)
\]

读取上一帧颜色，与当前帧进行融合。

```hlsl
// 读取当前帧颜色
float3 CurrentColor = SceneColor.Sample(Sampler, UV);

// 读取运动矢量，假设使用 UV 单位
float2 Velocity = ReadVelocity(UV);

// 找到上一帧对应位置
float2 HistoryUV = UV - Velocity;

// 读取历史颜色
float3 HistoryColor =
    HistoryBuffer.Sample(Sampler, HistoryUV);

// 简化的时间融合
float3 FinalColor =
    lerp(CurrentColor, HistoryColor, 0.9);
```

真实 TAA 还需要进行历史有效性判断、邻域范围限制、深度检查及动态权重调整。

```mermaid
flowchart TD
    A["当前帧颜色"] --> F["时间融合"]
    B["Velocity Buffer"] --> C["重投影到上一帧坐标"]
    C --> D["读取 History Buffer"]
    D --> E["历史有效性检查"]
    G["深度与邻域信息"] --> E
    E --> F
    F --> H["输出当前帧"]
    H --> I["保存新的历史数据"]
```

## 16.2 为什么会出现 Ghosting（拖影）？

假设角色快速离开某个位置，露出了背后的墙面。

当前帧：

- 当前位置是墙面。

上一帧：

- 当前位置被角色遮挡。

如果错误地复用上一帧角色颜色，就会造成残影。

这类问题称为 Disocclusion（解除遮挡）。

常见解决方式：

- 检查历史深度是否匹配。
- 限制历史颜色范围。
- 降低历史融合权重。
- 提高运动矢量准确性。
- 对高速特效进行特殊处理。
- 摄像机切换时重置相关历史数据。

---

# 十七、UE5 Custom Depth 与 Custom Stencil ★★★★★

这是动作游戏客户端开发中非常实用的功能。

## 17.1 Scene Depth 和 Custom Depth 的区别

假设场景中存在一堵墙，怪物位于墙后。

| 物体 | 距离摄像机 |
|---|---:|
| 石墙 | 3 米 |
| 怪物 | 5 米 |

普通场景深度记录了墙面的深度。

\[
SceneDepth=3
\]

如果只有怪物开启 Custom Depth，那么自定义深度可以记录怪物的位置。

\[
CustomDepth=5
\]

因此，即使怪物被墙面挡住，后处理仍然可以获得怪物对应的深度信息。

Custom Depth 是独立的深度渲染功能，需要额外的渲染工作。Custom Stencil 则提供配套的整数标记信息。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/post-process-materials-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

## 17.2 UE5 中如何开启？

在项目设置中找到：

**Project Settings → Rendering → Custom Depth-Stencil Pass**

设置为：

**Enabled with Stencil**

在需要描边的 Mesh 组件中开启：

- Render CustomDepth Pass。
- CustomDepth Stencil Value。

C++ 示例：

```cpp
void AEnemyCharacter::EnableOutline()
{
    USkeletalMeshComponent* MeshComp = GetMesh();

    if (!MeshComp)
    {
        return;
    }

    // 开启自定义深度渲染
    MeshComp->SetRenderCustomDepth(true);

    // 2 表示敌方怪物
    MeshComp->SetCustomDepthStencilValue(2);
}

void AEnemyCharacter::DisableOutline()
{
    if (USkeletalMeshComponent* MeshComp = GetMesh())
    {
        // 关闭额外的自定义深度渲染
        MeshComp->SetRenderCustomDepth(false);
    }
}
```

---

## 17.3 如何实现怪物隔墙透视？

假设已经将两种深度数据转换到了相同的线性深度空间。

```hlsl
// 场景可见物体深度
float SceneDepth = GetLinearSceneDepth(UV);

// 自定义深度
float CustomDepth = GetLinearCustomDepth(UV);

// 自定义模板值
uint Stencil = GetCustomStencil(UV);

// 判断是不是敌人
bool IsEnemy = Stencil == 2;

// 判断是否被其他物体遮挡
bool IsOccluded =
    CustomDepth > SceneDepth + DepthBias;

// 只对被遮挡的敌人进行染色
if (IsEnemy && IsOccluded)
{
    SceneColor = lerp(
        SceneColor,
        float3(1, 0, 0),
        0.5);
}
```

上述比较使用的是线性深度。

如果直接比较 UE 的原始 Reversed-Z 设备深度，比较方向需要相应反转。

---

## 17.4 如何实现屏幕空间描边？

核心思路为检测当前像素和周围像素之间的模板值或深度差异。

```hlsl
// 一个像素对应的 UV 偏移
float2 Offset = 1.0 / ScreenSize;

// 获取中心模板值
uint Center = GetCustomStencil(UV);

// 采样上下左右
uint Left = GetCustomStencil(
    UV - float2(Offset.x, 0));

uint Right = GetCustomStencil(
    UV + float2(Offset.x, 0));

uint Up = GetCustomStencil(
    UV - float2(0, Offset.y));

uint Down = GetCustomStencil(
    UV + float2(0, Offset.y));

// 周围是否存在敌人
bool HasEnemyNeighbor =
    Left == 2 ||
    Right == 2 ||
    Up == 2 ||
    Down == 2;

// 当前像素在敌人外部，周围存在敌人
bool IsOuterEdge =
    Center != 2 && HasEnemyNeighbor;

if (IsOuterEdge)
{
    return float3(1, 0, 0);
}

return SceneColor;
```

通过扩大采样偏移或使用更完整的邻域检测，可以改变描边粗细和连续性。

商业项目还可以结合：

- Sobel（边缘检测算法）。
- 深度差异。
- 法线差异。
- 距离衰减。
- 遮挡判断。
- 描边闪烁及呼吸效果。

需要注意，多个开启 Custom Depth 的物体相互遮挡时，常规自定义深度资源也只能记录对应采样点最终通过测试的那一层。

---

# 十八、Buffer 在 UE5 底层中的管理

## 18.1 常见底层资源类型

| UE 类型 | 中文解释 |
|---|---|
| `FRHIBuffer` | 底层 GPU 缓冲资源 |
| `FRHITexture` | 底层 GPU 纹理资源 |
| `FRHIUniformBuffer` | 统一参数缓冲区 |
| `FRHIShaderResourceView` | Shader 资源读取视图 |
| `FRHIUnorderedAccessView` | Shader 无序访问视图 |
| `FRDGTextureRef` | RDG 管理的纹理引用 |
| `FRDGBufferRef` | RDG 管理的缓冲区引用 |
| `FRDGBuilder` | 渲染依赖图构建器 |

其中：

- RHI（Render Hardware Interface）是渲染硬件接口。
- RDG（Render Dependency Graph）是渲染依赖图。

## 18.2 什么是 SRV、RTV、DSV、UAV？

这些概念描述 GPU 如何访问资源。

| 缩写 | 英文全称 | 中文 | 用途 |
|---|---|---|---|
| SRV | Shader Resource View | 着色器资源视图 | Shader 读取纹理或 Buffer |
| RTV | Render Target View | 渲染目标视图 | 输出颜色等数据 |
| DSV | Depth Stencil View | 深度模板视图 | 深度及模板测试与写入 |
| UAV | Unordered Access View | 无序访问视图 | Shader 灵活读写资源 |
| CBV | Constant Buffer View | 常量缓冲视图 | 提供常量数据 |

例如同一张纹理资源：

```mermaid
flowchart TD
    A["Scene Color 纹理资源"] --> B["RTV"]
    A --> C["SRV"]
    A --> D["UAV"]

    B --> E["渲染阶段写入颜色"]
    C --> F["后处理阶段读取颜色"]
    D --> G["Compute Shader 读写"]
```

前提是资源创建时支持相应的访问方式，并且正确处理资源状态与同步关系。

---

## 18.3 RDG 为什么能节省显存？

假设有三个临时渲染目标。

| 缓冲资源 | 生命周期 | 大小 |
|---|---|---:|
| SSAO 临时纹理 | Pass 1～3 | 20 MiB |
| Bloom 临时纹理 | Pass 4～6 | 20 MiB |
| 后处理临时纹理 | Pass 7～9 | 20 MiB |

如果每张纹理都单独持有独立显存，那么需要 60 MiB。

但它们的生命周期完全错开，在满足格式、内存和同步等条件的情况下，可以复用底层物理显存。

理论上只需要 20 MiB。

这种方式称为：

**Resource Aliasing（资源内存别名复用）。**

RDG 根据各 Pass 声明的资源读写依赖关系，进行资源生命周期管理、Pass 调度、资源状态转换和临时资源复用。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/render-dependency-graph-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

这也是现代渲染引擎管理大量中间 Buffer 的重要技术。

---

# 十九、Buffer 到底占用多少显存？★★★★★

## 19.1 基础计算公式

对于普通未压缩、无 Mip 的二维资源：

\[
Memory=Width\times Height\times BytesPerPixel\times Samples
\]

例如，一张 1920 × 1080 的 RGBA8：

\[
1920\times1080\times4
\]

\[
=8,294,400\text{ Bytes}
\]

\[
\approx7.91\text{ MiB}
\]

## 19.2 不同分辨率显存占用

| 格式 | 每像素 | 1080P | 2K（2560×1440） | 4K |
|---|---:|---:|---:|---:|
| R8 | 1 B | 1.98 MiB | 3.52 MiB | 7.91 MiB |
| RG8 | 2 B | 3.96 MiB | 7.03 MiB | 15.82 MiB |
| RGBA8 | 4 B | 7.91 MiB | 14.06 MiB | 31.64 MiB |
| D24S8 | 4 B | 7.91 MiB | 14.06 MiB | 31.64 MiB |
| RG16F | 4 B | 7.91 MiB | 14.06 MiB | 31.64 MiB |
| RGBA16F | 8 B | 15.82 MiB | 28.13 MiB | 63.28 MiB |
| RGBA32F | 16 B | 31.64 MiB | 56.25 MiB | 126.56 MiB |

4K 的像素数量是 1080P 的四倍，因此同格式、同采样数的缓冲区占用也是四倍。

---

## 19.3 一个延迟渲染场景需要多少显存？

假设使用如下教学配置，分辨率为 1920 × 1080。

| Buffer | 格式假设 | 显存占用 |
|---|---|---:|
| Scene Color | RGBA16F | 15.82 MiB |
| Scene Depth | D24S8 | 7.91 MiB |
| GBuffer A | RGBA8 | 7.91 MiB |
| GBuffer B | RGBA8 | 7.91 MiB |
| GBuffer C | RGBA8 | 7.91 MiB |
| GBuffer D | RGBA8 | 7.91 MiB |
| Velocity | RG16F | 7.91 MiB |
| Custom Depth | D24S8 | 7.91 MiB |
| History Color | RGBA16F | 15.82 MiB |
| 两张交换链颜色资源 | RGBA8 × 2 | 15.82 MiB |
| **合计** | | **约 102.83 MiB** |

如果全部改成 4K：

\[
102.83\times4\approx411.33\text{ MiB}
\]

这还没有考虑：

- 阴影贴图。
- Bloom 临时纹理。
- Lumen 相关数据。
- Nanite 相关数据。
- SSR。
- SSAO。
- 场景材质贴图。
- 骨骼动画资源。
- 顶点和索引缓冲区。

这张表用于说明容量量级，实际 UE5 的显存占用还会受到动态分辨率、资源复用、内存对齐、压缩、不同渲染分辨率等因素影响。

---

## 19.4 为什么 Buffer 还会影响 GPU 带宽？

假设一张 4K RGBA16F 纹理：

\[
3840\times2160\times8
\]

每帧约 66.36 MB。

一次全屏后处理需要读取一次，再写入另一张同大小的纹理。

60 FPS 下，理论数据量为：

\[
3840\times2160\times8\times2\times60
\]

\[
\approx7.96\text{ GB/s}
\]

如果有十次这样的全屏读写：

\[
\approx79.6\text{ GB/s}
\]

这还没有计算额外的深度、法线、多次纹理采样等数据访问。

真实外部显存带宽会受到 GPU Cache、纹理压缩和片上存储等机制影响。

因此，移动端游戏尤其需要控制全屏后处理和 GBuffer 带宽。

### 常用优化方案

- 减少不必要的 Render Target。
- 降低 Buffer 格式精度。
- 多种属性打包到不同颜色通道。
- Bloom、AO 等使用半分辨率或更低分辨率。
- 合并可以合并的后处理 Pass。
- 使用 RDG 复用临时显存。
- 避免无效 Buffer 拷贝。
- 按需开启 Custom Depth。
- 使用动态分辨率。

---

# 二十、UE5 中如何查看各种 Buffer？

在 UE5 编辑器场景视口中，可以通过：

**View Mode（视图模式）→ Buffer Visualization（缓冲区可视化）**

查看不同的渲染数据。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/viewport-modes-in-unreal-engine?utm_source=chatgpt.com)

常用调试视图如下。

| 调试模式 | 查看内容 | 常见排查问题 |
|---|---|---|
| Buffer Overview | 多种缓冲区总览 | 整体渲染问题 |
| Base Color | 基础颜色 | 材质颜色错误 |
| World Normal | 世界空间法线 | 法线错误、模型阴影异常 |
| Roughness | 粗糙度 | 高光过强、表面过亮 |
| Metallic | 金属度 | 金属材质异常 |
| Scene Depth | 场景深度 | 遮挡、深度重建错误 |
| Custom Depth | 自定义深度 | 描边、透视异常 |
| Custom Stencil | 自定义模板 | 对象分类错误 |
| Ambient Occlusion | 环境光遮蔽 | 接触阴影异常 |

还可以使用：

- **RenderDoc**，查看单帧 Draw Call、Render Target 和资源读写过程。
- **PIX**，分析 DirectX 12 渲染与 GPU 性能。
- **Unreal Insights**，分析 CPU 和 GPU 执行时间。
- **Render Resource Viewer**，查看 UE 渲染资源及显存占用。
- `stat gpu`，查看 GPU 各阶段耗时。
- `ProfileGPU`，分析 GPU 渲染阶段。

---

# 二十一、高频面试问题及答案

## 1. 深度缓冲区保存的是物体到摄像机的真实距离吗？

通常不是。

普通透视投影下，深度缓冲区保存的是经过投影、透视除法和深度范围映射后的设备深度，通常与视空间 Z 呈非线性关系。

需要通过投影参数或逆投影矩阵还原线性深度和空间位置。

---

## 2. 深度测试和深度写入有什么区别？

深度测试决定当前片元的覆盖样本能否通过比较。

深度写入决定通过测试后是否更新深度缓冲区。

透明物体通常开启深度测试、关闭深度写入。

---

## 3. 为什么 UE5 使用反向深度？

利用浮点数在接近 0 时具有更高绝对精度的特点，将远距离映射到接近 0 的范围，提高远距离深度精度，缓解 Z-Fighting。

---

## 4. Early-Z 和 Depth PrePass 有什么区别？

Early-Z 是 GPU 提前执行深度测试的优化机制。

Depth PrePass 是引擎在主要材质绘制之前主动执行的深度渲染阶段，用于提高后续提前深度测试的有效性。

---

## 5. 为什么开启了 Early-Z 还需要进行遮挡剔除？

Early-Z 通常发生在顶点处理和光栅化之后。

即使片元被提前淘汰，仍可能已经产生：

- CPU 提交成本。
- Draw Call。
- 顶点处理。
- 图元装配。
- 光栅化工作。

如果通过遮挡剔除提前判断整个物体不可见，就有机会跳过更多渲染工作。

---

## 6. GBuffer 保存了哪些数据？

通常保存：

- 基础颜色。
- 世界空间法线。
- 金属度。
- 粗糙度。
- 镜面反射参数。
- AO。
- 着色模型编号。
- 特殊材质参数。

光照阶段再结合深度、光源和阴影计算最终颜色。

---

## 7. 为什么 GBuffer 不直接保存世界坐标？

可以通过屏幕 UV、深度和逆视图投影矩阵重建世界坐标。

这样能够减少显存占用和带宽消耗，代价是增加一定的数学计算。

---

## 8. 为什么延迟渲染不适合处理透明物体？

常规 GBuffer 每个采样点通常只能表示一层表面材质。

透明渲染需要多个表面按照一定顺序进行颜色混合，因此通常使用独立的透明渲染路径。

---

## 9. 为什么延迟渲染使用 MSAA 成本较高？

MSAA 可能需要为 GBuffer 的多个渲染目标保存多份采样数据。

物体边缘还可能包含多个不同表面的材质属性，需要正确处理逐样本光照和解析。

这会增加显存、带宽以及光照计算成本。

---

## 10. Stencil Buffer 为什么通常只有 8 位？

因为它主要用于区域标记、掩码和简单计数，8 位可以提供 256 种数值组合。

还能够通过按位掩码实现多个功能共享模板资源。

---

## 11. Velocity Buffer 保存的是物体的世界空间速度吗？

通常保存的是表面在连续两帧之间的屏幕空间位移信息。

摄像机移动、物体移动、骨骼动画和顶点形变都可能贡献运动矢量。

---

## 12. 为什么 TAA 会产生拖影？

主要原因包括：

- 运动矢量错误。
- 历史数据对应关系错误。
- 解除遮挡。
- 历史权重过高。
- 透明特效缺少有效运动信息。
- 动画顶点没有正确的上一帧位置。

---

## 13. Front Buffer 和 Back Buffer 的区别？

Front Buffer 从概念上提供当前显示画面。

Back Buffer 提供准备提交显示的新画面。

通过交换链和 Present 机制组织连续帧的提交和显示。

---

## 14. GPU 渲染瓶颈一定是 Shader 计算量过大吗？

不一定。

可能涉及：

- ALU Bound，计算单元瓶颈。
- Bandwidth Bound，显存带宽瓶颈。
- Texture Bound，纹理采样瓶颈。
- Fillrate Bound，像素填充瓶颈。
- Geometry Bound，几何处理瓶颈。
- CPU Draw Call 提交瓶颈。

大量高分辨率 Buffer 的反复读写，即使 Shader 逻辑简单，也可能导致 GPU 性能不足。

---

## 15. 如何实现敌人被墙遮挡时显示红色轮廓，正常可见时不显示？

可以使用 Custom Depth、Custom Stencil 和后处理材质。

1. 敌人开启 Custom Depth。
2. 设置 Custom Stencil 为指定编号。
3. 后处理读取 Scene Depth 和 Custom Depth。
4. 将两者转换到相同深度空间。
5. 判断敌人是否被遮挡。
6. 对目标区域进行邻域边缘检测。
7. 只对被遮挡的轮廓输出红色。

---

# 二十二、交互演示——直观理解不同 Buffer

下面使用一个球体、一堵墙和背景模拟不同渲染缓冲区的效果。

可以切换不同的 Buffer，并拖动墙的位置，重点观察球体被遮挡前后的变化。



建议重点记住这几个对应关系：

- **Depth Buffer** 决定谁在前面。
- **Stencil Buffer** 标记当前位置属于哪类对象。
- **GBuffer** 描述可见表面具有什么材质属性。
- **Scene Color** 保存场景渲染颜色。
- **Shadow Map** 判断光线是否被遮挡。
- **Velocity Buffer** 记录表面在屏幕空间中的运动。
- **History Buffer** 提供之前帧的渲染数据。
- **Custom Depth / Stencil** 为指定物体提供独立的深度与分类信息。
