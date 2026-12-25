# 鸣潮主线剧情

《鸣潮》简体中文主线阅读稿，从序幕《万象新声》到第五章第一幕《锈骨的挽歌》。4.0.0 快照共 **46 节、85 个任务**，包含剧透。

[从序幕读起](TXT版/00_序幕/01_万象新声/001_139000025_万象新声·上.txt) · [按章选读](主线分块索引.md) · [跳到第五章](主线分块索引.md#第五章) · [查看连读全文](TXT版/鸣潮主线连读全文.txt)

| 下载 | 内容 |
| --- | --- |
| [分块 ZIP](https://github.com/WinterMoonlight/wuwa-main-story/releases/download/snapshot-4.0.0/wuwa-main-story-4.0.0.zip) | 解压后打开 `主线分块索引.md`，可离线阅读全部任务、查阅配套 JSON。 |
| [连读 TXT](https://github.com/WinterMoonlight/wuwa-main-story/releases/download/snapshot-4.0.0/wuwa-main-story-full-4.0.0.txt) | 按阅读顺序合并的 UTF-8 全文，可搜索任务编号跳转。 |
| [全集 JSON](https://github.com/WinterMoonlight/wuwa-main-story/releases/download/snapshot-4.0.0/wuwa-main-story-full-4.0.0.json) | 全部任务与结构化事件，适合检索对白和分析选项。 |

## 4.0.0 更新

本次用[新版解析器](https://github.com/WinterMoonlight/wuwa-story-parser/tree/2916d9c7a2e33065c6ee06cf4ba3a7709c8aba8b)从 4.0.0 快照重新解析所有章节。前 80 个任务沿用原来的编号、任务 ID 和分块路径。需要对照旧稿时，可下载 [3.8.11 快照](https://github.com/WinterMoonlight/wuwa-main-story/releases/tag/snapshot-3.8.11)。

第五章「新联邦」新增 5 个任务。序幕[《风沙尽处的喧嚣》](TXT版/05_第五章/01_风沙尽处的喧嚣/081_120000001_风沙尽处的喧嚣.txt)从 081 开始，第一幕[《锈骨的挽歌》](主线分块索引.md#第五章)由 082 至 085 四个同名任务组成。

旧章节同步更新了 11 句引语的署名、1 处转场和 1 句补文。以下标记帮助区分配置原文和补充说明。

| 标记 | 读法 |
| --- | --- |
| ▷ | 默认路线选中的选项。可用性待核的条件分支另有起止标记。 |
| 〔引语〕 | 根据早期对白追溯引语来源。JSON 保留当前场景的说话人 ID。 |
| 【转场】 | 取自转场配置的场景和时间说明。 |
| 〔同语音引用补文〕 | 根据同一语音配置引用的另一句原文补入，未核听音频。 |
| 【入学办理 · 剧情提要节选】 | 学生证交接采用剧情提要，实际界面内容及返回逻辑待核。 |

## 章节与收录范围

[序幕](主线分块索引.md#序幕) · [第一章](主线分块索引.md#第一章) · [第二章](主线分块索引.md#第二章) · [第三章](主线分块索引.md#第三章) · [第四章](主线分块索引.md#第四章) · [第五章](主线分块索引.md#第五章)

[TXT 版](TXT版/) 和 [JSON 版](JSON版/) 按章、节、任务一一对应。节号表示阅读位置，文件头另列游戏原幕名。阅读顺序结合任务前置、剧情回顾和章节树整理，并行解锁等先后未定的位置在索引与正文中标明。玩家名显示为「漂泊者」，性别分支沿用解析器的女性默认值。

本合集只收录连读路线。90 条 Type1 记录中，4 条追月节活动和 1 条乘霄山总回顾不单独编入正文。解析器报告的 19 处待核记录里有 2 处来自总回顾。**连读稿保留 17 处待核记录**，包括 12 处流程缺失、2 处空对白列表、1 处空正文、1 处菜单条件和 1 处入学界面。按出现次数计数，详见各任务的 `gaps`。

## 使用 JSON

[全集](JSON版/wuwa-main-story-full-4.0.0.json)与[单任务示例](JSON版/00_序幕/01_万象新声/001_139000025_万象新声·上.json)沿用 `chapters[].sections[].tasks[].events[]` 层级。默认路线共 29,213 条事件，含 25,768 条对白、2,420 次选择和 793 条字幕。

- 任务的 `sequence` 是全局阅读序号，`quest_id` 是游戏任务 ID。事件的 `sequence` 在各自列表内从 1 开始。
- `kind` 标识事件类别，`speaker` 和 `text` 分别为署名和正文。无署名时 `speaker` 为 `null`。选项的 `selected_index` 从 0 开始，对应 `options` 中的当前选择。
- 引语的 `speaker_attribution` 记录署名依据。补文的 `raw_text` 保持为空，`resolved_text` 存放补入的文字。
- `conditional_alternatives` 按 `after_sequence` 标注条件分支插入点，`unordered_attachments` 保存未选或位置待核的片段。两者独立于默认路线，均不计入 `stats.events_by_kind`。

本项目为非官方整理，游戏文本权利归原权利人。仓库仅提供阅读稿及结构化文本，不含游戏数据库、客户端资源或解析器源码。发现问题可在 [Issues](https://github.com/WinterMoonlight/wuwa-main-story/issues) 提供任务 ID 和文件位置。
