# X-Forge: Multi-Intensity Synthetic Face Manipulation Dataset

\<p align="center">   \<b>A Research Dataset for Deepfake Detection and Synthetic Media Forensics\</b> \</p>

## Overview

**X-Forge** is a multi-intensity synthetic facial manipulation dataset developed to support research in deepfake detection, synthetic media analysis, and facial image forensics.

The dataset consists of authentic facial images and AI-manipulated facial images generated across multiple intensity levels using an AI-based image generation pipeline.

Unlike conventional binary real-versus-fake datasets, X-Forge incorporates multiple manipulation intensity categories, enabling researchers to investigate synthetic facial alterations at varying degrees of manipulation.

The primary objective is to provide a structured dataset for developing, evaluating, and improving deepfake detection and image authenticity classification models.

## Dataset Highlights

- Authentic facial images sourced from FFHQ.
- AI-generated manipulated facial images.
- 43 manipulation intensity levels.
- Intensity-based image categorization.
- Structured metadata and image annotations.
- Designed for binary and multi-class classification research.

## Dataset Information

| Attribute               | Description                                   |
| ----------------------- | --------------------------------------------- |
| Dataset Name            | X-Forge                                       |
| Domain                  | Deepfake Detection                            |
| Data Type               | Facial Images                                 |
| Original Dataset        | FFHQ                                          |
| Generation Framework    | Stable Diffusion XL (SDXL)                    |
| Manipulation Categories | 43 intensity levels                           |
| Annotation Format       | CSV Metadata                                  |
| Primary Applications    | Computer Vision and Synthetic Media Forensics |

## Dataset Structure

```text
X-Forge-Dataset/
│
├── Authentic/
│
├── Generated/
│   ├── Intensity_100/
│   ├── Intensity_90/
│   ├── Intensity_80/
│   └── ... 
│
├── metadata.csv
│
└── README.md
```

The authentic images and generated images are organized separately. Generated images are categorized according to their assigned manipulation intensity levels.

## Dataset Generation Methodology

The dataset was developed using authentic facial images from the Flickr-Faces-HQ (FFHQ) dataset.

Stable Diffusion XL (SDXL) was used as the AI-based image generation framework to create manipulated facial image variations.

The generation pipeline involves:

1. Collection of authentic facial images.
2. Preparation of source images for manipulation.
3. Application of controlled AI-based facial image manipulation.
4. Generation of synthetic images across different intensity levels.
5. Categorization and storage of generated images.
6. Preparation of structured metadata for image identification and classification.

The multi-intensity approach allows researchers to investigate the relationship between manipulation strength and the visual characteristics of synthetic facial images.

## Metadata

The dataset includes a CSV metadata file containing information associated with the images.

The metadata is intended to support:

- Image identification.
- Authenticity classification.
- Manipulation intensity categorization.
- Source-image tracking.
- Dataset organization and analysis.

Refer to the metadata documentation for details about individual fields.

## Potential Research Applications

X-Forge can be used for research involving:

- Binary Real vs Fake Classification.
- Multi-Class Manipulation Intensity Classification.
- CNN-Based Deepfake Detection.
- Synthetic Facial Image Analysis.
- AI-Based Image Forensics.
- Robustness Evaluation of Deepfake Detection Models.
- Research on Subtle Synthetic Image Manipulations.

## Dataset Limitations

- The dataset is generated using a specific AI-based manipulation pipeline.
- Synthetic image characteristics may vary depending on generation settings.
- Results obtained using X-Forge alone may not represent performance on all real-world deepfakes.
- Independent datasets should be used for cross-dataset evaluation and generalization testing.

## Acknowledgements

We acknowledge the contributors of the FFHQ dataset and the developers of Stable Diffusion XL and associated tools used during dataset development.

We also acknowledge all team members who contributed to dataset generation, organization, and preparation.

## Dataset Availability

The public dataset will be made available through:

- **Kaggle:** To be added.
- **Hugging Face:** To be added.

## Citation

Citation information will be provided following the official dataset release.

## License and Usage

The dataset's redistribution and usage conditions will be specified in the official release after reviewing the applicable FFHQ source-image licensing conditions and image-generation model terms.

---

**X-Forge**
*Exploring Synthetic Facial Manipulation Across Multiple Intensity Levels.*
