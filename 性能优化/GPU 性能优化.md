# **GPU 性能优化详解（结合 UE5 游戏客户端）**

对于《鸣潮》这类开放世界动作游戏，GPU 优化主要涉及场景渲染、角色渲染、材质、光照、阴影、技能特效、后处理以及显存带宽等方面。

GPU 优化并不只是减少 Draw Call（绘制调用）和模型面数，更重要的是分析 GPU 渲染管线中，究竟哪个阶段出现了性能瓶颈，再针对性地减少计算量、数据传输量以及无效渲染。

下面主要围绕**底层原理、常用优化手段、UE5 工程实践、高频面试问题**进行讲解。

# **一、GPU 优化核心知识点**

|优化方向|核心优化技术|重要程度|
|---|---|---|
|几何体优化|LOD、HLOD、Nanite、模型减面|★★★★★|
|可见性剔除|视锥剔除、遮挡剔除、Hi-Z|★★★★★|
|绘制提交优化|Draw Call、Instance、Batching|★★★★★|
|Overdraw 优化|Early-Z、透明物体优化、深度预通道|★★★★★|
|Shader 优化|指令数量、分支、纹理采样、精度|★★★★★|
|光照优化|烘焙光照、光源裁剪、Clustered Lighting|★★★★★|
|阴影优化|CSM、VSM、阴影缓存、阴影距离|★★★★★|
|纹理优化|Mipmap、纹理压缩、Texture Streaming|★★★★★|
|带宽优化|GBuffer、Render Target、Tile Memory|★★★★★|
|分辨率优化|动态分辨率、TSR、DLSS、FSR|★★★★★|
|后处理优化|Bloom、SSAO、DOF、SSR|★★★★☆|
|特效优化|GPU 粒子、透明混合、粒子 LOD|★★★★☆|
|GPU 并行优化|Warp、Wavefront、Occupancy|★★★★☆|
|GPU 调度优化|Async Compute、资源屏障、RDG|★★★★☆|

# **二、GPU 渲染管线与性能瓶颈**

## **2.1 GPU 渲染管线**

<img width="739" height="1138" alt="image" src="https://github.com/user-attachments/assets/59ff12c0-de01-424a-abd9-e6f2b0845374" />

GPU 中不同阶段产生的瓶颈，对应不同的优化方案。

## **2.2 常见 GPU 瓶颈类型**

|瓶颈|中文含义|常见原因|
|---|---|---|
|Geometry Bound|几何处理瓶颈|模型面数过多、顶点过多|
|Vertex Bound|顶点计算瓶颈|骨骼蒙皮、复杂 WPO|
|Pixel Bound|像素处理瓶颈|高分辨率、复杂材质|
|ALU Bound|算术运算瓶颈|Shader 数学运算过多|
|Texture Bound|纹理访问瓶颈|纹理采样过多、缓存命中率低|
|Bandwidth Bound|显存带宽瓶颈|GBuffer 读写、大量 RT 切换|
|ROP Bound|像素输出瓶颈|大量透明混合、颜色写入|
|Occupancy Bound|并行利用率不足|寄存器压力、工作组资源占用|
|Synchronization Bound|同步等待瓶颈|GPU Pass 之间存在大量依赖|

需要特别注意：**Draw Call 过多通常首先造成 CPU 渲染提交瓶颈，而不是纯粹的 GPU 计算瓶颈。** 但大量细碎的绘制也可能降低 GPU 的执行效率。

# **三、如何判断是 CPU 瓶颈还是 GPU 瓶颈？**

优化之前，必须先进行性能分析。

UE 中常用命令：

```
stat unit       // 查看 Game、Draw、GPU 等帧耗时
stat unitgraph  // 查看帧耗时变化曲线
stat gpu        // 查看各 GPU 渲染阶段耗时
ProfileGPU      // 分析 GPU Pass 耗时
stat RHI        // 查看绘制调用、三角形等渲染统计
```

## **3.1 CPU 与 GPU 帧耗时**

<img width="741" height="412" alt="image" src="https://github.com/user-attachments/assets/eae47fd3-ce90-441a-9254-462d1b1b8c49" />

由于 CPU 和 GPU 通常是流水线并行工作的，因此稳态帧时间可以粗略估算为：

$$
T_{Frame}\approx\max(T_{Game},T_{Render},T_{GPU})
$$

并不是简单地将三者相加。实际还要考虑 RHI 线程、同步等待、垂直同步、帧率限制等因素。

不同帧率对应的帧时间预算：

|目标帧率|单帧时间预算|
|---|---|
|30 FPS|33.33 ms|
|60 FPS|16.67 ms|
|90 FPS|11.11 ms|
|120 FPS|8.33 ms|
|144 FPS|6.94 ms|

## **3.2 通过降低分辨率判断瓶颈**

例如将 UE 的内部渲染分辨率降低到 50%：

```
r.ScreenPercentage 50
```

如果 GPU 耗时明显下降，通常说明瓶颈与以下内容有关：

- Pixel Shader（像素着色器）。
- Overdraw（重复绘制）。
- 屏幕空间后处理。
- Render Target 读写带宽。
- 像素级光照计算。

如果 GPU 耗时没有明显下降，则可能是几何处理、骨骼蒙皮、阴影、GPU 同步或其他与屏幕分辨率关系不大的计算造成的。

这是一种快速定位手段，但不能代替 GPU Profiler 的详细分析。

## **3.3 常用 GPU 性能分析工具**

|工具|主要作用|
|---|---|
|Unreal Insights|CPU、GPU 时间线及线程等待分析|
|GPU Visualizer|分析各渲染 Pass 的耗时|
|RenderDoc|单帧捕获、Draw Call、纹理、Shader 分析|
|NVIDIA Nsight Graphics|GPU 硬件利用率、Shader、带宽分析|
|AMD Radeon GPU Profiler|GPU 指令、Wave、异步计算分析|
|Android GPU Inspector|Android GPU 性能分析|
|Xcode GPU Frame Capture|Apple GPU 渲染分析|

UE 编辑器中还提供了多种可视化调试模式：

- **Shader Complexity（着色器复杂度）**：观察材质计算及重复绘制的综合开销。
- **Quad Overdraw（四片元组重复绘制）**：观察微小三角形等造成的像素着色器执行浪费。
- **Light Complexity（光照复杂度）**：观察动态光源的覆盖情况。
- **Shader Complexity & Quads**：综合观察 Shader 和 Quad 的开销。
- **Nanite Visualization**：观察 Nanite 的三角形、Cluster、Overdraw 等信息。

正式项目应尽量在目标设备的打包版本上进行性能测试，避免编辑器本身的额外开销影响判断。

# **四、几何体优化（Geometry Optimization）**

几何体优化主要减少顶点处理、图元装配、光栅化和相关数据读取的开销。

## **4.1 LOD（Level of Detail，细节层级）**

根据物体在屏幕上的大小，选择不同精细程度的模型。

<img width="717" height="362" alt="image" src="https://github.com/user-attachments/assets/f8f2d08e-ea16-4c64-a86f-00ee5b0bfccf" />

例如一个角色可以使用以下 LOD 配置（示例数值）：

|LOD|三角形数量|使用场景|
|---|---|---|
|LOD0|100,000|主角、近距离角色|
|LOD1|30,000|中距离敌人|
|LOD2|8,000|远距离敌人|
|LOD3|500|极远距离物体|
|Culled|0|不再渲染|

LOD 可以减少：

- Vertex Shader 的执行次数。
- GPU 骨骼蒙皮计算。
- 三角形装配与光栅化开销。
- 顶点、索引缓冲区读取带宽。
- Shadow Map 中的几何体绘制开销。

但是，LOD 不一定能显著减少 Pixel Shader 的开销。如果减面后模型的屏幕覆盖面积和材质复杂度基本不变，像素计算量也可能基本不变。

