# 吴伟健 · 游戏渲染开发

北京邮电大学 · 数字媒体技术 · 2028 届

[战斗特效](#combat-vfx)　[角色与宝石材质](#materials)　[水面与沙地交互](#ue-interaction)　[GPU 路径追踪](#ray-tracing)　[OpenGL 光照与阴影](#opengl-lighting)

<a id="combat-vfx"></a>

## 游戏特效 · 空中五段连击

[![空中五段连击，光束在掌心交汇，宝石绕身后沿交叉轨迹飞出](assets/muriel-combo.webp)](https://github.com/ww-g-h/ww-g-h/releases/tag/muriel-combo-v1)

[下载完整实机演示（21 秒）](https://github.com/ww-g-h/ww-g-h/releases/download/muriel-combo-v1/Muriel_Island_Ice_Final_1296p60.mp4)　[项目说明](https://github.com/ww-g-h/ww-g-h/releases/tag/muriel-combo-v1)

我在 Unreal Engine 5.7 中把一套五段连击迁移到骨骼结构不同的角色上，完成了飞行与攻击动画适配、弹道控制和命中特效。

- **动作与发射时机**　用 IK Rig 和 IK Retargeter 映射骨骼链，再用 Control Rig 驱动头部跟随瞄准方向。将蒙太奇引用集中到结构体，让子蓝图替换动画、复用移动和连击逻辑。用蒙太奇通知让起手特效和弹体发射对齐出手动作。
- **弹道控制**　第四击用右手挂点实时更新 Niagara 光束端点，让多束光随手势交汇。第五击用 Timeline 驱动宝石沿样条绕身，发射时用三次贝塞尔曲线的两个中间控制点调整弧度，形成交叉弹道。
- **拖尾与命中**　用三层 Niagara Ribbon 分别表现高亮线芯、蓝色主带和柔光外沿。命中时用网格粒子表现宝石碎裂，叠加向外散射的光点，标出弹道落点。

<a id="materials"></a>

### 角色外壳与宝石材质

<p align="center">
  <img src="assets/shell-original.png" width="32%" alt="原始材质球，银白清漆与紫色金属饰件">
  <img src="assets/shell-blue.png" width="32%" alt="调整后的材质球，银白清漆与蓝色金属饰件">
  <img src="assets/shell-result.png" width="32%" alt="调整后的角色，头盔、肩甲和胸口的蓝色细节">
</p>

**角色配色**　从左到右为原始材质、调色后的实例和角色预览。我保留了原有的银白清漆，用材质实例分别调整金属饰件和 Fresnel 边缘光，让蓝色集中在关节、镶边和胸口核心。

**宝石边缘光**　飞行中的宝石和命中碎块共用网格。为了让碎块在明亮海面上也能看清，我在 Niagara 网格渲染器里单独覆盖碎块的材质实例，增强冰蓝色自发光，保留飞行宝石的金色轮廓。

<details>
<summary>查看宝石材质的外发光节点图</summary>

![UE 宝石外发光节点，从法线与视线的点积到自发光输出](assets/gem-rim.png)

将法线贴图采样结果从切线空间转换到世界空间，与视线方向做点积。用 OneMinus 和 Power 控制轮廓高光的宽度，再用 Lerp 混合内部颜色和边缘光，输出到自发光通道。

</details>

<a id="ue-interaction"></a>

## Unreal Engine · 角色与环境交互

<a id="water-demo"></a>

### 涉水波纹与水草回弹

<p align="center">
  <a href="https://github.com/ww-g-h/ww-g-h/releases/tag/water-demo-v1"><img src="assets/water.webp" alt="角色涉水激起波纹，波纹在礁石处反射，水草随扰动弯曲"></a>
  <br><a href="https://github.com/ww-g-h/ww-g-h/releases/download/water-demo-v1/waterinteractive.mp4">下载 4K 实机演示（26 秒）</a>
</p>

角色踩进浅水时，波纹向外扩散，遇到礁石后反射。角色站定后不再产生新波纹，已有波纹继续衰减，水草逐渐回正。

我用 **C++ 和渲染依赖图（RDG）** 调度 HLSL 计算着色器，根据脚和小腿碰撞体的有符号距离场（SDF）计算接触变化。只在角色周围更新高度场，模拟区域移动时按整像素重映射历史数据，让波纹留在原来的世界位置。

<details>
<summary>查看水波传播与水草回弹公式</summary>

**高度场更新**　h 表示水面高度，v 表示单步高度变化量，M 表示接触权重。以相邻两步的接触权重差作为扰动源。Lᵢ 是四个相邻点与中心的高度差之和，邻点落在礁石内时，用中心高度替代该点高度，模拟反射边界。

![水波更新，速度由阻尼和邻域高度差决定，高度再叠加接触权重变化](assets/water-wave.svg)

其中 c 为波速，γ 为阻尼系数，A 控制触水扰动强度，Δt 和 Δx 分别为时间步长和网格间距。

**水草回弹**　用距离场梯度和水面坡度确定目标偏移，通过二维阻尼弹簧更新实际偏移。k 控制回弹强度，b 控制阻尼。根据模型局部高度减小根部位移。

![水草偏移的加速度等于指向目标偏移的弹力减去速度阻尼](assets/water-spring.svg)

水波更新参考 [Evan Wallace 的 WebGL Water](https://github.com/evanw/webgl-water/blob/master/water.js)。

</details>

<a id="sand-demo"></a>

### 沙地脚印与压痕回填

<p align="center">
  <a href="https://github.com/ww-g-h/ww-g-h/releases/tag/sand-demo-v1"><img src="assets/sand.webp" alt="角色转身、拖步时留下连续压痕，抬脚后脚印断开并逐渐回填"></a>
  <br><a href="https://github.com/ww-g-h/ww-g-h/releases/download/sand-demo-v1/Sand.mp4">下载 4K 实机演示（19 秒）</a>
</p>

角色在沙地上拖步时留下连续压痕，抬脚时轨迹断开。脚印边沿略微隆起，随后逐渐回填。

我用上下两个方向的正交深度估算鞋底到沙面的距离，只有前后两帧都接触沙面时，才沿脚骨轨迹补采样。我通过 RDG 调度三个 HLSL 像素着色器，分别负责压痕写入、回填和法线重建。静态地形深度只需缓存一次，新压痕只写入角色附近。

<details>
<summary>查看鞋底接触与沙面回填公式</summary>

**接触估算**　两台正交相机相距 L。将鞋底和地面的深度图逐像素对齐，求出离地间隙 d，再用过渡距离 h 将间隙转换为压痕权重 P。

![离地间隙为两侧深度之和减去相机间距，通过平滑插值转换为压痕权重](assets/sand-contact.svg)

**回填过程**　δᵢ 为相邻像素与中心像素的压痕权重差。仅在差值的绝对值超过阈值 τ 时进行扩散。k 控制扩散速度，T 控制压痕的线性衰减时间。

![沙地回填，对超过阈值的四邻域差值做扩散，再随时间衰减](assets/sand-recovery.svg)

</details>

<a id="ray-tracing"></a>

## GPU 路径追踪渲染器

<p align="center">
  <img src="assets/ray-tracing-car.webp" width="49%" alt="蓝色跑车的车漆反射、玻璃和橡胶材质">
  <img src="assets/ray-tracing-horse.webp" width="49%" alt="侧光下的白马雕塑，展示明暗过渡与投影">
</p>

[项目仓库与更多渲染图](https://github.com/ww-g-h/OpenGL-GPU-#readme)　[光线追踪技术文章](https://zhuanlan.zhihu.com/p/1947054030682588914)

我用 **C++、OpenGL 和 GLSL** 实现了蒙特卡洛路径追踪渲染器，支持带纹理的三角网格和 HDR 环境光照。跑车场景展示不同材质的反射与透射，雕塑场景展示侧光下的明暗过渡。

在 CPU 端构建包围盒层次结构（BVH），将几何、材质和加速结构打包上传。在 GPU 端遍历 BVH 求交，按材质采样漫反射、镜面反射和折射方向。两组帧缓冲交替读写，保存光线状态并逐帧累积采样结果。

<a id="opengl-lighting"></a>

## OpenGL 光照与阴影

### [PBR 材质与基于图像的光照（IBL）](https://github.com/ww-g-h/-IBL-PBR-#readme)

基于同一张 HDR 环境贴图，按材质粗糙度控制反射的清晰程度。光滑金属保留清晰倒影，粗糙表面呈现柔和高光。

- **预计算**　将 HDR 全景图转换为立方体贴图。漫反射部分做[辐照度卷积](https://github.com/ww-g-h/-IBL-PBR-/blob/main/Shaders/irradiance.frag#L9-L34)，镜面反射部分用 [GGX 重要性采样](https://github.com/ww-g-h/-IBL-PBR-/blob/main/Shaders/prefilter.frag#L57-L94)生成不同粗糙度的预过滤结果，并预计算 [BRDF 查找表](https://github.com/ww-g-h/-IBL-PBR-/blob/main/Shaders/brdf_LUT.frag#L76-L106)。
- **实时着色**　按材质粗糙度选择贴图的 mip 层级，结合视角和粗糙度查表得到镜面反射项。与 Cook–Torrance 直接光照合成后，执行 [Reinhard 色调映射与 Gamma 校正](https://github.com/ww-g-h/-IBL-PBR-/blob/main/Shaders/fragment.frag#L125-L144)。

另有 [WebGL 版本](https://github.com/ww-g-h/WebGL_IBL/blob/master/src/main.js#L13-L56)，用 Three.js 的 PMREM 处理环境贴图，采用 ACES Filmic 色调映射。

### [级联阴影贴图（CSM）与 PCF 过滤](https://github.com/ww-g-h/CSM#readme)

为兼顾近处阴影的精度和远处的覆盖范围，将相机视锥划分为五段。在 C++ 中[将视锥角点还原到世界空间并计算各级光空间矩阵](https://github.com/ww-g-h/CSM/blob/main/render.cpp#L559-L638)，再通过[几何着色器](https://github.com/ww-g-h/CSM/blob/main/Shaders/shadow_mapping_depth.gs#L1-L19)把深度写入纹理数组的对应层。

片元着色器根据视空间深度[选择级联并计算阴影](https://github.com/ww-g-h/CSM/blob/main/Shaders/shadow.frag#L26-L79)。根据表面朝向和级联范围调整深度偏移，抑制自阴影伪影，再用 3×3 PCF 平滑阴影边缘。
