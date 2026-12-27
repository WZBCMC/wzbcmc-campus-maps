# wzbcmc-campus-maps

温州商学院 Minecraft 社团（WZBC MC）校园复建新版 2D / 3D 地图数据包仓库，供官网仓库 [WZBCMC/wzbcmc-site-v5](https://github.com/WZBCMC/wzbcmc-site-v5) 集成打包与校验使用。

## 当前版本

| 字段 | 值 |
| --- | --- |
| 批号（`build`） | `047-v8` |
| 数据目录 | `047-v8/` |
| 文件总数 | `3,184`（含原始资源与 `.br` / `.gz` 预压副本） |
| 总大小 | `239,559,145` bytes（约 `228.46 MiB`） |
| 整包摘要（`SHA256SUMS` SHA-256） | `e389eb842da2d498a95890c55b4d1e4212d3c09d4da57faa09b2e660d4177121` |

上述批号、文件数与摘要与 `WZBCMC/wzbcmc-site-v5` 中的 `infra/maps/release.json` 严格对齐。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `047-v8/` | `047-v8` 完整 2D / 3D 地图成品包根目录（直接包含 `manifest.json`、2D 四天色瓦片、`chunks/`、`shell/`、`textures/`、`sample/` 等） |
| `checksums/047-v8.SHA256SUMS` | 外置逐文件 SHA-256 校验清单（LF 换行，共 3,184 行） |
| `.gitattributes` | 全仓禁用文本换行符转换（`* -text`），保证 Windows / Linux 检出字节与摘要一致 |
| `NOTICE` | 版权与使用边界声明 |

## 使用方式

在官网源码仓库（`WZBC-Web`）之外浅克隆本仓库：

```bash
git clone --depth=1 https://github.com/WZBCMC/wzbcmc-campus-maps.git
```

随后在 `WZBC-Web` 仓库根目录（Node.js 24 环境，已配置所需的 `PUBLIC_*` 构建环境变量）执行校验、集成打包与 SEO 后处理：

```bash
# 1. 校验地图包结构、文件清单与 release.json 摘要
node infra/maps/verify-artifacts.cjs <maps-repo>/047-v8

# 2. 连同地图打包到仓库与地图包之外的全新目录
node infra/demo/package.cjs --maps <maps-repo>/047-v8 --output <OUT>

# 3. 执行 SEO 后处理
node infra/seo/optimize.cjs <OUT>/wwwroot
```

## 目录纯净性约束

`047-v8/` 目录必须始终保持纯净，仅存放离线构建产出的正式数据包文件：

- 切勿将 `README.md`、`NOTICE`、`.git/`、外置 `SHA256SUMS` 或任何隐藏文件、临时文件放进 `047-v8/` 内部；
- `WZBC-Web` 的 `verify-artifacts.cjs` 与 `package.cjs` 会严格枚举包根内全部文件并核对数量、白名单路径与整包 SHA-256，任意多余文件或换行符改动都会导致校验失败。

## 版权与授权声明

**All Rights Reserved（保留全部权利）。**

本仓库中的校园复建模型、2D / 3D 渲染瓦片、贴图与相关数据包归温州商学院 Minecraft 社团（WZBC MC）及原作者保留全部权利，仅限社团内部维护与官网非商业展示使用。未经权利人事先明确授权，禁止用于商业用途或进行二次分发。本仓库不适用 MIT 许可证，详见 [NOTICE](NOTICE)。
