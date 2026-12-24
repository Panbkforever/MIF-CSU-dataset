# MIF-CSU Dataset

This repository contains an authorized subset of circuit schematic images and annotations associated with **MIF-CSU: Evidence-Guided Multi-source Information Fusion for Circuit Schematic Understanding and Netlist Reconstruction**. The dataset supports research on schematic perception, text association, pin interpretation, and electrical topology reconstruction.

## Dataset at a glance

- **Images:** 86 circuit schematics in PNG format.
- **Annotations:** component segmentation, text recognition, component–text association, chip pin matching, and electrical topology.
- **Distribution:** [MIF-CSU-dataset-selection.zip](MIF-CSU-dataset-selection.zip).

This archive is a subset of the data used in the study, not the full 306-image private test set. Other data originate from internal company documents and are not publicly available.

## Directory structure

After extracting the archive:

```text
Data/                              # Original schematic images (.png)
Data_gt/
  component_seg/
    classes.txt                    # Segmentation class names
    labelme/                       # LabelMe annotations (.json)
    labels/                        # Segmentation labels (.txt)
  ocr/                             # Text annotations (.json)
  COMPONENT-TEXT_MATCH_gt/         # Component–text annotations (.json)
  PIN_MATCH_gt/                    # Chip pin annotations (.json and .txt)
  PEGT_gt/<image stem>/            # Electrical topology ground_truth.json
matching_manifest.csv              # Image-to-annotation index
```

Each image has a corresponding entry in the manifest. Annotation files generally share the image filename stem; topology annotations are stored in a folder named after that stem. Preserve spaces and punctuation in filenames when matching files. The manifest lists both pin annotation formats and identifies the topology folder for each image.

The segmentation class list contains ten categories: `arrow`, `capacitor`, `chip`, `ground`, `motor`, `resistor`, `zener_diode`, `mov`, `fuse`, and `inductor`. Class indices correspond to the order in `classes.txt`.

## Getting started

1. Download [MIF-CSU-dataset-selection.zip](MIF-CSU-dataset-selection.zip) from this repository and extract it.
2. Open `matching_manifest.csv` to locate the annotation files associated with each image.
3. Use the annotations for the task of interest. JSON files preserve their original fields and may contain task-specific metadata; consult the individual records when processing them.

## Availability and citation

The samples in this archive have been authorized for public release. The repository is currently private; the code, model weights, and authorized data are planned for public release upon acceptance of the article. Publication and citation details will be added when available.

## License and contact

A reuse license has not yet been specified. Please contact the authors about reuse or questions concerning the dataset.
