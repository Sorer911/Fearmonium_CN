# 《Fearmonium》简体中文汉化

给 Steam 版《Fearmonium》（AppID 1068360）增加一条「简体中文」语言线的非官方汉化补丁。
补丁替换 `package.nw`，不改动游戏目录结构，除简体中文外，英文、俄文、德文、葡萄牙文、西班牙文、法文、日文 7 种原有语言全部保留可用。

- 适配版本：Steam 版，2026-12-09 安装状态（buildid 11505256），`package.nw` 原版 601,367,723 字节
- 翻译依据：英文原文为主，俄文（作者母语）核对
- 字体：思源黑体 / Noto Sans CJK SC（SIL Open Font License 1.1）
- 当前发布：v2.6
- 下载：[Releases](../../releases/latest) 里的 `Fearmonium-zh-v2.6.zip` 与 `Fearmonium-zh-v2.6.zip.sha256`

## 截图

![语言选择（简体中文）](screenshots/01-language.png)

![存档位](screenshots/02-slot.jpg)

![能力与物品界面](screenshots/03-inventory.jpg)

![漫画分镜对白](screenshots/04-comic.jpg)

![制作人员名单](screenshots/05-credits.jpg)

## 安装

1. 完全退出游戏（任务管理器里确认没有残留的 `nw.exe`）。
2. 校验并解压 `Fearmonium-zh-v2.6.zip`（校验值见同目录 `.sha256` 文件）。
3. 双击 `安装.bat`（或右键 `Install.ps1` →「使用 PowerShell 运行」）。
4. 安装器一般会自动定位游戏目录；没有的话点「浏览…」选到 `...\steamapps\common\Fearmonium`（目录里应有 `nw.exe` 与 `package.nw`）。
5. 点「安装汉化」，等待进度结束（需要约 1.4 GB 空闲空间，约 10–60 秒）。
6. 从 Steam 启动游戏 → 在语言选择界面最下方选「简体中文」→ 回车。

若提示没有写入权限，按安装器提示「以管理员身份重新打开」即可。详细说明见包内 `使用说明.md`。

## 恢复原版

双击 `恢复原版.bat`，或打开安装器点「恢复原版」。安装时原版 `package.nw` 已备份为 `package.nw.orig.bak`，恢复会原样放回；想彻底不留痕迹，恢复后再手动删除 `package.nw.orig.bak`。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File patch.ps1 status
powershell -NoProfile -ExecutionPolicy Bypass -File patch.ps1 install -GameDir "D:\...\Fearmonium"
powershell -NoProfile -ExecutionPolicy Bypass -File patch.ps1 restore -GameDir "D:\...\Fearmonium"
```

## 本版（v2.6）变更

- 修正设置页等 4 行以上列表的文字被「垂直居中」整体下移的问题：居中只作用于 1～3 行的短文本框（存档框、对话框、是/否框），长列表回到原版贴顶排布，左右两列恢复对齐。
- 其余排版沿用 v2.5：中文字宽、三套字体家族垂直位置统一、存档框文字居中、主菜单/暂停菜单不再沉底、地图完成度百分比字宽正确。

## 实测范围

已在本机隔离副本中实机观察：

- 语言选择界面（新增的「简体中文」一项在列表最下方，可正常选中进入）
- 主菜单、暂停菜单、存档框、是/否确认框、设置页
- 游戏内 HUD 与地图完成度显示、漫画分镜对白、剧情对话

静态检查：`dialogs.json` 2097 条 × 9 语言结构完整、简体中文新增 2097 条；`data.js` 静态文本、语言菜单贴图已同步。

未测试：全部剧情分支与中后段关卡（受抽检配额限制未逐段游玩）、其他分辨率与窗口模式下的排版、游戏更新后的兼容性。

## 已知问题

1. 「设置」界面的语言一行右侧显示的是 `English` 而非「简体中文」：原版语言切换器只认识内置语言代码，中文代码不在其名称表里。仅显示名称，菜单正文仍为中文。
2. 在「设置」里切换语言会切回官方 7 种语言之一，切走后本次运行不会自动回到中文，需要重启游戏并在语言界面重新选择「简体中文」。
3. 游戏启动时会把 `package.nw` 解包到系统临时目录（每次约 600 MB），系统盘空间紧张时可能启动失败；这是原版行为。
4. 存档、成就、Steam 云同步均未改动。

## 版权与免责声明

1. 本补丁仅供学习与交流使用，不得用于任何商业用途，请在已购买正版游戏的前提下使用。
2. 游戏文本及资源的版权归开发者/发行商所有；中文译文采用 CC BY-NC-SA 4.0（知识共享 署名-非商业性使用-相同方式共享 4.0 国际）；字体使用 Noto Sans CJK SC（思源黑体），遵循 SIL Open Font License 1.1。如有侵权，请联系移除。
3. 本汉化包为非官方汉化程序，对于使用汉化包而造成的任何损失，本人不负任何责任。
4. 您肯定已经详细阅读并已理解本协议，并同意严格遵守免责声明的各条款和条件。如不同意，请勿使用。
