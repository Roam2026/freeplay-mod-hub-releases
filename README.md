# 自在游社 · Freeplay Club — MOD HUB

0.6.56 在《魅影破坏者：Battle Grounds Ultimate》横幅提供「装备说明」，可离线查阅四种光环和五种大范围道具。横幅也可编辑键盘和本地手柄按键。本地剧情和本地合作支持 10%–300% 战斗速度，默认 H 切换 25% 和原速。P1–P4 各有独立的瞬间过载与能量锁满。支持 Steam Build 20217448。

MOD HUB 0.6.56 adds an offline guide to all four auras and five Outrange items for Phantom Breaker: Battle Grounds Ultimate. Open Game Controls on the banner to edit keyboard and local controller bindings. On Steam Build 20217448, Story and local co-op support 10%–300% battle speed with independent P1–P4 Overdrive actions and Burst Gauge locks. Press H to toggle 25% and normal speed.

按自己的节奏，玩喜欢的游戏。**Play your way.**

## ⬇ 下载 / Download

### [直接下载 Windows 绿色版 ZIP](https://github.com/Roam2026/freeplay-mod-hub-releases/releases/download/modhub-download/GameModHub-Windows.zip)

### [Download the portable Windows ZIP](https://github.com/Roam2026/freeplay-mod-hub-releases/releases/download/modhub-download/GameModHub-Windows.zip)

**当前文件：MOD HUB 0.6.56 社区预览，含十三款游戏完整模块。固定地址，后续更新沿用同一链接。**

**Current package: MOD HUB 0.6.56 community preview, including thirteen complete game modules. This download address stays the same for future approved updates.**

旧 `modhub-stable` 下载别名已锁定并保留旧版；当前固定ZIP使用上方新入口，程序内升级继续有效。
The old immutable alias retains its archived version; use the fixed download above for current packages. In-app updates continue normally.

