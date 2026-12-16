<div align="center">

# 你好，我是吴伟健 👋

### 计算机图形学 · 实时渲染 · 游戏引擎 · 交互式应用开发

C++ · C# · Python · OpenGL · WebGL · Three.js · Unity · Unreal Engine

[GitHub Repositories](https://github.com/ww-g-h?tab=repositories)

</div>

---

## 关于我

我目前就读于**北京邮电大学数字媒体技术专业**，关注计算机图形学、实时渲染、游戏引擎与交互式应用开发。

我希望将计算机基础、图形学原理与实际工程实现结合起来：既关注渲染算法和 GPU 工作流程，也关注引擎中的功能开发、交互逻辑、工具构建与项目工程化。

这个主页用于整理个人项目、技术实践和学习记录。仓库内容会持续完善，欢迎交流与讨论。

## 技术方向

| 方向 | 涉及内容 |
|---|---|
| **编程与计算机基础** | C++、C#、Python、面向对象设计、STL、数据结构与算法 |
| **计算机图形学** | 渲染管线、坐标变换、光栅化、光照与材质、GPU 编程 |
| **实时渲染** | PBR、IBL、Shadow Mapping、CSM、PCF、抗锯齿与后处理 |
| **图形与着色器开发** | GLSL、HLSL、ShaderLab、Compute Shader、材质效果 |
| **引擎与交互开发** | Unity、Unreal Engine、动画与交互系统、实时应用开发 |
| **工程与工具** | Git、CMake、Visual Studio、VS Code、Web 前端与 Python 工具 |

## 项目实践

### 计算机图形学与实时渲染

| 项目 | 内容 |
|---|---|
| [**OpenGL-GPU-**](https://github.com/ww-g-h/OpenGL-GPU-) | 基于 OpenGL Compute Shader 的实时光线追踪渲染系统。包含场景构建、BVH / 材质 / 纹理数据组织、GPU 数据传递与着色器渲染流程。 |
| [**-IBL-PBR-**](https://github.com/ww-g-h/-IBL-PBR-) | 基于图像的光照（IBL）与 PBR 实时渲染实践，围绕环境光照和材质表现展开。 |
| [**CSM**](https://github.com/ww-g-h/CSM) | 级联阴影映射（CSM）与百分比渐近过滤（PCF）实践，关注实时阴影覆盖范围与边缘质量。 |
| [**WebGL_IBL**](https://github.com/ww-g-h/WebGL_IBL) | 基于 Three.js / WebGL 的 PBR IBL 实践，涉及 HDR 环境贴图、PMREM、环境光照和材质参数交互。 |

### 引擎、交互与应用开发

| 项目 | 内容 |
|---|---|
| [**实时交互水面**](#water-demo) | UE 5.7 · C++ · HLSL。用骨骼驱动的距离场生成水波，模拟礁石反射和水草回弹。 |
| [**实时交互沙地**](#sand-demo) | UE 5.7 · C++ · HLSL。根据鞋底接触生成脚印与连续拖痕，用动态高度场表现压陷、隆起和回填。 |
| [**ImageToMaterial**](https://github.com/ww-g-h/ImageToMaterial) | 多图实拍转材质的网页端工具项目，围绕图片导入、纹理处理、材质编辑、风格化与 3D 预览等流程展开。 |
| [**market-pulse-stock-demo**](https://github.com/ww-g-h/market-pulse-stock-demo) | 基于 FastAPI 的前后端分离行情展示 Demo，包含 HTTP API、静态页面、Mock 数据、错误处理与测试。项目数据为 Mock 示例，不代表实时行情。 |
| **Unity / Unreal Engine 实践** | 进行引擎功能开发与学习实践，涉及 C# / C++、Blueprint、动画、交互逻辑、资源与渲染工作流。相关内容会随着项目整理逐步补充到仓库。 |

<a id="water-demo"></a>

#### 实时交互水面 · Interactive Water

[![角色从礁石旁跑入浅水，脚下泛起涟漪，穿过一片水草](assets/water.webp)](https://github.com/ww-g-h/ww-g-h/releases/tag/water-demo-v1)

[下载实机演示 · 4K / 120 FPS · 26 秒 · 177 MB](https://github.com/ww-g-h/ww-g-h/releases/download/water-demo-v1/waterinteractive.mp4)

- **停步后水面恢复平静**　从脚和小腿的动画碰撞体计算有符号距离场（SDF），用前后帧接触权重的变化驱动水波，避免静止时持续起波。
- **波纹遇礁石反射**　用岩石与水面的交线生成障碍遮罩，在 GPU 上求解阻尼波动方程。高度场同时驱动水面顶点起伏与法线变化。
- **水草弯曲与回弹**　用距离场梯度推开脚边的水草，用水面坡度近似波浪扰动。阻尼弹簧让叶片在角色离开后逐渐回正。

<details>
<summary>展开查看核心公式与渲染优化</summary>

**水波传播**　$h$ 为高度，$v$ 为每步高度变化量，$M$ 为接触权重。$L_i$ 是四个相邻点与中心的高度差之和。若相邻点落在岩石内，用中心高度替代该点高度，实现零法向导数边界。

$$
v_i^{n+1}=e^{-\gamma\Delta t}\left[v_i^n+\left(\frac{c\Delta t}{\Delta x}\right)^2L_i^n\right]
$$

$$
h_i^{n+1}=h_i^n+v_i^{n+1}+A(M_i^n-M_i^{n+1})
$$

**水草响应**　用目标偏移 $\mathbf{x}_*$ 驱动二维阻尼弹簧，按模型局部高度降低根部位移。

$$
\ddot{\mathbf{x}}=k(\mathbf{x}_*-\mathbf{x})-b\dot{\mathbf{x}}
$$

**渲染开销**　通过 RDG 调度 Compute Shader，在角色附近的 10 m × 10 m 区域以 512 × 512 分辨率模拟。窗口按整像素移动并重映射上一帧数据，让波纹留在原来的世界位置。

场景素材来自 SoStylized 海岛资源，角色使用 UE 第三人称模板。水波更新参考 [Evan Wallace 的 WebGL Water](https://github.com/evanw/webgl-water/blob/master/water.js)。

</details>

<a id="sand-demo"></a>

#### 实时交互沙地 · Interactive Sand

[![角色在海滩上移动，沙面留下脚印与连续拖痕](assets/sand.webp)](https://github.com/ww-g-h/ww-g-h/releases/tag/sand-demo-v1)

[下载实机演示 · 4K / 60 FPS · 19 秒 · 115 MB](https://github.com/ww-g-h/ww-g-h/releases/download/sand-demo-v1/Sand.mp4)

- **脚印贴合姿态**　从上下两个方向捕获地形与角色深度，用鞋底离地距离估算接触强度，保留落脚时的轮廓变化。
- **拖步不断线**　根据脚骨位移在相邻帧之间补采样。只有前后两帧都检测到接触才连接轨迹，避免抬脚时画出长线。
- **压痕逐渐回填**　用 GPU 渲染目标保存压痕，通过邻域扩散和时间衰减让陡峭边缘逐渐变缓。由高度差重建法线，保留原有沙粒细节。

<details>
<summary>展开查看核心公式与渲染优化</summary>

**接触估算**　两台正交相机间距为 $L$，对齐像素后，鞋底离地间隙为 $d=D_{\mathrm{body}}+D_{\mathrm{ground}}-L$。在有效采样范围内，间隙越小，压痕越深。

$$
P=1-\operatorname{smoothstep}(0,h,d)
$$

**沙面回填**　对中心压痕 $P$ 与四邻域的差值 $\delta_i=P_i-P$，仅交换超过阈值 $\tau$ 的部分。$k$ 控制扩散速度，$T$ 控制线性衰减时间。

$$
F_i=\operatorname{sgn}(\delta_i)\max(0,|\delta_i|-\tau)
$$

$$
P'=\max\left(0,P+\frac{1-e^{-k\Delta t}}{4}\sum_{i=1}^{4}F_i-\frac{\Delta t}{T}\right)
$$

**渲染开销**　通过 RDG 调度 Global Shader，缓存静态地形深度，只在角色附近写入新压痕。回填与接触检测分开更新，回填频率上限为 30 Hz。

场景素材来自 SoStylized 海岛资源，角色使用 UE 第三人称模板。沙面起伏通过材质法线表现，地形碰撞保持不变。

</details>

### 嵌入式与底层开发实践

| 项目 | 内容 |
|---|---|
| [**Fo**](https://github.com/ww-g-h/Fo) | ESP32-S3 LCD 测试项目，使用 ESP-IDF，涉及 SPI LCD、I2C 扩展芯片、UART 命令接收、FreeRTOS 任务与队列通信。 |

## 技术学习与持续实践

我持续整理和实践以下主题：

- **C++ 与计算机基础**：内存管理、智能指针、STL、数据结构、操作系统、计算机网络与并发编程。
- **图形学与渲染**：渲染管线、深度测试、透明混合、纹理采样、PBR / BRDF、IBL、阴影、抗锯齿与性能优化。
- **引擎开发**：Unity 生命周期、资源管理、动画、物理、渲染管线与 Shader；Unreal Engine C++、对象模型、Gameplay Framework 与动画系统。
- **工程实践**：模块化设计、调试与性能分析、自动化脚本、版本管理和项目文档。

## 联系与交流

如果你对图形学、实时渲染、游戏引擎或交互式应用开发感兴趣，欢迎通过 GitHub Issues 或 Discussions 交流。

---

<div align="center">

**Keep learning · Keep building · Keep exploring**

</div>
