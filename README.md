# MinnanSpeech-100h

**100h 闽南语（Hokkien / Southern Min）对话语音数据集**

121,018 段 · 16 kHz · 单声道 FLAC

面向闽南语语音研究，提供原始字幕、简体字幕、两路自动语音识别结果，以及按集编号的说话人时间段。

[ModelScope 数据集](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h) · [下载 ZIP（9.20 GB）](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h/resolve/master/MinnanSpeech-100h.zip?view=false) · [🔊 在线试听](#先试听) · [SHA256](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h/resolve/master/MinnanSpeech-100h.zip.sha256?view=false) · [下载与校验](DOWNLOAD.md) · [📋 数据卡](DATA_CARD.md) · [📜 Apache 2.0](LICENSE)

| 项目 | 说明 |
|---|---|
| **时长** | 100h |
| **规模** | 121,018 段，单段 1.000–14.958 秒 |
| **音频** | FLAC，16 kHz，16-bit PCM，单声道 |
| **字幕** | 原字幕和简体文本；主要是普通话意译，不是闽南语逐字稿 |
| **ASR** | 两路自动识别结果，供研究参考，不是人工标准答案 |
| **说话人** | 自动生成、集内编号的时间段；不确定处留空 |
| **人工核验** | 未逐条人工听审，不是人工精标语料 |
| **默认划分** | 未提供训练集、验证集或测试集划分 |

> **重要**　本数据不能直接当作人工核验的闽南语逐字转写集或说话人基准。字幕、ASR 和说话人标签都是不同性质的字段，请先按研究目标确认标签含义。

**快速导航**　[研究用途](#本数据适合什么研究) · [文件结构](#文件结构) · [质量与局限](#质量与局限) · [来源与许可](#来源许可与反馈)

## 本数据适合什么研究

- 闽南语语音到普通话书面文本的识别与语音翻译探索。
- 字幕与音频对齐、低资源方言数据筛选及噪声标签研究。
- 说话人区间处理的初步实验；这些自动标签不是人工说话人评测基准。

本项目尚未报告微调收益或独立人工准确率。

## 先试听

ModelScope「数据预览」的 default / preview 配置含 126 条带音频的分层抽检样本。这些试听样本包含于完整数据包内，不是单独划分的训练集或测试集。index / all 配置含 121,018 段索引，可按 ID 查询原包中的音频路径和同集片段。

| 示例 | 时长 | 原始字幕 | 简体字幕 |
|---|---:|---|---|
| [短句 FLAC](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h/resolve/master/preview/short.flac) | 3.50 秒 | 江小姐再見 | 江小姐再见 |
| [日常对白 FLAC](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h/resolve/master/preview/daily.flac) | 4.02 秒 | 家庭這麼幸福美滿真的很難得 | 家庭这么幸福美满真的很难得 |
| [较长对白 FLAC](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h/resolve/master/preview/long.flac) | 5.34 秒 | 這是我特別安排的是要讓我們一家人一起出去走走的 | 这是我特别安排的是要让我们一家人一起出去走走的 |

短句的两路自动识别分别给出「高小姐啊再见」和「江小姐 再見」。可打开上表的 FLAC 链接，直接对照录音与字幕。

## 文件结构

~~~text
audio/<source_group>/<hash_prefix>/<clip_id>.flac
segments.jsonl         # 主清单：文本、时间、说话人和质量信息
transcripts.tsv        # 便于浏览的文本表
speaker_turns.rttm     # 已赋编号的自动说话人区间
review_samples.jsonl   # 126 条抽检入口，不表示已人工通过
schema.json            # 字段和类型说明
SHA256SUMS             # 完整性校验
~~~

保留了既有无损导出结果，没有为凑整时长截断片段。16 kHz 为处理后的采样率。说话人编号只在同一 episode_id 内有效，不表示跨集身份；RTTM 未标注处不等于静音。

## 质量与局限

- 按原流程 A 档和附加机器规则筛选；筛选等级不等于人工准确率。
- 已对入选音频执行完整解码、帧数、文件与 PCM 哈希、时间轴及包内精确重复检查。
- 63,525 段至少含一个已赋编号的自动说话人区间，共 69,248 个已赋编号区间。
- 准备了 126 条分层抽检入口，未完成逐条人工听审。
- 噪声、音乐、叠话漏检、字幕意译、首尾对齐误差及说话人误判仍可能存在。
- 未提供默认数据划分，不声称说话人隔离，也未核实与其他公开语料完全无重叠。

完整标签字段及统计请见[标注指南](ANNOTATIONS.md)、[数据卡](DATA_CARD.md)和[统计信息](metadata/statistics.json)。

## 来源、许可与反馈

数据整理自公开可访问的网络媒体。公开版本未列具体作品名和内部溯源表；这不等于声音已匿名化，也不改变原始内容的权利归属。Apache 2.0 适用于维护者有权发布的项目内容，具体范围与反馈方式见 [NOTICE.md](NOTICE.md)。

完整音频和标签托管在 ModelScope，GitHub 提供项目说明与下载校验指南。一般问题请提交 [GitHub Issue](https://github.com/sssggghhh007/MinnanSpeech-100h/issues)。权利问题请提供对应片段 ID，不要在公开评论中上传身份证件等敏感资料。

---

**English summary.** MinnanSpeech-100h is a 100-hour Hokkien (Southern Min) conversational speech collection with 121,018 FLAC clips, Mandarin subtitle-derived text, two automatic ASR outputs, and episode-scoped speaker intervals. Text and speaker labels are machine-generated and have not been verified by line-by-line manual listening. The complete dataset is hosted on [ModelScope](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h).
