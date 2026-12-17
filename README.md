# Masada Mod 管理器

Masada Playtest 的非官方 Mod 管理工具，支持在线安装、本地导入和版本更新。

**[下载标准版 v1.5.6（ZIP）](https://github.com/nvbinbin/Masada-Mod-Manager/releases/download/v1.5.6/MasadaModManager-v1.5.6-win-x64.zip)**　·　[所有版本](https://github.com/nvbinbin/Masada-Mod-Manager/releases)　·　[浏览 Mod](https://github.com/nvbinbin/Masada-Mods)

> [!IMPORTANT]
> v1.5.6 已通过本机 Microsoft Defender 扫描，暂无本版 VirusTotal 报告。旧版 v1.5.5 的两条告警仍待复核。[查看文件核对与历史记录](#文件核对)

Windows x64 便携版，解压即可运行。需要 .NET Framework 4.8。

> **玩 CN NVCX 请勿安装「游戏内菜单」。安装后无法进入该服。** 已安装时请先退出游戏，点顶部「游戏内菜单」→「移除内置 Mod」→「确认移除」。移除菜单后，UE4SS 和其他脚本仍可使用。桌面管理器和 Ctrl + F10 快捷浮层都可独立使用。

## v1.5.6 本地 Lua 导入

1. 把自己制作或修改的纯 Lua ZIP 拖入窗口，预览后点「确认安装，保持停用」。即使没装 NIYE MasadaCore，也可以先保存脚本。
2. 在「我的 Mod」启用脚本。需要前置时，管理器会核对前置的版本、启用状态和文件。若缺少兼容前置，请先在「在线 Mod」安装并启用，再回来启用脚本。
3. 前置可以直接升级到兼容版本。停用、卸载或回退到不兼容的版本前，请先停用提示中列出的本地脚本。

本地脚本不会自动安装 DLL。含 DLL 的模块仍需从「在线 Mod」安装，或使用可由本机签名清单核验的分享包。同名本地和在线模块不能互相覆盖。自制脚本使用独立 ID，按[作者指南](docs/Mod作者指南.md#使用-niye-masadacore)声明前置即可。

## 在线模块与共享前置

周围仓库、小队工业、自律、舰队任务和该死的空间站从 2.0.0 起共用一份 **NIYE MasadaCore**。每个功能包只含 Lua，前置带一个 DLL。信息留存需要 1.1.0 或更高的 1.x 前置。单独更新管理器会保留已有 Mod 的版本和开关。

- **更新单个 Mod**　退出游戏，在「我的 Mod」选中它，点右侧「更新」。核对确认框中的前置和 DLL。管理器会移除对应的旧 DLL，保留原开关和设置。手动安装的旧版请先备份，再核对并接管。
- **首次安装**　在「在线 Mod」选择要用的功能。只需安装一份前置。首次安装默认停用，后续启用时会列出需要一并启用的项目。
- **导入分享包**　若本机缺少前置且缓存未命中，管理器会在确认框列出来源和大小，确认后再从所选来源获取。离线时请备好 `catalog-core.json`、前置 ZIP 和功能包。
- **停用或回退**　停用或移除前置时，可以一起停用依赖它的在线模块。取消确认会保留原开关。回退时点「在线 Mod」中的「版本」，旧版可能含独立 DLL，请先查看[对应版本的检测记录](https://github.com/nvbinbin/Masada-Mods#文件扫描)。

## 主要功能

**标准版内嵌官方 UE4SS 4.0.0**，支持 Lua 脚本、原生模块（DLL）和游戏内菜单，无需单独下载 UE4SS。

| 功能 | 说明 |
| --- | --- |
| **在线安装** | 按当前游戏版本筛选兼容的 Mod。联机时，可用「同步服务器」安装服务器要求的版本。 |
| **本地导入** | 拖入资源包 ZIP、文件夹或配套的 `.pak`、`.utoc`、`.ucas` 文件，预览后安装。 |
| **我的 Mod** | 绿色 PAK 表示资源包，紫色 Lua 表示纯脚本，橙色 DLL 或 DLL + Lua 表示含原生代码。选中后可查看作者、兼容性和更新信息。 |
| **资源包管理** | 「一键排序」按依赖关系和作者建议的优先级排列，同分保持原顺序。支持搜索、批量启停、手动调整和查看资源覆盖。 |
| **脚本模块** | 拖入纯 Lua 脚本的 ZIP 包即可预览并导入。含 DLL 的模块可从「在线 Mod」安装，详情和确认框中可查看与 DLL 匹配的 VirusTotal 记录。 |
| **游戏内操作** | 保持管理器运行，在游戏中按 <kbd>Ctrl</kbd> + <kbd>F10</kbd> 调整资源包开关和优先级。安装游戏内菜单后，也可从主菜单进入「Mod 管理」。 |
| **备份与分享** | 右侧「导出此 Mod」打包原件、资料和图标。也可将整套资源包、开关、排序和合并设置保存为 ZIP，导入时一并恢复。 |

## 快速开始

1. 退出游戏，解压标准版 ZIP，双击 `MasadaModManager.exe`。
2. 核对窗口顶部的游戏目录。若未自动识别，点击「选择目录」，选择游戏根目录或 `Masada.exe`。
3. 在「在线 Mod」中选择项目并点击「安装」，或将本地文件拖入主窗口。
4. 在「我的 Mod」中完成设置，然后启动游戏。
   - **资源包**　启用需要的资源包，拖动调整顺序，再点击「应用更改」。列表中越靠上，优先级越高。
   - **MasadaTempo**　归入 UE4SS 模块，切换后点「应用更改」。不参与资源包排序和批量启停。
   - **其他脚本模块**　首次安装后默认停用。确认来源可信后再单独启用，启动游戏时加载。

## 文件核对

2026 年 12 月 17 日，本机 Microsoft Defender 扫描 v1.5.6 标准版 ZIP 和其中的 EXE，均未发现威胁。本次未向 VirusTotal 提交新文件。

| 文件 | SHA-256 |
| --- | --- |
| 标准版 ZIP | `d9fe6b8fec1e83d0534db80530885437ac6841e18ffb798de7b7bbc3f8e9c487` |
| MasadaModManager.exe | `a3a45f30fbd3e9ce7f2ec6087080f775eb325e99db2db9aaa8c6afbbb3caa3ad` |

**旧版 v1.5.5**　2026 年 12 月 16 日的 [VirusTotal 报告](https://www.virustotal.com/gui/file/62baaefd14305803bc63bc7447a740584943c5cfc39f530d04a00bce3528561b/detection)中，APEX 和 Trapmine 将旧版 EXE 标为恶意，64 个引擎未检出，3 个不支持。建议暂缓安装该旧版。单独发布的 [NIYE MasadaCore 1.0.0](https://www.virustotal.com/gui/file/167a8db87dccca7c413e6f9dc2efaa7b14fe7f605142cab1f650c73158000c25/detection) 有一条 Cynet 告警，建议暂缓启用该版本。各报告只对应当次检测的文件。

**旧版 v1.5.4** 2026 年 12 月 15 日的 [VirusTotal 报告](https://www.virustotal.com/gui/file/309612ea81ac3b5a6b632f4d081c8cfb4536e7097851a5b2badd172abda450c1/detection)中，APEX 和 Trapmine 将解压后的 MasadaModManager.exe 标为恶意，64 个引擎未检出，3 个不支持。原因待复核，尚不能确认感染或误报。

- **管理器**　请对照[发行页](https://github.com/nvbinbin/Masada-Mod-Manager/releases/tag/v1.5.6)分别核对 ZIP 和解压后的 EXE。
- **Mod**　[逐文件查看 Lua、DLL 和 UE4SS 报告](https://github.com/nvbinbin/Masada-Mods#文件扫描)。管理器里的检测数字只对应模块的 DLL。超时、失败和不支持的引擎不计入分母。「无记录」表示没有匹配该文件的报告。

DLL 和脚本可以使用游戏进程的权限读写文件。扫描可能误报或漏报，请只启用来源可信的模块。

## 更新与恢复

- **更新 Mod**　在「我的 Mod」选中已收录的条目，点右侧「检查更新」或「更新」。已安装的联机双表会配套更新。也可在「在线 Mod」中批量检查。
- **从作者仓库更新**　选中带 GitHub 地址的第三方资源包或纯 Lua 模块，点击「检查作者更新」。核对仓库后再允许查询，下载前另行确认。含 DLL 的模块仍需签名清单。
- **更新管理器**　点击「管理器更新」检查并安装新版。保留原有 Mod 开关和优先级。更新成功后，`backup/MasadaModManager.previous.exe` 只保留上一版程序。
- **卸载与恢复 UE4SS**　若游戏更新后无法启动，可在「UE4SS 脚本」中选择「卸载 UE4SS」排查。脚本和设置会自动备份，确认兼容后可从同一入口恢复。

## 制作和分享 Mod

在 ZIP 中加入 `modinfo.json` 和可选的 `icon.png`。一个 GitHub 仓库可以发布一个或多个 Mod。资源包和纯 Lua 模块首次导入后，玩家就能从你的仓库检查更新，无需先向公共清单投稿。

[完整使用说明](docs/使用说明.txt) · [Mod 作者指南](docs/Mod作者指南.md) · [NIYE MasadaCore 接口与示例](https://github.com/nvbinbin/Masada-Mods/blob/mods-27304004-r21/docs/NIYEMasadaCore.md) · [modinfo.json 示例](docs/modinfo.json)
