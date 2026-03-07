# Face Recognition Attendance

A small Python learning project for face recognition using `face_recognition` and OpenCV.

The repository contains two scenarios:
- `main.py` - basic face matching check using two images (Elon Musk vs. a test image).
- `AttendanceProject.py` - webcam-based recognition using reference images and attendance logging to CSV.

## Project Structure

- `AttendanceProject.py` - main attendance script.
- `main.py` - test script for comparing faces in images.
- `imagesAttendance/` - reference images of people (filename is used as the person name).
- `imgBasics/` - demo images used by `main.py`.
- `attendance.csv` - attendance log file.

## Dependencies

Python 3.9+ is recommended.

Install required packages:

```bash
pip install face-recognition opencv-python numpy
```

Note: `face-recognition` depends on `dlib`. On some systems, installing it may require additional system libraries and a C/C++ compiler.

## How to Run

### 1) Image-based face recognition test

```bash
python main.py
```

This script:
- loads `imgBasics/elon-musk.jpg` and `imgBasics/test-musk.jpg`;
- detects faces and generates encodings;
- computes face distance;
- shows the result in OpenCV windows.

### 2) Webcam attendance tracking

```bash
python AttendanceProject.py
```

This script:
- reads all images from `imagesAttendance/`;
- generates face encodings for each image;
- starts the webcam and performs real-time matching;
- writes a CSV entry in `NAME,HH:MM:SS` format when a person is recognized for the first time.

## Important Notes About Current Code

- In `AttendanceProject.py`, the file is opened as `Attendance.csv`, but the repository currently contains `attendance.csv`. On case-sensitive systems (Linux/macOS), this can raise `FileNotFoundError`.
- The camera is initialized as `cv2.VideoCapture(0, cv2.CAP_DSHOW)`. `CAP_DSHOW` is Windows-oriented. On macOS/Linux, `cv2.VideoCapture(0)` may be required.
- The main loop has no keyboard exit handler; the script is usually stopped with `Ctrl+C` in terminal.

## Data Format

The CSV file contains rows like:

```text
Name,Time
ELON MUSK,20:16:29
```

Each name is added only once per run (duplicate detections of the same person are ignored).

## Suggested Improvements

- Add `requirements.txt`.
- Fix `Attendance.csv`/`attendance.csv` filename mismatch.
- Add `q` key exit and proper camera resource cleanup.
- Add a confidence/threshold check for more reliable matching.
