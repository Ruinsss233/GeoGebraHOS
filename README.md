# GeoGebra for HarmonyOS

用 ArkTS + ArkUI Canvas 原生实现的 GeoGebra 风格数学作图应用，界面为浅色「液态玻璃」风格：磨砂玻璃悬浮按钮、胶囊输入框、可上拉代数面板。应用名为 **GeoGeBraHOS**。

## 关于 GeoGebra 源码

- 目标仓库：<https://github.com/geogebra/geogebra>（官方 GeoGebra 源码，Java + GWT）。
- 首次尝试时开发机没有可用的公网出口，后来定位到真正原因：git 配置里残留了未运行的本地代理（`http.proxy=http://127.0.0.1:…`）。用 `git -c http.proxy= -c https.proxy=` 显式清空代理后即可直连 GitHub，已成功克隆仓库到 `D:\DSH\geogebra-src`（`--depth 1 --filter=blob:none --sparse`，`refs/heads/main` = `58065d34c06115adfafac84a93390f6e39c36799`），并按需稀疏拉取 `kernel/parser`、`kernel/commands`、`kernel/arithmetic` 等目录。
- 即使有源码，也无法直接编译到鸿蒙：GeoGebra 主体是 Java 桌面程序 + GWT 编译的 Web 前端，HarmonyOS 不提供 JVM / GWT 运行时，也没有可用的 WebView 嵌入方案来承载完整 GeoGebra（体量大、依赖 WebGL/Canvas 与浏览器 API）。
- 因此本工程采用「按 Java 源码移植语义 + 原生 ArkTS 重写内核」的路线：表达式语法、几何构造与命令分派参照官方实现重写，UI 用 ArkUI 的 Canvas 与液态玻璃组件实现。移植清单见下节。

### 从 Java 源码移植的构造（`kernel/commands` + `kernel/algos`）
Java 侧命令类大多只做参数检查与算法分派，真正的几何算法在 algos 中；因此移植时按「命令语义 + 几何定义」重写为 ArkTS，并保留 GeoGebra 的输入名称：

| 命令 | 参考的 Java 文件 | 移植后的几何语义 |
| --- | --- | --- |
| `Ray(A,B)` | `commands/CmdRay.java`、`algos/AlgoJoinPointsRay.java` | 起点 A、方向 A→B 的射线，绘制时由视口边界截断并画箭头 |
| `Polygon(A,B,C,…)` | `commands/CmdPolygon.java` | 顶点序列闭合多边形；鞋带公式算面积、边长求和算周长 |
| `Parallel(P, g)` | `commands/CmdOrthogonalLine.java`（平行分支） | 过 P 且与 g 同方向的直线 |
| `Perpendicular(P, g)` / `Orthogonal(P, g)` | `commands/CmdOrthogonalLine.java`、`algos/AlgoOrthoLinePointLine.java` | 过 P 且方向旋转 90° 的直线 |
| `LineBisector(A,B)` | `commands/CmdLineBisector.java` | 过 AB 中点、垂直于 AB 的直线 |
| `Distance(A,B)` / `Distance(P,g)` | `commands/CmdDistance.java`、`algos/AlgoDistancePointObject.java` | 两点距离或点到直线距离，作为数值对象并随图形移动实时更新 |
| `Circle(A,B,C)` | `commands/CmdCircle.java` | 三点外接圆（行列式求圆心与半径） |
| `Angle(A,B,C)` | `commands/CmdAngle.java` | ∠ABC 的有向角，`atan2` 计算后归一到 0–360° |
| `Area(P)` / `Perimeter(P)` | `commands/CmdArea.java`、`commands/CmdPerimeter.java` | 多边形的面积（鞋带公式）与周长，作为派生数值 |
| `Slope(g)` | `commands/CmdSlope.java` | 直线/线段/射线的斜率 |
| `Rotate(P,α,O)` / `Translate(P,v)` / `Reflect(P,g)` | `commands/CmdRotate.java`、`commands/CmdTranslate.java`、`commands/CmdMirror.java` | 旋转、平移、关于直线镜像得到的依赖点 |
| `Polygon(A,B,n)` | `commands/CmdPolygon.java`（正多边形分支） | 以 AB 为边、按边向量逐次旋转生成的正 n 边形 |