另外，实际 GPU 顶点数量并不等于建模软件显示的几何顶点数量。UV 接缝、硬法线边界等都可能导致顶点拆分。

## **4.2 HLOD（Hierarchical Level of Detail，层级细节模型）**

普通 LOD 是针对单个模型进行简化，而 HLOD 是针对一组物体进行合并、简化或者代理表示。

<img width="740" height="356" alt="image" src="https://github.com/user-attachments/assets/9b9e83cb-4062-49f9-bd01-68cb7e813749" />

例如开放世界中有 100 栋建筑，每栋建筑有独立模型和材质。

近距离时，使用原始建筑模型；远距离时，将多个建筑替换为较少的代理模型。

HLOD 的主要收益是：

- 减少 Draw Call。
- 减少独立渲染对象数量。
- 减少材质切换。
- 减少远距离几何体复杂度。
- 降低大型场景的渲染管理开销。

UE5 的 World Partition（世界分区）可以结合 HLOD 管理大型开放世界的远距离场景。

需要注意，合并范围过大可能导致剔除粒度变粗。例如一个大型合并模型只有一小部分可见，整个模型仍可能需要提交渲染。

## **4.3 Nanite（虚拟化几何体）**

Nanite 是 UE5 的虚拟化几何渲染技术。

传统 LOD 一般需要提前生成若干完整模型。Nanite 则将模型划分为大量 Cluster（几何簇），构建层级结构，在运行时根据屏幕空间误差、可见性等条件选择合适的几何簇进行渲染。

<img width="739" height="544" alt="image" src="https://github.com/user-attachments/assets/4e39620d-5cb2-4d50-906d-c78e9215eb26" />

Nanite 的核心优化机制包括：

1. Cluster Based Rendering（基于几何簇的渲染）。
2. Hierarchical LOD（层级几何细节选择）。
3. GPU Driven Rendering（GPU 驱动渲染）。
4. Hierarchical Culling（层级可见性剔除）。
5. Geometry Streaming（几何数据流式加载）。
6. 结合硬件和软件光栅化处理不同大小的三角形。

Nanite 可以降低高复杂度场景的几何渲染成本，并减少传统逐物体提交的开销。

Epic Developer Community+1

但 Nanite 并不是万能的：

- 不会自动降低复杂材质的计算开销。
- 不会自动解决透明粒子的 Overdraw。
- 大量重叠几何体仍然可能产生较高的渲染成本。
- WPO（World Position Offset，世界位置偏移）等动态顶点变形仍有成本。
- 不同平台、UE 版本及模型类型的支持情况存在差异。

# **五、可见性剔除优化（Visibility Culling）**

核心思想：**不需要出现在画面中的几何体，尽可能在进入昂贵的 GPU 渲染阶段之前被剔除。**

## **5.1 常用剔除方式**

<img width="749" height="547" alt="image" src="https://github.com/user-attachments/assets/aea89755-52ec-4b2f-ac7c-cb3688237e56" />

## **5.2 Hi-Z（Hierarchical Z，层级深度缓冲）**

Hi-Z 将原始深度缓冲构建成多层低分辨率深度数据，用于快速判断一个区域内的物体是否被遮挡。

<img width="737" height="302" alt="image" src="https://github.com/user-attachments/assets/d9a714ea-7e72-4e66-90c4-17d83c4169ea" />

例如：

原始 Depth Buffer 为 1920×1080，之后逐级生成：

```
Level 0：1920 × 1080
Level 1： 960 × 540
Level 2： 480 × 270
Level 3： 240 × 135
...
```

当检测一个物体是否被遮挡时：

1. 获取物体的包围盒。
2. 将包围盒投影到屏幕空间。
3. 根据投影面积选择合适的 Hi-Z 层级。
4. 比较物体最近深度与区域的保守遮挡深度。
5. 如果能够确认物体完全被遮挡，则不提交后续绘制。

深度层级采用最小值还是最大值聚合，取决于普通 Z、Reversed-Z（反向深度）以及具体用途。遮挡剔除必须进行保守判断，避免错误剔除可见物体。

UE 支持多种可见性及遮挡剔除机制，可根据目标平台选择。

### **Hi-Z 与 Early-Z 的区别**

|对比|Hi-Z 遮挡剔除|Early-Z|
|---|---|---|
|主要检测对象|物体、Cluster 或屏幕区域|片元、采样点|
|目的|尽早排除不可见几何体|避免执行无效像素着色|
|优化范围|后续多个渲染阶段|主要为像素处理阶段|
|原理|层级深度比较|提前执行深度测试|

这里的 Hi-Z 指用于场景遮挡剔除的层级深度结构。GPU 硬件内部也可以通过层级深度机制加速 Early-Z，两者并不是完全独立的技术。

# **六、Overdraw（重复绘制）优化**

Overdraw 是游戏 GPU 优化中非常重要的内容，特别是在移动端和技能特效较多的动作游戏中。

## **6.1 什么是 Overdraw？**

一个屏幕像素位置在同一个渲染阶段可能被多个物体或多个三角形反复覆盖，这就是 Overdraw。

<img width="737" height="414" alt="image" src="https://github.com/user-attachments/assets/c89c54c6-0156-4655-a999-c1e7011d59ff" />

假设一个像素位置依次被背景、角色、烟雾、火焰、技能光效覆盖。

如果这些片元都需要执行 Pixel Shader，那么屏幕虽然最终只显示一个像素，但 GPU 可能执行了多次着色计算。

粗略估算：

$$
像素着色开销\propto 渲染像素数量\times Overdraw\times 单次着色成本
$$

<img width="738" height="443" alt="image" src="https://github.com/user-attachments/assets/76db85f4-262c-4733-9d2f-22665e056828" />

## **6.2 Early-Z（提前深度测试）**

传统的 Late-Z 流程中，片元可能在执行完 Pixel Shader 之后，才因为深度测试失败而被丢弃。

Early-Z 尝试在执行 Pixel Shader 之前进行深度测试。

<img width="740" height="282" alt="image" src="https://github.com/user-attachments/assets/53218d36-6e16-48e8-88e7-edb2a7206c72" />

假设场景中有 100 万个片元，其中 80 万个片元被其他物体遮挡。

理想情况下：

|渲染方式|Pixel Shader 执行量|
|---|---|
|Late-Z|100 万|
|Early-Z|20 万|

因此对于复杂材质，Early-Z 的收益非常明显。

常见影响 Early-Z 效率的因素：

- Shader 中使用 `clip()` 或 `discard`。
- Pixel Shader 修改输出深度，例如 `SV_Depth`。
- Shader 存在某些 UAV 写入等副作用。
- 深度缓冲中尚未记录遮挡物的深度。
- 不进行深度写入的透明物体相互重叠。

注意，这些因素并不意味着 Early-Z 一定完全失效。现代 GPU 可能提前测试、延迟写入深度，或者使用其他优化策略。

## **6.3 Z-Prepass（深度预通道）**

Z-Prepass 是引擎主动增加的深度渲染阶段，而 Early-Z 是 GPU 的深度测试优化机制。

深度预通道的基本流程：

```
第一遍：Depth Prepass
    ├── 执行必要的顶点处理
    ├── 光栅化不透明几何体
    └── 写入深度缓冲，不进行完整材质着色

第二遍：Base Pass
    ├── 再次提交相关几何体
    ├── 利用已有深度数据进行深度测试
    └── 对需要显示的片元执行材质计算
```

优点是显著减少复杂材质的无效 Pixel Shader 执行，且可以为其他渲染阶段提前提供深度数据。

缺点是部分几何体需要处理两次，增加顶点计算、绘制提交和深度带宽开销。Masked 材质的深度预通道还可能需要计算透明裁剪。

因此：

