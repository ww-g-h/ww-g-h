# 吴伟健 · 游戏渲染开发

北京邮电大学数字媒体技术专业，2028 届。我用 **C++、OpenGL 和 GLSL** 实现光照、阴影和路径追踪。在 **Unreal Engine** 中，我用 **HLSL** 模拟角色与环境的交互，用**蓝图和 Niagara** 制作战斗特效。

[战斗特效](#muriel-combo)　[交互水面与沙地](#ue-interaction)　[光线追踪渲染器](#user-content-ray-tracing)　[光照与材质](https://github.com/ww-g-h/-IBL-PBR-/blob/main/Shaders/fragment.frag#L86-L144)　[级联阴影](https://github.com/ww-g-h/CSM/blob/main/Shaders/shadow.frag#L26-L79)

<a id="muriel-combo"></a>

## Muriel 空中五段连击 · UE 5.7

[![Muriel 在海面上连续发射宝石，光束在手边交汇，最后多条蓝金色拖尾绕身交叉飞出](assets/muriel-combo.webp)](https://github.com/ww-g-h/ww-g-h/releases/tag/muriel-combo-v1)

[下载完整演示 · 21 秒 · 2304 × 1296 · 60 fps](https://github.com/ww-g-h/ww-g-h/releases/download/muriel-combo-v1/Muriel_Island_Ice_Final_1296p60.mp4)　[查看滑翔与连击时间轴](https://github.com/ww-g-h/ww-g-h/releases/tag/muriel-combo-v1)

第五击里，宝石先绕角色蓄势，再沿不同弧线交叉飞出。我用蓝图的 **Timeline** 控制宝石沿样条的运动和缩放，发射时用**三次贝塞尔曲线**计算弹道。固定起点和落点后，调整中间两个控制点就能改变出射方向和弧度。

- **动作与特效同步**　将 Nyx 的五段攻击动画重定向到 Muriel，用蒙太奇通知控制起手特效、宝石发射和连击衔接。用 Unreal Python 核对 5 个蒙太奇中的 17 个通知事件。
- **Niagara 拖尾与光束**　用三层 Ribbon 分别表现高亮线芯、蓝色主带和柔光外沿。第四击中，蓝图读取右手挂点 `Hand_R` 的位置并更新 Niagara 的 `BeamEnd`，让多束光随动作交汇在掌心。
- **命中与材质**　飞行宝石和命中碎块共用网格。为让小碎块在明亮的海面背景下依然清晰，我只在碎块的 Mesh Renderer 上覆盖材质实例，提高自发光并将 Fresnel 边缘光调成冰蓝色，保留飞行宝石的金色轮廓。

<details>
<summary>第一击的动画通知如何安排？</summary>

下表是第一段蒙太奇中的时间位置。起手闪光比宝石发射早 18 毫秒。重定向后，我按轨道检查通知类型和触发时间，并核对挂点、位置偏移与弹道旋转参数。

| 蒙太奇时间 | 事件 | 作用 |
| --- | --- | --- |
| 0.271 秒 | `NS_Attack_Start` | 在起手位置播放闪光 |
| 0.289 秒 | `BPAN_SpawnBullet` | 生成宝石弹体 |
| 0.576 秒 | `BPAN_ComboAttack` | 处理下一段连击 |
| 1.092 秒 | `BPAN_ResetAttack` | 重置攻击状态 |

</details>

特效参考月神课程，角色来自 Paragon，海岛场景来自 SoStylized。

<a id="ue-interaction"></a>

## UE 交互效果预览

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ww-g-h/ww-g-h/releases/tag/water-demo-v1"><img src="assets/water.webp" width="100%" alt="角色涉水，波纹在礁石处反射，水草随之弯曲"></a>
      <br><a id="ray-tracing"></a><strong>交互水面</strong>　UE 5.7<br>
      <a href="#water-demo">水波与水草模拟</a>　<a href="https://github.com/ww-g-h/ww-g-h/releases/download/water-demo-v1/waterinteractive.mp4">下载 4K 视频（26 秒）</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ww-g-h/ww-g-h/releases/tag/sand-demo-v1"><img src="assets/sand.webp" width="100%" alt="角色在沙地上转身和拖步，留下连续脚印"></a>
      <br><strong>交互沙地</strong>　UE 5.7<br>
      <a href="#sand-demo">脚印与沙面回填</a>　<a href="https://github.com/ww-g-h/ww-g-h/releases/download/sand-demo-v1/Sand.mp4">下载 4K 视频（19 秒）</a>
    </td>
  </tr>
</table>

## GPU 光线追踪渲染器

我在 OpenGL 中实现了**蒙特卡洛路径追踪**，支持带纹理的模型和不同的环境光照。C++ 端构建包围盒层次结构（BVH），把节点、模型几何、材质和纹理数据打包传给 GPU。

GLSL 着色器从相机发出光线，利用 BVH 加速求交。每次命中物体后，根据材质对漫反射、镜面反射或折射方向进行采样，继续追踪光线。最后对多条路径的贡献取平均，得到像素颜色。

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/ww-g-h/ww-g-h/main/assets/ray-tracing-car.webp"><img src="assets/ray-tracing-car.webp" width="100%" alt="木地板上的蓝色跑车，深色车窗和轮胎衬托出蓝色车身"></a>
      <br><strong>蓝色跑车</strong>　车漆、玻璃和橡胶的材质对比
    </td>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/ww-g-h/ww-g-h/main/assets/ray-tracing-horse.webp"><img src="assets/ray-tracing-horse.webp" width="100%" alt="侧光下的白马雕塑，鬃毛和背部受光，腹部落入阴影"></a>
      <br><strong>白马雕塑</strong>　侧光下的轮廓与明暗过渡
    </td>
  </tr>
</table>

[项目仓库与更多渲染图](https://github.com/ww-g-h/OpenGL-GPU-#readme)　[光线追踪技术文章](https://zhuanlan.zhihu.com/p/1947054030682588914)

## OpenGL 光照与阴影

### [PBR 材质与基于图像的光照（IBL）](https://github.com/ww-g-h/-IBL-PBR-#readme)

同一张 HDR 环境贴图，如何既表现光滑金属上的清晰倒影，又表现粗糙表面上散开的高光？

- **预计算**　将 HDR 全景图转换为立方体贴图。漫反射部分做[辐照度卷积](https://github.com/ww-g-h/-IBL-PBR-/blob/main/Shaders/irradiance.frag#L9-L34)，镜面反射部分用 [GGX 重要性采样](https://github.com/ww-g-h/-IBL-PBR-/blob/main/Shaders/prefilter.frag#L57-L94)生成不同粗糙度的预过滤结果，并预计算 [BRDF 查找表](https://github.com/ww-g-h/-IBL-PBR-/blob/main/Shaders/brdf_LUT.frag#L76-L106)。
- **实时着色**　按材质粗糙度选择贴图的 mip 层级，结合视角和粗糙度查表得到镜面反射项。与 Cook–Torrance 直接光照合成后，执行 [Reinhard 色调映射与 Gamma 校正](https://github.com/ww-g-h/-IBL-PBR-/blob/main/Shaders/fragment.frag#L125-L144)。

另有 [WebGL 版本](https://github.com/ww-g-h/WebGL_IBL/blob/master/src/main.js#L13-L56)，用 Three.js 的 PMREM 处理环境贴图，采用 ACES Filmic 色调映射。

### [级联阴影贴图（CSM）与 PCF 过滤](https://github.com/ww-g-h/CSM#readme)

为兼顾近处阴影的精度和远处的覆盖范围，将相机视锥划分为五段。在 C++ 中[将视锥角点还原到世界空间并计算各级光空间矩阵](https://github.com/ww-g-h/CSM/blob/main/render.cpp#L559-L638)，再通过[几何着色器](https://github.com/ww-g-h/CSM/blob/main/Shaders/shadow_mapping_depth.gs#L1-L19)把深度写入纹理数组的对应层。

片元着色器根据视空间深度[选择级联并计算阴影](https://github.com/ww-g-h/CSM/blob/main/Shaders/shadow.frag#L26-L79)。根据表面朝向和级联范围调整深度偏移，抑制自阴影伪影，再用 3×3 PCF 平滑阴影边缘。

## Unreal Engine 交互效果

<a id="water-demo"></a>

### 交互水面

**角色停步后，水波如何自然消退？** 用脚和小腿的动画碰撞体构建有符号距离场（SDF），只把相邻帧的接触权重变化作为扰动。角色站定时不再持续激起新波纹，已有波纹继续传播并衰减。

通过渲染依赖图（RDG）调度 Compute Shader，在角色周围 10 m × 10 m 的区域内更新 512 × 512 高度场。模拟窗口按整像素移动，重映射前一帧数据，让波纹留在原来的世界位置。

<details>
<summary>水波反射与水草回弹的计算方法</summary>

用礁石与水面的交线生成障碍遮罩。高度场同时驱动水面顶点起伏与法线变化。水草受到距离场梯度和水面坡度的扰动，角色离开后逐渐回正。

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

水波更新参考 [Evan Wallace 的 WebGL Water](https://github.com/evanw/webgl-water/blob/master/water.js)。

</details>

<a id="sand-demo"></a>

### 交互沙地

**拖步时如何留下连续痕迹，又避免抬脚时连出长线？** 用上下两个方向的正交深度估算鞋底与沙面的距离，仅在相邻两帧都接触时沿脚骨轨迹补采样。由压痕高度差重建材质法线，保留沙粒细节，地形碰撞保持不变。

通过 RDG 调度 Global Shader，缓存静态地形深度，只在角色附近写入新压痕。接触检测与沙面回填分别更新，回填频率上限为 30 Hz。

<details>
<summary>鞋底接触与沙面回填的计算方法</summary>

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

</details>

两个演示均使用 SoStylized 海岛场景素材和 UE 第三人称模板角色。
