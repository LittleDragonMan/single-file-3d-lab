# Single-File 3D Lab · 单文件纯代码 3D 交互实验室

<p align="center">
  <a href="https://littledragonman.github.io/single-file-3d-lab/"><img src="https://img.shields.io/badge/Live_Demo-GitHub_Pages-f59e0b?style=for-the-badge" alt="Live Demo" /></a>
  <img src="https://img.shields.io/badge/Three.js-WebGL-0ea5e9?style=for-the-badge" alt="Three.js" />
  <img src="https://img.shields.io/badge/Zero_Assets-Single_HTML-10b981?style=for-the-badge" alt="Single HTML" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-6366f1?style=for-the-badge" alt="MIT License" /></a>
</p>

> **Zero external 3D models · Zero image textures · Zero physics engines · Zero audio files.**  
> Every interactive 3D experiment lives inside **one self-contained `.html` file** powered by procedural Three.js, GLSL shaders, and Web Audio API.
>
> **零外部 3D 模型 · 零贴图素材 · 零物理引擎 · 零音频文件。**  
> 每个 3D 交互实验都浓缩在 **1 个独立的 `.html` 文件**中，打开浏览器即可直接体验与二次改造（公众号 **「开源淘金客」** 开源实战实验室出品）。

---

## 🌐 在线试玩入口 / Live Demos

