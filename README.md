# Masada Mod 管理器

Masada Playtest 的非官方 Mod 管理工具。Windows x64 便携版，需要 .NET Framework 4.8。[下载 v1.5.2 标准版 ZIP](https://github.com/nvbinbin/Masada-Mod-Manager/releases/download/v1.5.2/MasadaModManager-v1.5.2-win-x64.zip)

## 安装和使用

1. 已有旧版时先退出旧程序。解压新 ZIP，在解压目录运行 `MasadaModManager.exe`。已有 Mod 的开关、优先级和本机 `Tempo.ini` 可继续使用。
2. 核对顶部的游戏目录。未检测到时点「选择目录」，选择 Masada 游戏根目录或 `Masada.exe`。
3. 可直接拖入资源包、Tempo 或纯 Lua ZIP，或在「在线 Mod」选择单项安装或「安装五件套」。只想加入 Build `27304004` 的 CN NVCX 时，选「同步服务器」。首次同步只需安装并启用同批的介绍补全和道具与蓝图名称，名称包优先。其他 Mod 按需安装。[独立 Mod 下载及手动安装](https://github.com/nvbinbin/Masada-Mods)
4. 在「我的 Mod」调整资源包和时间开关的启用状态与优先级，点「应用更改」。游戏正在运行时，先保存进度，再按提示重启应用，或退出游戏后应用。

## 在「我的 Mod」管理模块

1.5.2 会在列表顶部显示已安装的「周围仓库」「小队工业」及其他已管理的 UE4SS 模块。可按名称、ID 或文件名搜索，选中后查看详情、启停或卸载。升级后保留已有开关，无需重装。模块单独确认，不参与排序和资源批量启停。

## 安装和更新可选模块

打开「在线 Mod」，管理器按签名清单显示已收录的兼容版本。退出游戏后，选择「周围仓库」或「小队工业」，核对作者和用途，再点「安装」。首次安装保持停用。点「启用」后，下次启动游戏时加载。更新保留原有开关。已使用独立安装器的玩家可在文件完全匹配时选择「接管」。

每个脚本和原生模块单独确认，五件套及服务器同步不会附带安装。脚本和 DLL 以游戏权限运行，请只启用可信来源。[查看全部 Mod](https://github.com/nvbinbin/Masada-Mods#readme) · [我要投稿](https://github.com/nvbinbin/Masada-Mods/blob/HEAD/CONTRIBUTING.md)

## 检查更新

| 入口 | 操作 | 签名清单 |
| --- | --- | --- |
| 「在线 Mod」→「检查 Mod 更新」 | 「最新兼容版」按本机 Steam Build 找包。「一键更新」只更新已安装且有变动的资源包和 Tempo。选「手动更新」可关闭启动时的 Mod 检查。有多个兼容版本时可点版本号回退。 | [catalog.json](https://github.com/nvbinbin/Masada-Mods/releases/latest/download/catalog.json) |
| 「管理器更新」→「检查管理器更新」 | 可选「自动检查」或「手动检查」。看到新版后点「更新管理器」。更新保留游戏内 Mod 的开关、优先级和本机 `Tempo.ini`。 | [manager.json](https://github.com/nvbinbin/Masada-Mod-Manager/releases/latest/download/manager.json) |

两个入口各自设置备用 HTTPS 地址或选择本地签名包。离线检查时，把对应的清单和发行 ZIP 保留原名放在同一目录。管理器会验证清单签名和附件的 SHA-256。某一路不可用或校验失败时，可继续使用另一路。游戏 Build 未适配时，在线 Mod 会提示等待适配，旧包可在「我的 Mod」手动停用。

## Tempo、分享和 UE4SS

- 标准版内嵌官方 UE4SS 4.0.0，许可见随包的 `UE4SS-LICENSE.txt`。简中、联机双表和立绘无需运行库。安装 Tempo 或游戏内菜单时可离线安装或复用兼容的 UE4SS。若提示布局不兼容，先核对原安装再继续。
- 首次单独导入 Tempo 或从「在线 Mod」安装时，时间开关默认关闭。需要启用时，在「我的 Mod」打开「MasadaTempo · 时间开关」并应用。联机倍速由服务器决定。
- 用「整套 Mod 与配置」分享时可带上 Tempo。新管理器能继续导入 v1.4.1 的整套分享 ZIP，确认后按分享包恢复开关、顺序和合并设置。分享包带默认配置，导入时保留本机已有的 `Tempo.ini`。旧备份若提示「缺组件」，可补导独立 Tempo ZIP。
- 游戏更新后若启动异常，退出游戏，在「UE4SS 脚本」中选择「卸载 UE4SS」并确认。运行时、脚本和设置会移到游戏目录旁的备份文件夹。确认游戏兼容后可在同一入口恢复。

## 旧版归档

1.5.0 和 1.5.1 可直接使用「管理器更新」。v1.4.0 和 v1.4.1 的发布页和附件继续留在原仓。要升级到本仓的新版本，请按上方步骤手动下载、解压并运行。更多操作见管理器 ZIP 内的 `使用说明.txt`。[v1.4.0](https://github.com/nvbinbin/Masada-Mods/releases/tag/v1.4.0) · [v1.4.1](https://github.com/nvbinbin/Masada-Mods/releases/tag/v1.4.1)
