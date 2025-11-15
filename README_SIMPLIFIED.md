# Hand Gesture Recognition - Simplified Version

This is a simplified version of the hand gesture recognition project, focusing only on **static hand sign recognition** for easier learning and understanding.

## What Was Changed

### **Removed:**
- ✂️ Point history tracking (finger movement gestures)
- ✂️ `PointHistoryClassifier` and all related code
- ✂️ Point history visualization (green dots)
- ✂️ Mode 'h' for logging finger gestures
- ✂️ Non-English comments (Japanese comments removed)
- ✂️ `point_history_classification.ipynb` functionality

### **Kept:**
- ✅ Static hand sign recognition (Open, Close, Pointer, OK)
- ✅ MediaPipe hand tracking
- ✅ KeyPoint classifier
- ✅ Training data collection (press 'k' + numbers)
- ✅ FPS display
- ✅ All visualization features for hand landmarks

## Files Overview

### **Main Files:**
- `app_simplified.py` - Simplified main application (use this instead of `app.py`)
- `PROJECT_EXPLANATION.md` - Comprehensive project documentation
- `requirements.txt` - Python dependencies

### **Model Files (Still Used):**
- `model/keypoint_classifier/` - Hand sign recognition model
  - `keypoint_classifier.py` - Inference wrapper
  - `keypoint_classifier.tflite` - Trained model
  - `keypoint_classifier_label.csv` - Labels (Open, Close, Pointer, OK)
  - `keypoint.csv` - Training data

### **Utility Files:**
- `utils/cvfpscalc.py` - FPS calculator

### **Files You Can Ignore (Point History - Not Used):**
- `model/point_history_classifier/` - Not used in simplified version
- `point_history_classification.ipynb` - Not used
- `app.py` - Original (use `app_simplified.py` instead)

## Installation

1. Install Python 3.7 or higher

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### **Run the Application:**
```bash
python app_simplified.py
```

### **Command Line Options:**
```bash
python app_simplified.py --device 0 --width 960 --height 540
```

**Available options:**
- `--device` - Camera device number (default: 0)
- `--width` - Camera width (default: 960)
- `--height` - Camera height (default: 540)
- `--min_detection_confidence` - Detection threshold (default: 0.7)
- `--min_tracking_confidence` - Tracking threshold (default: 0.5)

### **Keyboard Controls:**
- **ESC** - Exit application
- **n** - Normal mode (default)
- **k** - Keypoint logging mode (for collecting training data)
- **0-9** - Assign class ID when logging (press 'k' first, then number)

## Recognized Hand Signs

The system recognizes 4 hand signs:

1. **Open** (0) - All fingers extended
2. **Close** (1) - Closed fist
3. **Pointer** (2) - Index finger pointing
4. **OK** (3) - Thumb and index finger forming a circle

## How It Works

1. **Camera captures video frame**
2. **MediaPipe detects 21 hand landmarks** (wrist + finger joints)
3. **Landmarks are normalized** (relative coordinates, scaled)
4. **TensorFlow Lite model classifies** the hand shape
5. **Result is displayed** on the screen

## Training Your Own Gestures

1. Run the application
2. Press **'k'** to enter logging mode
3. Make your hand gesture
4. Press **0-9** to assign a class ID
5. Repeat for different samples (100+ samples per gesture recommended)
6. Data is saved to `model/keypoint_classifier/keypoint.csv`
7. Use `keypoint_classification.ipynb` to retrain the model

## Project Structure

```
hand-gesture-recognition-mediapipe-main/
│
├── app_simplified.py              # Main application (simplified)
├── PROJECT_EXPLANATION.md         # Detailed documentation
├── requirements.txt               # Dependencies
├── README_SIMPLIFIED.md          # This file
│
├── model/
│   ├── keypoint_classifier/
│   │   ├── keypoint_classifier.py       # Hand sign classifier
│   │   ├── keypoint_classifier.tflite  # Trained model
│   │   ├── keypoint_classifier_label.csv # Labels
│   │   └── keypoint.csv                 # Training data
│   │
│   └── point_history_classifier/  # (Not used in simplified version)
│
└── utils/
    └── cvfpscalc.py              # FPS calculator
```

## Understanding the Code

### **Main Components:**

1. **`get_args()`** - Parse command line arguments
2. **`main()`** - Main loop (capture → detect → classify → display)
3. **`calc_landmark_list()`** - Convert MediaPipe landmarks to coordinates
4. **`pre_process_landmark()`** - Normalize landmarks for ML model
5. **`draw_landmarks()`** - Visualize hand skeleton
6. **`draw_info_text()`** - Display classification results

### **Data Flow:**
```
Camera → MediaPipe → 21 Landmarks → Normalization → ML Model → Hand Sign
```

### **Landmark Normalization:**
```python
# Step 1: Make relative to wrist (landmark 0)
# Step 2: Flatten to 1D array (42 values)
# Step 3: Normalize by max absolute value
```

## Learning Path

1. ✅ **Read** `PROJECT_EXPLANATION.md` for detailed explanations
2. ✅ **Run** `app_simplified.py` and test different hand gestures
3. ✅ **Experiment** with collecting your own training data
4. ✅ **Modify** the code - add new features, change UI
5. ✅ **Train** your own model using `keypoint_classification.ipynb`

## Advantages of Simplified Version

- **Easier to understand** - Less code, clearer logic
- **Faster execution** - No point history processing
- **Focused learning** - Concentrate on static gesture recognition
- **Less complexity** - One model instead of two
- **Better for beginners** - Gradual learning curve

## Next Steps

Once you understand this simplified version, you can:

1. Study the original `app.py` to learn about point history
2. Add your own gesture classes
3. Improve the model accuracy
4. Add new features (sound effects, keyboard control, etc.)
5. Deploy to Raspberry Pi or other devices

## Troubleshooting

**Camera not working?**
- Check camera device number: `python app_simplified.py --device 1`
- Ensure camera is not used by another application

**Poor detection?**
- Improve lighting
- Avoid cluttered backgrounds
- Keep hand within camera view
- Adjust detection confidence: `--min_detection_confidence 0.5`

**Slow performance?**
- Reduce resolution: `--width 640 --height 480`
- Close other applications

## Resources

- **MediaPipe Documentation:** https://google.github.io/mediapipe/solutions/hands
- **TensorFlow Lite:** https://www.tensorflow.org/lite
- **Original Repository:** https://github.com/Kazuhito00/hand-gesture-recognition-using-mediapipe

## License

Apache v2 License (same as original project)

## Credits

- **Original Author:** Kazuhito Takahashi
- **Translator:** Nikita Kiselov
- **Simplified Version:** For educational purposes

---

**Happy Learning! 🚀**

For any questions, refer to `PROJECT_EXPLANATION.md` for detailed explanations.
