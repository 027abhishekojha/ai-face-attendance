# 🤖 AI Face Attendance

> **A production-ready Computer Vision application for automated attendance management using real-time face recognition, OpenCV, and dlib face embeddings.**

![Python](https://img.shields.io/badge/Python-3.12-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![dlib](https://img.shields.io/badge/dlib-Face%20Recognition-orange)
![SQLite](https://img.shields.io/badge/Database-SQLite-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📖 Overview

AI Face Attendance is a real-time face recognition–based attendance management system that automatically identifies registered individuals from a live webcam feed and records attendance without manual intervention.

The application combines **OpenCV**, **dlib face embeddings**, and **SQLite** to create an end-to-end attendance solution capable of face detection, identity recognition, timestamp logging, and attendance reporting.

The project demonstrates practical applications of **Computer Vision**, **Deep Learning**, **Feature Embeddings**, and **Real-Time Inference** in a production-style machine learning workflow.

---

## ✨ Features

- 🎥 Real-time webcam face detection
- 🧠 Deep learning face recognition using dlib embeddings
- 👤 Automatic identity verification
- 🕒 Timestamped attendance logging
- 💾 SQLite database integration
- 📊 Attendance dashboard and reports
- 📅 Daily attendance summaries
- ❌ Duplicate attendance prevention
- ⚡ Fast real-time inference
- 📁 CSV attendance export
- 🔍 Face registration pipeline
- 📈 Clean modular architecture

---

# 📸 Demo

> **Demo GIF**

```
assets/demo/demo.gif
```

---

# 🏗 System Architecture

```text
                    Webcam
                       │
                       ▼
              Face Detection
         (OpenCV Haar / DNN Model)
                       │
                       ▼
              Face Alignment
                       │
                       ▼
          dlib Face Embedding Model
                       │
                       ▼
          Embedding Comparison
                       │
                       ▼
           Identity Recognition
                       │
                       ▼
         Attendance Validation
                       │
                       ▼
        SQLite Database + CSV Log
                       │
                       ▼
            Dashboard & Reports
```

---

# 📂 Repository Structure

```text
ai-face-attendance/
│
├── src/
│   ├── app/
│   ├── detection/
│   ├── recognition/
│   ├── attendance/
│   ├── database/
│   ├── preprocessing/
│   ├── utils/
│   └── main.py
│
├── datasets/
│   ├── registered_faces/
│   └── sample_images/
│
├── models/
│   ├── dlib_face_recognition.dat
│   └── shape_predictor.dat
│
├── configs/
│
├── assets/
│   ├── demo/
│   ├── screenshots/
│   └── architecture/
│
├── docs/
│   ├── Architecture.md
│   ├── Deployment.md
│   ├── Challenges.md
│   ├── Learnings.md
│   └── Future_Work.md
│
├── tests/
│
├── scripts/
│
├── notebooks/
│
├── .github/
│   └── workflows/
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

# ⚙️ Technology Stack

| Category | Technologies |
|-----------|--------------|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Face Recognition | dlib |
| Machine Learning | Face Embeddings |
| Database | SQLite |
| Data Storage | CSV |
| Visualization | Streamlit / Matplotlib |
| Development | VS Code |
| Version Control | Git & GitHub |

---

# 🧠 Machine Learning Pipeline

```text
Image Acquisition
        │
        ▼
Face Detection
        │
        ▼
Face Landmark Detection
        │
        ▼
Face Embedding Generation
        │
        ▼
Embedding Comparison
        │
        ▼
Identity Recognition
        │
        ▼
Attendance Validation
        │
        ▼
Database Logging
        │
        ▼
Dashboard Reporting
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/your-username/ai-face-attendance.git
```

Navigate into the project

```bash
cd ai-face-attendance
```

Create a virtual environment

```bash
python -m venv venv
```

Activate the environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Usage

Start the application

```bash
python src/main.py
```

or

```bash
streamlit run src/app.py
```

---

# 📊 Output

The system automatically

- Detects faces from a live webcam
- Identifies registered users
- Logs attendance with timestamps
- Prevents duplicate entries
- Stores attendance in SQLite
- Exports attendance reports to CSV

---

# 📈 Performance

The application is designed for:

- Low-latency face recognition
- Real-time inference
- Modular architecture
- Scalable attendance management
- Easy deployment

---

# 🧪 Future Improvements

- FaceNet integration
- ArcFace embeddings
- YOLO face detector
- Anti-spoofing detection
- Multi-camera support
- Cloud database integration
- Docker deployment
- REST API
- Mobile application
- Face mask recognition

---

# 📚 Learning Outcomes

Through this project, I gained hands-on experience with:

- Computer Vision pipelines
- Face detection algorithms
- Deep learning face embeddings
- Feature similarity matching
- Real-time video processing
- SQLite database management
- Performance optimization
- Modular software architecture
- Production-ready AI application development

---

# ⚠️ Challenges Solved

- Handling different lighting conditions
- Reducing false positives
- Managing pose variations
- Duplicate attendance prevention
- Optimizing frame processing speed
- Improving recognition consistency
- Database synchronization
- Organizing a scalable project structure

---

# 📌 Roadmap

- [x] Face Detection
- [x] Face Recognition
- [x] Attendance Logging
- [x] SQLite Integration
- [x] CSV Export
- [x] Reporting Dashboard
- [ ] Docker Support
- [ ] REST API
- [ ] Cloud Deployment
- [ ] Face Anti-Spoofing
- [ ] Mobile Integration

---

# 🤝 Contributing

Contributions are welcome.

If you'd like to improve the project, feel free to fork the repository, create a feature branch, and submit a pull request.

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Abhishek Ojha**

AI • Machine Learning • Computer Vision • Full Stack Development

If you found this project useful, consider giving it a ⭐ on GitHub.
