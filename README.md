<div align="center">

# Synthetic English OCR Detection and Recognition 240K

### 240,000 aligned synthetic English OCR pairs for text detection and recognition

> **Current release: v2.0 — 240,000 paired samples**
>
> The GitHub and Hugging Face repository names still contain `120k` because
> they are the stable names of the original release. They are intentionally
> retained so existing links, posts, citations, stars, and download scripts
> continue to work. The current dataset contains **240K pairs**, not 120K.

## License

This dataset and its documentation are licensed under the
[Creative Commons Attribution-NonCommercial 4.0 International License](LICENSE).

Commercial use requires prior written permission from the author.

[![Dataset](https://img.shields.io/badge/🤗%20Hugging%20Face-Dataset-yellow)](https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k)
[![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-blue.svg)](LICENSE)
[![Language](https://img.shields.io/badge/Language-English-green.svg)](#dataset-language)
[![OCR](https://img.shields.io/badge/Task-OCR-orange.svg)](#supported-tasks)
[![Samples](https://img.shields.io/badge/Paired%20Samples-240%2C000-purple.svg)](#dataset-summary)
[![Version](https://img.shields.io/badge/Version-v2.0-informational.svg)](#version-history)

**Created by Trần Phi**

[Download Dataset](https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k)
·
[View Files](https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k/tree/main)
·
[Report an Issue](https://github.com/Phitran21/synthetic-ocr-en-det-rec-120k/issues)

</div>

---

## Important Dataset Size Notice

The current release contains exactly:

- **240,000 full detector images**
- **240,000 matching recognition crops**
- **240,000 detector JSONL records**
- **240,000 recognizer JSONL records**
- **480,000 JPEG files in total**

Each numeric sample ID has one detector image and one recognizer crop:

```text
images/en_00000001.jpg  ↔  crops/en_00000001.jpg
images/en_00000002.jpg  ↔  crops/en_00000002.jpg
...
images/en_00240000.jpg  ↔  crops/en_00240000.jpg
```

This means the dataset contains **240,000 aligned OCR pairs**. The 480,000 JPEG
files are two representations of those 240,000 samples, not 480,000
independent text samples.

The stable repository identifier remains:

```text
synthetic-ocr-en-det-rec-120k
```

The `120k` suffix is a legacy name from v1.0. The repository was expanded in
place to preserve old URLs and citations.

## Overview

**Synthetic English OCR Detection and Recognition 240K** is a large synthetic
dataset for training and evaluating English optical character recognition
systems.

It contains:

- **240,000 full-size detector images**
- **240,000 cropped recognition images**
- Polygon-based text-region annotations
- Ground-truth English transcriptions
- Rotation and crop metadata
- JSONL annotation files
- Separate but ID-aligned detector and recognizer packages

The dataset supports both major stages of a complete OCR pipeline:

```text
Input image
    ↓
Text detection
    ↓
Polygon text regions
    ↓
Image cropping
    ↓
Text recognition
    ↓
English text
```

The complete dataset is hosted on Hugging Face:

> https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k

The URL contains the legacy `120k` repository name, while the current release
contains 240,000 paired samples.

## Dataset Summary

| Property | Value |
|---|---:|
| Dataset title | Synthetic English OCR Detection and Recognition 240K |
| Stable repository name | synthetic-ocr-en-det-rec-120k |
| Current version | v2.0 |
| Creator | Trần Phi |
| Language | English |
| Paired OCR samples | 240,000 |
| Full detector images | 240,000 |
| Recognition crops | 240,000 |
| Total JPEG files | 480,000 |
| Detector records | 240,000 |
| Recognizer records | 240,000 |
| Annotation format | JSON Lines |
| Detection annotation | Multi-point polygon |
| Image format | JPEG |
| Dataset type | Synthetic OCR |
| Public license | CC BY-NC 4.0 |
| Commercial use | Prior written permission required |

## Supported Tasks

This dataset can be used for:

- Optical character recognition
- English text detection
- English text recognition
- Scene text recognition
- Document text extraction
- Polygon-based text localization
- OCR preprocessing research
- End-to-end OCR pipelines
- Synthetic OCR data research
- Mobile OCR model development
- ONNX and ONNX Runtime experiments
- Lightweight OCR model training

## Dataset Language

The dataset contains primarily:

```text
English: en
Direction: horizontal
```

Samples include differences in:

- Font family
- Font weight
- Italic and regular styles
- Text length
- Text position
- Rotation angle
- Background type
- Text-region geometry
- Crop dimensions

## Download

The complete files are distributed through Hugging Face.

### Dataset page

```text
https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k
```

### Download with Hugging Face CLI

Install the client:

```bash
pip install -U huggingface_hub
```

Download the complete dataset:

```bash
hf download \
  Phitran21/synthetic-ocr-en-det-rec-120k \
  --repo-type dataset \
  --local-dir synthetic-ocr-en-det-rec-240k
```

The local directory may use `240k` even though the stable remote repository
name still uses `120k`.

### Clone using Git LFS

```bash
git lfs install

git clone \
  https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k
```

## Repository Structure

The downloaded dataset has the following structure:

```text
synthetic-ocr-en-det-rec-120k/
├── detector/
│   ├── detector.jsonl
│   └── images/
│       ├── part_001.zip
│       ├── part_002.zip
│       ├── part_003.zip
│       ├── part_004.zip
│       ├── part_005.zip
│       ├── part_006.zip
│       ├── part_007.zip
│       ├── part_008.zip
│       ├── part_009.zip
│       └── part_010.zip
│
└── recognizer/
    ├── recognizer.jsonl
    └── crops/
        ├── part_001.zip
        ├── part_002.zip
        ├── part_003.zip
        ├── part_004.zip
        ├── part_005.zip
        ├── part_006.zip
        ├── part_007.zip
        ├── part_008.zip
        ├── part_009.zip
        └── part_010.zip
```

The image collections are split into approximately equal ZIP archives to
simplify downloading, transfer, integrity checking, and extraction.

### v2.0 archive extension

The additional samples introduced for the 240K release are stored in:

| ZIP part | Sample ID range | Files in each detector/recognizer ZIP |
|---|---:|---:|
| `part_006.zip` | 120791–144632 | 23,842 |
| `part_007.zip` | 144633–168474 | 23,842 |
| `part_008.zip` | 168475–192316 | 23,842 |
| `part_009.zip` | 192317–216158 | 23,842 |
| `part_010.zip` | 216159–240000 | 23,842 |

## File Descriptions

### Detector files

```text
detector/detector.jsonl
detector/images/part_001.zip
detector/images/part_002.zip
detector/images/part_003.zip
detector/images/part_004.zip
detector/images/part_005.zip
detector/images/part_006.zip
detector/images/part_007.zip
detector/images/part_008.zip
detector/images/part_009.zip
detector/images/part_010.zip
```

The detector subset is used to train models that locate text inside complete
images.

Relationship:

```text
detector.jsonl
      ↕
images/en_XXXXXXXX.jpg
```

Each record contains:

- Full image path
- Image width
- Image height
- One or more text items
- Polygon coordinates
- Ground-truth text
- Language code
- Text direction
- Annotation confidence
- Synthetic-data metadata

### Recognizer files

```text
recognizer/recognizer.jsonl
recognizer/crops/part_001.zip
recognizer/crops/part_002.zip
recognizer/crops/part_003.zip
recognizer/crops/part_004.zip
recognizer/crops/part_005.zip
recognizer/crops/part_006.zip
recognizer/crops/part_007.zip
recognizer/crops/part_008.zip
recognizer/crops/part_009.zip
recognizer/crops/part_010.zip
```

The recognizer subset is used to train models that convert cropped text images
into English text.

Relationship:

```text
recognizer.jsonl
       ↕
crops/en_XXXXXXXX.jpg
```

Each record contains:

- Cropped image path
- Ground-truth transcription
- Language code
- Text direction
- Original source image
- Original polygon
- Crop bounding box
- Rotation angle

## Pair Alignment

The detector and recognizer subsets are aligned by numeric sample ID:

```text
Detector image:     images/en_00012345.jpg
Recognizer crop:   crops/en_00012345.jpg
Detector record:   detector JSONL record for ID 00012345
Recognizer record: recognizer JSONL record for ID 00012345
Ground-truth text: identical in both records
```

The two subsets can be trained independently or combined in an end-to-end OCR
pipeline.

When splitting the dataset into training, validation, and test sets, use the
same IDs for both subsets to preserve pair alignment.

## Detector Annotation Format

Each line of `detector.jsonl` is an independent JSON object.

Example:

```json
{
  "image": "images/en_00000001.jpg",
  "width": 960,
  "height": 640,
  "items": [
    {
      "polygon": [
        [676, 144],
        [682, 146],
        [688, 149],
        [693, 154]
      ],
      "text": "Example English text.",
      "lang": "en",
      "direction": "horizontal",
      "confidence": 1.0
    }
  ],
  "synthetic": true
}
```

### Detector fields

| Field | Description |
|---|---|
| `image` | Relative path to the full image |
| `width` | Original image width |
| `height` | Original image height |
| `items` | List of text regions |
| `polygon` | Ordered points surrounding the text region |
| `text` | Ground-truth transcription |
| `lang` | Language code |
| `direction` | Text direction |
| `confidence` | Annotation confidence |
| `background` | Background source or identifier |
| `font` | Font used during generation |
| `synthetic` | Indicates synthetic generation |

The polygons use multiple ordered coordinate points rather than only four
rectangle corners. This provides a more detailed boundary around rotated or
transformed text.

## Recognizer Annotation Format

Each line of `recognizer.jsonl` represents one cropped text image.

Example:

```json
{
  "image": "crops/en_00000001.jpg",
  "text": "Example English text.",
  "lang": "en",
  "direction": "horizontal",
  "source_image": "images/en_00000001.jpg",
  "source_polygon": [
    [676, 144],
    [682, 146],
    [688, 149],
    [693, 154]
  ],
  "crop_box": [39, 92, 767, 314],
  "rotation": -3.257
}
```

### Recognizer fields

| Field | Description |
|---|---|
| `image` | Relative path to the cropped image |
| `text` | Expected OCR transcription |
| `lang` | Language code |
| `direction` | Text direction |
| `source_image` | Original full image |
| `source_polygon` | Polygon used to locate the text |
| `crop_box` | Crop rectangle |
| `rotation` | Applied or detected rotation angle |

## Extraction

### Extract detector images

From the downloaded dataset directory:

```bash
mkdir -p extracted_detector

for archive in detector/images/part_*.zip; do
  unzip "$archive" -d extracted_detector
done
```

Expected result:

```text
extracted_detector/
└── images/
    ├── en_00000001.jpg
    ├── en_00000002.jpg
    ├── ...
    └── en_00240000.jpg
```

Use these files with:

```text
detector/detector.jsonl
```

### Extract recognizer crops

```bash
mkdir -p extracted_recognizer

for archive in recognizer/crops/part_*.zip; do
  unzip "$archive" -d extracted_recognizer
done
```

Expected result:

```text
extracted_recognizer/
└── crops/
    ├── en_00000001.jpg
    ├── en_00000002.jpg
    ├── ...
    └── en_00240000.jpg
```

Use these files with:

```text
recognizer/recognizer.jsonl
```

## Load JSONL with Python

### Load detector records

```python
import json
from pathlib import Path


annotation_path = Path("detector/detector.jsonl")

with annotation_path.open("r", encoding="utf-8") as file:
    first_record = json.loads(next(file))

print("Image:", first_record["image"])
print("Image size:", first_record["width"], first_record["height"])
print("Text regions:", len(first_record["items"]))
print("First polygon:", first_record["items"][0]["polygon"])
print("Text:", first_record["items"][0]["text"])
```

### Load recognizer records

```python
import json
from pathlib import Path


annotation_path = Path("recognizer/recognizer.jsonl")

with annotation_path.open("r", encoding="utf-8") as file:
    first_record = json.loads(next(file))

print("Crop:", first_record["image"])
print("Text:", first_record["text"])
print("Rotation:", first_record["rotation"])
```

## Validate the Dataset

Validate every JSONL record:

```python
import json
from pathlib import Path


def validate_jsonl(path: Path) -> int:
    count = 0

    with path.open("r", encoding="utf-8") as file:
        for line_number, line in enumerate(file, start=1):
            try:
                json.loads(line)
            except json.JSONDecodeError as error:
                raise RuntimeError(
                    f"Invalid JSON in {path} at line {line_number}: {error}"
                ) from error

            count += 1

    return count


detector_count = validate_jsonl(
    Path("detector/detector.jsonl")
)

recognizer_count = validate_jsonl(
    Path("recognizer/recognizer.jsonl")
)

print("Detector records:", detector_count)
print("Recognizer records:", recognizer_count)
```

Expected output for v2.0:

```text
Detector records: 240000
Recognizer records: 240000
```

Check archive integrity on Ubuntu:

```bash
for archive in \
  detector/images/part_*.zip \
  recognizer/crops/part_*.zip
do
  echo "Checking: $archive"
  unzip -tq "$archive" || exit 1
done

echo "All ZIP archives are valid."
```

## Suggested Dataset Split

The dataset is provided as one complete collection.

A practical experimental split is:

| Split | Percentage | Approximate samples |
|---|---:|---:|
| Training | 90% | 216,000 |
| Validation | 5% | 12,000 |
| Test | 5% | 12,000 |

Use a fixed random seed so experiments can be reproduced.

```python
import json
import random
from pathlib import Path


random.seed(42)

source_path = Path("recognizer/recognizer.jsonl")

with source_path.open("r", encoding="utf-8") as file:
    records = [json.loads(line) for line in file]

random.shuffle(records)

total = len(records)
train_end = int(total * 0.90)
validation_end = int(total * 0.95)

splits = {
    "train": records[:train_end],
    "validation": records[train_end:validation_end],
    "test": records[validation_end:],
}

for split_name, split_records in splits.items():
    output_path = Path(
        f"recognizer_{split_name}.jsonl"
    )

    with output_path.open("w", encoding="utf-8") as file:
        for record in split_records:
            file.write(
                json.dumps(record, ensure_ascii=False) + "\n"
            )

    print(split_name, len(split_records))
```

If creating detector and recognizer splits, use the same selected sample IDs in
both JSONL files.

## Compatible OCR Architectures

The dataset format can be adapted for many OCR architectures and toolkits.

### Text detection

Potential detector architectures include:

- DBNet
- CRAFT
- EAST
- Segmentation-based detectors
- Polygon regression models
- Custom text-region detectors

Some frameworks require four-point quadrilaterals or rectangular bounding
boxes. Convert the multi-point polygons during preprocessing when necessary.

### Text recognition

Potential recognizer architectures include:

- CRNN
- CTC-based OCR
- Transformer OCR
- Attention-based recognition
- SVTR
- PARSeq-style recognition
- Custom CNN-RNN recognizers
- Mobile ONNX recognition models

Compatibility may require converting the JSONL annotations into the target
framework's expected format.

## Data Quality and Validation

The annotations were generated automatically as part of the same synthetic
rendering pipeline that produced the images and crops.

Because the text, polygon, crop, and transcription originate from the same
pipeline, labels are expected to align closely with their corresponding images.

The v2.0 dataset was packaged with the following checks:

- Detector and recognizer JSON syntax
- Continuous sample IDs through `00240000`
- Matching detector and recognizer IDs
- Matching detector and recognizer text
- Missing image and crop detection
- Duplicate-ID detection
- Duplicate-text checks for the newly generated extension
- ZIP path verification
- ZIP CRC verification

Users should still perform independent validation before training production
systems.

## Intended Uses

Permitted public-license uses include:

- Academic research
- Education
- Personal experiments
- Non-commercial model training
- Non-commercial applications
- OCR benchmarking
- Computer vision research
- Synthetic-data research
- Student projects
- Open research publications

## Commercial Use

Commercial use is **not granted** by the public dataset license.

Commercial use includes, but is not limited to:

- Paid software
- Paid mobile applications
- Paid APIs
- Enterprise products
- Commercial OCR services
- Commercial model training
- Commercial dataset redistribution
- Internal commercial deployment
- Products that generate direct or indirect revenue

Prior written permission from the creator is required for commercial use.

Commercial licensing requests should include:

- Organization or individual name
- Intended use
- Product or service description
- Expected distribution
- Whether trained models will be redistributed
- Contact information

## Limitations

This is a synthetic OCR dataset.

It may not fully represent:

- Natural camera noise
- Real-world lighting
- Severe motion blur
- Handwritten text
- Highly curved text
- Extremely low-resolution text
- Complex natural scenes
- Physical surface deformation
- Every English font or writing style
- Every document layout

Some source sentences may also be unusual, imperfect, or semantically
unnatural.

For production systems, combining this dataset with legally compatible
real-world OCR datasets is recommended.

Users should independently validate:

- Image readability
- Polygon boundaries
- Text accuracy
- Duplicate samples
- Distribution balance
- Archive integrity
- Suitability for their intended application

## License

The dataset and accompanying documentation are released under:

**Creative Commons Attribution-NonCommercial 4.0 International  
CC BY-NC 4.0**

You may:

- Copy and redistribute the material
- Adapt and transform the material
- Use it for research
- Use it for education
- Train non-commercial models
- Publish non-commercial experimental results

You must:

- Credit the creator
- Identify the dataset
- Provide a reference to the original repository
- Indicate significant modifications
- Use the material only for non-commercial purposes under the public license

You may not:

- Use the dataset commercially without written permission
- Sell the dataset
- Sell access to the dataset
- Integrate it into a commercial product without permission
- Provide a paid service based on the dataset without permission
- Claim authorship of the original dataset
- Remove attribution notices

See the repository's [`LICENSE`](LICENSE) file for the applicable licensing
notice.

## Attribution

Recommended attribution:

```text
Synthetic English OCR Detection and Recognition 240K
Version 2.0
Created by Trần Phi
Hugging Face: Phitran21/synthetic-ocr-en-det-rec-120k
License: CC BY-NC 4.0
```

Recommended model-card attribution:

```text
This model was trained using the Synthetic English OCR Detection
and Recognition 240K dataset (v2.0), created by Trần Phi.

Dataset:
https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k
```

The Hugging Face URL contains the legacy `120k` repository identifier for
backward compatibility.

## Citation

When using this dataset in a publication, model card, repository, or research
project, please cite:

```bibtex
@dataset{tran_phi_synthetic_ocr_en_240k,
  author       = {Trần Phi},
  title        = {Synthetic English OCR Detection and Recognition 240K},
  year         = {2026},
  version      = {2.0},
  publisher    = {Hugging Face},
  url          = {https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k},
  note         = {240,000 aligned English synthetic OCR pairs for text detection and recognition}
}
```

## Author

### Trần Phi

Creator and maintainer of the dataset.

- Hugging Face: [Phitran21](https://huggingface.co/Phitran21)
- Website: [toren.io.vn](https://toren.io.vn)
- Facebook: [Contact through Facebook](https://www.facebook.com/share/1PqDzPQJYf/)
- Email: `phihhhhhhhhhh@gmail.com`

Email is checked infrequently. For public technical questions, bug reports, or
dataset discussions, please use GitHub Issues or the Hugging Face Community
tab.

## Contact and Support

For technical issues, include:

- Affected archive name
- Affected image filename
- JSONL file name
- JSONL line number
- Description of the problem
- Minimal reproduction steps
- Screenshot or sample where appropriate

Public dataset discussion:

```text
https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k/discussions
```

## Contributing

Contributions that improve documentation, validation tools, loaders,
converters, or dataset usage examples are welcome.

Do not submit copyrighted images, fonts, text collections, or other materials
without appropriate permission.

Before submitting a pull request:

1. Describe the proposed change.
2. Keep the existing dataset paths compatible.
3. Test Python examples.
4. Avoid changing annotation semantics without discussion.
5. Document any format conversion clearly.

## Version History

### v2.0 — Current release

- 240,000 full detector images
- 240,000 recognition crops
- 240,000 aligned detector/recognizer pairs
- 480,000 JPEG files in total
- Detector JSONL annotations
- Recognizer JSONL annotations
- Ten detector ZIP archives
- Ten recognizer ZIP archives
- Continuous IDs through `en_00240000.jpg`

### v1.0 — Legacy 120K release

- Initial approximately 120K paired OCR release
- Five detector ZIP archives
- Five recognizer ZIP archives
- Original stable repository name:
  `synthetic-ocr-en-det-rec-120k`

The repository name was retained when v2.0 expanded the dataset to 240K so old
links, posts, citations, and scripts would remain valid.

## Acknowledgements

This project benefits from the broader open-source OCR, computer vision,
Python, machine-learning, and font-tooling communities.

If this dataset is useful to your work:

- Star this GitHub repository
- Like the Hugging Face dataset
- Reference the original dataset
- Share experimental results with the community

<div align="center">

### Download the complete 240K dataset on Hugging Face

[![Open Dataset](https://img.shields.io/badge/Open%20240K%20Dataset-Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface)](https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k)

### The repository URL uses the legacy `120k` name; the current release contains 240,000 pairs.

</div>