- 像素瓶颈严重、场景遮挡关系复杂时，Z-Prepass 往往有较大收益。
- 几何体瓶颈严重、场景材质非常简单时，额外预通道不一定划算。
- 移动端 Tile-Based GPU 上需要结合具体硬件及渲染路径实测。

UE 中可以通过 Early Z-pass 相关项目设置进行配置。

## **6.4 透明物体优化**

常用材质类型：

|材质类型|是否通常写入深度|Overdraw 风险|
|---|---|---|
|Opaque（不透明）|是|较低|
|Masked（遮罩裁剪）|是|中等|
|Translucent（半透明）|否|高|
|Additive（加法混合）|否|高|

半透明物体通常需要根据已有背景颜色进行混合，因此不能像普通不透明物体一样，简单地依靠最近深度消除透明层之间的重复绘制。

实际项目常用优化方式：

- 能使用 Opaque 就不使用 Translucent。
- 只有完全透明和完全不透明两种状态时，考虑 Masked。
- 减少烟雾、火焰、光效的屏幕覆盖面积和叠加层数。
- 使用贴合特效轮廓的网格，减少透明空白区域。
- 远距离关闭或简化半透明特效。
- 对允许降低清晰度的特效使用低分辨率渲染。
- 避免无必要的双面材质。

一个常见误区：认为粒子贴图中完全透明的区域不会消耗 GPU。实际上，该区域仍可能执行 Pixel Shader，计算透明度后才发现没有可见贡献。

# **七、Shader（着色器）优化**

Shader 优化主要是减少单次顶点或像素着色的成本，同时提高 GPU 并行执行效率。

## **7.1 减少重复计算**

例如以下 HLSL 代码：

```
// 优化前：表达式中存在重复计算
float3 Color =
    BaseColor * saturate(dot(Normal, LightDir))
    + RimColor * saturate(dot(Normal, LightDir));

// 优化后：复用计算结果
float NdotL = saturate(dot(Normal, LightDir));

float3 Color =
    BaseColor * NdotL
    + RimColor * NdotL;
```

现代 Shader 编译器通常已经可以自动消除许多公共子表达式，因此优化前后不一定存在实际指令差异。最终应查看编译结果和 GPU 耗时。

更有价值的优化是减少不必要的复杂材质层、重复纹理访问以及昂贵算法。

## **7.2 减少复杂数学运算**

GPU 中常见运算包括：

|运算类型|示例|
|---|---|
|基础算术|Add、Multiply、MAD/FMA|
|向量运算|dot、cross|
|特殊函数|sin、cos、exp、log|
|幂运算|pow|
|向量归一化|normalize|
|纹理采样|Texture.Sample|

例如固定四次方可以写成：

```
// 原始写法
float Result = pow(x, 4.0);

// 固定整数指数的乘法形式
float x2 = x * x;
float Result = x2 * x2;
```

编译器可能自动进行这种优化。不能简单地认为某个 HLSL 函数一定比另一个函数慢，具体成本还取决于 GPU 架构、编译结果和指令吞吐量。

## **7.3 将合适的像素计算转移到顶点计算**

假设一个模型有 1,000 个参与着色的顶点，占据屏幕上的 500,000 个像素。

如果某项计算适合进行线性插值，那么将它从 Pixel Shader 移动到 Vertex Shader，理论执行次数就可能从几十万次降低到几千次。

UE 中可以使用 Customized UVs（自定义 UV）等方式将合适的计算移到顶点阶段。

但不是所有计算都可以这样做：

- 非线性运算的插值结果可能不准确。
- 高光、法线、精细光照等可能出现明显失真。
- 增加顶点到像素阶段之间的插值数据也有成本。
- 对于大量微小三角形的模型，顶点阶段未必更便宜。

## **7.4 降低 Shader 计算精度**

```
float3 WorldPos;     // 通常需要较高精度

half3 BaseColor;     // 颜色等数据可考虑较低精度
half  Roughness;     // 粗糙度
half  Metallic;      // 金属度
```

降低精度可能带来更低的寄存器占用、更高的计算吞吐量以及更少的数据传输。

特别是在部分移动 GPU 上，FP16（16 位浮点数）具有明显性能优势。

但是 `half` 是否真正使用 16 位计算，取决于 Shader 编译器、目标平台和编译设置，不能仅根据代码中的类型名称判断。

世界坐标、深度、距离以及大范围 UV 运算等精度敏感数据，不应该盲目降低精度。

## **7.5 Branch Divergence（分支发散）**

GPU 通常以一组线程为单位执行 Shader 指令。

- NVIDIA：Warp，通常包含 32 个线程。
- AMD：Wavefront，常见为 32 或 64 个线程，具体取决于架构及执行模式。

例如：

```
if (Value > 0.5)
{
    // 分支 A
    Color = CalculateA();
}
else
{
    // 分支 B
    Color = CalculateB();
}
```

<img width="739" height="450" alt="image" src="https://github.com/user-attachments/assets/3db98bae-4a14-4899-bbb6-306b7d185ad3" />

这会降低 GPU 的有效并行利用率。

但并不是所有 `if` 都很慢。如果同一个 Warp/Wave 内所有线程走相同分支，就不存在这种分支发散问题，并且动态分支还能跳过昂贵计算。

UE 材质中的 Static Switch（静态开关）可以在编译阶段生成不同 Shader 变体，避免相应的运行时分支。

代价是静态开关过多会增加 Shader Permutation（着色器排列组合）的数量，带来编译时间、内存和 PSO 管理方面的压力。

## **7.6 减少 Texture Sample（纹理采样）**

纹理采样不只是读取一个颜色值，还可能涉及：

- 纹理坐标计算。
- Mipmap 层级选择。
- Texture Cache（纹理缓存）查询。
- 显存数据读取。
- 双线性、三线性或各向异性过滤。
- 纹理格式解压。

常见优化方法是 Channel Packing（纹理通道合并）。

例如 PBR 材质中：

<img width="740" height="455" alt="image" src="https://github.com/user-attachments/assets/47649609-0644-4c92-b557-bf98daa82a99" />

```
// 优化前：三次纹理采样
float AO = AOTexture.Sample(Sampler, UV).r;
float Roughness = RoughnessTexture.Sample(Sampler, UV).r;
float Metallic = MetallicTexture.Sample(Sampler, UV).r;

// 优化后：一次纹理采样
float3 ORM = ORMTexture.Sample(Sampler, UV).rgb;

float AO        = ORM.r;
float Roughness = ORM.g;
float Metallic  = ORM.b;
```

这类数据纹理通常需要关闭 sRGB，避免颜色空间转换改变数据含义。

通道合并也要考虑不同数据所需要的纹理分辨率和压缩精度，不能为了减少采样次数而无限制合并。

## **7.7 Occupancy（GPU 占用率）**

Occupancy 通常表示 GPU 计算单元中，实际驻留的 Warp/Wave 数量与最大可驻留数量的比例。

GPU 为了隐藏纹理读取等操作产生的延迟，会在多个 Warp/Wave 之间调度执行。

影响 Occupancy 的常见因素：

|因素|影响|
|---|---|
|Register Pressure（寄存器压力）|单个线程占用寄存器过多，减少可驻留线程组|
|Shared Memory（共享内存）|每个工作组占用过多共享内存|
|Thread Group Size（线程组大小）|工作组大小不合理，造成资源浪费|
|Register Spilling（寄存器溢出）|部分数据溢出到更慢的存储层级|
|长生命周期变量|增加同时需要保留的寄存器数量|

例如某个 Shader 使用了大量中间变量，导致一个计算单元只能同时驻留少量 Warp。

当其中一个 Warp 等待纹理数据时，如果没有足够的其他 Warp 可以执行，就可能产生 GPU 空闲。

但 Occupancy 并不是越高越好。为了提高 Occupancy 而减少寄存器，可能反而产生更多内存访问和计算指令。