[首次可下载纯框架 / Framework-only ZIP](https://github.com/Roam2026/freeplay-mod-hub-releases/releases/download/v0.6.56/ModHub-Framework-v0.6.56.zip) · [版本记录 / Release notes](https://github.com/Roam2026/freeplay-mod-hub-releases/releases/tag/v0.6.56) · [SHA-256](https://github.com/Roam2026/freeplay-mod-hub-releases/releases/download/modhub-download/GameModHub-Windows.zip.sha256)

### 从旧版升级 / Upgrade from an older release

已有便携版的玩家可直接更新框架，设置、已安装模块和上一版保留。单个游戏的旧模块请从它自己的横幅更新。新游戏可点击「下载模块」，程序会下载并核验所选模块。启动连接由玩家决定。

从 0.3.1 起，使用原程序内的更新入口即可。0.2.1 没有内置更新器，0.3.0 使用早期的更新格式。这两版可先将[官方 0.3.1 过渡版](https://github.com/Roam2026/freeplay-mod-hub-releases/releases/tag/v0.3.1)解压到新的文件夹并运行，再使用程序内更新。原目录可以保留。

Use the updater in 0.3.1 and later. The earliest 0.2.1 preview and legacy 0.3.0 use the official 0.3.1 transition build once. Extract it into a separate folder, run it, and update from the app.

### 官方来源与文件校验 / Official source and integrity

官方发行仓库为 **Roam2026/freeplay-mod-hub-releases**。转载文件的 SHA-256 请与本官方页面提供的校验值核对；只有文件完全相同，才能视为官方原包。源码和源码备份仅保存在本机与私有开发仓库，公开包提供运行文件、说明及许可。

自 2026-11-14 启用保护后发布的新版本，版本化发行资产和标签由 GitHub 锁定，并提供可验证的发行证明。历史版本不自动获得此保护；请以发行页的 **Immutable** 标记为准。固定下载入口继续随版本更新，历史版本包保留供核对和回退。

The official release repository is **Roam2026/freeplay-mod-hub-releases**. Compare redistributed files with the SHA-256 published here. Source and source backups stay private. New versioned releases published after immutability was enabled on November 14, 2026 receive locked assets/tags and GitHub release attestations; look for the **Immutable** label. Existing releases remain unchanged and the fixed download URL continues to update.

0.6.24 / 仁王3模块1.12.0增加共通、武士、忍者三项独立技能容量倍率，1–10倍，初始关闭。基础容量30在3倍时为90，基础29为87；技能额外提供的容量仍原值相加。保留技能COST和学习条件，启用前自动备份存档。关闭前先把装备消耗降回原上限；关闭后重开管理技能页。先更新框架，再停用仁王并正常退出游戏，从仁王横幅更新模块和匹配插件后重启。技术与只读位置检查通过，超过30的实际装备及存档重载仍待玩家确认。其他四个游戏模块原包不变，设置与上一版保留。

0.6.24 / Nioh3 module1.12.0 adds independent common, Samurai and Ninja skill-capacity multipliers, x1-x10 and initially OFF. A base pool of30 becomes90 at x3, and29 becomes87; skill-provided capacity bonuses remain additive. Native COST and learning conditions remain. Saves are backed up before enabling. Reduce equipped COST to the original limit before disabling, then reopen Manage Skills. Update the framework first; disable Nioh controls and exit the game normally before updating its module/plugin from the Nioh banner and restarting. Native, IPC and read-only site checks passed; actual over30 equipping and save/reload await player testing. The four other game archives, settings and rollback versions are preserved.

<!-- dotnet-runtime-help:start -->
## 启动提示 / Startup help

如果 Windows 提示缺少 **.NET Framework 4.8**，请到[微软官方下载页](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48)选择 **Runtime（运行时）**，安装并按提示重启电脑，再打开工具。无需 Developer Pack、SDK 或 Python。已安装 4.8.1 或工具已能启动时无需补装；运行库使用系统版本，没有随 ZIP 附带。补装系统组件可能需要管理员权限。

If Windows reports missing **.NET Framework 4.8**, open [Microsoft's official download page](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48), choose **Runtime**, install it and restart Windows if requested, then reopen the tool. No Developer Pack, SDK or Python is needed. An installed 4.8.1 is compatible; no reinstall is needed if the app already starts. The system runtime is not bundled in the ZIP; installing it may require administrator rights.
<!-- dotnet-runtime-help:end -->

### Windows 安全中心 / Windows Security

遇到 Defender 拦截时，先核对下载来源和 SHA-256。确认信任官方包后，可以在「Windows 安全中心 → 病毒和威胁防护 → 管理设置 → 添加或删除排除项 → 添加排除项 → 文件夹」选择装有 GameModHub.exe 的专用便携目录。排除会跳过该目录的实时扫描，保持其他目录和实时保护开启。此项可在同一页面移除。 [微软说明](https://support.microsoft.com/zh-cn/windows/security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app)

If Defender interferes, verify the official download and SHA-256 first. If you trust that build, use Windows Security → Virus & threat protection → Manage settings → Add or remove exclusions → Add an exclusion → Folder, then select only the dedicated portable folder containing GameModHub.exe. Keep real-time protection enabled for the rest of the system. Remove the exclusion from the same page when needed. [Microsoft guide](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app)


## 中文

0.6.8 / 鬼武者1.4.0把自动子弹时间的持续时间上限从5000毫秒放宽到10000毫秒（10秒），默认仍为1200毫秒，已有时长和所有参数保留。前台输入、独立后台及游戏插件统一接受100–10000毫秒；保留真实时间到期、结束后冷却和H提前恢复。请先更新框架0.6.8，再在鬼武者横幅完成模块和插件更新；此版协议6，需停用功能并正常退出游戏后替换DLL，再重启。依用户要求，本机当前版暂不切换，由用户稍后一键更新。10秒实战与新插件实际加载待届时确认。

0.6.7 / 鬼武者1.3.1将关闭 / H恢复提示音改为更低的下行双音，便于与开启音区分；音量及约140毫秒时长保留。原15项、子弹时间和自动出鞘录音保留，红魂经验、黄魂回血及识破槽均获本机玩家确认。同步更新框架和模块可使试听与后台一致。已安装1.3.0者停用鬼武者模块后即可切换，游戏可保持运行；更早插件按插件页要求正常退出更新。

0.6.6 / 鬼武者1.3.0新增“红魂经验倍率”和“黄魂回血倍率”，分别放大这两类吸魂结算的正向经验与回血量，独立1–10倍、默认关闭。掉落数量、吸魂连锁、原版条件和经验 / 生命上限沿用游戏逻辑。蓝魂与紫魂仍由既有鬼力 / 变身槽倍率独立控制。保留识破槽，共15项；原设置、子弹时间及真实出鞘音效保留。先更新框架0.6.6，再正常退出游戏更新1.3.0模块和协议5插件，重启后核验加载；新增效果由玩家实测。

本机玩家复测确认：手动减速、视角 / 人物控制和再次H恢复正常；最高难度自动减速及恢复正常。覆盖当前测试的敌人招式，完整招式和其他电脑仍未穷尽验证。

0.6.0新增鬼武者模块1.0.0：五种战斗窗口、伤害 / 防御 / 破防、鬼力 / 变身槽正向积累、鬼眼范围 / 持续时间，共12项独立开关、1–10倍，初次全关。需Steam Build24769601 / EXE1.0.1.0。完整模块包含匹配REFramework与控制插件，游戏关闭后在本游戏插件页安装。标题菜单核验12项全部就绪，实战待玩家测试。原三个游戏模块原包复用。

仁王模块1.4.0保留独立“红光反击窗口”，1–10倍、默认3倍（专用判定对象12→36帧）；仍需手动R。倍率和停用影响下次R，当前对象自然到期。游戏横幅收藏旁更新模块，停用功能并正常退出游戏后点“完成更新”，再重启试用。左侧只更新框架。实战效果待玩家确认。

常用功能在前台，维护进“更多”：收藏/收藏筛选、功能、连接、启动与一键更新直接可用；版本、依赖、诊断及回退保留在更多。

原有精防、精闪和三项战斗控制保留；三项战斗控制默认关闭/1倍，减伤输入3表示承受1/3。完美残心位置已只读核对，原生、跨进程和界面检查通过，实际效果由玩家试用确认。

1. 点击上面的 ZIP 下载链接，完整解压到自己选择的文件夹。
2. 运行根目录的 **GameModHub.exe**，保留 Framework、Modules、Downloads 和 UserData。
3. 在“模块管理”中安装随包提供的本地模块，再选择游戏并开启功能。无需安装 Python、Codex 或登录 GitHub。

| 游戏 | 已支持版本 | 当前功能 |
|---|---|---|
| 海洋盛宴 | Steam Build 26268989 / 26406937 | 贝里、海贼代币、桃心分别1–100倍；26406937另有训练点数、食材、道具1–10倍 |
| 仁王3 | Steam EXE 2.0.2.0 | 模块1.4.0：原七项；另有精力消耗降低、忍术恢复、金币及精华获得倍率 |
| 影之刃零 | Steam Build 26266538 / 26367565 | 五难度完美格挡窗口固定3倍 |
| 鬼武者 | Steam Build24769601 / EXE1.0.1.0 | 15项独立战斗、能量、鬼眼、识破与红黄魂收益控制；另有H / 自动子弹时间和音效 |
| 进击的巨人 3 | Steam Build 26917873 | 单机整体速度 10%–300%。资金、材料入库、角色经验和英雄点数各 1–10 倍 |
| 魅影破坏者 | Steam v1.04.4163 / Build 20217448 | 本地战斗整体速度 10%–300%，P1–P4 独立瞬间过载和能量锁满 |

保留高DPI文字和控件布局修复；保留独立框架/模块设置和安全回退升级。0.5.1已撤回，现有用户可从程序内更新。

下载、设置、收藏、模块和备份默认保存在平台目录。需要退出后台时，使用「停用并退出全部」或当前游戏的「更多」。可在「平台设置 → 运行与退出」开启自动停止。框架更新重启保留后台修改器。

仁王基础加载器原包不随工具转载。请从[作者页面](https://www.nexusmods.com/nioh3/mods/49?tab=files)取得已支持的v1.0.1并从插件管理导入；已有其他加载器时不要覆盖。首次安装插件后需重启游戏，文件已安装不等于实际加载。

0.3.x首次迁移到模块版需先停用并关闭游戏；已有模块版的框架更新不停止独立修改器。旧版、设置与恢复资料保留。请遵循包内使用说明和实际版本检查。

本包为社区预览：海洋盛宴资源倍率已获维护者本机实测确认；其他游戏按其说明及已验证版本使用，另一台电脑和实际体验仍需玩家反馈。游戏更新后遇到版本不符会拒绝修改。

**请下载上面的完整绿色ZIP。GitHub自动生成的 Source code 压缩包只是这个下载仓库的文档，不是程序。** 工具源码保持私有。官方运行包允许复制传播，保留随包许可和素材来源。

[Discord 中文反馈](https://discord.com/channels/1567700187412045936/1567701582840201256)（已加入成员使用） · [GitHub 问题反馈](https://github.com/Roam2026/freeplay-mod-hub-releases/issues)

## English

0.6.8 / Onimusha1.4.0 raises automatic bullet-time duration from a5000ms maximum to10000ms (10 seconds). The1200ms default and existing settings are retained. UI, worker and native validation accept100–10000ms; real-time expiry, post-expiry cooldown and manual H cancellation remain. Update framework0.6.8 first, then complete the Onimusha module/plugin update from its banner. Protocol6 requires disabling this module and exiting the game normally before DLL replacement, followed by restart. At the user request, the live installation is left unchanged for their later one-click update. New-plugin loading and10s gameplay remain pending that upgrade.

0.6.7 / Onimusha1.3.1 lowers the disconnect/manual-restore cue to a deeper descending pair, retaining its level and roughly140ms duration. The15 controls, bullet time and automatic sword-draw recording are retained. Red Soul EXP, Yellow Soul healing and Insight gain have player confirmation on this PC. Update both framework and module to keep Preview consistent. Users on1.3.0 can disable the module and switch workers while the game stays running; earlier plugins follow the normal exit/update requirement.

0.6.6 / Onimusha1.3.0 adds independent Red Soul EXP and Yellow Soul healing multipliers,1–10x and initially OFF. They multiply positive final absorption amounts; original drops, chain counting, eligibility and EXP/health caps remain. Blue/Purple use the existing Oni Power/Awakening gain controls. Insight is retained for15 controls total, with existing settings, bullet time and approved sword-draw audio. Update framework0.6.6 first, exit the game normally, update module/plugin1.3.0 and restart for protocol5. Gameplay testing of the new gains is pending.

Player retest on this PC confirmed normal manual slowdown, camera/character controls and restoration, plus automatic slowdown/restoration on the highest difficulty. Enemy-attack and other-PC coverage are not exhaustive.

Nioh module1.4.0 retains an independent Burst Break window (1–10x, default3x; counter collision 12 to 36 frames). Manual R input remains required. Changes/disable affect the next R; existing collisions expire naturally. Update beside Favorite, disable this game’s features and exit normally, then Finish update and restart for testing. The left action updates only the framework. Gameplay trial remains pending.

Common actions stay up front: favorites/filtering, features, connection, launch and one-click updates. More holds versions, dependencies, diagnostics and rollback.

Existing timing controls and three direct-hit controls are retained; direct-hit controls default off/x1. Reduction 3 means one-third incoming damage. Update the framework/module, then close the game before installing the matching plugin. Original hook sites are verified read-only; native/IPC/UI checks passed; gameplay still needs player testing.

Download the ZIP above, extract the complete folder, and run the root **GameModHub.exe**. Install the included cached game module from module management, select the game, then enable its features. No Python, Codex or GitHub sign-in is required. The application interface currently uses Chinese; **README.en.txt** is included.

The package supports ONE PIECE: Grand Gourmet builds 26268989 / 26406937, Nioh 3 EXE 2.0.2.0, Phantom Blade Zero builds 26266538 / 26367565, and Onimusha: Way of the Sword Build24769601 / EXE1.0.1.0 (15 controls plus bullet time). Grand Gourmet provides six independent gain controls (the three advanced gains require build26406937), Nioh module1.4.0 provides precision-guard/dodge, perfect-pulse and Burst Break windows plus outgoing hit damage, incoming hit-damage reduction and outgoing Ki damage, and PBZ uses the verified 3x perfect-deflect profile.

Framework and modules update independently. Closing the framework leaves independent trainers running; disable them through the game card, Disable all, or the tray menu. Settings, caches and recovery files default to the extracted folder and are retained. First migration from 0.3.x requires closing games; subsequent modular framework updates do not.

The original Nioh loader is not redistributed. Obtain supported v1.0.1 from the [author's page](https://www.nexusmods.com/nioh3/mods/49?tab=files), import it from plugin management and restart the game after first installation. Do not overwrite another loader. Unsupported game/plugin versions are refused.

This is a community preview. Grand Gourmet resource gains have maintainer player confirmation; cross-machine operation and other gameplay details still require player testing. The runnable ZIP contains no private source, saves or user settings. GitHub's automatic Source code archives contain download-repository documents, not the application. Preserve third-party notices when redistributing the runtime.

[Discord bug reports](https://discord.com/channels/1567700187412045936/1567709362745512076) (existing members) · [GitHub issues](https://github.com/Roam2026/freeplay-mod-hub-releases/issues)

本机玩家已确认红魂经验、黄魂回血和识破槽加成，识破上限及消耗 / 清空正常。其他装备和电脑未穷尽。

The player confirmed Red Soul EXP, Yellow Soul healing and Insight gain/cap/spending on this PC; other setups and PCs are not exhaustively tested.

本机玩家已试听安装后的关闭声并确认“可以了”；红魂、黄魂和识破槽均已获实测确认。

The player approved the installed deeper OFF cue; Red/Yellow Soul and Insight gains are also player-confirmed on this PC.

## Usagi AutoClicker / 乌沙奇连点器

**Portable ZIP / 绿色版：[Download v1.2.5](https://github.com/Roam2026/freeplay-mod-hub-releases/releases/download/autoclicker-stable/Freeplay-AutoClicker-Windows.zip)** · [Release notes / 发行说明](https://github.com/Roam2026/freeplay-mod-hub-releases/releases/tag/autoclicker-v1.2.5)

Extract the complete folder and run the root AutoClicker.exe. English by default; Simplified Chinese available. Windows 10/11 with .NET Framework 4.8. No installer, admin rights, account, Python or GameModHub required.

If startup reports missing .NET Framework 4.8, use [Microsoft's official download page](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48), choose Runtime, install it and restart Windows if requested. No Developer Pack or SDK is needed; 4.8.1 is compatible. The runtime is not bundled in the ZIP.

完整解压后运行根目录 AutoClicker.exe。默认英文，可切换中文。无需安装、管理员权限、账号或 GameModHub。

启动若提示缺少 .NET Framework 4.8，请到上述微软官方页面选择 Runtime（运行时），安装并按提示重启电脑，再打开工具。无需 SDK 或 Python；已安装 4.8.1 或已能启动时无需补装。运行库没有随 ZIP 附带，安装系统组件可能需要管理员权限。

**Updates → Update now** verifies and stages a complete package, preserves data and the previous version, and restarts idle after clicking stops. Previous version supports rollback. Startup checks can be disabled. v1.1.2 users must extract this release to a new folder and copy UserData/ and portable.json once; future upgrades work in the app. Keep the old folder for manual rollback.

**更新 → 一键升级**：校验、暂存完整包，保留设置和上一版，停止连点后以待机状态重启；支持回退。启动检查可关闭。v1.1.2 用户需手动解压本版到新目录，复制旧 UserData/ 与 portable.json 一次，以后在程序内升级。保留旧目录供手动回退。

[GitHub downloads](https://github.com/Roam2026/freeplay-mod-hub-releases) · [Discord member entrance / 成员入口](https://discord.com/channels/1567700187412045936/1567700187940392993) (new members need an invitation / 新成员需要邀请).

Only runtime packages and guides are public; source stays private. Copying and reverse engineering are allowed. 公开运行包与说明，源码保持私有；允许复制传播和逆向分析。

<!-- usagi-autoclicker:end -->