这些对象都参与依赖图（`parents` / `refId`）、级联删除、命中测试与代数面板描述；直线类对象新增 `lineMode` 区分「过两点 / 平行 / 垂直 / 中垂线」。

## 已实现的基本功能

### 表达式引擎（自研）
- 四则运算、幂（右结合）、一元正负号、括号嵌套、隐式乘法（`2x`、`x(x+1)`、`2sin(x)`）
- 绝对值 `|x|`、根号 `√x`、上标 `x²`、`x³`、常量 `pi` / `π` / `e`
- 40+ 内置函数：`sin cos tan cot sec csc asin acos atan sinh cosh tanh sqrt cbrt abs exp ln log log2 log10 floor ceil round sign min max atan2 mod pow nroot hypot …`
- 省略括号写法：`sin x`、`sinx`、`2sin(x)`
- 自定义函数与函数复合：`f(x)=sin(x)`、`g(x)=f(x)+1`
- 中文错误提示：`缺少右括号`、`未知变量或函数：…`、`表达式不完整` 等

### 作图对象
- 函数曲线 `f(x)=…` / 隐式 `sin(x)`（自动命名 f、g、h…）
- 自由点 `A=(2,3)`、坐标输入 `(2, 3)`
- 数值与参数滑块 `a=2`（代数面板中可拖动，驱动依赖对象实时更新）
- 线段 `Segment(A,B)`、直线 `Line(A,B)`、射线 `Ray(A,B)`、圆 `Circle(A,B)` / `Circle(A,2)`、中点 `Midpoint(A,B)`
- 多边形 `Polygon(A,B,C,…)`（面积/周长显示在代数面板）
- 平行线 `Parallel(P,g)`、垂线 `Perpendicular(P,g)`、中垂线 `LineBisector(A,B)`
- 距离 `Distance(A,B)` / `Distance(P,g)`、角度 `Angle(A,B,C)`、面积 `Area(P)`、周长 `Perimeter(P)`、斜率 `Slope(g)`
- 变换 `Rotate(P,α,O)`、`Translate(P,v)`、`Reflect(P,g)`：结果点是依赖对象，拖动原点/中心时实时跟随
- 三点外接圆 `Circle(A,B,C)`、正多边形 `Polygon(A,B,n)`（3 ≤ n ≤ 40）
- 交点 `Intersect(f,g)`，以及工具点按求交（曲线/直线/圆两两求交，含多解）；**绘图时自动探测交点**（GeoGebra 行为，可在右上角交点圆钮开关）
- 解方程 `Solve(x^2-4=0)` / `Solve(t^2-4=0, t)`：实根列表显示在代数面板，并在 x 轴上画出根的位置；参数滑块变化后解实时重算
- 小写字母自动成为变量滑块：输入 `a x + b` 会自动补出 `a`、`b` 两个参数滑块
- 级联删除：删除被依赖对象时自动清理依赖它的图形

### 画布与交互
- 自适应网格（1/2/5 × 10ⁿ）、坐标轴与刻度（13px 字号、4/2.2vp 主次刻度线）、浅色渐变背景
- 单指平移、双指以中点为锚缩放、右上角 `+ / − / 重置 / 网格 / 自动交点` 玻璃圆钮
- 「移动」工具可拖动自由点，拖动时依赖图形实时重算
- 工具坞 7 个玻璃按钮：移动、点、线段、直线、圆、交点、删除；快捷胶囊另有射线/多边形/中垂线/距离/角度/旋转/正六边形/外接圆示例
- 交点/中点等派生点会直接标注坐标：点旁显示 `A(-1.41, 2)`，并向 x、y 轴画细虚线，位置一目了然
- 代数面板：对象列表（表达式、当前值、派生值说明、错误提示）、显示/隐藏、删除、数值滑块、清空
- 快捷示例胶囊：`sin(x)`、`x^2`、`1/x`、`sqrt(x)`、`a=1`、`(2, 3)`、`射线`、`多边形`、`中垂线`、`距离`、`角度`、`旋转`、`正六边形`、`外接圆`、`解方程`（打开求解面板）、`解三角形`（打开三角形面板）
- 液态玻璃悬浮层：每个浮层是整屏 `Stack({ alignContent })` 的一层（分别贴顶部 / 右侧 / 底部），因此不会互相遮挡；界面图标全部使用 GeoGebra 官方 SVG 文件；顶部与底部按 `getWindowAvoidArea` 避让状态栏与手势条
- 设置面板（顶部齿轮）：关于与署名「移植 By Ruinsss」、「功能一览」七组内置说明（表达式与函数、几何作图工具、几何命令、交点与派生点、解方程、解三角形、视图与交互）、显示网格 / 自动交点开关、**坐标轴字号与交点字号步进器（9–20，实时重绘）**、重置视图、清空全部
- 画布空白时不显示任何灰色提示文字，视为干净坐标系
- 解方程面板与解三角形面板：底部玻璃弹层，输入条件后直接计算并显示结果，三角形可一键画到画布

