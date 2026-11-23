# RoboSAPIENS-ARDataGen: Augmented Reality-Based Human-Centric Dataset Generation

**ARDataGen** (AR Humanoid Dataset Generator) is an augmented reality (AR) Android application for generating annotated, human-centric image datasets. It places virtual humanoid models in real-world scenes and supports image capture from different viewpoints, distances, and environmental conditions. The accompanying dataset can be used for human and head detection, face recognition, and evaluation of vision-based perception methods.

This repository provides the RoboSAPIENS / INTO-CPS documentation for ARDataGen and points to the publicly released application and dataset. The Android package (APK), Unity project/source code, and dataset are **not included** in this repository.

---

## Relation to INTO-CPS

This repository is presented as part of the **INTO-CPS ecosystem** and documents a tool developed with support from the **RoboSAPIENS** project. ARDataGen contributes to the development and assessment of robust robotic perception by enabling the collection of annotated, human-centric images under controlled variations of appearance, viewpoint, distance, and background conditions.

In the context of trustworthy and adaptive cyber-physical systems, the resulting data can support:

- training and evaluation of human-centric perception models;
- testing of detection and recognition methods across viewpoints and acquisition conditions;
- data-driven evaluation of perception components used in robotic and autonomous systems.

---

## Method Overview

ARDataGen uses an Android-based augmented reality interface to combine rendered 3D humanoid models with recorded or live real-world environments. Users can select predefined humanoid models and configure their placement and capture settings to obtain images from multiple viewpoints and distances.

Its main functions include:

1. **AR visualization:** Display predefined 3D humanoid models in a real-world scene.
2. **Configurable image capture:** Capture the models at specified distances, orientations, and rotation increments.
3. **AR video recording:** Record scenes for subsequent review and data extraction.
4. **Offline scene use:** Reuse previously recorded scenes for additional data collection.
5. **Annotation export:** Produce metadata for captured samples, including model identifiers, acquisition settings, and body/head bounding boxes.

