# Intelligent Proctor

A real-time computer vision app that watches a webcam feed and flags what breaks concentration or exam rules. A YOLOv8 model I fine-tuned finds phones, books and extra people, while MediaPipe tracks where the person is facing.

![Deep Work report with a focus score, a focus-over-time chart, and counts of phone and gaze distractions](docs/report.png)

*The report at the end of a Deep Work session, shown with sample data.*

There is no live demo. [Run it on your own machine](#run-it-locally) with a webcam.

## Two modes

| | Proctor | Deep Work |
|---|---|---|
| **For** | Exams and tests | Focus sessions |
| **Flags** | Phone, book, extra person, looking away | Phone, looking away |
| **Live view** | Running count of violations | Focus score and running count of distractions |
| **Report** | For each type of violation, how often it happened and how many frames it covered | The same, plus a focus chart and longest streaks |

## How it works

```mermaid
flowchart TB
    App["Browser app (React)<br/>webcam and live view"] -->|"JPEG frames over WebSocket"| API["FastAPI"]
    API --> Pose["MediaPipe + solvePnP<br/>head angle"]
    API --> Yolo["YOLOv8s<br/>phone, book, extra person"]
    Pose --> Rules["Behavior rules"]
    Yolo --> Rules
    Rules -->|"state, counts, focus score"| App
```

- **It adapts to each person.** The first 3 seconds record how you normally sit, and head angles are measured from that baseline rather than from a perfect front view.
- **A glance is not a violation.** Turning more than 25° away gives a warning, and only counts after 2 seconds.
- **Events and frames are counted separately.** A phone held up for 10 seconds is one event across many frames, as long as the model sees it in each frame.
- **It never falls behind.** The browser sends the next frame only after the last one is answered, so a slow computer or connection lowers the frame rate instead of building up delay.
- **Each class has its own confidence cut-off.** Books need 0.85 and phones 0.4 ([`session_manager.py`](backend/session_manager.py)).

## The model

YOLOv8s, fine-tuned on [11,546 labelled images](https://universe.roboflow.com/maanavs-workspace/proctor_vision/dataset/1) in five classes: book, extra person, laptop, phone and student. The trained weights are in [`backend/best.pt`](backend/best.pt).

| Split | Images |
|-------|--------|
| Train | 10,626 (92%) |
| Valid | 447 (4%) |
| Test  | 473 (4%) |

## Run it locally

You need Python 3.10 to 3.12, and Node.js 20.19+ or 22.12+.

```bash
# Terminal 1: backend, on http://localhost:8000
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

```bash
# Terminal 2: frontend, on http://localhost:5173
cd frontend
npm install
npm run dev
```

Start the backend first. The app connects to it when a session begins.

## Built with

- **Vision:** Ultralytics YOLOv8, MediaPipe Face Mesh, OpenCV
- **Backend:** FastAPI, WebSockets
- **Frontend:** React 19, TypeScript, Vite

## Limits

- The backend runs one session at a time. Starting a second one ends the first.
- Frames are sent to the backend for analysis. The code saves session reports, not video or camera images.
- It follows head direction, not eye movement, so a sideways glance without turning the head is missed. Looking down is not flagged either.
- If no face is visible, it reports the person as missing and does not check for phones, books or extra people.
- A flag is a prompt for a person to review, not proof of cheating.