## 输入语法速查

| 输入 | 结果 |
| --- | --- |
| `sin(x)` / `sin x` / `sinx` | 函数 f |
| `f(x)=x^2-2` | 命名函数 f |
| `x²-1` | 上标写法 |
| `a=2` | 数值 a，附滑块 |
| `A=(2,3)` | 点 A |
| `(2,3)` | 自动命名的点 |
| `Segment(A,B)` | 线段 |
| `Line(A,B)` | 直线 |
| `Ray(A,B)` | 射线（起点 A） |
| `Polygon(A,B,C)` | 多边形 |
| `Parallel(P,g)` | 过 P 平行于 g 的直线 |
| `Perpendicular(P,g)` | 过 P 垂直于 g 的直线 |
| `LineBisector(A,B)` | AB 的中垂线 |
| `Angle(A,B,C)` | ∠ABC（数值） |
| `Area(P)` / `Perimeter(P)` | 多边形面积 / 周长 |
| `Slope(g)` | 直线斜率 |
| `Rotate(P,90,O)` | 绕 O 旋转 90° 的点 |
| `Translate(P,v)` | 平移得到的点 |
| `Reflect(P,g)` | 关于直线 g 的镜像点 |
| `Distance(A,B)` / `Distance(P,g)` | 两点距离 / 点到直线距离（数值） |
| `Circle(A,B)` / `Circle(A,2)` / `Circle(A,B,C)` | 圆（过点 / 半径 2 / 三点外接圆） |
| `Polygon(A,B,n)` | 正 n 边形（n = 3…40） |
| `Midpoint(A,B)` / `Midpoint(s)` | 中点（两点或线段） |
| `Intersect(f,g)` | 交点 |
| `Solve(x^2-4=0)` / `Solve(t^2-4=0, t)` | 解方程（实根，绘制在 x 轴上） |
| `Point(1,2)` | 点 |

### 解方程：`Solve(...)`

微软的 Math Solver（Maths）是闭源商业软件，没有可下载的源码，因此不存在"移植它的解方程逻辑"这条路；这里按 GeoGebra 的 `CmdSolve` / `AlgoRoots` 思路自行实现了等价能力（`core/Solver.ets`）：

| 能力 | 做法 |
| --- | --- |
| 线性 / 二次方程 | 直接公式求解，二次判别式 < 0 时报告复根个数 |
| 三次及以上多项式 | 先用 AST 提取多项式系数，再用 Durand-Kerner 迭代求全部复根，筛出实根并做牛顿抛光 |
| 三角、指数、有理方程 | 在 `[-60, 60]` 采样 4000 点找符号变化，再二分 70 次；根去重后排序 |
| 恒等式 / 无解 | `x = x` 报「任意 x 都是解」；无实根时区分「无实根」与「无实根（N 个复根）」 |
| 参数方程 | `Solve(a*x-2=0)` 会自动补出滑块 `a`，拖动滑块后解实时重算 |
| 任意未知量 | `Solve(t^2-4=0, t)`，内部把 `t` 重命名为解析器的自变量槽 |
| 可视反馈 | 每个实根在 x 轴上画一个菱形标记，第一个根旁标注 `x = 值`；代数面板显示解集 |

### 解方程面板

底部快捷胶囊「解方程」不再只是把命令塞进输入框，而是打开一个专用面板：

