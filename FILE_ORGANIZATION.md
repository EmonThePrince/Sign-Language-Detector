# File Organization Guide

This document explains which files to keep, which to remove, and which to use for the simplified version.

## ✅ Files to KEEP (Essential for Simplified Version)

### Main Application
- `app_simplified.py` ⭐ **USE THIS** - Simplified version without point history
- `app_original_backup.py` - Backup of original (for reference)

### Documentation
- `PROJECT_EXPLANATION.md` ⭐ **READ THIS FIRST** - Complete project explanation
- `README_SIMPLIFIED.md` ⭐ - Guide for simplified version
- `README.md` - Original documentation (reference)
- `LICENSE` - License file

### Dependencies
- `requirements.txt` ⭐ - Python packages needed

### Model Files (KeyPoint Classifier)
- `model/keypoint_classifier/keypoint_classifier.py` ⭐
- `model/keypoint_classifier/keypoint_classifier.tflite` ⭐
- `model/keypoint_classifier/keypoint_classifier_label.csv` ⭐
- `model/keypoint_classifier/keypoint.csv` ⭐

### Utilities
- `utils/cvfpscalc.py` ⭐
- `utils/__init__.py` ⭐
- `model/__init__.py` ⭐

### Training (Optional - Only if you want to retrain)
- `keypoint_classification.ipynb` - For retraining hand sign model
- `keypoint_classification_EN.ipynb` - English version

---

## ❌ Files to REMOVE/IGNORE (Point History - Not Needed)

### Point History Files (Not Used in Simplified Version)
- `model/point_history_classifier/` ❌ **Entire folder can be deleted**
  - `point_history_classifier.py`
  - `point_history_classifier.tflite`
  - `point_history_classifier_label.csv`
  - `point_history.csv`
  - `point_history_classifier.hdf5`

### Point History Training (Not Needed)
- `point_history_classification.ipynb` ❌ Can be deleted

### Original App (Replaced by Simplified Version)
- `app.py` - Moved to `app_original_backup.py`

---

## 📁 Recommended File Structure (After Cleanup)

```
hand-gesture-recognition-mediapipe-main/
│
├── 📄 app_simplified.py          ⭐ Main application
├── 📄 app_original_backup.py     (Backup - for reference)
├── 📄 PROJECT_EXPLANATION.md     ⭐ Read this for learning
├── 📄 README_SIMPLIFIED.md       ⭐ Quick start guide
├── 📄 README.md                  (Original docs)
├── 📄 requirements.txt           ⭐ Dependencies
├── 📄 LICENSE
├── 📄 FILE_ORGANIZATION.md       (This file)
│
├── 📓 keypoint_classification.ipynb      (Optional - for training)
├── 📓 keypoint_classification_EN.ipynb   (Optional - English version)
│
├── 📂 model/
│   ├── __init__.py
│   └── 📂 keypoint_classifier/   ⭐ Hand sign recognition
│       ├── keypoint_classifier.py
│       ├── keypoint_classifier.tflite
│       ├── keypoint_classifier_label.csv
│       ├── keypoint.csv
│       └── keypoint_classifier.hdf5
│
└── 📂 utils/
    ├── __init__.py
    └── cvfpscalc.py              ⭐ FPS calculator
```

---

## 🗑️ How to Clean Up (Optional)

If you want to remove unused files, run these commands:

### PowerShell (Windows):
```powershell
cd "c:\Users\Emon\Desktop\Computer Vision projects\hand-gesture-recognition-mediapipe-main"

# Remove point history folder
Remove-Item -Recurse -Force "model\point_history_classifier"

# Remove point history notebook
Remove-Item "point_history_classification.ipynb"

# Remove original app.py (already backed up)
Remove-Item "app.py"
```

### Or manually delete:
1. Delete folder: `model/point_history_classifier/`
2. Delete file: `point_history_classification.ipynb`
3. Delete file: `app.py` (backup exists as `app_original_backup.py`)

---

## 🚀 Quick Start After Cleanup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run simplified version:
   ```bash
   python app_simplified.py
   ```

3. Read documentation:
   - `PROJECT_EXPLANATION.md` - Comprehensive learning guide
   - `README_SIMPLIFIED.md` - Quick reference

---

## 📊 File Size Comparison

**Before cleanup:**
- Total files: ~20+
- Model folders: 2 (keypoint + point_history)
- Complexity: High (two ML models)

**After cleanup:**
- Total files: ~12
- Model folders: 1 (keypoint only)
- Complexity: Low (one ML model)

---

## 🎓 Learning Progression

### Stage 1: Understand Simplified Version
1. Read `PROJECT_EXPLANATION.md`
2. Run `app_simplified.py`
3. Experiment with hand gestures
4. Understand the code flow

### Stage 2: Collect Training Data
1. Press 'k' to enter logging mode
2. Make hand gestures
3. Press 0-9 to label
4. Collect 100+ samples per gesture

### Stage 3: Train Your Model (Advanced)
1. Open `keypoint_classification.ipynb`
2. Modify number of classes
3. Train on your data
4. Export to TFLite

### Stage 4: Explore Original (Advanced)
1. Review `app_original_backup.py`
2. Understand point history tracking
3. Study finger gesture recognition
4. Implement your own features

---

## ⚠️ Important Notes

### Don't Delete These:
- `model/__init__.py` - Required for Python imports
- `utils/__init__.py` - Required for Python imports
- `.tflite` files - Trained models
- `.csv` files in keypoint_classifier - Labels and training data

### Can Delete These (After Cleanup):
- `model/point_history_classifier/` folder
- `point_history_classification.ipynb`
- `app.py` (if you keep backup)
- `.pyc` files in `__pycache__` folders
- `.hdf5` files (Keras models - only needed for retraining)

---

## 📝 Summary

**Files Marked with ⭐ are ESSENTIAL for the simplified version.**

**Total essential files:** ~12 files
**Total optional files:** ~3 files (training notebooks)
**Files to remove:** ~8 files (point history related)

---

**Remember:** You can always refer back to the original repository if you need the point history feature later!

GitHub: https://github.com/Kazuhito00/hand-gesture-recognition-using-mediapipe
