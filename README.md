# Real-Time Gesture Detection

A computer vision project that uses **OpenCV**, **MediaPipe**, and **machine learning** to detect hand gestures in real-time and map them to system-level actions (e.g., controlling mouse/keyboard functions).

##  Features

* Real-time hand tracking using **MediaPipe Hands**.
* Gesture classification with a trained ML model.
* Integration with **PyAutoGUI** for automating system controls.
* Modular and extensible design for adding new gestures.

##  Tech Stack

* **Python 3.10+**
* **OpenCV** – image processing and video capture
* **MediaPipe** – hand landmark detection
* **scikit-learn / TensorFlow** – gesture classification model (depending on your code)
* **PyAutoGUI** – system control (keyboard, mouse actions)

##  Project Structure

```
ml 2/
│── data/               # Training datasets (CSV, images, etc.)
│── models/             # Saved trained models
│── real_time_gesture.py  # Main script for real-time gesture detection
│── train_model.py        # Script for training gesture classifier
│── utils/                # Helper functions (preprocessing, etc.)
│── README.md             # Project documentation
```

##  Installation

1. Clone the repository / download the project.
2. Create a virtual environment (recommended):

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Linux/Mac
   venv\Scripts\activate     # On Windows
   ```
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

##  Usage

1. Train the model (if not already trained):

   ```bash
   python train_model.py
   ```
2. Run real-time gesture detection:

   ```bash
   python real_time_gesture.py
   ```

##  Future Improvements

* Add support for more gestures.
* Improve classification accuracy with deep learning models.
* Build a simple **UI** to select gesture-to-action mappings.

##  Author

Developed as a computer vision & machine learning project for gesture-based system control.

