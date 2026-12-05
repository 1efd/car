# McLaren F1 · 3D Interactive

一个基于 **Three.js** 的迈凯伦 F1 赛车 3D 交互展示页。纯深色极简视觉，支持 360° 旋转、滚轮缩放、右键平移，赛车自动旋转并与实时速度数字联动。全部代码集中在单个 `index.html` 中，无构建步骤、无前端框架。

**在线体验**：<https://37nvpb6xl9ibgwzqrwv.traesite.cn>

> 页面依赖 jsDelivr 加载 Three.js，访问时需保持联网。

## 功能特性

- **单文件交付**：HTML / CSS / JavaScript 全部内联，双击即可运行
- **3D 赛车模型**：程序化构建的 F1 赛车，含鼻锥、侧箱、Halo、前翼、尾翼、扩散器、悬挂、四轮与车手头盔，木瓜橙 + 碳黑涂装
- **品牌涂装**：Coca-Cola、VELO、Hilton、McLaren 标识均由 Canvas 实时生成，无外部图片依赖
- **交互控制**：左键拖拽 360° 旋转、滚轮缩放、右键平移、双指缩放/平移，带阻尼惯性
- **自动旋转**：加载后缓慢自转，鼠标/触摸交互时暂停，交互结束 3 秒后恢复
- **速度联动**：速度数字在 38–350 km/h 间循环跳变，数字带模糊拖影，旋转角速度与速度实时关联
- **响应式 UI**：左侧半透明 `McLaren` 大标题、右上角橙色渐变发光速度面板，适配 PC 与移动端
- **性能优化**：抗锯齿、DPR 上限、`THREE.LOD` 细节分层、移动端关闭实时阴影
- **外部模型支持**：预留 GLTF/GLB 加载管线，可替换为自定义赛车模型

## 快速开始

### 方式一：直接打开

```text
双击 index.html
```

### 方式二：本地静态服务器（推荐）

```bash
# Node.js
npx serve .

# 或 Python
python -m http.server 8080
```

访问 `http://localhost:8080`。

> 首次运行需要联网，从 jsDelivr 加载 Three.js 0.158.0 官方 CDN 资源；若网络受限，加载层会在 8 秒后给出提示。

## 技术栈

| 项目 | 说明 |
| --- | --- |
| 渲染核心 | [Three.js 0.158.0](https://threejs.org/)（ES Module + importmap） |
| 交互控制 | `OrbitControls`（官方 `examples/jsm`） |
| 模型加载 | `GLTFLoader`（预留） |
| 前端 | 原生 HTML / CSS / JavaScript，无 React / Vue |

> 说明：r148 起 Three.js 官方已移除 `examples/js` 下的 UMD 版控制器，因此使用同版本官方 ESM 模块，版本仍锁定在 `0.158.0`。

## 目录结构

```text
F1/
├── index.html   # 页面、样式、Three.js 场景与全部逻辑
└── README.md
```

## 使用自定义 GLB 模型

内置模型为程序化生成，便于开箱即用。若需替换为真实扫描/商用模型：

1. 将 `.glb` 文件放到 `index.html` 同级目录，例如 `mclaren-f1.glb`；
2. 打开 `index.html`，找到 `MODEL_URLS` 配置（约第 320 行）；
3. 取消对应注释：

```js
const MODEL_URLS = [
  './mclaren-f1.glb',
  // 'https://your-cdn.example.com/mclaren-f1.glb',
];
```

加载成功后会自动完成尺寸归一化（车长 5.7m）、水平居中、底部贴地、阴影与环境反射适配；加载失败会自动回退到内置模型，并显示底部提示。

## 常用自定义项

| 内容 | 位置 |
| --- | --- |
| 主色 / 背景色 | CSS `:root` 中的 `--bg`、`--papaya`；车漆材质 `MAT.papaya` |
| 速度曲线 | `SPEED_KEYS` 关键帧数组（时间 / km/h） |
| 自动旋转速度 | `updateSpin()` 中的 `0.18 ~ 1.0 rad/s` |
| 交互恢复时间 | `scheduleResume()` 中的 `3000` 毫秒 |
| 模型占屏比例 | `computeBaseDistance()` 中的 `fraction`（横屏 0.7 / 竖屏 0.9） |
| 标题与单位文案 | `.brand`、`.speed__unit` |

## 浏览器兼容性

- Chrome / Edge 最新版
- Safari 16.4+（需支持 import maps）
- iOS / Android 主流浏览器，支持触摸旋转与双指缩放

## 已知限制

- 内置赛车为程序化近似模型，并非官方 CAD 或商业扫描模型，细节与实车存在差异。
- CGTrader 等平台的免费模型需要登录后下载，无法直接热链，需自行获取并通过 `MODEL_URLS` 接入。
- 页面依赖 Three.js CDN，离线环境需将依赖改为本地文件。

## 说明

本仓库未附带开源许可证文件。如需商用，请自行补充 `LICENSE`，并确认 Three.js（MIT）及页面中出现的品牌标识使用授权。