The published study reports a dataset using **19 humanoid models across 11 physical locations**; see the publication in the [Citation](#citation) section.

**Limitation:** The application uses predefined humanoid models; loading arbitrary user-supplied models is not currently supported, according to the original project documentation.

---

## Repository Structure

```text
robosapiens-ARDataGen/
├── README.md         # Project overview, installation and dataset instructions
├── LICENSE           # Apache License 2.0 for authorized repository content
├── NOTICE            # Upstream attribution and externally hosted asset notices
├── CITATION.cff      # Citation metadata for the associated publication
└── CONTRIBUTING.md   # Guidance for documentation contributions
```

**Important:** No Unity source files, APK, generated images, or dataset archives are included in this package. Downloadable application and dataset assets are hosted in the [original upstream releases](https://github.com/Alexandros-Vas/AR_Humanoid_App/releases).

---

## Requirements

- An **Android device** compatible with the released APK and the required augmented reality functionality.
- Sufficient device storage for captured images and metadata.
- Appropriate camera and storage/media permissions, where requested by the application and Android version.

The repository does not include a build environment or an Android/Unity source project. Consequently, it does **not** provide commands for building the application from source.

---

## Installation

1. Open the [upstream AR Humanoid App releases](https://github.com/Alexandros-Vas/AR_Humanoid_App/releases).
2. Download the Android **APK** from the available release assets.
3. Transfer the file to an Android device, if it was downloaded elsewhere.
4. Install the APK using your device's installation procedure. You may need to permit installation from the source you used, depending on your Android settings.
5. Launch the installed application.

> **Availability:** The original [`cidl-auth/ARDataGen`](https://github.com/cidl-auth/ARDataGen) repository does not currently publish a release, and this documentation package does not include an APK. Refer to the upstream releases for downloadable binaries.

---

## Running the Application

A typical data-generation workflow is:

1. Launch ARDataGen and select the desired application function.
2. Choose the **live camera feed** or a previously recorded AR scene, as supported by the application.
3. Select a predefined humanoid model and configure the desired capture setup.
4. Specify acquisition parameters such as rotation-angle increments and the number of rotations.
5. Capture the AR imagery and export or retrieve the resulting images and metadata from the device.

The available menus, storage locations, and permission prompts may vary depending on the application build and Android device.

---

## Dataset

The released dataset combines real backgrounds with rendered humanoid models. It is **not included in this repository** and is available from the [upstream release page](https://github.com/Alexandros-Vas/AR_Humanoid_App/releases).

### Contents

The dataset is organized by environment or room (for example, `Bedroom/`, `Kitchen/`, or `Office_A/`). As described in the original project, the folders contain captured images together with CSV files recording their associated annotations and acquisition settings.

Representative metadata fields are:

| Field | Description |
| --- | --- |
| Humanoid ID | Identifier of the rendered humanoid model |
| Distance from Camera | Camera-to-model distance used for capture |
| Rotation Angle | Orientation or capture rotation parameter |
| Bounding Box Coordinates (Body & Head) | Ground-truth annotations for body and head regions |
| Screenshot Filename | Corresponding captured image |

### Intended Uses

The data is intended for developing and evaluating human body and head detectors, face recognition models, and visual perception approaches whose behavior depends on viewpoint or acquisition conditions. Consult the dataset provider's terms before reuse or redistribution.

---

## Screenshots

The images below are linked from the original ARDataGen README and illustrate the application interface and capture examples.

![ARDataGen application main scene](https://github.com/vasalpa/AR_Humanoid_App/assets/54214302/6a226e87-af7a-4b6d-8faf-4d001766dcbc)

![ARDataGen humanoid capture example](https://github.com/vasalpa/AR_Humanoid_App/assets/54214302/da85c8ef-173f-44d6-9d5c-16f95036d094)

![ARDataGen settings menu](https://github.com/vasalpa/AR_Humanoid_App/assets/54214302/ac9ff553-a2bd-4f5c-9de8-aeef133e7a35)

![ARDataGen recording selection](https://github.com/vasalpa/AR_Humanoid_App/assets/54214302/7ca9c27b-6a72-47b0-a720-d4cbeab1bcf6)

---

## Reproducibility

The available material consists of the application distributed through the upstream release assets and an externally hosted dataset. The precise images generated in a new collection session depend on the selected humanoid models, scene, viewpoint, distance, and other capture settings. Refer to the [associated publication](https://eusipco2025.org/wp-content/uploads/pdfs/0000785.pdf) for the methodological description and reported dataset-generation experiment.

---

## Known Limitations

- The original documentation reports that users cannot import their own humanoid models.
- This repository does not include Unity source code, application binaries, or the dataset itself.
- Application compatibility and output depend on the Android device and the availability of the upstream distribution assets.
- Third-party assets and the dataset may have licensing or usage restrictions separate from this repository's documentation.

---

## License

The `LICENSE` file contains the **Apache License 2.0** for repository material whose copyright holders have authorized its use. **The pre-existing ARDataGen application, Unity/3D assets, and separately distributed dataset are not licensed by this repository merely because they are linked here.** Review the upstream terms and obtain any necessary permissions before redistributing those assets. See [NOTICE](NOTICE) for attribution and scope information.

---

## Acknowledgment

The work was funded in part by the European Union research and innovation projects **OpenDR** (Horizon 2020, grant agreement No. **871449**) and **RoboSAPIENS** (*Robotic Safe Adaptation In Unprecedented Situations*, Horizon Europe, grant agreement No. **101133807**).

This publication reflects the authors' views only. The European Commission is not responsible for any use that may be made of the information it contains.

Learn more about [RoboSAPIENS](https://robosapiens-eu.tech/).

---

## Citation

If you use ARDataGen or its dataset in research, please cite the associated publication:

```bibtex
@inproceedings{vasileiadis2025generation,
  author    = {Vasileiadis, Alexandros K. and Nikolaidis, Nikos},
  title     = {Generation of Annotated Data for Human-Centric Computer Vision Tasks Using Augmented Reality},
  booktitle = {Proceedings of the 33rd European Signal Processing Conference (EUSIPCO)},
  pages     = {785--789},
  year      = {2025},
  url       = {https://eusipco2025.org/wp-content/uploads/pdfs/0000785.pdf}
}
```

The [original application repository](https://github.com/Alexandros-Vas/AR_Humanoid_App) should also be acknowledged when appropriate.
