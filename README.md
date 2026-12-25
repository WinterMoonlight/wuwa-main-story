# 鸣潮主线剧情与世界观文本

《鸣潮》4.0.0 简体中文文本，收录从《万象新声》到第五章第一幕《锈骨的挽歌》的 **46 节、85 个主线任务**，以及 **9 类、6,498 条世界观资料**。包含剧情剧透。

[从序幕读起](TXT版/00_序幕/01_万象新声/001_139000025_万象新声·上.txt) · [主线分块索引](主线分块索引.md) · [跳到第五章](主线分块索引.md#第五章) · [世界观总索引](世界观/README.md) · [最新发布](https://github.com/WinterMoonlight/wuwa-main-story/releases/tag/snapshot-4.0.0-lore-2)

## 下载与阅读

| 想要的内容 | 下载 |
| --- | --- |
| 主线与世界观全部分条、合集和索引 | [完整 ZIP](https://github.com/WinterMoonlight/wuwa-main-story/releases/download/snapshot-4.0.0-lore-2/wuwa-story-and-lore-4.0.0.zip) |
| 九类世界观文本 | [分条 ZIP](https://github.com/WinterMoonlight/wuwa-main-story/releases/download/snapshot-4.0.0-lore-2/wuwa-lore-4.0.0.zip) · [单文件 TXT](https://github.com/WinterMoonlight/wuwa-main-story/releases/download/snapshot-4.0.0-lore-2/wuwa-lore-full-4.0.0.txt) · [单文件 JSON](https://github.com/WinterMoonlight/wuwa-main-story/releases/download/snapshot-4.0.0-lore-2/wuwa-lore-full-4.0.0.json) |
| 主线阅读稿 | [主线分块 ZIP](https://github.com/WinterMoonlight/wuwa-main-story/releases/download/snapshot-4.0.0/wuwa-main-story-4.0.0.zip) · [连读 TXT](https://github.com/WinterMoonlight/wuwa-main-story/releases/download/snapshot-4.0.0-lore-2/wuwa-main-story-full-4.0.0.txt) · [全集 JSON](https://github.com/WinterMoonlight/wuwa-main-story/releases/download/snapshot-4.0.0-lore-2/wuwa-main-story-full-4.0.0.json) |

解压完整包后，从 `主线分块索引.md` 按章阅读，或打开 `世界观/README.md` 按分类查找资料。全部文本使用 UTF-8。想查一句话出现在哪里，可以直接下载对应的单文件 TXT 搜索。

## 世界观资料

本次使用 [Wuwa Story Parser v0.2.1](https://github.com/WinterMoonlight/wuwa-story-parser/releases/tag/v0.2.1) 重新导出世界观文本。原有主线分块路径、任务编号、连读全文和全集 JSON 均保留。点击分类名可查看分条索引。

| 分类 | 条目 | 收录内容 |
| --- | ---: | --- |
| [角色档案](世界观/角色档案/README.md) | 67 | 角色简介、共鸣能力鉴定与超频诊断、295 篇故事、177 件珍贵之物、4,475 条语音文字和 84 条服饰背景 |
| [武器](世界观/武器/README.md) | 138 | 128 件武器的背景与各阶谐振效果，10 件武器投影 |
| [图鉴](世界观/图鉴/README.md) | 1,105 | 10 类图鉴目录共 1,061 条，另有 44 条敌人补充资料 |
| [物品](世界观/物品/README.md) | 2,548 | 用途、背景、获得说明和关联资料 |
| [资料正文](世界观/资料正文/README.md) | 832 | 可阅读文件、调查记录和资料面板 |
| [术语](世界观/术语/README.md) | 700 | 术语标题、释义与参数 |
| [羁旅印章](世界观/羁旅印章/README.md) | 88 | 印章背景和获取提示 |
| [共鸣链](世界观/共鸣链/README.md) | 378 | 节点、顺序及效果 |
| [技能](世界观/技能/README.md) | 642 | 技能描述、简述和补充说明 |

**试读**　[秧秧的档案](世界观/角色档案/favorroleinfo/1402_秧秧.txt) · [纹秋的武器背景](世界观/武器/weaponconf/21010074_纹秋.txt) · [黑海岸](世界观/图鉴/nounhandbook/133001001_黑海岸.txt) · [夜归](世界观/术语/termconfig/03/850086_夜归.txt)

按顶层配置行计数，同一段文字可能出现在不同分类。角色档案包含 8 个不同属性与性别的漂泊者配置。静态文本可能包括未解锁、测试或未展示内容。

本次修订展开了共鸣链、技能、声骸和武器的静态参数。阳焰第五阶已补为 4 层。称号进度保留玩家变量。

原配置有 181 处缺键引用。8 处匹配到异写键，24 处术语附上关联活动道具效果，34 处由同类配置推定。仍有 115 处缺文，涉及 86 个简中键。详见[核对报告](世界观/核对报告.json)。

世界观 JSON 使用 `4.0-lore-2` 格式。每个文件的 `records` 数组保存条目，按 `source.table` 和 `id` 组合定位。每个条目的 `sections[].fields` 保留文本键、原文、阅读文本和字段状态。TXT 用〔〕标明补充依据。遇到 `recovered` 时，原始 `raw` 仍为 `null`，补充来源见 `evidence`。参数展开结果见 `rendered` 或 `variants`。详见[字段说明](https://github.com/WinterMoonlight/wuwa-story-parser/blob/v0.2.1/docs/lore.md)。

## 主线剧情

[查看连读全文](TXT版/鸣潮主线连读全文.txt) · [4.0.0 主线原版](https://github.com/WinterMoonlight/wuwa-main-story/releases/tag/snapshot-4.0.0) · [3.8.11 历史快照](https://github.com/WinterMoonlight/wuwa-main-story/releases/tag/snapshot-3.8.11)

第五章「新联邦」新增 5 个任务。序幕[《风沙尽处的喧嚣》](TXT版/05_第五章/01_风沙尽处的喧嚣/081_120000001_风沙尽处的喧嚣.txt)从 081 开始，第一幕[《锈骨的挽歌》](主线分块索引.md#第五章)由 082 至 085 四个同名任务组成。

旧章节同步更新了 11 句引语的署名、1 处转场和 1 句补文。以下标记帮助区分配置原文和补充说明。

| 标记 | 读法 |
| --- | --- |
| ▷ | 默认路线选中的选项。可用性待核的条件分支另有起止标记。 |
| 〔引语〕 | 根据早期对白追溯引语来源。JSON 保留当前场景的说话人 ID。 |
| 【转场】 | 取自转场配置的场景和时间说明。 |
| 〔同语音引用补文〕 | 根据同一语音配置引用的另一句原文补入，未核听音频。 |
| 【入学办理 · 剧情提要节选】 | 学生证交接采用剧情提要，实际界面内容及返回逻辑待核。 |

### 章节与收录范围

[序幕](主线分块索引.md#序幕) · [第一章](主线分块索引.md#第一章) · [第二章](主线分块索引.md#第二章) · [第三章](主线分块索引.md#第三章) · [第四章](主线分块索引.md#第四章) · [第五章](主线分块索引.md#第五章)

[TXT 版](TXT版/) 和 [JSON 版](JSON版/) 按章、节、任务一一对应。节号表示阅读位置，文件头另列游戏原幕名。阅读顺序结合任务前置、剧情回顾和章节树整理，并行解锁等先后未定的位置在索引与正文中标明。玩家名显示为「漂泊者」，性别分支沿用解析器的女性默认值。

主线部分只收录连读路线。90 条 Type1 记录中，4 条追月节活动和 1 条乘霄山总回顾不单独编入正文。解析器报告的 19 处待核记录里有 2 处来自总回顾。**连读稿保留 17 处待核记录**，包括 12 处流程缺失、2 处空对白列表、1 处空正文、1 处菜单条件和 1 处入学界面。按出现次数计数，详见各任务的 `gaps`。

### 主线 JSON

[全集](JSON版/wuwa-main-story-full-4.0.0.json)与[单任务示例](JSON版/00_序幕/01_万象新声/001_139000025_万象新声·上.json)沿用 `chapters[].sections[].tasks[].events[]` 层级。默认路线共 29,213 条事件，含 25,768 条对白、2,420 次选择和 793 条字幕。

- 任务的 `sequence` 是全局阅读序号，`quest_id` 是游戏任务 ID。事件的 `sequence` 在各自列表内从 1 开始。
- `kind` 标识事件类别，`speaker` 和 `text` 分别为署名和正文。无署名时 `speaker` 为 `null`。选项的 `selected_index` 从 0 开始，对应 `options` 中的当前选择。
- 引语的 `speaker_attribution` 记录署名依据。补文的 `raw_text` 保持为空，`resolved_text` 存放补入的文字。
- `conditional_alternatives` 按 `after_sequence` 标注条件分支插入点，`unordered_attachments` 保存未选或位置待核的片段。两者独立于默认路线，均不计入 `stats.events_by_kind`。

本项目为非官方整理，游戏文本权利归原权利人。仓库仅提供阅读稿及结构化文本，不含游戏数据库、客户端资源或解析器源码。发现问题可在 [Issues](https://github.com/WinterMoonlight/wuwa-main-story/issues) 提供任务 ID 和文件位置。
