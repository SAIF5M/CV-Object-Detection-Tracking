# VisDrone Object Detection & Tracking System

> **Course:** Computer Vision (AI447) — Spring 2025-2026  
> **University:** Jordan University of Science and Technology

---

## 1. Project Overview

A deep learning-based object detection and tracking system trained on the **VisDrone dataset**. It detects 10 aerial object classes using three architectures and provides an interactive **FastAPI** web interface for image detection and video tracking.

| | |
|---|---|
| **Dataset** | VisDrone (drone aerial imagery) — see `link data.txt` |
| **Classes (10)** | `pedestrian`, `people`, `bicycle`, `car`, `van`, `truck`, `tricycle`, `awning-tricycle`, `bus`, `motor` |
| **Models** | YOLOv8m · Faster R-CNN (ResNet50-FPN v2) · SSD MobileNet (SSDLite320 MobileNetV3-Large) |
| **Tracking** | YOLOv8m + DeepSORT multi-object tracking on video |
| **Interface** | FastAPI web app (`app.py`) |

---

## 2. Project Structure

```text
CV_Project/
├── app.py                  # Main FastAPI web application (image detection & video tracking)
├── CV.ipynb                # Training, evaluation, and interactive notebook
├── config.json             # Class names, num_classes, and expected weight filenames
├── requirements.txt        # Python dependencies (app + notebook)
├── link data.txt           # VisDrone Kaggle dataset URL
├── tracked_output.mp4      # Sample tracked output video
├── trcking video.mp4       # Sample input video
├── yolov8m_best.pt         # (Excluded from git — download from GitHub Releases)
├── fasterrcnn_best.pth     # (Excluded from git — download from GitHub Releases)
├── ssd_mobilenet_best.pth  # (Excluded from git — download from GitHub Releases)
└── outputs/                # Created automatically at runtime for processed videos
```

> **Note on Model Weights:** Large `.pt` and `.pth` weight files (`yolov8m_best.pt`, `fasterrcnn_best.pth`, `ssd_mobilenet_best.pth`) are excluded from Git via `.gitignore` and can be downloaded from **GitHub Releases**. Place them in the **project root directory** (alongside `app.py` and `config.json`).

---

## 3. Requirements

- Python 3.9+
- GPU recommended (NVIDIA + CUDA); CPU works with slower inference
- At least 4 GB RAM (8 GB recommended)

Install dependencies:

```bash
pip install -r requirements.txt
```

If you only want CPU-only PyTorch before installing the rest:

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

---

## 4. Setup & Run

1. **Clone the repository and enter the folder:**

   ```bash
   git clone https://github.com/SAIF5M/CV-Object-Detection-Tracking.git
   cd CV-Object-Detection-Tracking
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Download model weights:**

   Download the following files from **GitHub Releases** and place them in the repository root (next to `app.py` and `config.json`):

   - `yolov8m_best.pt`
   - `fasterrcnn_best.pth`
   - `ssd_mobilenet_best.pth`

4. **Start the FastAPI server:**

   ```bash
   uvicorn app:api --reload --port 8000 --reload-exclude "outputs/*"
   ```

5. **Open in your browser:**

   ```text
   http://localhost:8000
   ```

   Press `Ctrl + C` in the terminal to stop the server.

---

## 5. Using the Web Interface

### Image Detection Tab
1. Upload an image (`JPG` / `PNG` / `WEBP`) by drag-and-drop or file picker.
2. Select a model: **YOLOv8m**, **Faster R-CNN**, or **SSD MobileNetV3**.
3. Adjust the confidence threshold slider (default: `0.35`).
4. Click **RUN DETECTION** to view the annotated image, detection list, confidence scores, and inference time.

### Video Tracking Tab
1. Upload a video (`MP4` / `AVI` / `MOV` / `MKV` / `WEBM`).
2. Adjust the confidence threshold slider (default: `0.35`).
3. Click **RUN TRACKING** to run **YOLOv8m + DeepSORT** and track progress.
4. View the output video with persistent track IDs and summary statistics (saved under `outputs/`).

---

## 6. Models Overview

| Model | Weight File | Speed | Accuracy | Best Used For |
|---|---|---|---|---|
| **YOLOv8m** | `yolov8m_best.pt` | Fastest | High | Balanced real-time detection & video tracking |
| **Faster R-CNN** | `fasterrcnn_best.pth` | Moderate | Highest | High-accuracy scenarios & small objects |
| **SSD MobileNet** | `ssd_mobilenet_best.pth` | Fast | Moderate | Lightweight / low-resource inference |

---

## 7. Dataset & Notebook

- **Dataset link:** `link data.txt` (`https://www.kaggle.com/datasets/banuprasadb/visdrone-dataset`)
- To reproduce training in `CV.ipynb` (e.g., on Google Colab), supply your own `kaggle.json` API credentials. **Never commit `kaggle.json` to git** — it is ignored by `.gitignore`.

---

## 8. Troubleshooting

| Problem | Solution |
|---|---|
| Model file not found | Confirm `yolov8m_best.pt`, `fasterrcnn_best.pth`, `ssd_mobilenet_best.pth`, and `config.json` are in the same directory as `app.py` |
| Port 8000 already in use | Run `uvicorn app:api --port 8001 --reload-exclude "outputs/*"` and open `http://localhost:8001` |
| No detections shown | Lower the confidence threshold (e.g., `0.15`–`0.20`) |
| Slow CPU inference | Use a shorter clip or select YOLOv8m |

---

*Computer Vision Project — AI447 | Spring 2025-2026 | Jordan University of Science and Technology*