最终应以实际 GPU 耗时为判断依据。

# **八、Draw Call 与批处理优化**

## **8.1 Draw Call 是什么？**

Draw Call 是 CPU 通过图形 API 向 GPU 提交的一次绘制命令。

例如：

```
// 伪代码：分别绘制三个模型

SetMaterial(MaterialA);
DrawIndexed(MeshA);

SetMaterial(MaterialB);
DrawIndexed(MeshB);

SetMaterial(MaterialC);
DrawIndexed(MeshC);
```

每次绘制可能涉及：

- PSO（Pipeline State Object，管线状态对象）。
- Vertex Buffer（顶点缓冲区）。
- Index Buffer（索引缓冲区）。
- Shader 参数。
- 纹理和资源绑定。
- GPU 绘制命令。

需要注意，一个模型不一定只产生一次 Draw Call。

例如一个角色拥有身体、头发、衣服、武器等多个材质 Section，并参与深度预通道、阴影、Base Pass、速度缓冲等多个渲染阶段，最终绘制次数可能远大于模型数量。

## **8.2 常用批处理方式**

|技术|中文解释|适用场景|
|---|---|---|
|Mesh Merge|网格合并|静态建筑、场景物件|
|Material Atlas|材质图集|共用材质的场景物件|
|GPU Instancing|GPU 实例化|树木、石头、草丛|
|Indirect Draw|间接绘制|GPU Driven 渲染|
|HLOD|层级代理模型|开放世界远景|
|Dynamic Instancing|动态实例合批|兼容的网格绘制命令|

## **8.3 GPU Instancing（GPU 实例化）**

<img width="738" height="643" alt="image" src="https://github.com/user-attachments/assets/ba93867a-0258-4f1f-91b2-36a8d44be433" />

例如场景中有 1,000 棵相同的树。

普通绘制：

```
// 伪代码：逐个提交绘制
for (int i = 0; i < 1000; ++i)
{
    SetTransform(TreeTransforms[i]);
    DrawIndexed(TreeMesh);
}
```

实例化绘制：

```
// 伪代码：提交实例数据
SetInstanceBuffer(TreeTransforms);

// 一次提交多个实例
DrawIndexedInstanced(TreeMesh, 1000);
```

UE 常用组件：

```
UInstancedStaticMeshComponent
// ISM：实例化静态网格组件

UHierarchicalInstancedStaticMeshComponent
// HISM：层级实例化静态网格组件
```

HISM 可以利用层级结构管理实例的可见性等信息，适用于大量相对静态的实例。

**GPU Instancing 不会直接将 1,000 棵树的顶点计算量变成一棵树。** 如果所有实例都可见，GPU 仍然需要处理这些实例的几何体和像素。

它的主要收益是减少 CPU 提交、资源绑定和绘制管理成本，以及提高部分 GPU 执行效率。

# **九、纹理与显存优化**

## **9.1 Mipmap（多级渐远纹理）**

Mipmap 为一张纹理提前生成多个不同分辨率的版本。

当物体距离摄像机较远、屏幕覆盖面积较小时，GPU 可以采样低分辨率 Mipmap。

优点：

- 减少远距离纹理闪烁和走样。
- 提高 Texture Cache 命中率。
- 降低纹理读取带宽。
- 避免高分辨率纹理的过度采样。

缺点是需要额外存储空间。

对于完整的二维 Mipmap 链：

$$
1+\frac14+\frac1{16}+\frac1{64}+\cdots \approx\frac43
$$

因此完整 Mipmap 链大约比原始纹理增加 33.3% 的存储空间（不考虑压缩块对齐等额外开销）。

## **9.2 Texture Streaming（纹理流式加载）**

Mipmap 负责提供不同分辨率的纹理，而 Texture Streaming 负责决定哪些 Mipmap 需要驻留在内存中。

```
玩家靠近角色
    → 申请加载高分辨率 Mip

玩家远离角色
    → 保留低分辨率 Mip
    → 释放不再需要的高分辨率 Mip
```

这可以有效控制大型开放世界的纹理显存占用。

UE 常用调试命令：

```
stat streaming          // 查看纹理流送统计

r.Streaming.PoolSize    // 查看或设置纹理流送池大小（MB）

r.Streaming.MipBias     // 调整纹理 Mip 偏移
```

纹理流送池过小可能导致纹理模糊、Mip 频繁切换；过大则可能挤占其他 GPU 资源的内存预算。

## **9.3 Texture Compression（纹理压缩）**

常见 GPU 纹理压缩格式：

|格式|常见用途|每像素位数|
|---|---|---|
|RGBA8|未压缩颜色纹理|32 bit|
|BC1 / DXT1|不透明颜色纹理|4 bit|
|BC3 / DXT5|带 Alpha 的纹理|8 bit|
|BC5|双通道数据、法线纹理|8 bit|
|BC7|高质量颜色纹理|8 bit|
|ETC2|移动端纹理|4 或 8 bit|
|ASTC|移动端等平台，灵活压缩|取决于块大小|

以 2048×2048 的纹理为例，不包含 Mipmap：

<img width="737" height="339" alt="image" src="https://github.com/user-attachments/assets/42ef8715-d3a8-482a-baaa-9fcbd7c103cf" />

GPU 纹理压缩能够减少显存占用、纹理读取带宽，并提高缓存利用率。

注意，PNG、JPEG 属于常见图片文件压缩格式，不等于 GPU 运行时可以直接采样的块压缩纹理格式。

# **十、GPU 显存带宽优化**

GPU 性能不仅取决于计算能力，还取决于数据读取和写入速度。

很多场景并不是 GPU 算不过来，而是 GPU 在等待数据。

## **10.1 显存带宽消耗来源**

```
GPU 显存访问
    ├── Vertex Buffer        顶点数据
    ├── Index Buffer         索引数据
    ├── Texture              纹理数据
    ├── Depth Buffer         深度缓冲
    ├── GBuffer              几何信息缓冲
    ├── Render Target        渲染目标
    ├── Shadow Map           阴影贴图
    └── Compute Buffer       计算缓冲
```

尤其在延迟渲染中，需要先将材质属性写入多个 GBuffer，再在光照阶段读取这些数据。

## **10.2 GBuffer 的带宽开销**

假设使用以下简化 GBuffer 配置：

|缓冲区|格式|每像素大小|
|---|---|---|
|Base Color|RGBA8|4 Byte|
|Normal|RGBA16F|8 Byte|
|Material Data|RGBA8|4 Byte|
|Velocity|RG16F|4 Byte|
|Depth|D32|4 Byte|
|合计||24 Byte|

以上仅用于举例，并非 UE 固定的 GBuffer 格式。

在 4K 分辨率下：

$$
3840\times2160\times24
$$

单次完整写入约为 199 MB 数据。

60 FPS 下，每秒仅完整写入一次这些缓冲，就对应约 11.94 GB 的逻辑数据量。后续还可能存在读取、混合、中间缓冲写入等操作。

实际外部显存带宽会受到 GPU 缓存、硬件压缩、Tile Memory 等机制影响。

## **10.3 常用带宽优化方式**

|优化方式|原理|
|---|---|
|减少 GBuffer 数量|减少渲染目标读写|
|降低 RT 格式精度|减少单像素数据量|
|降低 RT 分辨率|减少总像素数量|
|合并渲染 Pass|减少中间结果读写|
|纹理压缩|减少纹理读取数据量|
|提高缓存命中率|减少外部显存访问|
|减少透明混合|减少颜色缓冲重复读写|
|Render Target 复用|降低资源分配和峰值显存占用|

例如，对于只需要保存单通道遮罩数据的 Render Target，使用 R8 可能就足够了，不需要使用 RGBA16F。

# **十一、前向渲染与延迟渲染优化**

