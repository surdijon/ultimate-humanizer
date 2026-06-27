<div align="center">

# Ultimate Humanizer

**最全面的反AI写作模式技能，适用于 Claude Code、Open Code 和 Hermes Agent。**

![版本](https://img.shields.io/badge/version-0.3.0-8B5CF6?style=flat-square)
![许可协议](https://img.shields.io/badge/license-MIT-8B5CF6?style=flat-square)
![模式](https://img.shields.io/badge/patterns-50-8B5CF6?style=flat-square)
![Agent](https://img.shields.io/badge/Claude%20Code%20-%20Open%20Code%20-%20Hermes-8B5CF6?style=flat-square)

> 融合 5 个开源项目的最佳成果：**blader/humanizer**、**stop-slop**、**Lynote.ai humanize-text**、**Humanizer-zh** 和 **hallmark**。
> 57+ 原始模式整合为 **50 个独立模式**，带有优先级排序、2 轮自我审核和量化五维评分。
> 针对法语优化。通过 `--learn` 启用学习功能。

</div>

**语言** : **简体中文** | [English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [日本語](README.ja.md) | [Deutsch](README.de.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

---

## 功能简介

一条命令即可**检测并消除任何文本中的AI写作模式**，替换为真实的人类写作风格。它不仅仅是"清理"——它增添了语气、节奏和有意的"不完美"。

该技能适用于**任何语言**。法语的模式库最为丰富（专用短语目录）。英语覆盖完善（P41-P50 加模式适配）。其他语言通过通用概念支持。

## 主要特性

| 特性 | 说明 |
|---------|---------------|
| **50 种模式** | 40 个内容/风格 + 4 个开头与连接 + 6 个谷歌垃圾邮件防护。无一冗余。各有优先级。 |
| **2 轮处理** | 第 1 轮：检测并重写。第 2 轮：自我审核并评分。永不循环。 |
| **五维评分** | 直接度、节奏、可信度、真实性、密度——每项 1-10 分，配客观验证计数器。阈值：>35/50。 |
| **学习功能（可选）** | 默认关闭（零副作用）。使用 `--learn` 后，技能将模式外的高频表达记录到 `evolution/log.md`，并为 `evolution/proposals.md` 提出候选。 |
| **语音校准** | 提供 2-3 段你的写作样本，配合 `--voice`。技能分析句子长度、词汇水平、语气特征，并复现你的风格。 |
| **保护规则** | 代码、数字、名称、引文、Markdown 结构**永远不被修改**。反注入机制防止提示注入。 |
| **试运行模式** | `--dry-run` 列出检测到的模式而不修改文本。 |
| **错误处理** | 空文本、纯代码或少于 10 个词的内容将被检测并原样保留。 |
| **误报保护** | 弱模式单独出现（弯引号、孤立谄媚语气、标题大写）不会触发重写。P20/P27/P18 标记为弱模式。 |
| **通用语言** | 支持法、英、德、西、中、日等多种语言。以输入语言回复，而非固定法语。 |

## Ultimate Humanizer 与众不同之处

| 其他技能 | Ultimate Humanizer |
|-------------|-------------------|
| 列出模式但不分优先级 | **攻击顺序**定义：先 P1-P5、P7、P13、P14 |
| 无验证过程 | **2 轮自我审核**，带量化评分 |
| 连人类文本也重写 | **零模式检测**：若已是人类风格，告知并停止 |
| 无限制（死循环） | **严格停止**：最多 2 轮迭代，始终交付 |
| 主观评分 | **客观计数器**："统计元评论（P31）：0 个 = 8-10 分，3+ 个 = 1-3 分" |
| 自相矛盾 | **自洽**：技能以身作则，文件中零个 em dash |
| 模式过多 | **快速总结**："人类不这样写" 10+ 要点 |
| 忽略代码和引文 | **明确的保护规则**：永不修改代码、数字、名称、引文 |
| 语言受限 | **通用**：可检测任何语言，法语最丰富，英语覆盖完善 |
| 静态不变 | **自动进化**：日志随时间建议新模式 |

## 模式概要

### 核心模式 (P1-P6) - 高优先级
P1：重要性夸大（"plays a crucial role"）  
P2：模糊引用背书（"featured in Forbes"）  
P3：-ing 分析式表达（"symbolizing..."、"reflecting..."）  
P4：促销式语言（"exceptional"、"unique"）  
P5：模糊归因（"experts believe"、"studies show"）  
P6：格式化标题结构（"Challenges & Perspectives"）

### 语言模式 (P7-P14) - P7、P13、P14 高优先级
P7：黑名单词汇（完整列表见 `references/phrases.md`）  
P8：动词-être 回避（"serves as" → "is"）  
P9：否定式排比（"it's not just X, it's Y"）  
P10：三法则（强行三元素列表）  
P11：同义词循环（每句换不同词描述同一概念）  
P12：虚假范围（无实际尺度的 "from X to Y"）  
P13：二元对立（"it's not X, it's Y" — 18 种变体）  
P14：虚假拟人（"the data tells us"、"the market demands"）

### 风格模式 (P15-P24)
P15：Em dash 滥用（每篇最多 1 个）  
P16：过度加粗  
P17：行内标题式加粗  
P18：标题大写（英语特定）  
P19：标题中使用 emoji  
P20：弯引号（单独出现时为弱模式）  
P21：连字符复合词（"data-driven"）  
P22：连续 3 句等长句子  
P23：副词滥用（见 `references/phrases.md`）  
P24：表演式强调（"Full stop."、"Make no mistake."）

### 填充模式 (P25-P31)
P25：聊天机器人痕迹（"Hope this helps!"）  
P26：知识截止日期免责声明  
P27：谄媚语气（"Excellent question!"）  
P28：填充短语（"in order to"、"it should be noted"）  
P29：模糊堆砌（"might potentially perhaps"）  
P30：泛泛的正面总结（"the future looks bright"）  
P31：元评论（"let's explore"、"as we will see"）

### 高级模式 (P32-P40)
P32：说教式权威口吻  
P33：反问式开头（"Honestly?"、"The thing is..."）  
P34：戏剧性碎片化断句  
P35：格言式套话（"X is the language of Y"）  
P36：刻意制造包袱句  
P37：抽离叙述者（"no one designed this"）  
P38：逐层否定揭秘  
P39：设问铺垫（"What if...?"）  
P40：差异锚定式写作

### 通用模式 (P41-P44)
P41：通用开头（"In today's rapidly evolving landscape"）  
P42：不仅而且句式（not-only-but-also）  
P43：序列副词串（"Moreover, Furthermore, Additionally"）  
P44：填充宣告（"It is important to note that"）

## Google 垃圾邮件防护 (P45-P50)

P45-P50 针对 Google 2026 年 6 月垃圾邮件更新信号：关键词堆砌、城市/地理位置堆砌、人工 FAQ、可互换内容、页脚 SEO 垃圾信息以及薄弱的联盟内容。这些模式保护 Rank & Rent 和本地 SEO 网站免受 Google 处罚。

| # | 模式 | 目标 |
|---|------|------|
| P45 | 关键词堆砌 | 每段落同一关键词出现 3x+ |
| P46 | 城市/地理位置堆砌 | 列出 5+ 城市但没有本地语境 |
| P47 | 人工 FAQ | 问题中包含精确关键词，每页 8+ |
| P48 | 可互换内容 | 仅位置不同的页面 |
| P49 | 页脚/区块 SEO 垃圾 | 页脚中 10+ 城市链接 |
| P50 | 薄弱联盟 | 复制商家描述，无真实评测 |

## 快速示例

**之前**（AI 风格）：*In today's rapidly evolving landscape, our platform plays a crucial role in helping businesses navigate digital transformation. Moreover, it fosters collaboration between teams. Not only does it save time, but it also reduces errors.*

**之后**（人类风格）：*Our platform helps businesses with digital transformation. Teams collaborate better. It saves time and reduces errors.*

**移除的模式**：P41（通用开头）、P1（重要性夸大）、P7（黑名单词汇）、P43（序列副词串）、P42（不仅而且句式）

## 安装

### Claude Code
```bash
mkdir -p ~/.claude/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.claude/skills/ultimate-humanizer/
```
激活：`/ultimate-humanizer`

### Open Code
```bash
mkdir -p ~/.config/opencode/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.config/opencode/skills/ultimate-humanizer/
```

### Hermes Agent
将 `SKILL.md` 的内容添加到你的 system prompt 或技能配置中。

### 验证安装
```bash
ls ultimate-humanizer/
# 应显示：SKILL.md, README.md, references/, evolution/
```

## 使用方法

```bash
/ultimate-humanizer [待人性化的文本]
```
或：
```
Humanize this text: [文本]
```

**校准语气**（可选）：
```bash
/ultimate-humanizer --voice [2-3 段你的写作样本] -- [待人性化的文本]
```

**试运行**（查看模式但不重写）：
```bash
/ultimate-humanizer --dry-run [文本]
```

**仅获取结果**（无分析）：
```
Just the text: [文本]
```

## 学习功能（可选）（`--learn`）

默认关闭：无副作用，无隐性成本。添加 `--learn` 即可启用：

1. 检测到的模式和可疑表达将记录到 `evolution/log.md`
2. 当同一个模式外表达出现 5 次以上时，技能会提出建议：*"[表达] 频繁出现，且不在 50 种模式中。是否设为新模式？"*
3. 如果回答是，它将候选写入 `evolution/proposals.md`
4. 你之后审查候选，手动整合到 `SKILL.md` 中

参考文件**永远不会被自动修改**。由用户决定。

## 目录结构

```
ultimate-humanizer/
├── SKILL.md                     AI Agent 的核心指令
├── README.md                    本文件
├── references/
│   ├── phrases.md               短语目录：黑名单、拟人、对比、填充、副词、开头
│   ├── patterns.md              50 种模式详细前后对比（法语）
│   ├── examples.md              3 个完整转换示例及修改过程
│   └── seo-spam.md              P45-P50 针对的 Google 垃圾邮件信号
├── tests/
│   └── fixtures.md              评估集：15 个 AI 案例 + 5 个误报陷阱（精确率/召回率测量）
├── evolution/
│   ├── log.md                   可选日志（--learn），默认为空
│   ├── stats.md                 可选统计（--learn）
│   └── proposals.md             用户批准的候选模式
└── LICENSE                      MIT
```

## 致谢

由 [SurDijon](https://github.com/SurDijon) 整合自 5 个优秀的开源项目：

| 项目 | 作者 | 使用内容 |
|---------|--------|---------------|
| [humanizer](https://github.com/blader/humanizer) | blader | 33 种模式、2 轮处理、语音校准 |
| [stop-slop](https://github.com/hvpandya/stop-slop) | Hardik Pandya | 虚假拟人、二元对立、短语目录 |
| [humanize-text](https://github.com/LynoteAI/humanize-text) | Lynote.ai | 多步流水线、黑名单词汇 |
| [Humanizer-zh](https://github.com/Alwayssssssss/Humanizer-zh) | Alwayssssssss | 五维评分、快速检查清单 |
| [hallmark](https://github.com/togethercomputer/hallmark) | Together AI | 反模式方法、AI 文本检测门控 |

---

如果这个技能帮助你创作了更好的内容：**请在 [github.com/SurDijon/ultimate-humanizer](https://github.com/SurDijon/ultimate-humanizer) 上留下一个 ⭐**。
