<div align="center">

# ♠ FormAI

**A webcam fitness coach that watches your form and only counts the reps that count.**

![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.8-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Pose-0097A7?style=flat-square&logo=google&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-API-000000?style=flat-square&logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![MongoDB](https://img.shields.io/badge/MongoDB-history-47A248?style=flat-square&logo=mongodb&logoColor=white)

</div>

---

## Why I built it

I hurt myself at the gym because of bad form. A trainer isn't there for every set, but a webcam can be. FormAI checks your technique live, so mistakes get caught on the rep where they happen and not weeks later.

## What it does

- **Live joint tracking.** MediaPipe Pose finds 33 body landmarks per frame, and FormAI computes joint angles (hip–knee–ankle for squats, shoulder–elbow–wrist for curls) in real time.
- **Rep counting with standards.** Each exercise is a small state machine. A rep only counts once it reaches full range of motion.
- **88% pose-detection accuracy,** with frame processing tuned so feedback arrives without visible lag.
- **Workout history.** Sessions are saved per user, and the React dashboard charts form scores and rep counts over time with Chart.js, plus a calendar view.
- **Accounts.** Register and log in with bcrypt-hashed passwords and JWT sessions.

## Architecture

```mermaid
flowchart LR
    Cam[Webcam] --> CV[OpenCV capture]
    CV --> MP[MediaPipe Pose<br/>33 landmarks]
    MP --> Ang[Joint-angle math]
    Ang --> SM[Exercise state machines<br/>squats · bicep curls]
    SM --> API[Flask API<br/>/video_feed · /exercise_data]
    API --> UI[React dashboard<br/>live feed · charts · history]
    API <--> DB[(MongoDB<br/>workout history)]
```

## Run it locally

```bash
git clone https://github.com/YashPatel2008/FormAI.git
cd FormAI

# Backend
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # add your MongoDB URI and OAuth credentials
python main.py                # Flask API on http://localhost:5000

# Frontend (new terminal)
cd ../frontend
npm install
npm start                     # http://localhost:3000
```

## Project layout

| Path | Role |
|---|---|
| `backend/main.py` | Flask API: video stream, exercise control, workout history |
| `backend/exercises/` | Per-exercise angle logic and rep state machines |
| `backend/auth.py` | Register, login, profile, save workout |
| `frontend/src/components/` | Live feed, exercise picker, analytics, calendar, history |

## What's next

More exercises (push-ups, lunges, overhead press), spoken cues during a set, and on-device inference in the browser.

---

<sub>Built by <a href="https://yashpatel2008.github.io">Yash Patel</a> · CS + BBA @ University of Waterloo</sub>