## **11.1 Forward Rendering（前向渲染）**

<img width="741" height="246" alt="image" src="https://github.com/user-attachments/assets/10dba807-79e1-4119-be24-62d8f5264ffe" />

前向渲染在绘制物体时直接计算材质和光照。

优点是渲染目标较少、带宽开销相对较低，适合部分移动端、VR 和光源数量较少的场景。

缺点是传统前向渲染中，复杂的多光源场景容易产生较多重复光照计算。

## **11.2 Deferred Rendering（延迟渲染）**

<img width="744" height="338" alt="image" src="https://github.com/user-attachments/assets/dab7f50b-46cd-473e-9938-20e721addd52" />

延迟渲染将材质计算与光照计算分离。

优点是处理大量动态光源时更加灵活，可以结合光源体积、Tile、Cluster 等方式限制光照计算范围。

缺点是 GBuffer 占用较高的显存和带宽，透明物体通常还需要额外的前向渲染路径。

## **11.3 两者性能对比**

|对比项|前向渲染|延迟渲染|
|---|---|---|
|显存带宽|通常较低|通常较高|
|大量动态光源|传统方案成本较高|通常更有优势|
|透明物体|自然支持|通常使用额外前向路径|
|MSAA|比较容易支持|实现成本较高|
|材质自由度|相对灵活|受 GBuffer 表达限制|
|典型应用|VR、部分移动端|PC、主机、大型场景|

现代 Forward+、Clustered Forward 和移动端 Tile-Based Deferred 技术改善了传统前向、延迟渲染的部分缺点，因此不能仅凭渲染路径名称判断性能。

# **十二、光照优化（Lighting Optimization）**

## **12.1 Baked Lighting（烘焙光照）**

将不会发生变化的光照结果提前计算，存入 Lightmap（光照贴图）或其他预计算数据。

运行时通过采样这些数据获得光照贡献，减少实时光照、阴影及间接光照计算。

适用于静态建筑、室内场景、固定光源等。

优点是运行时计算成本低；缺点是增加光照贴图占用、烘焙时间，并且难以适应完全动态的环境。

## **12.2 减少动态光源覆盖范围**

动态点光源、聚光灯的影响范围越大，可能参与光照计算的像素越多。

UE 中需要重点控制：

```
Attenuation Radius  // 光源衰减半径
Cast Shadows        // 是否投射阴影
Max Draw Distance   // 最大绘制距离
```

特别是角色释放技能时，不能让每个粒子都产生一个大范围动态阴影光源。

可以根据特效的重要程度，将部分动态光照替换为：

- Emissive（自发光材质）。
- 美术制作的假光照。
- 局部无阴影光源。
- 屏幕空间闪光效果。

注意，自发光材质并不一定会照亮周围物体，具体取决于是否使用 Lumen 等支持相应间接光照的方案。

## **12.3 Tiled Lighting（分块光照）**

传统光照计算可能需要考虑大量光源。

Tiled Lighting 将屏幕划分为若干 Tile（屏幕块），提前计算每个 Tile 可能受到哪些光源影响。

<img width="738" height="500" alt="image" src="https://github.com/user-attachments/assets/cb976bc6-9070-4dbc-9ac4-c71329ddc993" />

例如屏幕中有 100 个光源，而一个 Tile 只受到其中 3 个光源影响，就没有必要让该 Tile 中的每个像素都遍历全部 100 个光源。

## **12.4 Clustered Lighting（聚簇光照）**

Clustered Lighting 在屏幕 XY 分块的基础上，进一步沿深度 Z 方向划分空间。

<img width="668" height="443" alt="image" src="https://github.com/user-attachments/assets/8eb5405a-7864-44a1-b8ad-0064e652cd12" />

相比二维 Tiled Lighting，Clustered Lighting 可以更准确地排除虽然投影在同一区域、但深度相距很远的光源。

核心思想都是建立局部光源列表，减少不必要的光照计算。

## **12.5 Lumen 优化**

Lumen（UE5 动态全局光照与反射系统）主要成本来自场景表示、间接光照采样、光线追踪、反射及相关缓存更新。

常见优化方向：

- 降低全局光照和反射质量档位。
- 降低 Screen Probe Gather 的计算成本。
- 限制远距离场景的光照更新范围。
- 减少复杂且大量重叠的几何体实例。
- 根据平台选择 Software Ray Tracing 或 Hardware Ray Tracing。
- 对性能较低的平台使用更简单的光照方案。

Lumen 通常需要结合较低的内部渲染分辨率和 TSR 等技术才能达到合理的性能预算。

# **十三、阴影优化（Shadow Optimization）**

阴影通常是大型场景中非常昂贵的 GPU 模块，因为投射阴影的几何体可能需要从光源视角再次进行渲染。

## **13.1 Shadow Map 的性能消耗**

```
Shadow Depth Pass
    ├── 从光源视角绘制几何体
    └── 生成 Shadow Map

Lighting Pass / Shadow Projection
    ├── 将当前着色点转换到光源空间
    ├── 采样 Shadow Map
    ├── 比较深度
    └── 执行阴影过滤
```

阴影包含两类主要成本：

|成本|来源|
|---|---|
|Shadow Depth|生成阴影贴图时的几何体绘制|
|Shadow Projection|光照阶段的阴影采样与过滤|

因此阴影优化不能只关注 Shadow Map 分辨率。

## **13.2 CSM（Cascaded Shadow Maps，级联阴影贴图）**

CSM 将摄像机视锥划分成多个距离区间，近距离使用高精度阴影，远距离使用相对低精度阴影。

<img width="732" height="414" alt="image" src="https://github.com/user-attachments/assets/f34501d4-a76a-422d-84b4-6e4bf1dd144d" />

主要优化手段：

- 减少 Cascade 数量。
- 缩短动态阴影距离。
- 合理设置级联划分比例。
- 远距离物体使用简化的阴影模型。
- 关闭小型物件的阴影。
- 降低阴影贴图分辨率。

级联越多，潜在的几何体重复绘制成本就越高。

## **13.3 VSM（Virtual Shadow Maps，虚拟阴影贴图）**

这里的 VSM 指 UE5 的 Virtual Shadow Maps，而不是 Variance Shadow Maps（方差阴影贴图）。

VSM 将大规模虚拟阴影贴图划分成大量 Page（页面），根据可见区域按需分配实际物理页面，并尝试复用之前帧中仍然有效的页面。

<img width="739" height="365" alt="image" src="https://github.com/user-attachments/assets/faa0a586-0d1a-4be8-9267-ccb0d04653ab" />

VSM 优化的关键之一是 Cache（缓存）。

如果静态建筑和光源没有发生变化，之前计算好的阴影页面可以在后续帧复用。

但是以下情况可能导致缓存失效：

- 光源位置或方向变化。
- 投射阴影的物体移动。
- 骨骼动画改变模型形状。
- WPO 实现的树叶摆动、草丛摆动。
- 某些几何细节变化。

因此 VSM 性能异常时，应重点检查页面更新量和缓存失效情况。远距离关闭不重要的 WPO，也是常见优化手段。

## **13.4 PCF 和 PCSS 的优化**

|技术|原理|性能优化方向|
|---|---|---|
|PCF（百分比渐近过滤）|多次深度比较后平均结果|减少采样次数、优化采样核|
|PCSS（百分比渐近软阴影）|搜索遮挡物并计算半影大小|减少遮挡搜索和过滤采样|
|Shadow Cache|复用未变化的阴影|减少缓存失效|
|Blob Shadow（圆片阴影）|用简化贴片模拟阴影|替代低重要度实时阴影|
|Contact Shadow（接触阴影）|补充局部接触区域阴影|限制检测距离和计算范围|

实际动作游戏中，主角、Boss 使用高质量动态阴影，而远处小怪、NPC 和装饰物使用低质量阴影，是非常常见的分级策略。

