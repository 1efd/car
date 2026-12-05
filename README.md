# McLaren F1 · 3D Interactive

基于 **Three.js** 的赛车 3D 交互展示页：赛车静置于紫色霓虹隧道中缓慢旋转，点击「启动」后镜头丝滑切到车尾第三视角，赛车在通道中加速跑动，轮胎随车速滚动、灯带向后掠过。纯深色科技风，无前端框架、无构建步骤。

**在线体验**：<https://37nvpb6xl9ibgwzqrwv.traesite.cn>

> 页面依赖 jsDelivr 加载 Three.js 与模型，访问时需保持联网。

## 功能特性

- **紫色霓虹隧道**：方截面通道，四角通长灯带 + 每 8 米一道矩形门框 + 侧壁/地面网格线，全部由 `InstancedMesh` 合批渲染
- **展示态**：赛车停在通道中央缓慢自转，速度表为 0，镜头可自由环绕
- **启动流程**：点击「启动」→ 1.5 秒镜头平滑转到车尾第三视角 → 镜头到位后开始加速，4.2 秒内 0 → 350 km/h
- **自由第三视角**：镜头到位后不锁定，可随时拖拽环绕、滚轮缩放，驾驶中也能观察车身
- **平滑停车**：点「停止」后按 4 秒 smoothstep 曲线减速，隧道灯带同步变慢、变暗，完全停稳后镜头再回到展示视角
- **车轮滚动**：GLB 已拆分为 `BODY + WHEEL_FL/FR/RL/RR`，行驶时按 `ω = v / r` 滚动，高速限幅避免频闪
- **速度面板**：紫色渐变数字 + 发光 + 跳变模糊拖影，与车速实时联动
- **性能优化**：抗锯齿、DPR 上限、隧道合批、Draco 压缩模型、移动端关闭实时阴影

## 快速开始

模型通过 `fetch` 加载，**必须使用静态服务器**（直接双击 `index.html` 会被浏览器 CORS 拦截，导致模型加载失败）。

```bash
# Node.js
npx serve .

# 或 Python
python -m http.server 8080
```

访问 `http://localhost:8080`。

## 技术栈

| 项目 | 说明 |
| --- | --- |
| 渲染核心 | [Three.js 0.158.0](https://threejs.org/)（ES Module + importmap） |
| 交互控制 | `OrbitControls`（官方 `examples/jsm`） |
| 模型加载 | `GLTFLoader` + `DRACOLoader` |
| 前端 | 原生 HTML / CSS / JavaScript，无 React / Vue |

> r148 起 Three.js 官方移除了 `examples/js` 下的 UMD 版控制器，因此使用同版本官方 ESM 模块，版本锁定 `0.158.0`。

## 目录结构

```text
F1/
├── index.html          # 页面、样式、Three.js 场景与全部逻辑
├── models/
│   └── mclaren.glb     # Draco 压缩模型（BODY + 四个 WHEEL 节点，约 3.5 MB）
└── README.md
```

## 模型说明

- 车长归一化为 **4.6 m**，长轴沿 +X，底部贴地，居中于隧道
- GLB 由 Blender 从源模型拆分后导出：车身 `BODY`，四轮 `WHEEL_FL / WHEEL_FR / WHEEL_RL / WHEEL_RR`，节点原点位于轮心
- 页面加载后自动收集名称以 `WHEEL_` 开头的节点用于滚动；若替换的模型没有这些节点，车轮将保持静止

### 替换模型

把新的 `.glb` 放到 `models/` 并修改 `MODEL_URLS` 中的路径即可。若希望车轮转动，需在建模软件中把四个车轮拆成独立对象、原点置于轮心，并命名为 `WHEEL_*`。

## 常用自定义项

| 内容 | 位置 |
| --- | --- |
| 隧道灯带颜色 | `tunnelOrange` / `tunnelWhite` 的 `color`，以及 `TUNNEL_COLOR_SLOW / TUNNEL_COLOR_FAST` |
| 隧道间距 / 段数 | `TUNNEL_SPACING`、`TUNNEL_SEGMENTS` |
| 最高车速 | `MAX_SPEED`（默认 350 km/h） |
| 加速时长 | `LAUNCH_DURATION`，曲线为 `Math.pow(k, 1.7)` |
| 减速时长 | `STOP_DURATION`（默认 4 秒，低速按比例缩短） |
| 第三视角机位 | `CHASE_POS`（位置）与 `CHASE_TARGET`（注视点，必须与控制器目标一致） |
| 镜头过渡时长 | `camState.dur`（1.5 秒） |
| 车轮半径 | `WHEEL_RADIUS`（0.33 m，影响滚动速度） |
| 速度面板样式 | `.speed__value` 渐变与 `updateSpeed()` 中的模糊滤镜 |
| 模型占屏比例 | `computeBaseDistance()` 中的 `fraction` |

## 浏览器兼容性

- Chrome / Edge 最新版
- Safari 16.4+（需支持 import maps）
- iOS / Android 主流浏览器，支持触摸旋转、双指缩放与平移

## 已知限制

- 模型为黑紫涂装的公路超跑造型，并非迈凯伦 F1 实车，涂装与细节和真实赛车存在差异
- 模型约 3.5 MB，首次加载受网络影响；CDN 不可用时会提示刷新
- 本地必须通过静态服务器访问，`file://` 无法加载 GLB
- `index.html` 中仍保留程序化赛车的构建代码作为历史实现，但默认永久隐藏，不会出现在页面上

## 说明

本仓库未附带开源许可证文件。如需商用，请自行补充 `LICENSE`，并确认 Three.js（MIT）及模型素材的使用授权。
