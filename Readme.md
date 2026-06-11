# Industrial Vehicle Dataset Annotation Tool v2.0

A professional YOLO dataset annotation tool built using Python, OpenCV, Pillow, and Tkinter.

The application provides an efficient graphical interface for creating bounding box annotations for vehicle detection datasets and exports labels directly in YOLO format.

---

## Features

### Annotation Features

- Multi-class object annotation
- YOLO format label generation
- Bounding box creation
- Bounding box deletion
- Clear all annotations
- Auto-save support
- Resume previous session

### Dataset Management

- Automatic train/validation split
- Progress tracking
- Annotation statistics
- Dataset report export
- YOLO data.yaml generation

### Image Viewing

- Zoom In / Zoom Out
- Fit to Screen
- Pan Navigation
- Brightness adjustment
- Contrast adjustment

### Productivity Features

- Keyboard shortcuts
- Class quick selection
- Session timer
- Annotation counter
- Validation before saving

---

## Supported Classes

Default classes:

1. Car
2. Truck
3. Motorbike
4. Bus
5. Person
6. Bicycle

These can be modified inside:

dataset/classes.txt

---

## Project Structure

```text
project/
│
├── annotator.py
│
├── rawimages/
│   ├── image1.jpg
│   ├── image2.jpg
│
├── dataset/
│   ├── classes.txt
│   │
│   ├── images/
│   │   ├── train/
│   │   └── val/
│   │
│   ├── labels/
│   │   ├── train/
│   │   └── val/
│   │
│   ├── data.yaml
│   └── annotation_report.json
│
├── requirements.txt
└── README.md
```

---

## Installation

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/vehicle-annotation-tool.git

cd vehicle-annotation-tool
```

### 2. Create Virtual Environment

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

Linux/Mac:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

### Add Images

Place all images inside:

```text
rawimages/
```

Supported formats:

- JPG
- JPEG
- PNG
- BMP
- WEBP

---

### Run Application

```bash
python annotator.py
```

---

## Keyboard Shortcuts

| Key      | Action                |
| -------- | --------------------- |
| D / →   | Save & Next           |
| A / ←   | Previous Image        |
| Z        | Undo Last Box         |
| Delete   | Delete Selected Box   |
| S        | Skip Image            |
| F        | Fit Image             |
| R        | Reset View            |
| +        | Zoom In               |
| -        | Zoom Out              |
| Ctrl + S | Save Labels           |
| Ctrl + E | Export Report         |
| 1-8      | Quick Class Selection |

---

## YOLO Training

After annotation completes:

```bash
yolo detect train \
data=dataset/data.yaml \
model=yolov8n.pt \
epochs=100 \
imgsz=640
```

Example:

```bash
yolo detect train \
data=dataset/data.yaml \
model=yolov8m.pt \
epochs=100
```

---

## Output Files

### Labels

```text
dataset/labels/train/
dataset/labels/val/
```

YOLO format:

```text
class x_center y_center width height
```

---

### Dataset YAML

Generated automatically:

```text
dataset/data.yaml
```

---

### Annotation Report

Generated automatically:

```text
dataset/annotation_report.json
```

Contains:

- Total images
- Annotated images
- Skipped images
- Validation images
- Total bounding boxes
- Session statistics

---

## Recommended Dataset Size

| Project Size    | Images    |
| --------------- | --------- |
| Small           | 500-1000  |
| Medium          | 3000-5000 |
| Production      | 10000+    |
| Industrial ANPR | 20000+    |

For best YOLOv8 performance:

- 5,000+ vehicle images
- Diverse lighting conditions
- Different camera angles
- Day and night samples
- Occlusions
- Rain and fog conditions

---

## Future Improvements

- Polygon Annotation
- Segmentation Labels
- Instance Segmentation
- Auto Annotation using YOLO
- Label Editing (Resize/Move)
- Dataset Analytics Dashboard
- COCO Export
- Pascal VOC Export
- Multi-user Annotation

---

## License

MIT License

Copyright (c) 2026
