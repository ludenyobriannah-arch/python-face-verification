# Python Face Verification

A Google Colab computer-vision learning project that compares two images using facial embeddings and an illustrative three-way decision rule.

## What the project demonstrates

- Python functions, input validation and exception handling.
- Face detection and alignment using RetinaFace.
- Face embeddings using ArcFace through DeepFace.
- Cosine-distance comparison and a separate uncertain range.
- Boundary tests for the decision rule, independent of model inference.

## Workflow

```mermaid
flowchart LR
    A[Two consented photos] --> B[RetinaFace detection]
    B --> C[ArcFace embeddings]
    C --> D[Cosine distance]
    D --> E{Demo thresholds}
    E -->|At most 0.35| F[Likely match]
    E -->|Above 0.35 through 0.50| G[Uncertain]
    E -->|Above 0.50| H[Likely not a match]
```

The three labels describe model similarity only. Smaller distance indicates greater similarity under this model; it does not establish that two people are the same person.

| Cosine distance | Demo output |
| --- | --- |
| ≤ 0.35 | Likely Match |
| > 0.35 and ≤ 0.50 | Uncertain |
| > 0.50 | Likely Not a Match |

The cutoffs are intentionally illustrative; they have not been calibrated on a representative evaluation dataset.

## Run in Google Colab

1. Download [face_verification.ipynb](face_verification.ipynb) using GitHub's notebook file page.
2. Open [Google Colab](https://colab.research.google.com/) and upload the downloaded notebook.
3. Run the installation and decision-rule test cells.
4. Run the comparison cell, uploading one JPG or PNG at each prompt, with only one clear face in each image.
5. Review the similarity distance and demo label. Use only photos you have permission to process, and clear outputs before sharing the notebook.

Package installation and model weights require internet access. Versions are not yet pinned; no end-to-end inference run was performed during this portfolio review.

## Validation and limitations

The decision-rule checks cover exact threshold values, nearby values, and invalid non-finite or negative inputs. The comparison source was checked for Python syntax. These checks do **not** establish face-recognition accuracy, false-positive or false-negative rates, or demographic fairness.

The original project explores false-positive matches and conservative cutoffs. This reorganized version isolates uploads in temporary folders, validates upload count and file type, and avoids explicitly displaying the source images. It does not verify face count, provide liveness detection, or offer production-grade authentication. A result must not be used as the sole basis for identity, access, or other high-stakes decisions.

## Project files

- [Notebook](face_verification.ipynb): setup, decision rule, boundary tests and interactive comparison.