- **方程**输入框（默认 `x^2 - 4 = 0`），**未知量**输入框（单字母，默认 `x`）
- 点「求解」后，面板内直接显示解集（如 `x = -2, 2`、`无实根（2 个复根）`、`任意 x 都是解`），失败时用红色提示具体原因（缺等号、未知量不合法等）
- 同一个方程也会加入画布与代数面板，根以菱形标在 x 轴上；参数方程会自动补滑块，拖动滑块时面板与画布同步刷新

### 解三角形面板

底部快捷胶囊「解三角形」打开专用面板，包含三种经典情形，输入后点「计算」：

| 标签 | 已知 | 解析方式 |
| --- | --- | --- |
| SSS 三边 | 边 a、b、c | 余弦定理求三个角，赫伦公式求面积 |
| SAS 两边夹角 | 边 b、c 与夹角 A | 余弦定理求第三边，再求其余两角 |
| ASA 两角夹边 | 角 A、B 与边 c | 内角和求 C，正弦定理求 a、b |

结果统一给出三条边、三个角（度）、面积、周长、外接圆半径 R 与内切圆半径 r；点「画到画布」会在画布上生成三个顶点与一个多边形，并自动把视口缩放到这个三角形。校验包含正数检查、三角形不等式、角度范围和内角和。实现位于 `core/Triangle.ets`。

代数面板中解对象与其它对象一样可以隐藏、删除；`Solve(...)` 也出现在快捷胶囊里（`解方程`、`解三角`）。

### 坐标系：移植 GeoGebra 的坐标轴与网格算法
坐标轴与网格不再用"固定 80px 目标步长"的自写逻辑，而是按 GeoGebra 的 Java 实现重写（`core/Scene.ets`）：

| GeoGebra 源码 | 移植到 ArkTS 的规则 |
| --- | --- |
| `EuclidianView.setAxesIntervals` | 主刻度间距 `maxPix = 100`：`units = 100 / scale`，`exp = floor(log10(units))`，再按 1/2/5 × 10^exp 取整，所以刻度间距始终落在 40–100vp |
| 同上 | 次刻度间距 = 主刻度间距 / 2（`axesTickInterval`） |
| `EuclidianStyleConstants.DEFAULT_GRID_DIST_FACTOR` | 网格线间距 = 主刻度间距（factor = 1），画在轴线上时跳过（±2px） |
| `DrawAxis.drawXTicksLinear` / `drawYticksLinear` | 主刻度 3vp、次刻度 1.6vp；标签按 `unitsPerLabel = nextPrettyNumber(标签宽 / 刻度间距)` 抽稀，避免相邻数字重叠 |
| 同上 | 数字按 `labelNo × 间距` 计算，`maxFractionDigits = max(-exp, 2)`，超过 1e6 / 小于 1e-6 时用 `0.##E0` 科学计数 |
| `DrawAxis.drawZero` | 原点处的 0 单独绘制一次（左下方），其余刻度不画 0 |
| `DrawAxis.drawAxes` | 箭头为 GeoGebra 默认的空心折线箭头；坐标轴不在视口内时不画该轴的刻度与数字（不再把文字硬夹到屏幕边缘） |
| `DrawGrid.drawCartesianGrid` | 网格只画主刻度线，`GRID_CARTESIAN` 语义一致 |

### 图标：直接使用 GeoGebra 的原始 SVG
工具坞与缩放的图标不再是自绘线条，而是把官方仓库里的 `source/shared/common/src/main/resources/org/geogebra/common/icons/svg/web/toolIcons/*.svg` **原样复制**到 `entry/src/main/resources/rawfile/icons/`，用 `Image($rawfile('icons/mode_xxx.svg'))` 渲染：

| 界面位置 | 使用的 GeoGebra 图标 |
| --- | --- |
| 移动 / 点 / 线段 / 直线 / 圆 / 交点 / 删除 | `mode_move.svg`、`mode_point.svg`、`mode_segment.svg`、`mode_line.svg`、`mode_circle.svg`、`mode_intersect.svg`、`mode_delete.svg` |
| 放大 / 缩小 | `mode_zoomin.svg`、`mode_zoomout.svg` |
| 设置 / 重置 / 网格 / 提交 | `menu_settings.svg`、`menu_reset.svg`、`menu_grid.svg`、`menu_check.svg` |
| 显示·隐藏 / 键盘 / 关闭 / 清空 | `menu_eye.svg`、`menu_keyboard.svg`、`menu_clear.svg`、`menu_clear.svg` |
| 代数 / 空态 / 品牌 | `menu_algebra.svg`、`menu_functions.svg`、`ggb_logo.svg` |
| 备选（已拷入工程） | `mode_ray.svg`、`mode_polygon.svg`、`mode_showhideobject.svg`、`mode_showhidelabel.svg`、`menu_backspace.svg` |

