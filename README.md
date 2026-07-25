<div align="center">

# Synthetic English OCR Detection and Recognition 120K

### 120,792 synthetic English OCR images for text detection and recognition

## License

This dataset and its documentation are licensed under the
[Creative Commons Attribution-NonCommercial 4.0 International License](LICENSE).

Commercial use requires prior written permission from the author.

[![Dataset](https://img.shields.io/badge/🤗%20Hugging%20Face-Dataset-yellow)](https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k)
[![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-blue.svg)](LICENSE)
[![Language](https://img.shields.io/badge/Language-English-green.svg)](#dataset-language)
[![OCR](https://img.shields.io/badge/Task-OCR-orange.svg)](#supported-tasks)
[![Samples](https://img.shields.io/badge/Samples-120%2C792-purple.svg)](#dataset-summary)

**Created by Trần Phi**

[Download Dataset](https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k)
·
[View Files](https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k/tree/main)
·
[Report an Issue](https://github.com/Phitran21/synthetic-ocr-en-det-rec-120k/issues)

</div>

---

## Overview

**Synthetic English OCR Detection and Recognition 120K** is a large synthetic dataset for training and evaluating English optical character recognition systems.

It contains:

- **120,792 full-size detector images**
- **120,792 cropped recognition images**
- Polygon-based text-region annotations
- Ground-truth English transcriptions
- Rotation and crop metadata
- JSONL annotation files
- Separate detector and recognizer packages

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

The full dataset is hosted on Hugging Face:

> https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k

## Dataset Summary

| Property | Value |
|---|---:|
| Dataset name | Synthetic English OCR Detection and Recognition 120K |
| Creator | Trần Phi |
| Language | English |
| Full detector images | 120,792 |
| Recognition crops | 120,792 |
| Detector records | 120,792 |
| Recognizer records | 120,792 |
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

The full files are distributed through Hugging Face:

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
  --local-dir synthetic-ocr-en-det-rec-120k
```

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
│       └── part_005.zip
│
└── recognizer/
    ├── recognizer.jsonl
    └── crops/
        ├── part_001.zip
        ├── part_002.zip
        ├── part_003.zip
        ├── part_004.zip
        └── part_005.zip
```

The image collections are split into approximately equal ZIP archives to simplify downloading, transfer, integrity checking, and extraction.

## File Descriptions

### Detector files

```text
detector/detector.jsonl
detector/images/part_001.zip
detector/images/part_002.zip
detector/images/part_003.zip
detector/images/part_004.zip
detector/images/part_005.zip
```

The detector subset is used to train models that locate text inside complete images.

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
```

The recognizer subset is used to train models that convert cropped text images into English text.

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

The polygons use multiple ordered coordinate points rather than only four rectangle corners. This provides a more detailed boundary around rotated or transformed text.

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
    └── ...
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
    └── ...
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

| Split | Percentage |
|---|---:|
| Training | 90% |
| Validation | 5% |
| Test | 5% |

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

Some frameworks require four-point quadrilaterals or rectangular bounding boxes. Convert the multi-point polygons during preprocessing when necessary.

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

Compatibility may require converting the JSONL annotations into the target framework's expected format.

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

Some source sentences may also be unusual, imperfect, or semantically unnatural.

For production systems, combining this dataset with legally compatible real-world OCR datasets is recommended.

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

See the repository's [`LICENSE`](LICENSE) file for the applicable licensing notice.

## Attribution

Recommended attribution:

```text
Synthetic English OCR Detection and Recognition 120K
Created by Trần Phi
Hugging Face: Phitran21/synthetic-ocr-en-det-rec-120k
License: CC BY-NC 4.0
```

Recommended model-card attribution:

```text
This model was trained using the Synthetic English OCR Detection
and Recognition 120K dataset created by Trần Phi.

Dataset:
https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k
```

## Citation

When using this dataset in a publication, model card, repository, or research project, please cite:

```bibtex
@dataset{tran_phi_synthetic_ocr_en_120k,
  author       = {Trần Phi},
  title        = {Synthetic English OCR Detection and Recognition 120K},
  year         = {2026},
  publisher    = {Hugging Face},
  url          = {https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k},
  note         = {English synthetic OCR dataset for text detection and recognition}
}
```

## Author

### Trần Phi

Creator and maintainer of the dataset.

- Hugging Face: [Phitran21](https://huggingface.co/Phitran21)
- Website: [toren.io.vn](https://toren.io.vn)
- Facebook: [Contact through Facebook](https://www.facebook.com/share/1PqDzPQJYf/)
- Email: `phihhhhhhhhhh@gmail.com`

Email is checked infrequently. For public technical questions, bug reports, or dataset discussions, please use GitHub Issues or the Hugging Face Community tab.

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

Contributions that improve documentation, validation tools, loaders, converters, or dataset usage examples are welcome.

Do not submit copyrighted images, fonts, text collections, or other materials without appropriate permission.

Before submitting a pull request:

1. Describe the proposed change.
2. Keep the existing dataset paths compatible.
3. Test Python examples.
4. Avoid changing annotation semantics without discussion.
5. Document any format conversion clearly.

## Version

Current release:

```text
v1.0
```

Release contents:

- 120,792 full detector images
- 120,792 recognition crops
- Detector JSONL annotations
- Recognizer JSONL annotations
- Five detector ZIP archives
- Five recognizer ZIP archives

## Acknowledgements

This project benefits from the broader open-source OCR, computer vision, Python, machine-learning, and font-tooling communities.

If this dataset is useful to your work:

- Star this GitHub repository
- Like the Hugging Face dataset
- Reference the original dataset
- Share experimental results with the community

<div align="center">

### Download the complete dataset on Hugging Face

[![Open Dataset](https://img.shields.io/badge/Open%20Dataset-Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface)](https://huggingface.co/datasets/Phitran21/synthetic-ocr-en-det-rec-120k)

</div>
