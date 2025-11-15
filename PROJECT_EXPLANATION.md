# Hand Gesture Recognition Project - Detailed Explanation

## Project Overview
This is a real-time hand gesture recognition system using **MediaPipe** for hand tracking and **TensorFlow Lite** for gesture classification. The system can recognize both static hand signs and dynamic finger gestures.

---

## Architecture Components

### 1. **Main Application (app.py)**
The core application that integrates all components:

#### **Key Functions:**

- **`get_args()`**: Parses command-line arguments for camera configuration
  - `--device`: Camera device number (default: 0)
  - `--width`: Camera width (default: 960)
  - `--height`: Camera height (default: 540)
  - `--use_static_image_mode`: MediaPipe static image mode
  - `--min_detection_confidence`: Detection threshold (default: 0.7)
  - `--min_tracking_confidence`: Tracking threshold (default: 0.5)

- **`main()`**: Main execution loop
  1. Initializes camera and MediaPipe Hands
  2. Loads ML models (KeyPoint Classifier & Point History Classifier)
  3. Continuously captures frames
  4. Detects hand landmarks
  5. Classifies gestures
  6. Displays results with visual overlays

- **`select_mode(key, mode)`**: Handles keyboard input for different modes
  - **Mode 0**: Normal operation
  - **Mode 1** (key 'k'): Logging keypoint data for hand sign training
  - **Mode 2** (key 'h'): Logging point history for finger gesture training
  - **Keys 0-9**: Assign class labels when logging

- **`calc_bounding_rect(image, landmarks)`**: Calculates bounding box around detected hand

- **`calc_landmark_list(image, landmarks)`**: Converts MediaPipe landmarks to pixel coordinates
  - MediaPipe detects 21 hand landmarks (wrist + 4 fingers × 5 points each)

- **`pre_process_landmark(landmark_list)`**: Normalizes hand landmarks
  1. Converts to relative coordinates (relative to wrist)
  2. Flattens to 1D array (42 values for 21 points)
  3. Normalizes to 0-1 range for ML model input

- **`pre_process_point_history(image, point_history)`**: Normalizes fingertip trajectory
  1. Converts to relative coordinates
  2. Normalizes by image dimensions
  3. Creates 32-value feature vector (16 points × 2 coordinates)

- **`logging_csv()`**: Saves training data to CSV files
  - Mode 1: Saves to `keypoint.csv`
  - Mode 2: Saves to `point_history.csv`

- **`draw_landmarks(image, landmark_point)`**: Visualizes hand skeleton
  - Draws lines connecting joints
  - Draws circles at each landmark point

- **`draw_info_text()`**: Displays gesture classification results

- **`draw_point_history()`**: Visualizes fingertip trajectory (green dots)

- **`draw_info()`**: Displays FPS and current mode

---

### 2. **Hand Landmark Detection (MediaPipe)**

MediaPipe Hands detects **21 3D landmarks** on each hand:

```
Landmark Index Map:
0:  Wrist
1:  Thumb CMC (base)
2:  Thumb MCP
3:  Thumb IP
4:  Thumb Tip
5:  Index MCP
6:  Index PIP
7:  Index DIP
8:  Index Tip
9:  Middle MCP
10: Middle PIP
11: Middle DIP
12: Middle Tip
13: Ring MCP
14: Ring PIP
15: Ring DIP
16: Ring Tip
17: Pinky MCP
18: Pinky PIP
19: Pinky DIP
20: Pinky Tip
```

**Processing Pipeline:**
1. RGB image → MediaPipe Hands
2. 21 normalized 3D coordinates (x, y, z)
3. Convert to pixel coordinates
4. Calculate bounding box

---

### 3. **KeyPoint Classifier (Static Hand Sign Recognition)**

**Purpose**: Recognizes static hand shapes (Open, Close, Pointer, OK)

**Model Architecture**: Simple Multi-Layer Perceptron (MLP)
- Input: 42 features (21 landmarks × 2 coordinates)
- Hidden layers with dropout for regularization
- Output: 4 classes (hand signs)

