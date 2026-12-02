# MinnanSpeech-100h

面向闽南语语音研究的约 100 小时对话语音数据，包含普通话字幕文本、双路自动识别参考、说话人时间段和质量信息。

**v1 已于 2026-12-03 在 ModelScope 公开，采用 [Apache License 2.0](LICENSE)。**

[ModelScope 数据集](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h) · [下载 ZIP（9.20 GB）](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h/resolve/master/MinnanSpeech-100h.zip?view=false) · [下载与校验说明](DOWNLOAD.md)

## 数据概况

| 项目 | 内容 |
| --- | --- |
| 时长和片段 | 100.0006525 小时，121,018 段 |
| 音频 | FLAC，16 kHz，16-bit PCM，单声道；每段 1.000–14.958 秒 |
| 文字 | 字幕原文、简体字幕文本、两路自动语音识别结果 |
| 说话人 | 自动标注的时间段与集内编号，不确定的区间留空 |
| 人工核验 | 未逐条人工听审，不属于人工精标语料 |

**中文字幕主要是闽南语的普通话意译，不是闽南语逐字稿。** 双路 ASR 仅供参考，不是人工正确答案。数据可用于研究闽南语语音到普通话文本、字幕对齐、噪声标签和说话人处理；不提供默认训练／验证／测试划分。

## 数据包结构

~~~text
audio/<source_group>/<hash_prefix>/<clip_id>.flac
segments.jsonl         # 主清单：文本、时间、说话人与质量信息
transcripts.tsv       # 便于浏览的文本表
speaker_turns.rttm     # 已赋编号的自动说话人时间段
review_samples.jsonl  # 126 条分层抽检入口，未标为人工通过
schema.json           # 字段和类型说明
SHA256SUMS            # 包内文件校验
~~~

说话人编号只在同一 `episode_id` 内有效。63,525 段至少包含一个已赋编号区间，共 69,248 个区间；未知部分不强行编号，RTTM 中未标注处不等于静音。详见[数据卡](DATA_CARD.md)、[标签指南](ANNOTATIONS.md)和[统计信息](metadata/statistics.json)。

## 来源与许可

数据整理自公开可访问的网络媒体。公开版不列具体作品名称，也不包含内部溯源表；这不等于对声音作了匿名化。Apache 2.0 适用于项目维护者有权许可的发布内容。权利范围与反馈方式见 [NOTICE.md](NOTICE.md)。

GitHub 托管文档和发布入口，完整音频及标签由 ModelScope 托管。问题可通过 [Issues](https://github.com/sssggghhh007/MinnanSpeech-100h/issues) 反馈。

**English summary:** MinnanSpeech-100h contains 121,018 Minnan conversational speech clips (100.00065 hours), with Mandarin subtitle-derived text, automatic ASR outputs, and episode-scoped speaker turns. These are not manually verified ground-truth labels. The Apache-2.0 release is available on [ModelScope](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h).
