# PixelFX Skills · 像素游戏特效收藏

本仓库是 [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) 的个人收藏与中文使用入口，**不是原创特效项目，也不是官方发布**。原作者为 **Patch**，部分代码改编自 Hugo Duprez / Sprite Fusion 和 rehan-remade / Hollow Crown，具体见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。

收录原版 **pixelfx Skill** 及其配套源码、渲染工具和文档。上游只有 **1 个 Skill**，不是 244 个 Skill；244 指配套的像素特效数量。

## 已收录内容

| 路径 | 内容 |
| --- | --- |
| [skills/pixelfx/SKILL.md](skills/pixelfx/SKILL.md) | 原版 Skill，逐字保留 |
| `.claude-plugin/` | 原版 Claude Code 插件配置，保留作者信息 |
| `src/core/` | 像素绘制、粒子、光照与角色动作等核心代码 |
| `src/fx/` | 火焰、爆炸、冰、雷电、魔法、天气、UI、转场等现成特效 |
| `tools/` | 查找、生成、渲染、导出精灵表和质量检查工具 |
| [docs/CATALOG.md](docs/CATALOG.md) | 特效完整目录 |
| [docs/AUTHORING.md](docs/AUTHORING.md) | 编写新特效的接口和质量要求 |
| `gallery/` | 本地特效浏览页面，改用系统字体 |
| [README.upstream.md](README.upstream.md) | 上游原始英文说明，不做改写 |
| [UPSTREAM.md](UPSTREAM.md) | 来源版本、收藏范围和本仓库改动说明 |

## 为什么不只复制 SKILL.md？

Skill 负责指导 AI 如何找特效、改配色、导出和制作新特效，本身不包含完整引擎。它会调用 `tools/render.mjs`、`tools/check.mjs` 等工具，并读取 `src/`、`docs/`。因此本仓库保留配套文件，避免只有说明书、没有实际工具。

## 使用方式

以下是给你后续手动使用的命令；收藏过程中未自动安装依赖、未执行上游脚本、未把 Skill 安装到本机 AI 工具。

### 方式一：克隆仓库，让 AI 在仓库内工作（推荐）

先准备 **Node.js 18 或更新版本**。PNG 渲染与精灵表导出使用 Node 内置功能；GIF / MP4 预览另需 FFmpeg。静态展示页的打包工具需要项目的开发依赖。

```bash
git clone https://github.com/0xnullfeng/pixelfx-skills.git
cd pixelfx-skills
```

用支持本地读写和命令执行的 AI 编程工具打开整个仓库，然后发送：

> 请先阅读 skills/pixelfx/SKILL.md 和 docs/AUTHORING.md，在本仓库内工作。先检查 Node 环境，再查找并渲染一个蓝色火焰和一个冰霜爆发特效，给我看预览。不要直接发布游戏，也不要安装全局软件。

### 方式二：安装到 Claude Code

在 Claude Code 中使用本收藏仓库作为插件来源：

```text
/plugin marketplace add 0xnullfeng/pixelfx-skills
/plugin install pixelfx@pixelfx
```

或者把本仓库的 `skills/pixelfx` 目录复制到 `~/.claude/skills/pixelfx`。只安装 Skill 时仍需配套仓库：请让 AI 在克隆后的本仓库里工作。原版 Skill 在找不到 `tools/render.mjs` 时，会提示克隆原作者仓库；这是上游行为，本收藏没有改动。

如果已经安装过官方的 `pixelfx` 插件，不要重复安装同名收藏版，直接使用已有 Skill 配合本仓库即可。

### 几个常用命令

以下命令在仓库根目录执行：

```bash
# 搜索现成特效
node tools/list.mjs frost

# 输出火焰特效的联系表 PNG
node tools/render.mjs fire/torch

# 导出冰霜爆发透明 PNG 精灵表和 JSON
node tools/render.mjs ice/frost-nova --sheet

# 导出动画预览（需要 FFmpeg）
node tools/render.mjs fire/torch --gif

# 质量检查
node tools/check.mjs fire/torch

# 浏览本地特效库（启动本地 HTTP 服务）
node tools/serve.mjs
```

本地服务默认使用 8080 端口，浏览器打开 `http://localhost:8080/gallery/`。原版服务会按 Node 默认行为监听网络接口，不是仅绑定回环地址；只在可信网络中启动，不要把服务暴露到公网。

渲染输出默认进入 `records/`，精灵表可用于 Godot、Unity 等游戏引擎。具体参数和导入要求以原版 Skill / 英文说明为准。

## 可以向 AI 提的需求

- 给法师做一个蓝色火球，包含蓄力、释放和命中反馈。
- 找几个金币拾取闪光效果，换成我的游戏配色。
- 把冰系特效导出为 Godot 可用的透明精灵表。
- 这个攻击效果太轻飘，增加命中停顿、震屏和碎屑。
- 先生成几个不同草稿，渲染后逐帧检查，再保留最好的版本。

## 许可与边界

- 代码和特效沿用上游 **MIT** 许可；再分发时必须保留版权与许可声明。
- 保留上游 `NOTICE.md` 中的第三方来源说明。
- 上游 `gallery/fonts/PatchPixel-Regular.woff2` **不属于 MIT 许可**，本仓库不收录该字体；展示页改用系统等宽字体，构建脚本不再嵌入它。原版字体说明仍保留用于溯源。
- 这是个人收藏快照，不自动同步上游。建议关注原仓库更新和问题反馈。
- 未对 244 个特效做运行验证；本次仅检查文件完整性、来源和许可，以及本仓库与上游的差异。
- Skill 内包含发布到 Patch 的可选流程；收藏或安装 Skill 不等于授权 AI 自动安装软件或发布内容。使用时仍应由你明确决定。

## 原始来源

- 原项目：https://github.com/patch-gg/pixelfx
- 原版 Skill：https://github.com/patch-gg/pixelfx/blob/5294518ce7c72e48b6100a744596e0acf57f2826/skills/pixelfx/SKILL.md
- 本次收藏基准：`5294518ce7c72e48b6100a744596e0acf57f2826`（v0.3.1）