所有界面图标都来自 `source/shared/common/src/main/resources/org/geogebra/common/icons/svg/web` 下的原始文件（`toolIcons/`、`matDesignIcons/ev/`、`matDesignIcons/contextMenu/`、`menu_icons/`、`keyboard/`、`header/`），不再使用自绘 `Path`——真机反馈的"圆钮里出现偏左上小方块"正是 `Path` 路径渲染不稳导致的，换成 SVG `Image` 后图标由图形自身 viewBox 居中缩放。工具按钮 44vp / 图标约 0.86 倍（≈38vp），右栏圆钮 50vp / 图标 30vp，提交钮 52vp / 图标 27vp，代数面板行图标 26vp，胶囊图标 23vp。

### 设置菜单

顶部齿轮打开底部「设置」面板：关于卡片（`ggb_logo` + **GeoGeBraHOS** + **移植 By Ruinsss** + 版本 1.0.0 + 能力简介）、显示网格与自动交点两个开关（与右栏圆钮状态联动）、重置视图、清空全部对象，以及右上角关闭。面板与代数/键盘面板互斥，打开时画布点击不再落点。

### 计算器式表达式输入
输入框左侧的键盘图标可打开「表达式输入」面板，分三个页签，覆盖 GeoGebra 计算器的常用符号与变量：

- **123**：数字、小数点、`÷ × − + = ( )`、`x`、`^`、`π`、`√`、`e`
- **f(x)**：`sin cos tan ln asin acos atan log`、`x² x³ √ abs |x|`、`π eˣ`、`min max mod 1/x round floor ceil`、逗号与右括号
- **变量**：`a`–`z` 全部小写字母（输入后自动补出同名参数滑块）、`π ( ) ⌫`

底部为「清空」与「完成并作图」，顶部实时显示当前表达式；也可以直接点输入框用系统键盘输入。

## 工程结构

```
GeoGebraHOS/
├─ AppScope/                        应用级配置与图标
├─ entry/
│  └─ src/main/
│     ├─ ets/
│     │  ├─ entryability/EntryAbility.ets
│     │  ├─ core/Expr.ets           词法/语法分析 + AST 求值
│     │  ├─ core/Model.ets          对象模型、命令、依赖与求交
│     │  ├─ core/Viewport.ets       世界坐标 ↔ 屏幕坐标
│     │  ├─ core/Scene.ets          Canvas 绘制（网格/轴/曲线/图形）
│     │  ├─ core/Solver.ets         解方程（多项式 + 数值求根）
│     │  ├─ core/Triangle.ets       解三角形（SSS / SAS / ASA）
│     │  ├─ ui/Theme.ets            液态玻璃设计令牌
│     │  ├─ ui/Icons.ets            24×24 矢量图标路径
│     │  ├─ ui/Glass.ets            玻璃面板/圆钮/胶囊/工具按钮
│     │  └─ pages/Index.ets         主界面、手势、工具与代数面板
│     ├─ resources/
│     │  ├─ rawfile/icons/           GeoGebra 官方 SVG 图标（原样拷贝）
│     │  └─ base/                    字符串、颜色、启动图、路由
│     └─ module.json5
├─ build-profile.json5              API 26，debug/release
├─ oh-package.json5
└─ hvigorfile.ts
```

## 构建

环境：DevEco Studio（build `DS-261.23567.138.36.2600821`）+ OpenHarmony SDK API 26（`D:\DevEco Studio\sdk`）。命令行构建：

```powershell
cd D:\DSH\GeoGebraHOS
$env:DEVECO_SDK_HOME='D:\DevEco Studio\sdk'
$env:NODE_HOME='D:\DevEco Studio\tools\node'
& 'D:\DevEco Studio\tools\node\node.exe' 'D:\DevEco Studio\tools\hvigor\bin\hvigorw.js' `
  --mode module -p product=default -p buildMode=debug assembleHap --no-daemon
