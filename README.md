# VisionScout Hardware Backend

Hardware streaming and computer vision backend for **VisionScout**—smart glasses that turn live video feeds into structured listings and condition reports. **Winner, Best Hardware** at **HackUTD 2025: Lost in the Pages**.

## Links
- **Frontend Repo (React + Vite):** [ashzaeen/vision_scout_frontend](https://github.com/ashzaeen/vision_scout_frontend) (built by Ashzaeen Fatmi Khan, also included under `./frontend`)
- **Main VisionScout Repo:** [ClosetCoderSad/VisionScout](https://github.com/ClosetCoderSad/VisionScout)
- **Devpost:** [VisionScout on Devpost](https://devpost.com/software/coolproject69)
- **Demo Video:** [Watch on YouTube](https://youtu.be/9z8L_u_UNNw)

## Repository Structure

### `./yolo` — Vision Models & Streaming Server
Streams video from the Voxel smart glasses, runs local computer vision models, and serves live detections via a Flask API (`/detections`). Run `setup.py` to start the backend server:
- `yolo11m_car_damage.pt` — Local YOLO11m model for car damage detection (`--mode car_damage_yolo11m`)
- `wall_quality_detector.pt` — Local model for wall quality detection
- `yolov8n.pt` — General object detection mode (`--mode general`)
- `classifier.py` — Car make recognition using Hugging Face (`fnayres/car-make-recognition-google-siglip-base-patch16-224`)

### `./voxel-sdk` — Voxel Glasses Configuration
SDK and interactive CLI for manually configuring, controlling, and streaming from the Voxel smart glasses over wired Serial or Bluetooth Low Energy (BLE). Run `terminal.py` (or `python -m voxel_sdk.terminal`) to configure the glasses.

### `./frontend` — Web App (React + Vite)
The VisionScout web app built by Ashzaeen Fatmi Khan ([ashzaeen/vision_scout_frontend](https://github.com/ashzaeen/vision_scout_frontend)).