**Preprocessing Steps:**
1. Extract 21 landmarks from MediaPipe
2. Convert to relative coordinates (wrist = origin)
3. Normalize by max absolute value
4. Flatten to 1D vector (42 values)

**File Structure:**
- `keypoint_classifier.py`: TensorFlow Lite inference wrapper
- `keypoint_classifier.tflite`: Trained model (optimized for mobile/embedded)
- `keypoint_classifier.hdf5`: Original Keras model
- `keypoint_classifier_label.csv`: Class names
- `keypoint.csv`: Training data

**Labels:**
0. Open (hand open, all fingers extended)
1. Close (fist)
2. Pointer (index finger pointing)
3. OK (thumb + index finger circle)

---

### 4. **Point History Classifier (Dynamic Finger Gesture Recognition)**

**Purpose**: Recognizes finger movement patterns (Clockwise, Counter-Clockwise, Move, Stop)

**Model Architecture**: MLP or LSTM (optional)
- Input: 32 features (16 timesteps × 2 coordinates)
- Processes fingertip trajectory over time
- Output: 4 classes (movement patterns)

**How it Works:**
1. Tracks index finger tip (landmark #8) position
2. Stores last 16 positions in a deque (queue)
3. When "Pointer" gesture detected, records fingertip trajectory
4. Classifies movement pattern using ML model

**Preprocessing Steps:**
1. Store 16 consecutive fingertip positions
2. Convert to relative coordinates
3. Normalize by image dimensions
4. Flatten to 32-value vector

**File Structure:**
- `point_history_classifier.py`: TensorFlow Lite inference wrapper
- `point_history_classifier.tflite`: Trained model
- `point_history_classifier.hdf5`: Original Keras model
- `point_history_classifier_label.csv`: Class names
- `point_history.csv`: Training data

**Labels:**
0. Stop (no movement)
1. Clockwise (circular motion clockwise)
2. Counter Clockwise (circular motion counter-clockwise)
3. Move (linear movement)

---

### 5. **FPS Calculator (utils/cvfpscalc.py)**

**Purpose**: Measures and displays frames per second

**How it Works:**
- Uses OpenCV's `getTickCount()` for precise timing
- Maintains a buffer of frame times (default: 10 frames)
- Calculates average FPS from buffer
- Smooths FPS display (reduces jitter)

---

## Data Flow Diagram

```
Camera Frame
    ↓
[MediaPipe Hands Detection]
    ↓
21 Hand Landmarks (x, y, z)
    ↓
    ├─→ [Keypoint Preprocessing] → [KeyPoint Classifier] → Hand Sign (0-3)
    │
    └─→ [Point History Buffer (16 frames)]
            ↓
        [Point History Preprocessing] → [Point History Classifier] → Finger Gesture (0-3)
            ↓
        [Display Results on Frame]
```

---

## Training Pipeline

### **Hand Sign Training:**
1. Run `app.py`
2. Press 'k' to enter keypoint logging mode
3. Make hand gesture
4. Press 0-9 to assign class ID
5. Repeat for multiple samples
6. Open `keypoint_classification.ipynb`
7. Train MLP model on collected data
8. Export to TFLite format

### **Finger Gesture Training:**
1. Run `app.py`
2. Press 'h' to enter point history logging mode
3. Make "Pointer" gesture
4. Perform movement (circle, swipe, etc.)
5. Press 0-9 to assign class ID
6. Repeat for multiple samples
7. Open `point_history_classification.ipynb`
8. Train MLP/LSTM model
9. Export to TFLite format

---

## Key Technologies

### **MediaPipe Hands**
- Google's hand tracking solution
- Real-time 21-landmark detection
- Works on CPU (no GPU required)
- Highly accurate and robust

### **TensorFlow Lite**
- Optimized for mobile/embedded devices
- Fast inference (< 5ms)
- Small model size
- Runs on CPU efficiently

### **OpenCV**
- Camera capture
- Image processing
- Visualization (drawing landmarks, text)

---

## Coordinate Normalization Explained

### **Why Normalize?**
- Makes model invariant to hand position/size
- Improves generalization
- Reduces training data requirements

### **Keypoint Normalization:**
```python
# Step 1: Make relative to wrist (landmark 0)
relative_x = landmark_x - wrist_x
relative_y = landmark_y - wrist_y

# Step 2: Normalize by max absolute value
max_val = max(abs(all_coordinates))
normalized = coordinate / max_val
```

### **Point History Normalization:**
```python
# Step 1: Make relative to first point
relative_x = point_x - first_point_x
relative_y = point_y - first_point_y

# Step 2: Normalize by image dimensions
normalized_x = relative_x / image_width
normalized_y = relative_y / image_height
```

---

## Performance Considerations

- **FPS**: Typically 30-60 FPS on modern CPUs
- **Latency**: < 50ms total (detection + classification)
- **Model Size**: 
  - KeyPoint Classifier: ~10 KB
  - Point History Classifier: ~15 KB
- **Memory**: Minimal (< 100 MB)

---

## Keyboard Controls

- **ESC**: Exit application
- **k**: Enter keypoint logging mode (hand sign training)
- **h**: Enter point history logging mode (finger gesture training)
- **0-9**: Assign class ID when logging
- **n**: Return to normal mode

---

## Common Use Cases

1. **Gesture-based UI Control**: Navigate applications with hand gestures
2. **Sign Language Recognition**: Recognize alphabet or words
3. **Gaming**: Control games with hand movements
4. **Accessibility**: Assistive technology for disabled users
5. **Virtual Reality**: Interact with VR environments
6. **Presentations**: Control slides with gestures

---

## Limitations

1. **Lighting**: Poor lighting affects detection accuracy
2. **Background**: Cluttered backgrounds may cause false detections
3. **Hand Size**: Works best with adult-sized hands
4. **Occlusion**: Partially hidden hands may not be detected
5. **Speed**: Very fast movements may not be tracked accurately
6. **Single Hand**: Currently configured for 1 hand (can be changed)

---

## Model Training Details

### **KeyPoint Classifier (MLP):**
- Input Layer: 42 neurons
- Hidden Layers: Dense layers with ReLU activation
- Dropout: Prevents overfitting
- Output Layer: 4 neurons (softmax)
- Loss: Categorical Crossentropy
- Optimizer: Adam

### **Point History Classifier (MLP/LSTM):**
- Input Layer: 32 neurons
- Option 1 (MLP): Dense layers
- Option 2 (LSTM): Recurrent layers for temporal patterns
- Output Layer: 4 neurons (softmax)
- Loss: Categorical Crossentropy
- Optimizer: Adam

---

## File Purposes Summary

| File | Purpose |
|------|---------|
| `app.py` | Main application with real-time detection |
| `keypoint_classification.ipynb` | Train hand sign recognition model |
| `point_history_classification.ipynb` | Train finger gesture recognition model |
| `keypoint_classifier.py` | Hand sign inference wrapper |
| `point_history_classifier.py` | Finger gesture inference wrapper |
| `keypoint_classifier.tflite` | Trained hand sign model |
| `point_history_classifier.tflite` | Trained finger gesture model |
| `keypoint.csv` | Hand sign training data |
| `point_history.csv` | Finger gesture training data |
| `*_label.csv` | Class name mappings |
| `cvfpscalc.py` | FPS measurement utility |

---

## Next Steps for Learning

1. **Experiment**: Try the app, test different gestures
2. **Collect Data**: Add your own hand signs (press 'k' + numbers)
3. **Train Models**: Run Jupyter notebooks to retrain
4. **Modify Code**: Add new gestures, change UI
5. **Optimize**: Improve accuracy, add features
6. **Deploy**: Use in your own projects

---

## Additional Resources

- MediaPipe Docs: https://google.github.io/mediapipe/solutions/hands
- TensorFlow Lite: https://www.tensorflow.org/lite
- Original Repository: https://github.com/Kazuhito00/hand-gesture-recognition-using-mediapipe

---

**Created**: November 15, 2025
**Purpose**: Educational documentation for understanding hand gesture recognition system
