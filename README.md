# FitVision_AI
Got it — here’s your **final polished README** with exercises listed cleanly (no “planned/implemented” labels):

---

# FitVision AI

FitVision AI is a real-time pose detection and exercise tracking web application that uses computer vision to analyze human movement and accurately count exercise repetitions. The system combines a FastAPI backend with MediaPipe and OpenCV, while the frontend streams webcam data via WebSockets for real-time feedback.

---

## Overview

FitVision AI allows users to perform exercises while receiving instant feedback on posture and repetition count. It processes live video streams from the browser and applies pose estimation techniques to monitor body movements efficiently.

---

## System Architecture

### Backend

* Framework: FastAPI
* Technologies: MediaPipe, OpenCV, NumPy
* Responsibilities:

  * Pose landmark detection
  * Joint angle calculation (e.g., hip–knee–ankle)
  * Exercise state tracking (up/down)
  * Repetition counting
  * WebSocket communication handling

### Frontend

* Technologies: HTML, CSS, JavaScript
* Responsibilities:

  * Webcam video capture
  * Streaming frames to backend via WebSockets
  * Displaying repetition count, exercise stage, and feedback

---

## Features

* Real-time pose detection using MediaPipe
* Accurate repetition tracking using joint angle calculations
* Low-latency communication via WebSockets
* Browser-based webcam integration
* Supports multiple exercises
* Extensible architecture for adding new exercises
* Real-time feedback on exercise posture

---

## Supported Exercises

* Squats – Tracks hip, knee, and ankle angles
* Push-Ups – Tracks elbow bending and extension
* Bicep Curls – Tracks elbow joint movement
* Lunges – Tracks knee and hip alignment
* Shoulder Press – Tracks arm extension above head
* Jumping Jacks – Tracks full-body movement symmetry
* Plank – Tracks body alignment and posture stability
* Sit-Ups / Crunches – Tracks torso movement and core engagement

---

## Prerequisites

* Python 3.8 or higher
* Modern web browser (Chrome, Firefox, Edge, Safari)
* Webcam access enabled

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/fitvision-ai.git
cd fitvision-ai
```

---

### 2. Backend Setup

```bash
cd backend
```

Create a virtual environment (recommended):

```bash
python -m venv .venv
```

Activate the environment:

Windows:

```bash
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the server:

```bash
uvicorn main:app --reload
```

Backend WebSocket endpoint:

```
ws://localhost:8000/ws
```

---

### 3. Frontend Setup

```bash
cd ../frontend
```

Run a local server:

```bash
python -m http.server 5500
```

Open in browser:

```
http://localhost:5500
```

---

## Usage

1. Open the application in your browser
2. Select an exercise from the dropdown
3. Click "Start Exercise"
4. Allow camera permissions
5. Ensure your full body is visible in the frame
6. Perform the exercise
7. View repetition count and current stage
8. Click "Stop" when finished

---

## How It Works

1. The webcam captures live video frames
2. Frames are sent to the backend via WebSockets
3. MediaPipe extracts body landmarks
4. Joint angles are calculated
5. Logic determines exercise stage and valid repetitions
6. Results are sent back to the frontend

---

## Future Enhancements

* Improve accuracy using advanced pose smoothing
* Add AI-based posture correction feedback
* Store workout history and analytics
* Add user authentication and profiles
* Mobile and responsive UI improvements

---

## Project Structure

```
FitVision AI/
│
├── backend/
│   ├── main.py
│   └── requirements.txt
│
└── frontend/
    ├── index.html
    ├── script.js
    └── style.css
```

---

## Technologies Used

* FastAPI
* MediaPipe
* OpenCV
* NumPy
* WebSockets

---

## Contribution

Contributions are welcome. You can fork the repository, create a new branch, and submit a pull request.

---

## License

This project is open-source and available under the MIT License.

---

If you want, I can next:

* make this **ATS-ready for resume (very important for placements)**
* or create **GitHub repo description + tags + cover image** for better reach
