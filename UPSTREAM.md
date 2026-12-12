# Upstream provenance / 上游来源

## 来源版本

- Repository: https://github.com/patch-gg/pixelfx
- Commit: `5294518ce7c72e48b6100a744596e0acf57f2826`
- Commit timestamp: `2026-11-12T08:42:34Z`
- Package version: `0.3.1`
- Collection date: `2026-12-12`
- Original authors: Patch; adapted portions attributed to Hugo Duprez and rehan-remade in `NOTICE.md`.

## 收藏范围

原样保留：

- `skills/pixelfx/SKILL.md`
- `.claude-plugin/`
- `src/`
- `docs/`
- `LICENSE`、`NOTICE.md`
- `package.json`、`package-lock.json`、`.gitignore`
- 除下述修改外的 `tools/`、`gallery/`

上游 `README.md` 保存为 `README.upstream.md`，本仓库新增中文 `README.md` 和本来源记录。

未收录：

- 上游 `.git` 历史与原远程配置，本仓库使用独立历史。
- 上游 `.github/workflows/gallery.yml`：避免收藏仓库自动部署展示站点或触发构建。
- `gallery/fonts/PatchPixel-Regular.woff2`：上游单独保留所有权利，不属于 MIT；未复制或再分发。

## 本仓库改动

1. 新增中文使用说明 `README.md`。
2. 新增来源与版本说明 `UPSTREAM.md`。
3. 原英文说明重命名为 `README.upstream.md`，内容不变。
4. `gallery/style.css` 移除 Patch Pixel 的 `@font-face`，展示字体改为系统等宽字体。
5. `tools/build-gallery.mjs` 不再读取或嵌入被排除的字体；仍保留系统字体版本的展示页打包流程。

未修改原版 Skill、特效代码、渲染算法、质量检查规则或原作者标识。未安装或运行上游代码，未启用任何自动部署。

## 完整性检查

收藏后对每个文件与上述上游提交的本地快照进行 SHA-256 比对：除明确记录的两项修改、新增文档、重命名 README 和排除文件外，所有收录文件保持一致。此为文件完整性检查，不代表运行测试或视觉效果验收。

## 许可

MIT license and notices are preserved verbatim. This is a personal collection, not an official release and not an original implementation. See `LICENSE`, `NOTICE.md`, and `gallery/fonts/NOTICE.md` for original attribution and exclusions.
