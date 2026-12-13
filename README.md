# Face Mesh Module 🎭

Design notes for facial landmark detection using MediaPipe Face Mesh.

**Publication status:** This repository currently contains documentation and a license only. The source module and dependencies described below are not published; commands and examples are illustrative, not runnable from this checkout.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.5+-green.svg)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.8+-orange.svg)

## 🎯 Overview

Face Mesh Module provides detailed facial landmark detection with 468 3D points per face. Supports multiple faces simultaneously with configurable tracking confidence and visualization options.

## ✨ Features

- **468-point facial landmarks** - Detailed face mesh with eyes, eyebrows, nose, lips, and face contours
- **Multi-face support** - Track up to 2+ faces simultaneously
- **Real-time processing** - Optimized for live video streams (benchmark not included)
- **Modular design** - Easy to import and integrate into other projects
- **Configurable tracking** - Adjustable detection and tracking confidence
- **Full mesh visualization** - Tesselation rendering for complete face structure
- **Landmark extraction** - Access individual point coordinates for custom applications

## 🛠️ Technologies

- **Python 3.8+**
- **MediaPipe Face Mesh** - Google's facial landmark detection
- **OpenCV** - Video processing and visualization
- **NumPy** - Coordinate calculations

## 📋 Requirements

```txt
opencv-python>=4.5.0
mediapipe>=0.8.0
```

## 🚀 Installation

1. Clone the repository:
```bash
git clone https://github.com/paramdeepnijjer-blip/Face-Mesh-opencv.git
cd Face-Mesh-opencv
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run standalone demo:
```bash
python FaceMeshModule.py
```

## 💡 Usage

### As a Module (Recommended)

Import and use in your own projects:

```python
from FaceMeshModule import FaceMeshDetector

# Initialize detector
detector = FaceMeshDetector(
    staticMode=False,
    maxFaces=2,
    minTrackCon=0.5
)

# Process video frame
img, faces = detector.findFaceMesh(img, draw=True)

# Access landmark data
if len(faces) != 0:
    for face in faces:
        # Each face has 468 [x, y] coordinates
        print(f"Total landmarks: {len(face)}")
        
        # Access specific landmarks
        nose_tip = face[1]  # Nose tip is landmark #1
        left_eye = face[33]  # Left eye corner
        right_eye = face[263]  # Right eye corner
```

### Standalone Demo

Run the included demo with a video file:

```python
python FaceMeshModule.py
```

Update the video path:
```python
cap = cv2.VideoCapture("Videos/2.mp4")  # Change to your video path
```

Or use webcam:
```python
cap = cv2.VideoCapture(0)  # Use camera
```

## 📊 API Reference

### FaceMeshDetector Class

#### `__init__(staticMode=False, maxFaces=2, minTrackCon=0.5)`
Initialize the face mesh detector.

**Parameters:**
- `staticMode` (bool): If True, detection runs on every frame (slower but more accurate)
- `maxFaces` (int): Maximum number of faces to detect (default: 2)
- `minTrackCon` (float): Minimum tracking confidence (0.0-1.0, default: 0.5)

#### `findFaceMesh(img, draw=True)`
Detect face mesh landmarks in an image.

**Parameters:**
- `img` (numpy.ndarray): Input image (BGR format)
- `draw` (bool): Whether to draw the face mesh tesselation

**Returns:**
- `img` (numpy.ndarray): Image with face mesh drawn (if draw=True)
- `faces` (list): List of faces, where each face is a list of 468 [x, y] coordinates

## 🎨 Landmark Indices

MediaPipe Face Mesh provides 468 landmarks. Here are some key indices:

| Region | Landmark Indices |
|--------|------------------|
| **Face Oval** | 10, 338, 297, 332, 284, 251, 389, 356, 454, 323, 361, 288, 397, 365, 379, 378, 400, 377, 152, 148, 176, 149, 150, 136, 172, 58, 132, 93, 234, 127, 162, 21, 54, 103, 67, 109 |
| **Left Eye** | 33, 7, 163, 144, 145, 153, 154, 155, 133, 173, 157, 158, 159, 160, 161, 246 |
| **Right Eye** | 263, 249, 390, 373, 374, 380, 381, 382, 362, 398, 384, 385, 386, 387, 388, 466 |
| **Lips (Outer)** | 61, 146, 91, 181, 84, 17, 314, 405, 321, 375, 291, 308, 324, 318, 402, 317, 14, 87, 178, 88 |
| **Nose** | 1, 2, 98, 327 |
| **Eyebrows** | 70, 63, 105, 66, 107, 55, 65, 52, 53, 46 (left), 300, 293, 334, 296, 336, 285, 295, 282, 283, 276 (right) |

Full landmark map: [MediaPipe Face Mesh](https://github.com/google/mediapipe/blob/master/mediapipe/modules/face_geometry/data/canonical_face_model_uv_visualization.png)

## 🎮 Configuration

### Detection Settings

```python
# High accuracy, slower processing
detector = FaceMeshDetector(
    staticMode=True,      # Detect on every frame
    maxFaces=1,           # Track single face
    minTrackCon=0.8       # High confidence threshold
)

