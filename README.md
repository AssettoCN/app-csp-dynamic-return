# 分段计时（Dynamic Return）

在单车离线练习中标记起终点，反复返回起点练习同一段赛道并比较用时。

这是 Assetto Corsa（神力科莎）Custom Shaders Patch（CSP）Lua 应用的中文独立版。

## 安装方式

可通过 OpenShelf 游戏内伴侣一键热装（[商店详情页](https://openshelf.acmods.cn/apps/csp-dynamic-return)）。如需使用 ZIP 安装，请按以下步骤操作。

1. 从 [Releases](https://github.com/AssettoCN/app-csp-dynamic-return/releases/tag/v0.8.1-cn.1) 下载 `app-csp-dynamic-return-v0.8.1-cn.1.zip`。请使用发布附件中的安装包。
2. 把 ZIP 拖入 Content Manager 确认安装，或将包内的 `apps/` 解压到游戏根目录。安装后，`assettocorsa/apps/lua/csp-dynamic-return/` 下应直接包含 `manifest.ini`、`csp-dynamic-return.lua`、`icon.png` 和 `LICENSE`，其余文件保持原有相对路径。
3. 进入赛道，在右侧应用栏中打开「分段计时」。独立目录 `csp-dynamic-return` 可避免覆盖 CSP 自带的 `DynamicReturn`。使用 OpenShelf 伴侣时请安装 CSP 0.3.x（基线 0.3.1 build 4302+）。

## 使用说明与设置项

进入离线单车练习，在「分段计时」的设置中绑定「标记键」。线上场次隐藏窗口，场次还需允许重置车辆。

- **划分区间**　经过起点时按标记键保存车辆状态，在终点再按一次。起点状态保存完毕后再标记终点。
- **反复练习**　按住标记键回到起点，松开开始下一次练习。窗口显示当前用时、最佳和上次成绩，鼠标移入后可查看操作提示。
- **保存与重置**　打开「区间」并点击「保存区间」，之后可在同一车辆和赛道下选回。点击「重置」可重新划分区间。

## 上游来源与许可

- 原作者为 x4fab / AC Modders Team，来自 [ac-custom-shaders-patch/app-csp-defaults 的 DynamicReturn 目录](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/DynamicReturn)。
- 固定提交为 [`7b9a279919ecc44cf0903dbb30547c53d03a2561`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/commit/7b9a279919ecc44cf0903dbb30547c53d03a2561)。上游版本 `0.8.1`，中文独立版 `0.8.1-cn.1`。
- 沿用 [MIT 许可证](LICENSE)。[改动说明与汉化对照表](NOTICE.md) 列出了界面译文及原样保留的文件。
