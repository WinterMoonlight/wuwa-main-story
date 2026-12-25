# 鸣潮世界观文本

[主线与世界观首页](https://github.com/WinterMoonlight/wuwa-main-story) · [核对报告](核对报告.json)

简体中文 4.0.0 快照，按顶层配置计 6,498 条。点击分类名查找单条 TXT 和 JSON。部分资料可在多个分类中找到，编号只在对应配置表内唯一。

| 分类 | 条目 | 合集 | 仍缺文的字段 | 无标题 |
| --- | ---: | --- | ---: | ---: |
| [角色档案](角色档案/README.md) | 67 | [TXT](角色档案/合集.txt) · [JSON](角色档案/合集.json) | 0 | 0 |
| [武器](武器/README.md) | 138 | [TXT](武器/合集.txt) · [JSON](武器/合集.json) | 0 | 0 |
| [图鉴](图鉴/README.md) | 1,105 | [TXT](图鉴/合集.txt) · [JSON](图鉴/合集.json) | 1 | 1 |
| [物品](物品/README.md) | 2,548 | [TXT](物品/合集.txt) · [JSON](物品/合集.json) | 108 | 12 |
| [资料正文](资料正文/README.md) | 832 | [TXT](资料正文/合集.txt) · [JSON](资料正文/合集.json) | 4 | 21 |
| [术语](术语/README.md) | 700 | [TXT](术语/合集.txt) · [JSON](术语/合集.json) | 0 | 0 |
| [羁旅印章](羁旅印章/README.md) | 88 | [TXT](羁旅印章/合集.txt) · [JSON](羁旅印章/合集.json) | 0 | 0 |
| [共鸣链](共鸣链/README.md) | 378 | [TXT](共鸣链/合集.txt) · [JSON](共鸣链/合集.json) | 0 | 0 |
| [技能](技能/README.md) | 642 | [TXT](技能/合集.txt) · [JSON](技能/合集.json) | 2 | 0 |

## 从一条资料开始

[秧秧](角色档案/favorroleinfo/1402_秧秧.txt) · [纹秋](武器/weaponconf/21010074_纹秋.txt) · [黑海岸](图鉴/nounhandbook/133001001_黑海岸.txt) · [夜归](术语/termconfig/03/850086_夜归.txt) · [金背蛙](图鉴/animalhandbook/25_金背蛙.txt)

## 如何核对

- 名称链接打开 TXT。JSON 的 records 数组保留相同的记录，单条文件包含一个元素。source.table 与 id 共同定位一条记录。
- sections 内的 fields 保留原始文本 raw、阅读文本 text、本地化键 key 与状态 status。JSON 使用 4.0-lore-2。参数展开结果见 rendered 或 variants，原参数与补充依据分别保留。
- 核对报告按引用次数统计，区分未配置（unconfigured）、空文本（empty）、缺少简中键（missing）和补充文本（recovered）。无标题可能与缺键重叠。
- 静态配置可能含未解锁、测试或未展示条目，语音仅有文字。详见[解析器字段说明](https://github.com/WinterMoonlight/wuwa-story-parser/blob/v0.2.1/docs/lore.md)。

## 本次修订

原配置有 181 处缺键引用。8 处匹配到异写键，24 处附上关联活动道具效果，34 处由同类配置推定。TXT 用〔〕标明依据，JSON 的原键和 raw 保留原值，补充来源见 evidence。

仍有 115 处引用缺文，涉及 86 个简中键。34 条无标题记录中，12 条与缺键重叠，17 条原文为空，1 条未配置名称，4 条只有图片。称号进度模板保留玩家变量。