```

产物：`entry\build\default\outputs\default\entry-default-unsigned.hap`（约 762 KB）。

也可直接用 DevEco Studio 打开工程根目录，同步后运行。

> 说明：工程未配置签名（`build-profile.json5` 中 `signingConfigs` 为空），因此构建产物是 unsigned HAP。安装到真机需在 DevEco Studio 里配置自动签名（需登录华为开发者账号）或使用自有证书与 Profile。

## 验证情况

- `hvigor assembleHap` 构建通过（"BUILD SUCCESSFUL in 26 s 860 ms"，HAP 915,989 B），无 ArkTS 错误；仅两条提示：未配置签名、`TextInputController` 的系统能力提示。
- 核心逻辑单元测试（把 `core/*.ets` 原样复制为 `.ts`，用 SDK 自带 tsc 编译后在 Node 中运行）：**35 项基础 + 27 项命令 + 11 项自动交点/变量 + 16 项新命令 + 15 项解方程 + 23 项解三角形 = 127 项全部通过**。覆盖解析、求值、隐式乘法、上标与根号、函数复合、命令、求交、滑块依赖、命中测试、级联删除、视口缩放锚点、射线端点、多边形面积/周长、平行/垂直/中垂线、距离、三点外接圆、角度、正多边形、旋转/平移/反射、`Area`/`Perimeter`/`Slope` 派生值、线段中点与级联删除；解方程覆盖一次/二次/三次/双重根/因式分解/三角/有理/恒等式/参数滑块/自定义未知量/缺 `=` 报错；解三角形覆盖 SSS/SAS/ASA 的角度与面积、半径、顶点坐标、三角形不等式与角度非法输入、全角数字解析。
- 绘制层用 Mock Canvas 上下文跑通 **13 种场景**（空白画布、多函数、点线圆、交点坐标标注、射线+多边形、拖拽环、待选环、关网格、极端视口尺寸），无异常调用。
- 真机回归：用户已安装多版并截图反馈——第一轮「浮层互相遮挡、图标实心黑块」、第二轮「图标太小、缺少计算器输入」、第三轮「坐标轴数字太小、交点要手动加、名称仍是 GeoGebra」、第四轮「图标未居中且太小、需要设置菜单」均已修复并进入本版；第五轮「交点坐标要直接显示、解方程与解三角形要有内置界面」已在本次实现（坐标标注 + 两个专用面板）。
- 本机 `hdc list targets` 为空、且未安装模拟器镜像，因此**尚未在真机/模拟器上做自动化运行验证**；UI 的最终观感需在设备上确认。

## 已知限制与后续

- 无持久化：退出应用后图形不保留（下一步可接 `PersistentStorage` 或关系型数据库）。
- 未实现 `.ggb` 文件导入导出、GeoGebra 命令全集、3D 视图、统计与微积分。
- 函数仅支持单变量 `x`，暂不支持参数方程、极坐标、分段函数。
- 交点数值求解基于采样 + 二分，极端密集交点可能漏解；自动交点最多 48 个、对象超过 40 个时暂停探测。
- `Solve` 只给实根列表（复根仅报个数），不展开逐步推导；非多项式方程在 `[-60, 60]` 内搜索，范围外的根会漏；`Solve` 的第二参数目前只接受单个字母的未知量。
- `Polygon(A,B,n)` 正多边形的顶点按边向量旋转生成，是构造时的快照（拖动 A/B 不会让整个正多边形保持正多边形）；`Parallel` / `Perpendicular` 目前要求第二个参数是已存在的直线、线段或射线。
- 自动补全的变量滑块范围固定为 −5…5、步长 0.1；`Angle` 只返回数值，尚未画角度弧与角标。
- Java 侧的 `kernel/algos/generic` 算法（如 `AlgoIntersectLineConic`、`AlgoPolygon`）只移植了必要语义，未做逐行转译；`.ggb` 的 XML 解析器与 GeoGebra 的 CAS / 脚本引擎未移植。
- 未做深色模式与横屏专门适配。
