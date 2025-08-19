# 🚗 Drowsiness & Yawning Detector

![Python](https://img.shields.io/badge/Python-3.10-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Working%20✅-brightgreen)


This project is a real-time **driver monitoring system** that detects **drowsiness, yawning, and distraction** using **OpenCV** and **MediaPipe Face Mesh**.
When drowsiness or yawning is detected, an **alert sound** (`AlertSound.wav`) is played to warn the driver.

---

## 📂 Project Structure

```
Drowsiness-Detector/
│── app.py                 # Main script (drowsiness, yawning & attention detection)
│── requirements.txt       # Dependencies for running the project
│── AlertSound.wav         # Alert sound file
│── README.md              # Project documentation
│── .gitignore             # Ignore cache, venv, temp files
```

---

## 🛠️ Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone https://github.com/YOUR-USERNAME/Drowsiness-Detector.git
cd Drowsiness-Detector
```

### 2️⃣ Create Virtual Environment

(Recommended to keep dependencies isolated)

```bash
# Create virtual environment
python -m venv venv

# Activate it
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate
```

### 3️⃣ Install Requirements

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

Run the app using:

```bash
python app.py
```

The webcam will open and the system will:

* Detect **eye closure** → Triggers drowsiness alert.
* Detect **yawning (mouth opening)** → Triggers yawning alert.
* Detect **looking away** → Triggers distraction alert.
* Play `AlertSound.wav` when any of these occur.

Press **`q`** to quit the application.

---

## 📖 What We Did (Step by Step)

1. **Set up project folder** with `app.py`, `requirements.txt`, and sound file.
2. Used **OpenCV** to access the webcam and display video.
3. Integrated **MediaPipe Face Mesh** to track facial landmarks (eyes, mouth, face position).
4. Implemented logic for:

   * **Eye Aspect Ratio (EAR)** → Detects eye closure (drowsiness).
   * **Mouth Aspect Ratio (MAR)** → Detects yawning.
   * **Face orientation** → Detects if the driver looks away.
5. Added **pygame** to play an alert sound when drowsiness/yawning/distraction is detected.
6. Created `requirements.txt` for easy installation.
7. Wrote this README for setup & usage documentation.

---

## 🔮 Future Improvements

* Add voice alerts instead of just beep sounds.
* Improve accuracy with deep learning models.
* Deploy as a desktop app or mobile app.

---

## 👨‍💻 Author

Developed by **Rishu Chaubey** 🚀

