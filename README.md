# MinnanSpeech-100h

**100h 闽南语（Hokkien / Southern Min）对话语音数据集**

121,018 段 · 16 kHz · 单声道 FLAC

欢迎在许可范围内用这 **100 小时闽南语对白** 训练语音翻译模型、试验低资源语音识别，或用留出的录音做独立评测。打开[Hugging Face 数据卡](https://huggingface.co/datasets/sssggghhh/MinnanSpeech-100h)可试听样本、查完整索引和获取划分脚本。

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

**快速导航**　[研究用途](#本数据适合什么研究) · [文件结构](#文件结构) · [质量与局限](#质量与局限) · [来源与许可](#来源许可与反馈)

## 本数据适合什么研究

- **闽南语语音翻译成普通话字幕**。用录音和 `text` 配对做微调，在未参与训练的集上对比微调前后的人名、数字和否定词翻译。
- **闽南语逐字识别**。两路 ASR 可用于伪标签实验。先留出一批录音，请熟悉闽南语的人独立听写，再以人工参考计算字错率。
- **复现实验划分**。下载[按集划分脚本](https://huggingface.co/datasets/sssggghhh/MinnanSpeech-100h/blob/main/split_example.py)，在解压目录运行 `python split_example.py`。按集划分的示例得到训练 76.91 小时、开发候选 10.38 小时、测试候选 12.71 小时。没有官方划分，请另外排查跨集说话人和重复对白。

我们重新解码了 v1 公开包里的全部 121,018 段 FLAC，逐个核对了文件 SHA-256 和采样帧数，全部与清单一致。合计 100.0006525 小时，包内没有发现解码后完全相同的音频。 普通话字幕多为意译，不能用作闽南语逐字真值。两路 ASR 和集内说话人标签都未经逐条人工核验。现阶段没有经独立人工听写验证的转写准确率，也没有实测的微调增益。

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

可从 ModelScope 获取完整包，GitHub 提供校验指南。欢迎分享训练时长、数据划分、参考稿制作方法及评测结果。一般问题请提交 [GitHub Issue](https://github.com/sssggghhh007/MinnanSpeech-100h/issues)。权利问题请提供对应片段 ID，不要在公开评论中上传身份证件等敏感资料。

---

**English summary.** MinnanSpeech-100h is a 100-hour Hokkien (Southern Min) conversational speech collection with 121,018 FLAC clips, Mandarin subtitle-derived text, two automatic ASR outputs, and episode-scoped speaker intervals. Text and speaker labels are machine-generated and have not been verified by line-by-line manual listening. For training and evaluation, see the [Hugging Face card](https://huggingface.co/datasets/sssggghhh/MinnanSpeech-100h) and download the full dataset from [ModelScope](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h).
