# DiscThumb — 一键让 DiscImageStudio 文件显示缩略图

[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?logo=windows)](#)
[![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.x-512BD4?logo=dotnet)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **本项目基于 [DiscImageStudio](https://github.com/JiaFeiMiao-K-Cat/DiscImageStudio) 项目运行**：DiscThumb 是 DiscImageStudio 的配套小工具，不生成也不刻录光盘，只读取 DiscImageStudio 写出的工程与导出文件（`.discproj` 的 `thumbnailPngBase64`、`*.iso.json` 的 `format` 等字段），为它们在 Windows 资源管理器中显示缩略图。请先安装 DiscImageStudio 并用它保存工程 / 导出 ISO，再使用本工具。

给 [DiscImageStudio](https://github.com/JiaFeiMiao-K-Cat/DiscImageStudio) 的输出文件加一个 Windows 资源管理器缩略图处理器（Shell Thumbnail Handler）：在「大图标 / 超大图标」视图里，`.discproj`、`.iso`、`.iso.json` 直接显示盘面图、彩色 / 黑白角标或元数据卡片。

![效果预览](缩略图预览/sheet_preview.png)

## 与 DiscImageStudio 的关系

- DiscThumb 是 DiscImageStudio 的**外围配套工具**，基于其工程 / 导出文件格式运行，不修改主程序，也不参与图片生成、ISO 导出或刻录。
- 相关文件均由 DiscImageStudio 产出：保存工程得到 `.discproj`（内含 256×256 盘面缩略图 `thumbnailPngBase64`），导出 ISO 得到 `.iso` 及同名 `.iso.json` 元数据；本工具只读取这些已有文件。
- 已在 DiscImageStudio v1.8.0 的输出上实测通过（Windows 11 x64）；主程序升级若改动文件格式字段，可在 Issues 反馈。

## 显示效果

| 文件类型 | 缩略图 |
|---|---|
| `*.discproj` | 工程内嵌的 `thumbnailPngBase64`（256×256 盘面图） |
| `*.iso` | 同目录同名 `.discproj` 的盘面图；同目录有 `*.iso.json` 时叠加角标：蓝色「彩色 RGBK」/ 灰色「黑白 NRZI」（黑白模式自动转灰度） |
| `*.iso.json` | 元数据小卡片：彩色 / 黑白镜像、`format`、内外径、扇区数与 GiB、回放介质或算法 |

`缩略图预览/` 里有逐项的样张（`discproj_C.png`、`iso_C.png`、`iso_C_AM3.png`、`json_C.png`、`json_C_AM3.png`）。

## 安装 / 卸载

要求：64 位 Windows 10 / 11，系统自带 .NET Framework 4.x（`csc.exe`），**不需要管理员权限**。

1. 下载本仓库（Code → Download ZIP）并解压；
2. 双击 **`一键显示缩略图.bat`** —— 脚本会：
   - 结束资源管理器（它会锁住旧的 `DiscThumb.dll`）；
   - 用 `csc.exe` 把 `DiscThumb.cs` 编译到 `%LOCALAPPDATA%\DiscThumb\DiscThumb.dll`；
   - 在当前用户注册表 `HKCU\Software\Classes` 下注册缩略图处理器（CLSID `{7C4E5B2A-9F1D-4D3B-8A6E-1B2C3D4E5F60}`，`DisableProcessIsolation=1`），并把 `.discproj` / `.iso` / `.json` 三个扩展名挂到 `ShellEx\{E357FCCD-A995-4576-B01F-234630154E96}`；
   - 清一次缩略图缓存并重新启动资源管理器。
3. 打开装有工程 / ISO 的文件夹，右键 → **查看 → 大图标 / 超大图标**。
4. 卸载：双击 **`一键卸载缩略图自动显示.bat`**，删除注册项与 `%LOCALAPPDATA%\DiscThumb\`，重启资源管理器，恢复系统默认。

> 列表 / 详细信息 / 小图标视图只显示图标、不显示缩略图，这是资源管理器的限制。

注册只作用于当前 Windows 用户，装好后**新生成**的三类文件自动生效，无需重装；换账户或换电脑后重新双击一次即可。

## 工作原理

- 单个 C# 源文件（`DiscThumb.cs`），无第三方依赖，通过 COM 互操作实现 `IThumbnailProvider` + `IInitializeWithItem`（GUID `7f73be3f-fb79-493c-a6c7-7ee14e245841`）。
- 主程序把处理器放在隔离进程里运行时只会调用 `IInitializeWithStream`，而 `.iso` 需要文件路径去同目录找同名 `.discproj`；因此注册时在 CLSID 下写 `DisableProcessIsolation=1`，让资源管理器在进程内用 `IInitializeWithItem` 初始化。
- `.discproj` 直接解析 JSON 里的 `thumbnailPngBase64`；`.iso` 用去掉扩展名后的同名 `.discproj` 取盘面图，再读同名 `.iso.json` 判断 `format` 是否含 `nrzi` 来决定灰度与角标；`*.iso.json` 渲染元数据卡片，其他普通 `.json` 返回失败回退系统默认图标。
- 诊断日志写到 `%LOCALAPPDATA%\DiscThumb\log.txt`（卸载时一并删除）。

## 文件说明

| 文件 | 说明 |
|---|---|
| `DiscThumb.cs` | 缩略图处理器源码，必须与两个 bat 放在同一目录 |
| `一键显示缩略图.bat` | 安装 / 更新（编译 + 注册 + 重启资源管理器） |
| `一键卸载缩略图自动显示.bat` | 卸载 |
| `logo.ico` / `logo.png` | 图标（256×256 多尺寸 ICO），可用来给 bat 建快捷方式 |
| `缩略图预览/` | 效果预览图 |

## 常见问题

- **编译报错**：多半是 `DiscThumb.cs` 不在 bat 同目录；把窗口里的错误文字发出来即可定位。
- **装了没反应**：确认视图是「大图标」；还不行就在任务管理器里重启「Windows 资源管理器」，或再跑一次 `一键显示缩略图.bat`。
- **`.iso` 没有缩略图**：检查同目录是否有同名 `.discproj`；改名、只拷走 iso 会退回普通图标。
- **覆盖同名文件后还是旧图**：按 F5 刷新，或重启资源管理器让缓存重建。
- **首次运行被 SmartScreen 拦**：点「更多信息 → 仍要运行」。

## English

DiscThumb is a tiny Windows Shell thumbnail handler for [DiscImageStudio](https://github.com/JiaFeiMiao-K-Cat/DiscImageStudio) files. Run `一键显示缩略图.bat` (Install) to compile `DiscThumb.cs` with the built-in .NET Framework 4.x compiler and register per-user thumbnail providers for `.discproj`, `.iso` and `.iso.json`; run `一键卸载缩略图自动显示.bat` (Uninstall) to remove them. No admin rights required; requires 64-bit Windows 10/11.

## 行为准则 / Code of Conduct

本项目采用 [Contributor Covenant 2.1](CODE_OF_CONDUCT.md)（行为准则）。参与讨论、提 Issue 或 PR 即表示同意遵守。This project follows the [Contributor Covenant 2.1](CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE)
