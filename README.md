# Smart Attendance System with Liveness Detection

A Final Year ML Project using Flask, OpenCV, and Face Recognition.

## 🚀 Features
- **High-Level Mode**: Uses `face_recognition` (dlib) for high accuracy + Blink Liveness Detection.
- **Fallback Mode**: If `dlib` is missing, automatically switches to **OpenCV Haar Cascades** for basic face detection (No recognition/liveness).
- **Web Interface**: User registration and attendance logs via Flask.

## 🛠️ Prerequisites
- Python 3.8+
- Webcam

## 📦 Installation & Setup

1. **Install Dependencies**
   ```bash
   pip install flask opencv-python numpy
   ```

2. **(Optional but Recommended) Install High-Accuracy Libraries**
   The project tries to use `face_recognition` for advanced features. This requires `dlib`.
   - **Step A**: Install "Desktop development with C++" from [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/).
   - **Step B**: `pip install cmake`
   - **Step C**: `pip install dlib face-recognition`
   
   *⚠️ If Step C fails (common on Windows), the app will run in FALLBACK MODE automatically.*

3. **Run the Application**
   ```bash
   python app.py
   ```

## 🎮 Usage
1. Open `http://127.0.0.1:5000/`.
2. **Register**: Add a new user (Only works fully in High-Level Mode).
3. **Take Attendance**:
   - **Advanced Mode**: Detects face, checks for Blink (Liveness), and Marks Attendance.
   - **Fallback Mode**: Detects presence of a face only (Shows "Face Detected").

## ❓ Troubleshooting
- **"ModuleNotFoundError: No module named 'cmake'"**: This means your python cmake installation is broken. Try:
  `pip uninstall cmake` then `pip install cmake --upgrade`
- **"Failed building wheel for dlib"**: You are missing C++ Build Tools. Please install them or use the Fallback Mode (which works out of the box).