# **十四、技能特效与 Niagara 优化**

对于鸣潮类动作游戏，大量技能特效叠加时，GPU 容易出现瞬时性能峰值。

特效系统通常包含：

```
Niagara
    ├── Particle Simulation    粒子模拟
    ├── Sprite Renderer        精灵渲染
    ├── Mesh Renderer          网格渲染
    ├── Ribbon Renderer        丝带渲染
    ├── Translucency           半透明渲染
    ├── Distortion             扭曲效果
    └── Light Renderer         粒子光源
```

## **14.1 CPU Particle 与 GPU Particle**

|对比|CPU 粒子|GPU 粒子|
|---|---|---|
|粒子模拟位置|CPU|GPU Compute|
|大量粒子模拟|CPU 压力较大|通常更适合|
|CPU 游戏逻辑交互|较方便|通常需要额外机制|
|数据回读|方便|可能产生同步延迟|
|粒子渲染|GPU|GPU|

GPU 粒子主要优化的是**粒子模拟阶段**，并不能自动解决粒子渲染阶段的 Overdraw。

例如 10 万个 GPU 粒子模拟得很快，但如果大量粒子覆盖屏幕，仍然可能产生严重的像素着色瓶颈。

## **14.2 粒子系统优化手段**

|优化方式|主要收益|
|---|---|
|限制粒子数量|减少模拟与渲染开销|
|减少 Emitter 数量|减少系统及调度开销|
|减少透明覆盖面积|降低 Overdraw|
|简化粒子材质|降低 Pixel Shader 成本|
|减少 Ribbon 分段|降低几何体开销|
|降低碰撞检测复杂度|减少粒子模拟开销|
|使用合适的 Fixed Bounds|降低包围盒更新开销|
|Distance Culling|剔除远距离特效|
|Niagara Pooling|减少组件反复创建和销毁|
|Effect Type Scalability|统一管理特效质量及预算|

Fixed Bounds（固定包围盒）设置过小会导致粒子错误消失，设置过大又会降低可见性剔除效果。

Niagara 对象池主要降低 CPU 对象生命周期管理成本，不会直接降低正在显示的粒子数量。

## **14.3 战斗特效优先级管理**

大型动作游戏通常需要统一的特效预算，而不是每个技能独立决定自己的粒子数量。

例如：

|特效类型|优先级|性能不足时的策略|
|---|---|---|
|主角技能|最高|尽量保留核心表现|
|Boss 攻击预警|最高|保留必要战斗信息|
|队友技能|高|减少装饰粒子|
|普通敌人技能|中|简化材质和粒子数量|
|环境特效|低|降低更新频率或剔除|
|远距离装饰特效|最低|直接停止渲染|

例如四人联机同时释放技能时，可以将队友技能中的烟雾、碎片、装饰光效降级，但保留攻击范围和危险提示。

UE Niagara 的 Effect Type 可以统一配置系统实例数量、距离剔除、重要性和预算控制等策略。

# **十五、分辨率优化**

分辨率对 GPU 像素处理成本的影响非常大。

## **15.1 Screen Percentage（屏幕百分比）**

例如游戏输出分辨率为 1920×1080。

当内部渲染比例设置为 70% 时：

```
输出分辨率：1920 × 1080

内部渲染：1344 × 756

最后通过升采样输出到 1920 × 1080
```

像素数量不是减少到 70%，而是：

$$
70\%\times70\%=49\%
$$

<img width="739" height="733" alt="image" src="https://github.com/user-attachments/assets/d380da82-4a71-406c-89f1-ca7377325e6b" />

## **15.2 Dynamic Resolution（动态分辨率）**

根据 GPU 当前耗时动态调整内部渲染分辨率。

```
// 伪代码：动态分辨率基本思想

if (GPUFrameTime > TargetFrameTime)
{
    // GPU 超出性能预算，降低渲染分辨率
    ScreenPercentage -= Step;
}
else if (GPUFrameTime < TargetFrameTime - Margin)
{
    // GPU 存在性能余量，提高分辨率
    ScreenPercentage += Step;
}

ScreenPercentage = Clamp(
    ScreenPercentage,
    MinPercentage,
    MaxPercentage
);
```

实际系统还需要进行时间平滑、趋势判断、迟滞控制，避免画质频繁波动。

## **15.3 常用超分辨率技术**

|技术|中文解释|主要原理|
|---|---|---|
|TAAU|时序抗锯齿升采样|利用当前帧和历史帧重建|
|TSR|时序超分辨率|UE 自带的时序重建技术|
|DLSS|深度学习超采样|利用神经网络等技术重建高分辨率图像|
|FSR|超分辨率技术|根据版本使用空间或时序重建等方案|
|XeSS|超级采样|利用时序信息及机器学习重建|

时序超分辨率通常使用当前低分辨率画面、历史帧、Motion Vector（运动向量）、深度等数据重建高分辨率图像。

Epic Developer Community

注意区分超分辨率和 Frame Generation（帧生成）：

- 超分辨率减少真实渲染帧的内部像素计算量。
- 帧生成在真实帧之间生成额外显示帧。
- 帧生成提高显示帧率，但不会等比例提升游戏逻辑更新频率，也不一定降低真实帧的 GPU 耗时。

# **十六、后处理优化（Post Processing）**

后处理通常需要对屏幕纹理执行一次或多次采样与写入，因此很容易成为像素或带宽瓶颈。

|后处理效果|主要开销|常用优化方法|
|---|---|---|
|Bloom（泛光）|多级模糊、采样|降低分辨率、减少模糊层级|
|SSAO（屏幕空间环境遮蔽）|深度及法线采样|减少采样、降低分辨率|
|SSR（屏幕空间反射）|屏幕空间光线步进|减少步进次数、限制范围|
|DOF（景深）|大范围模糊|降低质量、限制模糊半径|
|Motion Blur（运动模糊）|速度缓冲采样|减少采样次数|
|Volumetric Fog（体积雾）|体积网格计算|降低体积网格分辨率|
|Outline（描边）|深度、法线、模板采样|减少采样方向及描边范围|
|Tone Mapping（色调映射）|全屏颜色转换|与其他兼容效果合并|

## **16.1 Half Resolution（半分辨率渲染）**

例如 Bloom 不需要保留与原图一样精细的像素细节，可以先降低分辨率，再执行模糊计算。

<img width="742" height="334" alt="image" src="https://github.com/user-attachments/assets/b0c80f10-87d2-4c26-a2f6-a74e0737dfc8" />

## **16.2 Separable Filter（可分离滤波）**

例如高斯模糊使用 9×9 的采样核。

直接二维模糊需要每个输出像素进行：

$$
9\times9=81次采样
$$

利用高斯滤波的可分离性质，可以拆成水平模糊和垂直模糊两个阶段：

$$
9+9=18次采样
$$

<img width="744" height="452" alt="image" src="https://github.com/user-attachments/assets/de0d4478-285a-4082-b012-bd4951359730" />

虽然采样次数大幅下降，但可分离滤波还需要中间缓冲以及额外 Pass，应综合考虑带宽与计算开销。

# **十七、GPU 调度与并行优化**

## **17.1 GPU Driven Rendering（GPU 驱动渲染）**

传统渲染方式：

```
CPU
    ├── 遍历场景物体
    ├── 可见性剔除
    ├── 选择 LOD
    ├── 生成绘制命令
    └── 提交给 GPU
```

GPU Driven Rendering 将部分工作转移到 GPU：

```
CPU
    └── 提交场景和实例数据

GPU Compute Shader
    ├── 并行可见性剔除
    ├── 选择 LOD
    ├── 生成可见实例列表
    └── 生成 Indirect Draw 参数

GPU Graphics
    └── 执行间接绘制
```

主要技术包括：