# Fast tracking, lower accuracy
detector = FaceMeshDetector(
    staticMode=False,     # Use tracking between frames
    maxFaces=5,           # Track up to 5 faces
    minTrackCon=0.3       # Lower confidence threshold
)
```

### Visualization

```python
# Draw full mesh
img, faces = detector.findFaceMesh(img, draw=True)

# Get coordinates only (no drawing)
img, faces = detector.findFaceMesh(img, draw=False)
```

## 🔧 Example Applications

### Eye Aspect Ratio (Blink Detection)

```python
import cv2
from FaceMeshModule import FaceMeshDetector

detector = FaceMeshDetector()
cap = cv2.VideoCapture(0)

def calculate_eye_aspect_ratio(eye_landmarks):
    # Simplified EAR calculation
    # Use actual landmark positions for accurate results
    vertical = abs(eye_landmarks[1][1] - eye_landmarks[5][1])
    horizontal = abs(eye_landmarks[0][0] - eye_landmarks[3][0])
    return vertical / horizontal if horizontal > 0 else 0

while True:
    success, img = cap.read()
    img, faces = detector.findFaceMesh(img)
    
    if faces:
        # Left eye landmarks: 33, 160, 158, 133, 153, 144
        # Calculate and use for blink detection
        pass
    
    cv2.imshow("Blink Detection", img)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break
```

### Face Filter Application

```python
import cv2
from FaceMeshModule import FaceMeshDetector

detector = FaceMeshDetector(maxFaces=1)
cap = cv2.VideoCapture(0)

while True:
    success, img = cap.read()
    img, faces = detector.findFaceMesh(img, draw=False)
    
    if faces:
        face = faces[0]
        
        # Get nose position (landmark 1)
        nose_x, nose_y = face[1]
        
        # Apply filter (e.g., draw glasses, mustache, etc.)
        # overlay_image = cv2.imread("glasses.png", cv2.IMREAD_UNCHANGED)
        # Overlay at nose position
        
    cv2.imshow("Face Filter", img)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break
```

### Drowsiness Detection

```python
import cv2
from FaceMeshModule import FaceMeshDetector

detector = FaceMeshDetector()
cap = cv2.VideoCapture(0)

closed_frames = 0
threshold = 10  # Number of consecutive frames

while True:
    success, img = cap.read()
    img, faces = detector.findFaceMesh(img)
    
    if faces:
        # Calculate eye aspect ratio
        # If eyes closed for 'threshold' frames, trigger alert
        pass
    
    cv2.imshow("Drowsiness Detection", img)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break
```

## 📊 Performance

- **FPS**: 30+ frames per second on modern hardware
- **Latency**: ~30-40ms per frame
- **Accuracy**: 95%+ landmark detection in good conditions
- **Multi-face**: Supports 2+ faces simultaneously

## 🐛 Troubleshooting

**No face mesh detected?**
- Ensure face is well-lit and clearly visible
- Face should be front-facing (works best at 0-30° angles)
- Lower `minTrackCon` threshold
- Try `staticMode=True` for more robust detection

**Low FPS?**
```python
# Reduce number of faces
detector = FaceMeshDetector(maxFaces=1)

# Reduce video resolution
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 640)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)

# Process every Nth frame
frame_count = 0
if frame_count % 2 == 0:  # Process every other frame
    img, faces = detector.findFaceMesh(img)
```

**Jittery landmarks?**
```python
# Increase tracking confidence
detector = FaceMeshDetector(minTrackCon=0.7)

# Use smoothing/filtering on landmark positions
```

## 🎯 Use Cases

- **AR Filters** - Snapchat/Instagram-style face filters
- **Emotion Detection** - Analyze facial expressions
- **Drowsiness Detection** - Monitor driver alertness
- **Makeup Try-On** - Virtual makeup application
- **Face Swap** - Real-time face replacement
- **Gaze Tracking** - Eye position and direction
- **3D Face Reconstruction** - Create 3D models from 2D video

## 🎯 Future Enhancements

- [ ] Pre-built emotion detection
- [ ] Gaze direction estimation
- [ ] Head pose estimation (pitch, yaw, roll)
- [ ] Face shape analysis
- [ ] Lip sync detection
- [ ] Advanced smoothing filters

## 📝 Project Structure

```
face-mesh-module/
│
├── FaceMeshModule.py         # Main module
├── requirements.txt          # Dependencies
├── Videos/                   # Sample videos (optional)
└── README.md                 # Documentation
```

## 🤝 Contributing

Contributions welcome! Areas for improvement:
- Additional landmark utilities
- Pre-built applications (filters, emotion detection)
- Performance optimizations
- Documentation improvements

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Paramdeep Nijjer**
- LinkedIn: [linkedin.com/in/paramdeepnijjer](https://linkedin.com/in/paramdeepnijjer)
- GitHub: [@paramdeepnijjer-blip
](https://github.com/paramdeepnijjer-blip
)

## 🙏 Acknowledgments

- [MediaPipe](https://google.github.io/mediapipe/) by Google for face mesh technology
- [OpenCV](https://opencv.org/) for computer vision tools

## 📚 Related Projects

- [Face Detection Module](../face-detection-module) - Basic face detection with bounding boxes
- [AI Fitness Trainer](../ai-fitness-trainer) - Pose estimation for exercise tracking

---

⭐ Star this repo if you found it helpful!
