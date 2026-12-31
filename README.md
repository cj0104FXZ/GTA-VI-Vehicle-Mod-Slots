# GTA VI Vehicle Mod Slots

**[Search all 527 slots / 查询全部 527 个槽位](all-slots.csv)**

A bilingual reference for GTA VI vehicle customization slot hashes, based on in-game testing and documented research. Open the full table and search for the eight digits after `0x`, including leading zeros. Use **Download raw file** on the CSV page to save a copy.

这份中英文对照库供玩家和开发者查询载具改装槽位。打开总表，搜索 `0x` 后的八位十六进制编号，保留前导零。点击 CSV 页面上的下载按钮即可保存。名称描述功能，不代表官方菜单或内部命名。仓库不含修改器或游戏文件。

## Tables / 表格索引

| Table / 表格 | Rows / 条数 | Coverage / 范围 |
|---|---:|---|
| [All slots / 总表](all-slots.csv) | **527** | Every hash once, sorted by hash / 按编号升序排列，每个槽位一行 |
| [Explorer cross-checks / Explorer 核对](explorer-verified.csv) | 443 | No substantial discrepancy identified in the overall review / 整体核对中未发现明显偏差，沿用原功能含义 |
| [Independent contributions / 独立补充与修订](independent-contributions.csv) | 76 | Additional names, observations and corrected interpretations / 独立命名、观察记录与功能含义修订 |
| [Inferred and unconfirmed / 推断与待确认](inferred-and-unconfirmed.csv) | 8 | Four Restore options and four tentative labels / 四项复原选项与四项暂定名称 |

The three category tables divide the full table without overlap. I checked most names in game and recorded and corrected discrepancies. I did not retain individual evidence for every entry. The Explorer group reflects an overall review. Evidence for contributions includes direct testing, screenshot options and player reports, sometimes without a recorded test method. Translation alone does not count as an independent contribution. No claim of first discovery is made.

三个分类表互不重复，合起来正好是总表。我在游戏中核对了大部分名称，发现的偏差已记录并修正。Explorer 组反映整体核对结果，未逐项保留可复核证据。独立补充与修订组包括实测、截图选项佐证和玩家记录，部分未记录具体验证方式。单纯翻译不计作独立贡献，也不主张首次发现。

Of 48 individually documented records, four Restore entries are in the inferred group. The remaining 44 overlap with eight of the 40 material corrections, giving 76 unique contributions. A result on one vehicle may not apply to every model.

原有 48 条逐项记录中的 4 条复原项归入推断组。剩余 44 条与 40 条材质修订重合 8 条，去重后共 76 条。单一车型的验证结果未必适用于其他车型。

## Reading the labels / 名称说明

- **Same name, different slots.** `0x5DEC4267` and `0x5DEC4268` both describe right front fender decals. The vehicle split is unknown. Match by hash, even when names agree. 两个右前翼子板贴纸槽位分别保留，车型差异尚未确认。同名时请以编号为准。
- **Respray.** On tested exterior parts, this often selected a material or finish. Wheel colors and whole-vehicle paint are separate cases. 实测车身外部零件的改色项常对应材质或表面效果，不能直接推广到轮毂或整车喷漆。
- **Restore.** Some older vehicles may show reduced wear. Most tested vehicles showed no visible change. 部分老旧车型可能减轻磨损，多数实测车型没有明显变化。
- **Tentative labels.** Spec Level is a separate entry with no confirmed fallback role. A/B/C distinguish three records only. Security option numbers are not slot IDs and do not establish lock or anti-theft behavior. 配置等级的备用用途未证实。A/B/C 仅用于区分记录，Security 后的数字是选项信息，无法据此确定车锁或防盗功能。

## Scope / 适用版本

Personal testing and research by cj0104 used GTA VI for Xbox v1.0.2.1. Slot data and behavior may differ on other platforms, after updates or for newly added vehicles. Results are not guaranteed across versions. Third-party references retain their own scope and dates.

cj0104 的个人实测与研究基于 GTA VI Xbox 版 v1.0.2.1。平台差异、游戏版本更新或新增载具均可能改变槽位数据和对应功能，不保证其他平台或版本一致。第三方资料以各来源的版本与查阅日期为准。

## Sources and rights / 来源与权利

Thanks to Mic Scripts for the [GTA VI Explorer slot list](https://six.mics.dev/vehicle-mods#slots) and [source notes](https://six.mics.dev/about), and to the Kerosene contributors for the [slot database](https://kerosene.gg/research/database/vehicle-mod-slots/) and [v0.15.6-alpha reference](https://github.com/ACDevkit/Kerosene/tree/v0.15.6-alpha). Compared on 2026-12-31. Explorer-based rows use factual identifiers and independently worded descriptions. No original database export is included.

感谢 Mic Scripts 的 GTA VI Explorer 槽位资料及来源说明，也感谢 Kerosene 贡献者提供槽位库与版本参考。资料对照日期为 2026-12-31。Explorer 核对组使用事实性编号与另行撰写的简短描述，未附第三方原始数据文件。

Third-party rights remain with their respective holders. No explicit redistribution license was found on the Explorer pages consulted. Kerosene’s MIT code license does not license Explorer data. This repository grants no license to third-party material and has no blanket license.

第三方权利归各自权利人。所查 Explorer 公开页面未见明确转载授权。Kerosene 代码的 MIT 许可不适用于 Explorer 数据。本库不对第三方资料作出授权，也未设置覆盖全库的统一许可。

This is an unofficial, independent research project and is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive.

本项目为非官方独立研究，与 Rockstar Games 或 Take-Two Interactive 无隶属关系，也未获其背书。

## Credits / 署名

**cj0104** conducted the research and in-game verification. **ChatGPT and OpenAI Codex** assisted with organization, translation and publication.

**cj0104** 负责资料研究与实机核验。**ChatGPT 和 OpenAI Codex** 协助整理、翻译与发布。