- GPU Scene（GPU 场景数据）。
- GPU Culling（GPU 可见性剔除）。
- Indirect Draw（间接绘制）。
- Compute Shader（计算着色器）。

核心目的是减少 CPU 逐个管理大量渲染对象的成本，并利用 GPU 并行处理场景数据。

## **17.2 Async Compute（异步计算）**

普通情况下，某些 Graphics Pass 和 Compute Pass 可能串行执行。

<img width="740" height="584" alt="image" src="https://github.com/user-attachments/assets/701e9f5d-33cd-4fca-abe5-d240e5992714" />

适合异步计算的任务可能包括：

- GPU 粒子模拟。
- 部分 SSAO 计算。
- 部分光照数据处理。
- GPU 可见性检测。
- 某些独立的 Compute Shader Pass。

但 Async Compute 并不一定更快。

如果 Graphics 和 Compute 同时占用大量 ALU、寄存器或显存带宽，反而可能因为资源竞争降低性能。

## **17.3 Resource Barrier（资源屏障）**

假设 Pass A 向纹理写入数据，Pass B 读取该纹理。

```
Pass A
    写入 Texture

Resource Barrier
    保证必要的执行顺序和内存可见性
    完成必要的资源状态转换

Pass B
    读取 Texture
```

资源屏障用于确保 GPU 操作的正确性。

但是过多、范围过大的屏障可能导致 GPU Pipeline Stall（管线停顿）。

优化的方向不是删除必要屏障，而是：

- 减少不必要的 Pass 依赖。
- 避免反复切换资源状态。
- 合理安排 Pass 执行顺序。
- 尽量让没有依赖的任务并行执行。

## **17.4 RDG（Render Dependency Graph，渲染依赖图）**

UE5 使用 RDG 管理渲染 Pass 和资源之间的依赖关系。

<img width="733" height="445" alt="image" src="https://github.com/user-attachments/assets/ae3c53c8-298f-44c7-8275-46ff66eb0b3b" />

RDG 的主要作用：

- 自动分析渲染资源依赖。
- 管理临时渲染资源的生命周期。
- 进行资源屏障管理。
- 剔除不必要的渲染 Pass。
- 支持 Transient Resource Aliasing（临时资源内存复用）。
- 支持 Async Compute 调度。

例如两个 Render Target 的生命周期没有重叠，那么在满足资源条件时，它们可能复用同一块底层显存。

RDG 是 UE 渲染开发和引擎源码优化中比较重要的知识点。

# **十八、移动端 GPU 专项优化**

移动端 GPU 与 PC GPU 的优化重点存在明显差异。

## **18.1 Immediate Mode 与 Tile-Based Rendering**

<img width="738" height="391" alt="image" src="https://github.com/user-attachments/assets/1ec20751-0b7d-4cf1-81a2-feece6bf9d49" />

很多移动 GPU 使用 Tile-Based Rendering 或其变体。

其核心优势是尽可能利用速度较快、功耗较低的片上 Tile Memory（分块内存），减少外部内存访问。

不同 GPU 厂商的具体实现存在差异，现代桌面 GPU 也可能使用分块和缓存优化，因此不能将两种架构绝对化。

## **18.2 移动端常见优化重点**

|优化方向|原因|
|---|---|
|减少外部内存带宽|移动设备带宽和功耗受限|
|减少 RT Load/Store|避免不必要的 Tile 数据外部读写|
|合理合并 Render Pass|尽量保留片上数据|
|使用合适的低精度 Shader|部分 GPU 支持高效 FP16|
|控制透明特效|减少重复着色和混合|
|使用 ASTC / ETC2|降低纹理占用和读取带宽|
|减少实时阴影|降低重复几何体绘制|
|降低后处理分辨率|减少全屏纹理读写|
|控制渲染分辨率|降低像素处理压力|
|设备质量分级|适配不同 GPU 性能|

UE 为移动设备提供了专门的渲染路径以及 Device Profile（设备配置）等机制。

移动端还需要重点关注 Thermal Throttling（温控降频）。

例如刚进入游戏时能够稳定达到 60 FPS，但是持续战斗 20 分钟后，GPU 因温度和功耗限制降低工作频率，帧率下降到 40 FPS。

因此移动游戏不能只测试瞬时帧率，还需要测试持续运行性能、功耗、温度和帧时间波动。

# **十九、UE5 大型动作游戏 GPU 优化实战**

假设正在开发一款类鸣潮的开放世界动作游戏，目标是稳定 60 FPS。

当前 GPU 耗时为 27 ms，需要将其降低至 16.67 ms 以下。

## **19.1 GPU Pass 性能分析**

以下为假设的优化案例，并非《鸣潮》的真实项目数据。

<img width="740" height="727" alt="image" src="https://github.com/user-attachments/assets/fba87596-3331-4c6e-8d11-a573f15933d7" />

## **19.2 针对各模块进行优化**

|GPU Pass|优化方案|
|---|---|
|Shadow Depths|降低阴影距离、减少投射物、提高 VSM 缓存利用率|
|Base Pass|简化材质、减少采样、优化几何 LOD 和 Overdraw|
|Lumen / Lighting|降低 GI 质量、减少动态光源范围|
|Translucency|降低粒子数量、覆盖面积和透明材质复杂度|
|Post Processing|半分辨率渲染、减少不必要的 Pass|
|其他|减少资源屏障、优化资源访问和调度|

## **19.3 建立完整 GPU 性能预算**

以 60 FPS 为目标，可以制定如下示例预算：

<img width="739" height="354" alt="image" src="https://github.com/user-attachments/assets/0fce765c-2824-400f-bfd9-8711b6c10b75" />

性能预算需要根据目标设备、画面风格、游戏玩法和实际瓶颈进行调整。

特别是开放世界动作游戏，需要同时考虑：

- 城镇大量 NPC。
- 开放世界植被密集区域。
- Boss 战斗。
- 多人同时释放技能。
- 快速移动导致的资源流送。
- 昼夜变化产生的阴影更新。
- 移动端持续运行后的温控降频。

不能只在空旷场景中保证 60 FPS。

# **二十、UE 常用 GPU 优化调试命令**

|命令|作用|
|---|---|
|`stat unit`|查看 CPU、GPU、RHI 等耗时|
|`stat unitgraph`|查看帧耗时曲线|
|`stat gpu`|查看 GPU Pass 耗时|
|`ProfileGPU`|捕获 GPU 性能分析信息|
|`stat RHI`|查看渲染相关统计|
|`stat scenerendering`|查看场景渲染统计|
|`stat streaming`|查看纹理流送统计|
|`stat Niagara`|查看 Niagara 性能统计|
|`r.ScreenPercentage 70`|将内部渲染比例设置为 70%|
|`r.ShadowQuality 0`|用于测试关闭常规阴影后的性能变化|
|`r.BloomQuality 0`|关闭 Bloom 进行对比测试|
|`r.MotionBlurQuality 0`|关闭运动模糊|
|`r.SSR.Quality 0`|关闭传统 SSR|
|`r.AmbientOcclusionLevels 0`|用于测试相关 SSAO 路径|
|`r.Nanite 0`|禁用 Nanite 进行对比测试|
|`r.VSync 0`|关闭垂直同步|
|`t.MaxFPS 0`|解除该变量设置的帧率限制|
|`sg.ShadowQuality`|阴影质量档位|
|`sg.EffectsQuality`|特效质量档位|
|`sg.PostProcessQuality`|后处理质量档位|
|`sg.GlobalIlluminationQuality`|全局光照质量档位|
|`sg.ReflectionQuality`|反射质量档位|

这些命令主要用于分析和画质分级，不应直接将所有效果关闭作为最终优化方案。

