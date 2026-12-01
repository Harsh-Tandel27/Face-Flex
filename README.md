# Face-Flex

**Attendance management system that recognises students by face.**

Face-Flex replaces roll calls with a webcam. Each student's face is captured once, a face-recognition model is trained on those images, and from then on the system recognises students live from the camera and marks them present with a timestamp. It is a desktop app built with Python, OpenCV, Tkinter and MySQL.

---

## How it works

```
Register student ──► Capture 100 face images ──► Train LBPH model ──► Live recognition ──► Attendance logged
   (MySQL)            (Haar cascade crop,          (clf.xml)            (confidence > 77%)    (CSV + MySQL)
                       200×200 grayscale)
```

1. **Face detection.** A Haar cascade (`haarcascade_frontalface_default.xml`) finds faces in each webcam frame.
2. **Dataset generation.** For each registered student, 100 face crops are saved as 200×200 grayscale images labelled with the student ID.
3. **Model training.** An **LBPH (Local Binary Patterns Histograms) face recogniser** is trained on the full dataset and saved to `clf.xml` (`train.py`).
4. **Recognition.** Each detected face is classified by the trained model. The prediction distance becomes a confidence score, and only matches above **77%** count. Anything else is shown as *Unknown Face*.
5. **Attendance.** A recognised student is written once to `attendance.csv` with ID, roll number, name, time, date and status. The attendance panel can import that CSV, edit records, sync them to MySQL and export them again.

---

## Features

- Login and registration for teachers, with a security question for password recovery
- **Student panel:** add, update, delete and search students (department, course, year, semester, division, roll no, etc.), and capture face samples
- **Train panel:** one click retrains the recognition model on every captured face
- **Face detector:** live webcam recognition with a bounding box, ID, name and roll number on screen
- **Attendance panel:** view, edit, import and export attendance records as CSV
- Developer and help pages

---

## Tech stack

| Area | Tools |
|---|---|
| Computer vision / ML | OpenCV (Haar cascade, LBPH face recogniser from `opencv-contrib`), NumPy |
| GUI | Tkinter, Pillow |
| Database | MySQL (`mysql-connector-python`) |
| Language | Python 3 |

---

## Project structure

```
Face-Flex/
├── login.py                 Entry point: teacher login, then the main dashboard
├── register.py              Teacher registration
├── main.py                  Dashboard (opens without login)
├── student.py               Student records + face dataset capture
├── train.py                 Trains the LBPH model → clf.xml
├── face_recognition.py      Live recognition and attendance marking
├── attendance.py            Attendance records: import, edit, export CSV
├── developer.py, helpsupport.py
├── haarcascade_frontalface_default.xml
├── clf.xml                  Trained model
├── attendance.csv           Attendance log
└── Images_GUI/              UI images
```

---

## Setup

**1. Install dependencies**

```bash
pip install opencv-contrib-python numpy pillow mysql-connector-python
```

> You need `opencv-contrib-python`, not plain `opencv-python`, because `cv2.face.LBPHFaceRecognizer_create` comes from the contrib modules.

**2. Create the MySQL database**

Create a database named `face_recognition` with three tables:

- `student`: Student_ID, Name, Department, Course, Year, Semester, Division, Gender, DOB, Mobile_No, Address, Roll_No, Email, Teacher_Name, PhotoSample
- `stdattendance`: std_id, std_roll_no, std_name, std_time, std_date, std_attendance
- `regteach`: teacher registration and login details (7 columns, see `register.py`)

Then set the MySQL username, password and port in the `mysql.connector.connect(...)` calls to match your server.

**3. Create the dataset folder**

```bash
mkdir data_img
```

**4. Run**

```bash
python login.py
```

---

## Usage

1. Register as a teacher and log in.
2. Open **Student Pannel**, fill in the student's details, save, then click **Take Photo Sample** to capture 100 face images. Press Enter to stop early.
3. Open **Data Train** and click **Train Dataset**.
4. Open **Face Detector**. Recognised students are marked present automatically. Press Enter to close the camera.
5. Open **Attendance** to review, edit or export the records.
