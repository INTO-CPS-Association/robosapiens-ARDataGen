# RoboSAPIENS / INTO-CPS — ARDataGen: Augmented-Reality Generation of Annotated Human-Centric Data

**INTO-CPS RoboSAPIENS tool** providing an Android augmented-reality application and a released dataset for generating annotated images of 3D humanoid models placed in real environments.

The application accompanies the method described in

> Alexandros K. Vasileiadis and Nikos Nikolaidis, **“Generation of Annotated Data for Human-Centric Computer Vision Tasks Using Augmented Reality,”** in *Proc. 33rd European Signal Processing Conference (EUSIPCO)*, 2025, pp. 785–789. [Paper (PDF)](https://eusipco2025.org/wp-content/uploads/pdfs/0000785.pdf).

Collecting and manually annotating human-centric images is slow and costly. **ARDataGen** (AR Humanoid Dataset Generator) places predefined 3D humanoid models, with diverse appearances and postures, into a real scene seen through the camera of an Android device. It captures the models from a user-defined path at configurable rotation angles and distances and stores each image together with its annotations, including body and head bounding boxes. Scenes can be captured live or recorded beforehand as AR video, so that data can be extracted later without being physically present in the environment.

<p align="center">
  <img src="https://github.com/vasalpa/AR_Humanoid_App/assets/54214302/6a226e87-af7a-4b6d-8faf-4d001766dcbc" alt="ARDataGen main scene" width="400">
  <img src="https://github.com/vasalpa/AR_Humanoid_App/assets/54214302/da85c8ef-173f-44d6-9d5c-16f95036d094" alt="ARDataGen capture example" width="400">
</p>

This repository provides a reusable **perception data-generation tool**: produce annotated human-centric images under controlled variations of model, viewpoint, distance and background, and train or evaluate human body detection, head detection and face recognition models.

It is the INTO-CPS version of the application documented at [cidl-auth/ARDataGen](https://github.com/cidl-auth/ARDataGen). The APK and the dataset are distributed through the [AR Humanoid App releases](https://github.com/Alexandros-Vas/AR_Humanoid_App/releases). This repository contains documentation only; it focuses on installing and using the application and the released dataset.

## Capabilities

| Operation | Description |
| --- | --- |
| AR visualization | Predefined 3D humanoid models with diverse appearances and postures, explored in augmented reality |
| Image capture | Images of the models along a user-defined path at configurable rotation increments, number of rotations and distances |
| AR video recording | Record an AR session for later data extraction, without being present in the environment |
| Offline capture | Reuse a pre-recorded scene instead of the live camera feed |
| Annotation export | Per-image metadata: humanoid ID, camera distance, rotation angle, body and head bounding boxes, file name |
| Released dataset | Images and CSV metadata from multiple rooms, for human body detection, head detection and face recognition |

## Repository layout

```text
robosapiens-ARDataGen/
├── README.md         # overview, installation, usage and dataset description
└── CITATION.cff      # citation metadata of the EUSIPCO 2025 paper
```

**Application and dataset:** no Unity project, source code, APK, images or dataset archives are stored in this repository. Download the APK and the dataset ZIP from the [AR Humanoid App releases](https://github.com/Alexandros-Vas/AR_Humanoid_App/releases) (release `v1.0`).

## Install

Requirements: an Android device that supports augmented reality, with camera and storage permissions granted to the application and enough free storage for the captured images. The application cannot be built from this repository.

1. Download the APK from the [AR Humanoid App releases](https://github.com/Alexandros-Vas/AR_Humanoid_App/releases).
2. Transfer the APK to the Android device, if it was downloaded elsewhere.
3. Allow installation from unknown sources if your device requires it (refer to your device's instructions).
4. Install the APK and launch the application.

## 1. Prepare the scene

Launch the application, select the desired function and choose the input:

- the **live camera feed**, to capture data on site; or
- a **pre-recorded AR video**, to capture data offline from a scene recorded earlier with the application.

## 2. Configure and capture

Select the humanoid models and define the capture settings: rotation-angle increment, total number of rotations, distances and the capture path. Seamless model switching and scene customization allow several models and viewpoints to be captured in one session.

The application then captures the models from the configured viewpoints and stores each image together with its annotations.

## 3. Retrieve the captured data

The images and metadata are stored on the device. Copy them to a computer for further processing or export. The exact storage location and menus may vary with the application build and the Android version.

## 4. Use the released dataset

The released dataset (ZIP file in the [releases](https://github.com/Alexandros-Vas/AR_Humanoid_App/releases)) is organized in room folders, for example `Bedroom/`, `Kitchen/` and `Office_A/`. Each folder contains images captured under different lighting conditions, distances and rotations, and a CSV metadata file with:

| Field | Description |
| --- | --- |
| `Humanoid ID` | Identifier of the rendered humanoid model |
| `Distance from Camera` | Camera-to-model distance |
| `Rotation Angle` | Rotation of the model at capture time |
| `Bounding Box Coordinates (Body & Head)` | Body and head bounding boxes |
| `Screenshot Filename` | Corresponding image file |

The metadata supports supervised training and evaluation of human body detection, head detection and face recognition models.

<p align="center">
  <img src="https://github.com/vasalpa/AR_Humanoid_App/assets/54214302/ac9ff553-a2bd-4f5c-9de8-aeef133e7a35" alt="ARDataGen settings menu" width="400">
  <img src="https://github.com/vasalpa/AR_Humanoid_App/assets/54214302/7ca9c27b-6a72-47b0-a720-d4cbeab1bcf6" alt="ARDataGen recording selection" width="400">
</p>

## Artifacts, configuration and limitations

The APK and the dataset are hosted externally and are not versioned in this repository. The application uses **predefined humanoid models only**; users cannot introduce their own models because of limitations of the chosen framework. Newly generated data depend on the selected models, scene, path, distances and rotation settings, as well as on the device's AR tracking. See the paper for the methodology and the reported dataset-generation experiment.

## INTO-CPS and RoboSAPIENS context

ARDataGen contributes to the development and assessment of robust robotic perception by enabling the collection of annotated, human-centric images under controlled variations of appearance, viewpoint, distance, and background conditions. In the context of trustworthy and adaptive cyber-physical systems, the resulting data can support:

- training and evaluation of human-centric perception models;
- testing of detection and recognition methods across viewpoints and acquisition conditions;
- data-driven evaluation of perception components used in robotic and autonomous systems.

The project is presented through the [INTO-CPS Association](https://github.com/INTO-CPS-Association) as part of the **RoboSAPIENS** (*Robotic Safe Adaptation In unprecedented Situations*) software collection.

## Attribution and license

The associated research was funded in part by the European Union's research and innovation projects **OpenDR** (Horizon 2020, grant agreement **No. 871449**) and **RoboSAPIENS** (Horizon Europe, grant agreement **No. 101133807**).

The application, its 3D assets and the dataset remain under the terms of their original authors and are not licensed by this repository. As stated in the original documentation, the application should not be used for commercial or unauthorized activities, and the developer is not responsible for any misuse. For scholarly use, cite the EUSIPCO 2025 paper above and the repository's `CITATION.cff`, and acknowledge the [original application repository](https://github.com/Alexandros-Vas/AR_Humanoid_App).

### BibTeX

```bibtex
@inproceedings{vasileiadis2025ardatagen,
  author    = {Alexandros K. Vasileiadis and Nikos Nikolaidis},
  title     = {Generation of Annotated Data for Human-Centric Computer Vision Tasks Using Augmented Reality},
  booktitle = {Proc. 33rd European Signal Processing Conference (EUSIPCO)},
  pages     = {785--789},
  year      = {2025},
  url       = {https://eusipco2025.org/wp-content/uploads/pdfs/0000785.pdf}
}
```