具体命令、统计结果和效果受 UE5 版本、渲染路径、平台以及打包配置影响。例如关闭传统 SSR 不代表关闭了 Lumen Reflection。这里以通用 UE5 渲染架构为主，没有针对某个具体项目版本进行实机验证。

# **二十一、GPU 优化高频面试题及答案**

## **1. GPU 性能优化主要有哪些方向？**

主要包括：

几何体优化、可见性剔除、Overdraw 优化、Shader 优化、光照阴影优化、纹理压缩、显存带宽优化、分辨率优化、后处理优化以及 GPU 调度优化。

首先需要通过 Profiler 确定瓶颈，再选择对应的优化方式。

## **2. 如何判断当前游戏是 CPU 瓶颈还是 GPU 瓶颈？**

使用 UE 的 `stat unit`、Unreal Insights 等工具查看 Game Thread、Render Thread、RHI Thread 和 GPU 耗时。

如果 GPU 处于帧时间关键路径，并且 GPU 耗时明显大于 CPU 有效工作耗时，则通常是 GPU 瓶颈。

还可以通过降低内部渲染分辨率辅助判断是否存在像素处理瓶颈。

## **3. Draw Call 过多是 CPU 瓶颈还是 GPU 瓶颈？**

通常首先是 CPU 瓶颈。

CPU 需要生成绘制命令、绑定资源和设置渲染状态。但大量细碎 Draw Call 也可能降低 GPU 批量执行效率和资源利用率。

## **4. GPU Instancing 为什么能够提升性能？**

通过复用相同的网格、材质和渲染状态，使用实例数据区分不同对象。

它能够减少绘制提交次数和资源绑定次数，但不会自动减少所有实例的顶点数量和像素数量。

## **5. LOD 为什么能够提高性能？**

LOD 根据物体的屏幕占比选择合适的几何体复杂度，减少顶点处理、图元装配、光栅化和部分阴影开销。

但如果屏幕覆盖面积没有减少，就不一定能显著降低像素着色开销。

## **6. LOD、HLOD 和 Nanite 有什么区别？**

|技术|优化粒度|
|---|---|
|LOD|单个模型的多个细节版本|
|HLOD|多个物体组成的代理模型|
|Nanite|模型内部的层级几何簇|

三者都可以降低场景几何渲染成本，但处理粒度和运行机制不同。

## **7. Early-Z 和 Z-Prepass 有什么区别？**

Early-Z 是 GPU 提前进行深度测试的优化机制。

Z-Prepass 是引擎主动增加的深度渲染阶段，为后续绘制提前建立深度数据。

Z-Prepass 可以提高后续 Early-Z 的剔除效率，但会增加额外几何体处理成本。

## **8. Early-Z 剔除的是像素还是片元？**

更准确地说，是对光栅化产生的片元及其覆盖采样进行深度测试，提前排除不需要进行着色的工作。

像素是最终图像中的位置，片元是几何体经过光栅化后生成的候选渲染数据。

## **9. 为什么透明物体的 Overdraw 比较严重？**

因为透明物体通常不写入深度，需要与之前的背景颜色进行混合。

多个透明层相互重叠时，即使位于相同屏幕位置，也可能需要分别执行 Pixel Shader 和颜色混合。

## **10. Masked 材质一定比 Translucent 材质快吗？**

不一定。

Masked 可以写入深度，并通过深度测试减少后续重复着色，但是透明度裁剪、密集植被和微小三角形仍可能造成较大的 GPU 开销。

实际需要根据覆盖面积、材质复杂度和目标硬件进行测试。

## **11. Mipmap 为什么可以降低 GPU 开销？**

远距离物体使用较低分辨率纹理，有利于提高纹理缓存命中率，并减少纹理访问带宽。

同时还可以降低纹理闪烁和走样。

## **12. Texture Streaming 和 Mipmap 有什么区别？**

Mipmap 提供纹理的多个分辨率版本。

Texture Streaming 根据摄像机、纹理使用需求和内存预算，决定哪些 Mipmap 需要驻留在内存中。

## **13. Shader 中使用 if 一定会降低性能吗？**

不一定。

如果同一个 Warp/Wave 中的线程选择相同分支，就不会产生这种分支发散开销。

如果不同线程分别选择不同分支，可能导致多条分支路径分别执行，从而降低并行效率。

## **14. 为什么延迟渲染的显存带宽开销较高？**

因为延迟渲染需要先将材质属性写入多个 GBuffer，再在光照阶段读取这些缓冲区。

相比直接计算光照并输出颜色的传统前向渲染，通常会产生更多中间数据读写。

## **15. 为什么降低分辨率可以大幅提升 GPU 性能？**

因为大量 Pixel Shader、屏幕空间光照和后处理的执行量与渲染像素数量有关。

当宽高分别降低到原来的 50% 时，内部像素数量仅为原来的 25%。

但几何体处理等不直接依赖屏幕像素数量的工作不会同比例减少。

## **16. GPU 粒子是否一定比 CPU 粒子快？**

不一定。

GPU 粒子适合大规模并行模拟，但少量粒子可能无法充分利用 GPU 并行能力，并且 GPU 粒子存在调度和资源管理成本。

此外，GPU 粒子也不能自动解决透明渲染和 Overdraw 问题。

## **17. Shadow Map 如何优化？**

主要从减少阴影生成成本和减少阴影采样成本两个方向优化。

例如减少阴影投射物、缩短阴影距离、减少 CSM 级联数量、优化阴影缓存、降低阴影分辨率、减少过滤采样次数。

## **18. 为什么大量草丛容易造成 GPU 性能问题？**

因为草丛通常同时存在以下问题：

- 大量几何体实例。
- Masked 和双面材质。
- 大量几何体重叠。
- 微小三角形造成 Quad Overdraw。
- WPO 风吹动画。
- 动态阴影及阴影缓存失效。

常用方案是实例化、植被 LOD、距离剔除、简化材质、远距离关闭 WPO 和实时阴影。

## **19. Async Compute 为什么不一定能提高性能？**

因为 Graphics Shader 和 Compute Shader 可能共享 GPU 计算单元、寄存器、缓存及显存带宽。

如果两者同时执行时产生严重资源竞争，性能反而可能下降。

## **20. 如何判断 GPU 是 ALU 瓶颈还是 Bandwidth 瓶颈？**

可以使用 Nsight Graphics、Radeon GPU Profiler 等硬件性能分析工具查看算术单元利用率、显存吞吐量、缓存命中率及等待原因。

也可以通过控制变量辅助判断：

- 简化 Shader 运算后耗时明显下降，可能偏向 ALU 瓶颈。
- 降低 RT 精度、纹理读取量后耗时明显下降，可能偏向带宽瓶颈。
- 两者也可能同时存在，不能只根据单个硬件指标判断。

## **21. 为什么 GPU 利用率 100% 不代表 GPU 优化得很好？**

GPU 利用率较高只能说明 GPU 处于较忙的状态。

它可能正在执行大量有效计算，也可能正在执行无效的 Overdraw、重复着色或低效率任务。

GPU 利用率并不等于有效计算效率。

# **二十二、GPU 优化知识体系总结**

![Uploading image.png…]()

对于 UE 游戏客户端开发面试，建议优先掌握以下核心内容：

**第一梯队：** GPU 渲染管线、CPU/GPU 瓶颈判断、Draw Call、LOD、可见性剔除、Overdraw、Early-Z、Shader 优化。

**第二梯队：** 前向与延迟渲染、显存带宽、纹理优化、阴影优化、粒子特效优化、动态分辨率。

**第三梯队：** Nanite、Lumen、VSM、GPU Driven Rendering、Warp/Wavefront、Occupancy、Async Compute、RDG。

GPU 优化的本质可以归纳为四句话：

**不需要渲染的，尽早剔除。
需要渲染的，减少计算。
需要计算的，提高执行效率。
需要传输的，尽量减少数据量。
