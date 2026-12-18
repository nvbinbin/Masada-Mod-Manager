# Masada Mod 作者指南

为资源包或脚本模组添加 `modinfo.json` 后，玩家可在管理器里查看作者、版本和游戏兼容信息。填上 GitHub 仓库地址后，玩家还可手动检查作者发布的更新。[下载带中文注释的 modinfo.json 示例](modinfo.json)

## 打包

- **资源包**　把同名 `.pak`、`.utoc`、`.ucas` 文件放进 ZIP。`id` 与管理器从资源文件识别出的 ID 一致，例如 `example-resource.pak` 对应 `example-resource`。
- **脚本模组**　把入口放在 `<id>/Scripts/main.lua`，目录名和元数据 `id` 一致。把脚本与资源分开打包。纯 Lua ZIP 可直接导入，含 DLL 的模组通过签名仓安装。
- ZIP 只有一个 Mod 时，把 `modinfo.json` 和可选的 `icon.png` 放在 ZIP 根目录。一个本地导入包包含多个同类型 Mod 时，改用 `modinfo/<id>/modinfo.json` 和同目录的 `icon.png`。每份元数据都应与包内的一个 Mod 对应。
- `modinfo.json` 使用 UTF-8，支持 `//` 行注释，最大 32 KiB。可选图标用 `icon.png`，最大 64 KiB，宽和高均不得超过 256 像素。

## 元数据

| 字段 | 填写方式 |
| --- | --- |
| `id`、`version`、`type` | 必填。`id` 与包内实际内容一致并在后续版本中保持一致。版本用 `1.2` 或 `1.2.3`，未标版本的旧包导出时记作 `0.0.0`。类型用 `pak` 或 `script`。 |
| `title` 或 `name` | 至少填写一个，作为玩家看到的名称。 |
| `description`、`authors`、`contact` | 可填写简介、作者字符串数组和联系方式。 |
| `builds` | 适配的 Steam Build ID 字符串数组，例如 `["27304004"]`。留空 `[]` 表示未声明。 |
| `priority` | 资源包作者建议的优先级，填写 0～999 的整数，默认 50。「一键排序」将高优先级排在上面。 |
| `github` | 选填，格式为 `https://github.com/owner/repo`。填写实际发布该 Mod 的公开仓库地址。 |
| `icon` | 提供图标时填 `icon.png`，将文件放在元数据同级。 |
| `dependencies` | 选填。每项填目标 Mod 的 `id`，可用 `exact` 指定版本或用 `min`、`max` 填写版本范围。支持 `2.*` 和 `2.1.*`。`optional` 表示可选，`incompatible` 表示互斥。 |
| `clientSideOnly`、`serverSideOnly` | 仅客户端填 `true, false`，仅服务端填 `false, true`，双端皆需请明确填写 `false, false`。不能同时为 `true`。省略两项表示未声明。 |
| `saveGameAltering` | 会修改存档时设为 `true`。 |

一键排序会把依赖其他包的资源放在所依赖的包上方，再按优先级从高到低排列，同分保留原顺序。检测到循环依赖时保留原列表。依赖和冲突会在列表提示，普通依赖只作提示。必需的 NIYE MasadaCore 在本地脚本启用时核验。

## 使用 NIYE MasadaCore

在游戏线程里通过 `NIYEMasadaCore.Open(1, "Fleet")` 取得接口。脚本应在安装钩子或定时器前确认前置可用。菜单页、切换世界时可能尚无有效舰船，稍后再读。

```lua
local core = NIYEMasadaCore
if type(core) ~= "table" or type(core.Open) ~= "function" then
    print("[Example] 请先启用 NIYE MasadaCore 1.x\n")
    return
end
local api, err = core.Open(1, "Fleet")
if not api then print("[Example] "..err.."\n") return end
ExecuteInGameThreadWithDelay(1000, function()
    local ships = api.Fleet.GetMyShips()
    if ships then print(("己方舰船数 %d\n"):format(#ships)) end
end)
```

从管理器 1.5.6 起，本地纯 Lua ZIP 可先导入，默认停用。自己的脚本需要共享前置时，在 `modinfo.json` 中加入以下字段，表示需要 Core 1.x 且最低为 1.1.0。

```json
"dependencies": [{ "id": "NIYEMasadaCore", "min": "1.1.0", "max": "1.*" }]
```

启用时管理器会核对已启用前置的版本、游戏和文件。未安装时先从「在线 Mod」安装并启用，手动安装的前置请先核对并接管。本地脚本不会自动安装 DLL。未声明前置的已收录模组会按清单匹配，自己开发的独立脚本请使用独立 ID。请勿将前置 DLL 打入脚本包，也勿将脚本命名为 `NIYEMasadaCore`。

需要管理器联动安装共享前置时，提交纯 Lua 包供维护者核对。维护者在签名清单条目上写 `"RequiresCore": "1.0.0"`，表示使用 Core 1.x，最低 1.0.0。管理器核对同一游戏、Build 和程序指纹，在玩家确认后一起安装或启用。

## 通过 GitHub 发布更新

每个作者更新 ZIP 只装一个资源包或纯 Lua 模组。更新时必须在 `builds` 填写适用的 Steam Build，脚本使用 `<id>/Scripts/main.lua` 路径。带 DLL 的分享包需通过本机签名清单，不能使用第三方作者更新。公开 GitHub Release 的附件须有 SHA-256 `digest`，格式为 `sha256:<64 位十六进制值>`。管理器会核对下载文件的摘要，并检查 ZIP 中 `modinfo.json` 的 `github`、`id`、`version` 是否与此次更新一致。

| 仓库组织方式 | 发布方式 |
| --- | --- |
| 单仓单包 | 最新正式 Release 仅附一个 ZIP 时，使用 `v1.2.3` 这样的标签，附件名为 `<id>.zip`，ZIP 内 `version` 填 `1.2.3`。 |
| 单仓多包 | 最新正式 Release 里按 `<id>-<version>.zip` 为各包命名。给特定游戏版本分包时可用 `<id>-<version>-b<Build>.zip`，在 `builds` 中填写相应的 Steam Build ID。 |

管理器只查最新正式 Release。多包仓库请在该 Release 中保留仍要提供更新的各个 ZIP。若通用附件和指定 Build 的附件版本相同，请只保留适用的一个，以免同版本产生歧义。

玩家点右侧「检查作者更新」，阅读来源提示并确认后才会查询 GitHub。更新前请让玩家先停用脚本模组，更新完成后由玩家按需启用。作者仓更新与「在线 Mod」的签名仓更新各有自己的入口。
