# 下载与校验

MinnanSpeech-100h v1 于 **2026-12-03（北京时间）**公开，许可为 [Apache-2.0](LICENSE)。

- [Hugging Face 数据卡](https://huggingface.co/datasets/sssggghhh/MinnanSpeech-100h) · 126 条可试听样本、121,018 条索引及示例划分脚本
- [ModelScope 数据集](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h)
- [下载 MinnanSpeech-100h.zip](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h/resolve/master/MinnanSpeech-100h.zip?view=false)
- [下载 SHA-256 校验文件](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h/resolve/master/MinnanSpeech-100h.zip.sha256?view=false)

ZIP 大小：**9,196,473,547 字节**（约 9.20 GB），含 **121,018 段、100.0006525 小时**音频。

~~~text
SHA-256  4b495feaa85ce304a87effc018e45eb6578bb7f3b9d3bce406fdf5121c31829a
~~~

Linux/macOS 下载后可执行 `shasum -a 256 MinnanSpeech-100h.zip`；Windows PowerShell 可执行 `Get-FileHash -Algorithm SHA256 .\MinnanSpeech-100h.zip`。比对通过后解压，`segments.jsonl` 中的 `audio` 是相对解压目录的路径。包内 `SHA256SUMS` 可进一步检验各文件。

公开版保留原音频字节、字幕、ASR 和说话人时间段，清理了内部来源字段并重新生成校验文件；早期内部 ZIP 的校验值不适用。
