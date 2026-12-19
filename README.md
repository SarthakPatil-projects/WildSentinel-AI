# WildSentinel AI — Laptop 1

Local leopard detection using the trained YOLO model in `models/best.pt`.

## Run
Activate the virtual environment, then:
`python main.py --source webcam`

For a video file:
`python main.py --source "C:\path\to\video.mp4" --save-video`

Press Q in the preview window to stop.

## Backend
When Laptop 2 is configured, set `WILDSENTINEL_API_URL` to its private
base URL, for example `http://100.x.y.z:8000`. The server must implement
`POST /api/events` accepting multipart `event` JSON and `evidence` JPEG.

Events are stored locally in `logs/events.jsonl`; evidence is saved under
`evidence/`. Backend delivery has no automatic retry queue in this version.

# WildGuard AI – Leopard Intrusion Detection System

WildGuard AI is a computer vision-based system designed to detect leopard intrusions near human settlements using CCTV camera feeds.

## System Architecture

![WildGuard AI Architecture](wildguard-architecture.jpeg)

## How the System Works

### 1. Training Pipeline
The model is trained using leopard images, images of other animals, and empty urban-background images. This helps the system learn to identify leopards while reducing incorrect detections.

### 2. Edge Processing
Live CCTV footage is received through an RTSP stream. Frames are extracted and filtered at the edge to remove empty or non-interesting frames before sending relevant frames for deeper detection.

### 3. Deep Detection
High-confidence candidate frames are passed to the leopard detection model for further analysis. Detected frames can also be stored for evidence and later review.

### 4. Alert Engine
When a leopard is detected, the alert engine can send notifications through multiple channels such as WhatsApp, email, phone/IVR, SMS, and a physical siren.

### 5. Feedback and Retraining
If an alert is identified as a false alarm, the user can provide feedback. These frames can be used to improve and retrain the detection model over time.

## Technology Stack

- Python
- OpenCV
- YOLO / Deep Learning
- RTSP CCTV Streams
- Object Storage
- Alert & Notification Services