👉 **作品集主页 / Lab Portal**：[https://littledragonman.github.io/single-file-3d-lab/](https://littledragonman.github.io/single-file-3d-lab/)

| 项目 / Demo | 在线体验 / Play Online | 核心技术亮点 / Highlights |
| :--- | :--- | :--- |
| **1. 3D Q弹切果冻 (`slice_jelly.html`)** | [🔪 点击在线切果冻](https://littledragonman.github.io/single-file-3d-lab/slice_jelly.html) | 实时 3D 三角网格平面切割与闭合封口、体积守恒软体 Q 弹震荡、PMREM 摄影棚物理折射、4 种口味切换、Web Audio ASMR 音效、一键录短视频 |
| **2. 3D 鹈鹕骑自行车 (`pelican_bicycle.html`)** | [🚲 点击在线围观骑车](https://littledragonman.github.io/single-file-3d-lab/pelican_bicycle.html) | 躯干颈部一体无缝参数化放样、分层羽翼、2-Bone 逆向运动学脚踏联动、多层雾气化体积云、GLSL 动态波光海面、晴空/落日氛围切换 |
| **3. 3D 环礁果冻 (`atoll_jelly.html`)** | [🏝️ 点击在线戳果冻海](https://littledragonman.github.io/single-file-3d-lab/atoll_jelly.html) | 等距微缩分层剖面、可交互戳波纹的透明 GLSL 果冻海、动态海底焦散、茅草水上屋与羽状椰林、盘旋水上飞机、水下小丑鱼群与扇翅魔鬼鱼、白昼/落日/蓝眼泪荧光夜 |
| **4. 3D 瓶中沧海 (`bottle_sea.html`)** | [🍾 点击在线摇漂流瓶](https://littledragonman.github.io/single-file-3d-lab/bottle_sea.html) | 手吹光学玻璃漂流瓶与胡桃木底座、GLSL 澄澈果冻海浪与水底焦散、参数化放样双桅白帆船、红白灯塔双体积光束、雕塑小蓝鲸/魔鬼鱼/热带鱼群、可交互摇晃起浪与拔开木塞放星尘 |
| **5. 3D 果冻锦鲤池 (`jelly_koi_pond.html`)** | [🐸 点击在线喂鱼跃蛙](https://littledragonman.github.io/single-file-3d-lab/jelly_koi_pond.html) | 零方块全曲面雕塑东方微缩荷塘、超清透椭圆 GLSL 果冻水体与焦散、7 条实时 S 弯变形红金锦鲤与活体抢食 AI、眨眼咕呱跨荷叶跳跃的雕塑树蛙、22 瓣重瓣粉莲与竹筒惊鹿流水、翡翠夏池/蜜桃落日/萤火夜池三态切换 |
| **6. 3D 山水碗中村 (`bowl_village_fuji.html`)** | [🏯 点击在线赏碗中村](https://littledragonman.github.io/single-file-3d-lab/bowl_village_fuji.html) | 手绘青海波青花白瓷碗与胡桃木筷架托盘、连续脊状分形东方远山与贴山飞瀑、GLSL 弯曲波光溪流、朱红太鼓桥与鸟居、精细五瓣樱花与 6 层松针树冠、点击民居点灯升炊烟与晴日樱春/晚霞炊烟/飞雪夜村三态切换 |
| **7. ROG RTX 5090 夜神 3D 拆解 (`rtx5090_teardown.html`)** | [🔧 点击在线拆 5090 夜神](https://littledragonman.github.io/single-file-3d-lab/rtx5090_teardown.html) | 6 层精密 CAD 爆炸拆解、CNC 钛灰装甲与四联轴流风扇（含背部第 4 排风扇）、Aura Sync 动态 GLSL 灯带、88 片铝鳍片与 8 根纯铜热管、纯铜均热板、黑金 PCB（GB202 硅晶圆 + 16 颗 32GB GDDR7 + 24+7 相供电）、3D 散热风道、12V-2x6 电流脉冲与暗黑棚拍/工程白棚/575W 满载烤机三模式切换 |
| **8. A380 涡扇发动机 Trent 970 (`trent970_engine.html`)** | [✈️ 点击拉推力杆试车](https://littledragonman.github.io/single-file-3d-lab/trent970_engine.html) | 96 段 C² 样条极致圆滑航空整流罩与镜面进气唇口、24 叶参数化扭转宽弦钛合金风扇与白色螺旋整流锥、N1/N2/N3 三转子实时联动、18 支喷油嘴 GLSL 环形燃烧室火焰、剖面/360° 闭罩切换、6 段同轴爆炸分解、双涵道 3D 气流与 340 kN TOGA 满推起飞尾焰 |
| **9. 3D 浮空岛 (`floating_island.html`)** | [🏝️ 点击登临浮空岛](https://littledragonman.github.io/single-file-3d-lab/floating_island.html) | 吉卜力天空微缩箱庭、柔焦水彩流云、环绕木露台风车塔、半木石屋与卷曲羽化炊烟、零穿模实心小木舟、FBM 焦散翡翠碧泉与同源色无缝倾泻飞瀑、10 组底部 3 棱魔力晶簇与 5 座可点击弹跳共鸣的嶙峋卫星浮岛、右侧天空参数滑块面板、晴空晨曦/晚霞云海/360° 水晶极光夜三态切换 |
| **10. 3D 小熊软糖 (`gummy_bears.html`)** | [🐻 点击拖着小熊撞](https://littledragonman.github.io/single-file-3d-lab/gummy_bears.html) | 3D 光滑布尔 SDF + Marching Tetrahedra 一体平背浇铸（零内部拼缝）、6 种物理折射明胶口味（`ior: 1.47`）、按住拖拽甩出连锁弹性碰撞、体积守恒 Q 弹顶点形变、一键软糖雨、1050 颗细密酸砂结晶、糖果白盘/阳光水晶/紫外荧光夜黑镜派对三态切换 |
| **11. Post-ASI 浮空乌托邦 (`post_asi_utopia.html`)** | [🌌 点击飞入浮空城](https://littledragonman.github.io/single-file-3d-lab/post_asi_utopia.html) | 基于开源 5,165 行体素世界深度交互增强（致敬 `RezAIT00/agent-demos`）：全屏 360° 自由缩放漫游、6 大地标一键平滑飞入（黄金能量环/服务器博物馆/聚变穹顶/猛犸象谷/自建造区与巨型棋盘/太空电梯）、半浮点 HDR+Bloom 黄金黄昏/晴空正午/赛博星夜三态反转、高空风瀑环境音与 30 秒大片录屏 |

---

## 🍓 Demo 1：3D Q弹切果冻（Interactive 3D Jelly Slicer）

<p align="center">
  <img src="./assets/jelly_demo.gif" alt="3D Q弹切果冻实时演示" width="600" />
</p>

- **Real-time 3D Triangle-Plane Slicing**：左键在屏幕上任意方向划线，算法实时将跨越刀面的三角形精准一分为二并生成闭合光滑切面，支持无限连切到薄片。
- **Volume-Preserving Soft-Body Jiggle**：底部贴合骨瓷盘、顶部按阻尼谐振子 Q 弹摇晃并保持体积守恒（`scaleXZ = 1 / sqrt(scaleY)`），内部悬浮果肉粒与微气泡同步形变。
- **4 Translucent Flavors**：草莓蜜桃冻 / 金芒布丁冻 / 青提玉露冻 / 日式焦糖布丁，一键切换。
- **Zero-Asset Web Audio ASMR & Video Recorder**：纯代码合成切冻沙沙声与回弹声，内置 `🎥 录短视频` 一键导出纯净 WebM 成片。

<p align="center">
  <img src="./assets/jelly_4flavors.jpg" alt="4种口味实机切割拼图" width="720" />
</p>

---

## 🚲 Demo 2：3D 鹈鹕骑自行车（Pelican Riding a Bicycle）

<p align="center">
  <img src="./assets/pelican_preview.png" alt="3D 鹈鹕骑自行车实景渲染" width="720" />
</p>

- **Unified Seamless Lofted Anatomy**：尾根 → 躯干 → 前胸 → S 型长颈单一连续脊柱放样（零拼缝），配合闭合渐变上喙、褶皱立体喉囊与分层飞羽。
- **2-Bone Inverse Kinematics (IK)**：双腿与三趾鸭蹼由实时 2-Bone 逆向运动学精准锁死在旋转脚踏板上。
- **Procedural Coastal Environment**：自定义 GLSL 波光海浪 + 拍岸白浪花、多层 FBM 雾气化体积云、程序化 PBR 沥青/风纹沙滩贴图、真羽状复叶椰树与 PMREM 天空 IBL 环境反射。

---

## 🏝️ Demo 3：3D 环礁果冻（Interactive Atoll Jelly Diorama）

<p align="center">
  <img src="./assets/atoll_sideview.png" alt="3D 环礁果冻侧边透明水族箱透视" width="720" />
</p>

- **Interactive Translucent Jelly Ocean**：点击任意海面位置触发 GLSL 多环扩散波纹、飞溅水花粒子、全岛弹性微晃与 Web Audio “啵-咚”液态 ASMR 音效；四周透明玻璃剖面清澈呈现水下生态与海底实时焦散。
- **Procedural Reef Ecosystem & Palms**：`LatheGeometry` 雕塑侧扁热带鱼群（小丑鱼、黄吊、蓝吊、珊瑚花鲈）配分叉摆尾与亮黑鱼眼，外加实时扇翅滑翔魔鬼鱼；26 对羽状小叶程序化椰叶贴合 3D 弯曲拱形网格，投出真实斑驳树影。
- **3 Lighting Moods & 15s Cinema Recorder**：一键丝滑过渡 **晴朗白昼 → 落日珊瑚 → 荧光海夜（戳出发光蓝眼泪波纹）**，内置 `录制演示` 按钮自动完成含低机位侧边推镜的 15 秒电影级运镜。

<p align="center">
  <img src="./assets/atoll_3modes.jpg" alt="3D 环礁果冻三套实时光影对比" width="760" />
</p>

---

## 🍾 Demo 4：3D 瓶中沧海（Ocean in a Bottle 3D Diorama）

<p align="center">
  <img src="./assets/bottle_closeup.png" alt="3D 瓶中沧海贴近玻璃壁特写" width="720" />
</p>

- **Optical Hand-Blown Glass Bottle & Walnut Stand**：自定义 Fresnel 光学玻璃瓶 Shader（中心超低 alpha 保证内部清晰通透 + 边缘厚壁折射与双条棚拍柔光高光带），配胡桃木弧形底座、黄铜铭牌、颈部麻绳与暗红火漆印。
- **Sculpted Tall Ship & Underwater Whale**：参数化放样曲面双桅木质帆船与动态迎风呼吸的缝线亚麻白帆、红白条纹圆柱灯塔（GLSL 玻璃内壁软裁切双光束）、26 对手绘羽状椰林；水下清澈呈现雕塑斑驳小蓝鲸、条纹小丑鱼/蓝黄吊鱼群、扇翅魔鬼鱼、Y 型鹿角珊瑚与实时流动焦散。
- **Shake Slosh, Poppable Cork & Bioluminescent Night**：支持摇晃瓶身起浪、点击海面激起涟漪、点击木塞「啵」声弹出放飞星尘，一键平滑过渡 **晴昼海瓶 → 落日琥珀 → 蓝眼泪荧光夜海**，内置 15 秒电影级运镜录屏。

<p align="center">
  <img src="./assets/bottle_3modes.jpg" alt="3D 瓶中沧海三套实时光影对比" width="760" />
</p>

---

## 🐸 Demo 5：3D 果冻锦鲤池（Jelly Koi Pond 3D Diorama）

<p align="center">
  <img src="./assets/pond_frog.png" alt="3D 果冻锦鲤池青蛙荷花与锦鲤微距特写" width="720" />
</p>

- **Zero-Block Sculpted Zen Pond**：80 段平滑分层椭圆禅意底座、超清透 GLSL 极坐标果冻水面与玻璃缸壁、42 颗平滑鹅卵石、动态水底焦散、8 片 V 型卷边露珠荷叶、3 朵 22 瓣重瓣粉莲 + 2 支含苞荷蕾、京都苔藓禅石、六角石灯笼（Tōrō）、摇曳翠竹与竹筒惊鹿流水。
- **Sinuous S-Curve Koi & Feeding AI**：7 条经典品系日式锦鲤（赤红 Benigoi / 红白 Kohaku / 大正三色 Sanke / 24K 黄金 Ogon / 丹顶 Tancho），每帧实时弯曲 18 圈脊柱与双叉燕尾纱鳍，支持点击池面撒下鱼食颗粒触发抢食上浮、扩散涟漪与气泡声效。
- **Blinking, Croaking & Leaping 3D Frog + Firefly Night**：`LatheGeometry` 雕塑翡翠树蛙配独立米白前胸、定时眨眼眼睑与呼吸鸣囊，点击即可双音节“咕呱”腾跃至另一片荷叶并压沉回弹；一键切换 **翡翠夏池 → 蜜桃落日 → 萤火夜池（点亮暖粉荷花灯 + 38 只柔光光晕萤火虫）**，内置 15 秒电影级运镜录屏。

<p align="center">
  <img src="./assets/pond_3modes.jpg" alt="3D 果冻锦鲤池三套实时光影对比" width="760" />
</p>

---

## 🏯 Demo 6：3D 山水碗中村（Ceramic Bowl Valley 3D Diorama）

<p align="center">
  <img src="./assets/bowl_bridge.png" alt="3D 山水碗中村太鼓桥贴山飞瀑与五瓣樱花微距" width="720" />
</p>

- **Hand-Painted Seigaiha Porcelain Bowl & Walnut Tray**：`LatheGeometry` 车制青花高足白瓷碗，程序化绘制青海波纹与钴蓝口沿，下垫黑胡桃木托盘与镶金箍漆木筷架。
- **Continuous Ridged Shanshui Mountains & Botanical Trees**：碗后弧 `84×144` 连续脊状分形远山搭配贴山倾泻的动态飞瀑流带；樱花树采用弯曲多分支枝干 + 30 组高精透明五瓣樱花簇贴图，松树采用 6 层 34 组细密放射状松针枝叶（冬夜自动覆霜）。
- **Interactive Hearth Smoke, Glass Wind Chime & Winter Snow Night**：点击古民居即可点亮暖黄障子窗并从烟囱升起卷曲炊烟，点击鸟居或摇风铃触发日式玻璃风铃与樱吹雪/飞雪；一键平滑切换 **晴日樱春 → 晚霞炊烟 → 飞雪夜村（全山雪毯、屋顶积雪、140 片飞雪与暖黄村灯）**，内置 15 秒电影级运镜录屏。

<p align="center">
  <img src="./assets/bowl_3modes.jpg" alt="3D 山水碗中村三套实时光影对比" width="760" />
</p>

---

## 🔧 Demo 7：ROG RTX 5090 夜神 3D 拆解（RTX 5090 Astral 3D Hardware Teardown）

<p align="center">
  <img src="./assets/rtx5090_exploded.png" alt="ROG RTX 5090 夜神显卡 6 层 CAD 爆炸拆解视图" width="720" />
</p>

- **6-Layer Precision Industrial CAD Teardown**：沿 Z 轴平滑展开 6 层核心工业结构——CNC 钛灰三联轴流风扇装甲（含中央反向旋转风扇与 8 颗内六角螺丝）→ 压铸中框与 GLSL 通长 Aura Sync ARGB 灯带 → 88 片 `InstancedMesh` 铝鳍片与 8 根烧结纯铜热管 → 纯铜均热板与导热垫 → 黑金 PCB（镜面幻彩 GB202 硅晶圆、16 颗激光丝印 32GB GDDR7、24+7 相供电、12V-2x6 600W 接口与 PCIe 5.0 金手指）→ 拉丝金属背板与标志性第 4 颗后置排风扇。
- **Interactive BOM Focus, 3D Airflow & PCB Power Flow**：点击左侧 BOM 清单自动平滑聚焦对应层（点选 PCB 自动钻入均热板与 PCB 缝隙零遮挡微距赏芯片）；支持独立开关 156 条 3D 散热风道流线与 12V-2x6 电流脉冲动画。
- **3 Studio Modes & 575W Stress Test**：一键丝滑切换 **暗黑棚拍（142W / 44°C） → 工程白棚（118W / 39°C，风道自动切高对比钴蓝/热橙色板） → 满载烤机（575W / 82°C / 3200 RPM，铜热管与均热板炽红发光）**，内置 15 秒电影级运镜录屏。

<p align="center">
  <img src="./assets/rtx5090_3modes.jpg" alt="ROG RTX 5090 夜神三模式实拍对比" width="760" />
</p>

---

## ✈️ Demo 8：A380 涡扇发动机（Trent 970 Turbofan 3D Cutaway Lab）

<p align="center">
  <img src="./assets/trent970_exploded.png" alt="A380 涡扇发动机 Trent 970 六段同轴剖面爆炸视图" width="720" />
</p>

- **Ultra-Smooth C² Aerospace Surfaces & 24-Blade Titanium Fan**：`SplineCurve` 加密插值 + `72–96` 段平滑 `LatheGeometry` 车削整流罩、镜面防冰进气唇口与耐热钛合金尾喷锥；24 片参数化索引放样 NACA 扭转宽弦钛合金叶片搭配标志性白色安全螺旋整流锥。
- **Triple-Spool Core, Annular Combustor & 6-Stage Axial Explode**：N1（风扇+低压涡轮）、N2（中压压气机+中压涡轮反向旋转）、N3（高压压气机+高压涡轮）三转子按真实速比联动，18 支黄铜喷油嘴搭配 GLSL 环形涡流燃烧室火焰，支持一键切换「剖面透视 / 360° 无缝闭罩」与 6 段同轴爆炸分解。
- **Interactive Thrust Lever & TOGA 340 kN Take-Off Finale**：拖动推力杆（0%–100%）实时联动 N1/EGT/推力遥测、双涵道 3D 气流与 Fresnel 柔边羽化马赫尾焰，支持暗黑机库 / 工程白棚 / TOGA 满推起飞三模式切换与 15 秒电影级录屏。

<p align="center">
  <img src="./assets/trent970_3modes.jpg" alt="A380 涡扇发动机三模式实拍对比" width="760" />
</p>

---

## 🏝️ Demo 9：3D 浮空岛（Floating Island 3D Sky Diorama）

<p align="center">
  <img src="./assets/island_morning_clean.png" alt="3D 浮空岛天空之城晨曦全景" width="720" />
</p>

- **Ghibli-Inspired Sky Diorama & Painterly Clouds**：起伏草甸高原、分层悬崖岩壁与 22 条成对水滴叶悬垂藤蔓，搭配程序化多瓣柔焦水彩积云；岛顶配备环绕木露台旋转风车塔、半木结构石砌小屋（格窗、门廊提灯与卷曲羽化炊烟）、木拱桥、干爽实心底板小木舟与多分支橡树/樱花树。
- **Unified FBM Caustics Creek-to-Waterfall & Orbiting Rune Islets**：山泉湖与溪道采用逐顶点水深羽化 + 白色岸边浪沫 + 双层 2D 噪声 FBM 流动焦散，并在崖口全宽无缝弯折倾泻为同源翡翠色飞瀑；5 座 3D 噪声雕琢的不规则卫星浮岛携迷你树与发光符文石碑绕岛公转，点击即触发弹性跳动与 Web Audio 晶铃共鸣。
- **Sky Control Panel & 360° Panoramic Crystal Aurora Night**：右侧实时参数滑块可随时调节浮空高度、瀑布流速、风车转速与岛屿缓转；一键丝滑切换 **天空之城晨曦 → 晚霞云海 → 水晶极光夜（360° 全景 GLSL 极光穹幕 + 56 只萤火虫 + 10 组底部青紫魔力晶簇与荧光瀑布）**，内置 15 秒电影级运镜录屏。

<p align="center">
  <img src="./assets/floating_island_3modes.jpg" alt="3D 浮空岛三模式实拍对比" width="760" />
</p>

---

## 🐻 Demo 10：3D 小熊软糖（Gummy Bears 3D Physics Lab）

<p align="center">
  <img src="./assets/gummy_clean_studio.png" alt="3D 小熊软糖平躺糖果白盘全景" width="720" />
</p>

- **Seamless SDF Smooth-Union Molded Geometry**：3D 光滑布尔有向距离场（SDF）+ Marching Tetrahedra + 牛顿等值面投影，一次浇铸出开放淀粉模具平背小熊软糖（凹耳窝、豆豆眼、立体口鼻与鼓鼓肚皮，零多球拼装内部穿帮重影），6 种宝石口味配 `ior: 1.47` 真实明胶折射与色深衰减。
- **Press-and-Drag Billiards Collision & Soft-Body Wobble**：捕获阶段优先拦截小熊抓取，按住任意小熊即可丝滑拖行或甩出，与其他软糖触发弹性动量传递、偏心旋转、盘沿反弹、体积守恒顶点 Q 弹剪切晃动与 Web Audio 「啵唧」ASMR 音效。
- **Gummy Rain, 1050 Sour Sugar Crystals & UV Blacklight Party**：支持一键下软糖雨、一键切换 1050 颗半透明细密酸砂微晶，以及 **糖果白盘 → 阳光水晶 → 紫外荧光夜（黑曜石镜面盘 + 青色霓虹光环 + 荧光小熊派对）** 三态平滑反转，内置含 3D 拖拽光环的 15 秒电影级录屏。

<p align="center">
  <img src="./assets/gummy_bears_3modes.jpg" alt="3D 小熊软糖三模式实拍对比" width="760" />
</p>

---

## 🌌 Demo 11：Post-ASI 浮空乌托邦 · 交互增强版（Post-ASI Voxel Utopia Remix）

<p align="center">
  <img src="./assets/utopia_clean_sunset.png" alt="Post-ASI 浮空乌托邦黄金黄昏全景" width="720" />
</p>

- **Full-Viewport 360° Exploration & 6 Landmark Fly-Ins**：在开源 5,165 行体素世界（致敬 `RezAIT00/agent-demos`）基础上彻底解放固定镜头与 16:9 黑边，接入 `OrbitControls` 自由旋转缩放与 6 大地标平滑飞入（Steward 黄金太阳环、旧时代服务器博物馆 & 紫色聚变穹顶、猛犸象谷 & 逆流云瀑、自建造工地 & 巨型国际象棋、太空电梯 & 生态塔树），近距离观赏 800 位微型乐高居民。
- **Native Half-Float HDR + Mip-Chain Bloom Day/Night Toggle**：接管原生天空着色器 12 个线性 HDR 色彩参数、五组光源及后处理雾效与 Bloom 强度，实现 **黄金黄昏 → 晴空正午 → 赛博星夜（程序化圆润星穹 + 0.36 增强 Bloom，黄金光束、螺旋无人机群、岩层青色矿脉与岛底脉冲水晶璀璨绽放）** 三态丝滑切换。
- **Web Audio Soundscape & 30s Cinema Tour Recorder**：内置高空风瀑与太阳和弦环境音开关，支持一键录制 **30 秒 9 关键帧样条电影大片**。

<p align="center">
  <img src="./assets/post_asi_utopia_3modes.jpg" alt="Post-ASI 浮空乌托邦三态昼夜实拍对比" width="760" />
</p>

---

## 🚀 本地运行 / Run Locally

无需安装任何依赖，直接克隆后用任意静态服务器（或现代浏览器直接打开）即可运行：

```bash
git clone https://github.com/LittleDragonMan/single-file-3d-lab.git
cd single-file-3d-lab
python -m http.server 8000
# 浏览器访问 http://localhost:8000
```

---

## 📄 开源协议 / License

本项目采用 [MIT License](./LICENSE) 开源，欢迎 Star、Fork 与二次创作！
