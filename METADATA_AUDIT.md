# MinnanSpeech-100h | Audit the duration and speaker counts from metadata

[Hugging Face dataset card](https://huggingface.co/datasets/sssggghhh/MinnanSpeech-100h) · Try Hokkien speech translation, download the episode split example and evaluate on independently transcribed clips.

How close is “100 hours” to the reported total? We maintain [MinnanSpeech-100h](https://github.com/sssggghhh007/MinnanSpeech-100h), a collection of 121,018 Hokkien dialogue clips. This check uses one public JSON file and requires no audio. It helps researchers distinguish a rounded dataset name, a precise duration and the availability of automatic labels.

## Check the arithmetic

The [statistics file](https://github.com/sssggghhh007/MinnanSpeech-100h/blob/HEAD/metadata/statistics.json) reports 5,760,037,584 frames at 16,000 frames per second. The [data card](https://github.com/sssggghhh007/MinnanSpeech-100h/blob/HEAD/DATA_CARD.md) describes mono FLAC audio with 16-bit PCM. Bit depth has no place in the frame-to-duration calculation.

| Quantity | Calculation | Expected result |
|---|---|---:|
| Total seconds | 5,760,037,584 ÷ 16,000 | 360,002.349 s |
| Time above 100 hours | 360,002.349 − 360,000 | 2.349 s |
| Mean clip length | 360,002.349 ÷ 121,018 | 2.9748 s |
| Clips with no assigned speaker interval | 121,018 − 63,525 | 57,493 |
| Assigned intervals beyond the first per labeled clip | 69,248 − 63,525 | 5,723 |

To repeat this check, record your revision with `git rev-parse HEAD` and run the following Python code from the repository root.

```python
import json
from decimal import Decimal
from pathlib import Path

path = Path("metadata/statistics.json")
d = json.loads(path.read_text(encoding="utf-8"), parse_float=Decimal)
seconds = Decimal(d["actual_frames"]) / d["sample_rate_hz"]
assert seconds == d["actual_seconds"]
assert seconds / 3600 == d["actual_hours"]
n = d["clips"]
assigned = d["clips_with_at_least_one_assigned_speaker_interval"]
intervals = d["assigned_speaker_intervals_in_rttm"]
print(seconds, seconds - 360000, round(seconds / n, 4))
print(n - assigned, intervals - assigned)
```

This verifies consistency among the reported fields. An independent measurement of individual audio files would require a separate procedure.

## Interpret the final two rows carefully

One clip can contain more than two intervals. The extra 5,723 intervals therefore cannot tell us how many clips contain multiple speakers. Likewise, a clip without an assigned speaker can contain audible dialogue. Speaker IDs only have meaning within the same episode.

The [annotation guide](https://github.com/sssggghhh007/MinnanSpeech-100h/blob/HEAD/ANNOTATIONS.md) describes mainly Mandarin subtitle paraphrases. They cannot establish verbatim Hokkien ground truth. Both ASR outputs and the speaker labels lack clip-by-clip human verification. Researchers exploring speech translation or label selection should define a separate human review protocol before reporting accuracy.

## Record the release and reuse terms

The maintainers confirm permission to publish this dataset. The [ModelScope file listing](https://modelscope.cn/datasets/sssggghhh/MinnanSpeech-100h/files) includes the archive. Please check the rights applicable to your intended reuse, including training, commercial use or redistribution. The statistics file still says `documentation_public_audio_not_yet_published` and sets both `redistribution_rights_verified` and `audio_license_granted` to `false`. Record this metadata discrepancy separately from the publication status. Under the [notice](https://github.com/sssggghhh007/MinnanSpeech-100h/blob/HEAD/NOTICE.md), Apache-2.0 applies only to material the maintainers can license. Third-party rights remain with their holders. Voice anonymity cannot be assumed.

For [metadata feedback](https://github.com/sssggghhh007/MinnanSpeech-100h/issues), include the revision, field names, calculation, expected value and observed value. Please omit audio, personal documents and guesses about speaker identity.
