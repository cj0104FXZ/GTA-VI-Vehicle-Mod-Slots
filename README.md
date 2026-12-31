# GTA VI Vehicle Mod Slots

A bilingual reference for GTA VI vehicle customization slot hashes, based on in-game testing and documented research.

**527 unique slot hashes · English / 简体中文 · Compiled by cj0104**

Use the eight hexadecimal digits after `0x` to look up a customization slot. Keep leading zeros. Each hash appears once across the seven CSV files. The names describe the slot’s likely function. They are not guaranteed internal names or official menu text. This reference contains no trainer, game files or installable modifications.

这份独立对照库供改装玩家和开发研究者查询槽位。请按 `0x` 后的八位十六进制编号查找，保留前导零。七份 CSV 共 527 条，每个槽位仅出现一次。中英文名称描述功能，不代表官方菜单或内部命名。仓库仅提供参考资料，不包含修改器、游戏文件或安装包。

## Index / 分组索引

| File / 文件 | Rows / 条数 | Basis / 依据 |
|---|---:|---|
| [Research / 研究整理](research.csv) | 475 | Functional descriptions and Chinese translations informed by GTA VI Explorer. Individual evidence is incomplete. 依据 Explorer 公开槽位资料整理及自译，未逐项保留验证记录。 |
| [Hands-on / 实机观察](observations/01_Hands-on.csv) | 27 | Observed in single-player testing. 单机实测记录。 |
| [Options / 截图选项](observations/02_Options.csv) | 5 | Names inferred from visible choices. 截图中的选项支持命名，未确认全部效果。 |
| [Reports / 玩家记录](observations/03_Reports.csv) | 6 | Reported functions with no recorded test method. 已记录功能，验证方式未留档。 |
| [Confirmations / 既有名称复核](observations/04_Confirmations.csv) | 6 | Existing labels checked in game, including body and lamp finishes. 实测复核车身外壳与灯具材质，不主张首次发现。 |
| [Restore / 复原选项](observations/05_Restore.csv) | 4 | Interpretation of menu options. 依据选项推断，效果未完全确认。 |
| [Tentative / 暂定](tentative.csv) | 4 | Unconfirmed functions. 仅供进一步验证。 |

I checked most of these 527 names in game and recorded and corrected the discrepancies I found. The five [observation files](observations/) contain 48 additions and confirmations with individual notes. I also checked names in the research group, but did not keep a separate test record for every entry. Some observations confirm earlier research. A match on one vehicle does not establish that the same label applies to every model.

527 条名称中，大部分已由我在游戏内核对，发现的偏差已记录并修正。五份个人记录中的 48 条是有逐条记录的补充与确认，部分槽位已有公开研究。研究整理组也包含实机核对过的名称，但没有为每条都保留可复核的证据。某辆车的验证结果不保证适用于所有车型。

## Reading the labels / 名称说明

- **Same name, different slots.** `0x5DEC4267` and `0x5DEC4268` both describe right front fender decals. The vehicle split is unknown. Match by hash, even when names agree. 两个右前翼子板贴纸槽位分别保留，车型差异尚未确认。同名时请以编号为准。
- **Respray.** On tested exterior parts, this often selected a material or finish. Wheel colors and whole-vehicle paint are separate cases. 实测车身外部零件的改色项常对应材质或表面效果，不能直接推广到轮毂或整车喷漆。
- **Restore.** Some older vehicles may show reduced wear. Most tested vehicles showed no visible change. 部分老旧车型可能减轻磨损，多数实测车型没有明显变化。
- **Tentative labels.** Spec Level is a separate entry with no confirmed fallback role. A/B/C distinguish three records only. Security option numbers are not slot IDs and do not establish lock or anti-theft behavior. 配置等级的备用用途未证实。A/B/C 仅用于区分记录，Security 后的数字是选项信息，无法据此确定车锁或防盗功能。

## Scope / 适用版本

Personal testing and research by cj0104 used GTA VI for Xbox v1.0.2.1. Slot data and behavior may differ on other platforms, after updates or for newly added vehicles. Results are not guaranteed across versions. Third-party references retain their own scope and dates.

cj0104 的个人实测与研究基于 GTA VI Xbox 版 v1.0.2.1。平台差异、游戏版本更新或新增载具均可能改变槽位数据和对应功能，不保证其他平台或版本一致。第三方资料以各来源的版本与查阅日期为准。

## Sources and rights / 来源与权利

Thanks to Mic Scripts for the [GTA VI Explorer slot list](https://six.mics.dev/vehicle-mods#slots) and [source notes](https://six.mics.dev/about), and to the Kerosene contributors for the [slot database](https://kerosene.gg/research/database/vehicle-mod-slots/) and [v0.15.6-alpha reference](https://github.com/ACDevkit/Kerosene/tree/v0.15.6-alpha). Compared on 2026-12-31. Research rows use factual identifiers and independently worded descriptions. No original database export is included.

感谢 Mic Scripts 的 GTA VI Explorer 槽位资料及来源说明，也感谢 Kerosene 贡献者提供槽位库与版本参考。资料对照日期为 2026-12-31。研究组使用事实性编号与另行撰写的简短描述，未附第三方原始数据文件。

Compilation, translations and personal research notes by **cj0104**. Third-party rights remain with their respective holders. No explicit redistribution license was found on the Explorer pages consulted. Kerosene’s MIT code license does not license Explorer data. This repository grants no license to third-party material and has no blanket license.

整理、翻译和个人实测记录署名 **cj0104**。第三方权利归各自权利人。所查 Explorer 公开页面未见明确转载授权。Kerosene 代码的 MIT 许可不适用于 Explorer 数据。本库不对第三方资料作出授权，也未设置覆盖全库的统一许可。

This is an unofficial, independent research project and is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive.

本项目为非官方独立研究，与 Rockstar Games 或 Take-Two Interactive 无隶属关系，也未获其背书。
