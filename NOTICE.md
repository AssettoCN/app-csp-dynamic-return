# 分段计时的上游来源与改动说明

- 上游仓库为 [ac-custom-shaders-patch/app-csp-defaults](https://github.com/ac-custom-shaders-patch/app-csp-defaults)，取自 [`DynamicReturn/`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/DynamicReturn)。
- 固定提交为 [`7b9a279919ecc44cf0903dbb30547c53d03a2561`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/commit/7b9a279919ecc44cf0903dbb30547c53d03a2561)。
- 原作者为 x4fab / AC Modders Team。原始 [MIT 许可证](LICENSE) 保留 `Copyright (c) 2023 AC Modders Team`。

## 改动清单

1. 将主脚本 `DynamicReturn.lua` 改名为 `csp-dynamic-return.lua`，对应独立安装目录 `apps/lua/csp-dynamic-return/`。
2. 更新应用元数据和窗口名称。保留 `[CORE]`、窗口 ID、入口、尺寸、标志及其他配置。
3. 翻译主脚本中的用户界面文案，保留原有逻辑、参数、格式占位符、存储键、路径和显式 ImGui 标识。区间记录模块 `SectorRecord.lua` 原样保留，自动生成的区间名可能含英文。
4. 增加中文使用说明与本文件。安装包只包含应用文件和上游许可。

## 未改动文件

根目录 `LICENSE` 与上游仓库根目录原文逐字节一致。以下文件与上游 `DynamicReturn/` 中的对应文件逐字节一致。

`icon.png`、`SectorRecord.lua`

## manifest.ini 对照

| 行号 | 字段 | 上游 | 中文独立版 |
| --- | --- | --- | --- |
| 2 | `NAME` | `Dynamic Return` | `分段计时` |
| 3 | `AUTHOR` | `x4fab` | `x4fab / AssettoCN 汉化` |
| 4 | `VERSION` | `0.8.1` | `0.8.1-cn.1` |
| 5 | `DESCRIPTION` | `Set a starting and a finishing point to learn a certain part of a track well.` | `在单车离线练习中标记起终点，反复返回起点练习同一段赛道并比较用时。` |
| 7 | `URL` | `https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/main/DynamicReturn` | `https://github.com/AssettoCN/app-csp-dynamic-return` |
| 21 | `NAME` | `Dynamic Return` | `分段计时` |

## csp-dynamic-return.lua 汉化对照

行号对应上述固定提交的主脚本。表中保留换行转义和格式占位符。

| 行号 | 原文 | 译文 |
| --- | --- | --- |
| 96 | `Dynamic Return` | `分段计时` |
| 96 | `Starting point has been set` | `已设置起点` |
| 102 | `Dynamic Return` | `分段计时` |
| 102 | `Setting starting point…` | `正在设置起点…` |
| 106 | `Dynamic Return` | `分段计时` |
| 106 | `Finishing point has been set` | `已设置终点` |
| 130 | `Map key:` | `标记键` |
| 202 | `Not available in this race. Try a single-car offline practice session.` | `当前场次不可用，请进入离线单车练习。` |
| 205 | `Map action is not configured. Open settings and assign some button to map the sector.` | `尚未绑定标记键，请在设置中指定按键来划分区间。` |
| 208 | `Press %s to save car state.` | `按 %s 保存车辆状态。` |
| 212 | `Time: ` | `用时 ` |
| 234 | `Best: ` | `最佳 ` |
| 239 | `Last: ` | `上次 ` |
| 246 | `Previous runs:` | `历次成绩` |
| 250 | `<Nothing to show>` | `<暂无成绩>` |
| 272 | `Press %s to start a new run.` | `按 %s 重新开始。` |
| 273 | `Press %s to save car state.` | `按 %s 保存车辆状态。` |
| 291 | `Teleporting back…` | `正在返回起点…` |
| 294 | `Press %s to set the end point.\nUse Reset button to restart.` | `按 %s 设置终点。\n点击「重置」重新开始。` |
| 296 | `Hold %s to teleport back.\nUse Reset button to map a new sector.` | `按住 %s 返回起点。\n点击「重置」划分新区间。` |
| 298 | `Reset` | `重置` |
| 302 | `Sectors` | `区间` |
| 306 | `Previous sectors:` | `已保存的区间` |
| 310 | `<No saved sectors for this car and track found>` | `<当前车辆和赛道没有已保存的区间>` |
| 321 | `Best time: %s\nTotal runs: %s` | `最佳用时 %s\n总次数 %s` |
| 329 | `Save sector` | `保存区间` |
