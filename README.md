# Virtual Mouse – Hand Gesture Controlled Mouse System

A Python-based Virtual Mouse application designed to control computer mouse operations using hand gestures. The project provides an alternative way to interact with a computer through gesture-based input.

## Project Overview

The Virtual Mouse System uses Python and computer vision techniques to provide mouse control through hand gestures. It includes a dedicated mouse application, machine learning components, and a Django project structure.

## Features

- Hand gesture-based mouse control
- Virtual mouse interaction
- Mouse movement control
- Gesture recognition components
- Machine learning integration
- Organized application modules
- Python-based implementation

## Technologies Used

- Python
- Computer Vision
- Machine Learning
- Django
- OpenCV (if used in the implementation)

## Project Structure

```text
VirtualMouse/
│
├── ml_engine/       # Machine learning components
├── mouseapp/        # Mouse application
├── virtualmouse/    # Main project configuration
├── db.sqlite3       # SQLite database
├── manage.py        # Django management script
└── run_mouse.py     # Virtual mouse execution script
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ansarkp100/VirtualMouse.git
cd VirtualMouse
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

**Windows:**
```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

To start the virtual mouse:

```bash
python run_mouse.py
```

For the Django application, use:

```bash
python manage.py runserver
```

## How It Works

1. Launch the virtual mouse application.
2. Use supported hand gestures in front of the camera.
3. The application processes hand movements.
4. Recognized gestures are translated into mouse operations.

## Author

**K ANSAR**

- GitHub: https://github.com/ansarkp100
- Portfolio: https://ansarkp10.github.io/
- Projects Portfolio: https://akprojecthub.github.io/

---

*Developed as a Python-based Virtual Mouse project.*
