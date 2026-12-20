# 🎭 Face Filter Studio

> Real-Time Face Detection and Image Processing System

![Python](https://img.shields.io/badge/Python-3.x-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📌 Project Info
| | |
|---|---|
| 👤 **Student** | Osama Abo-Khowayet |
| 🏛️ **University** | University of Baghdad |
| 🏗️ **Department** | Computer Engineering |
| 📚 **Course** | Image Processing & Computer Vision |

---

## 🛠️ Technologies Used
| Library | Purpose |
|---|---|
| **OpenCV** | Face detection & image processing |
| **NumPy** | Numerical operations |
| **Tkinter** | Graphical user interface |
| **Pillow** | Image saving & conversion |

---

## ✨ Features
- ✅ Real-time face detection using Haar Cascade Classifier
- ✅ Multiple image filters applied on detected face region
- ✅ Salt & Pepper Noise, Gaussian Blur, Median, Bilateral, Edge Detection
- ✅ Advanced techniques: CLAHE, LAB color space, Canny Edge, Unsharp Masking
- ✅ Interactive UI with live camera feed
- ✅ Blur intensity slider
- ✅ Click-to-enlarge filter preview
- ✅ Save processed results as image
- ✅ Real-time performance ~30 FPS

---

## 🚀 How to Run

### 1. Install dependencies
pip install opencv-python numpy pillow

### 2. Run the application
python main.py

---

## 📊 Performance
| Mode | FPS |
|---|---|
| No Filters | 60 FPS |
| ROI Filtering | ~30 FPS |
| Full Frame Filter | ~15 FPS |

---

## 🔮 Future Work
- 🤖 Deep learning-based face detection
- 🎨 Additional filters (cartoon, HDR)
- ⚡ GPU acceleration
- 📱 Mobile application version
