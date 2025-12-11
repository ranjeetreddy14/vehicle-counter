# EagleEye - Vehicle Counting and Classification

<div align="center">

**Real-time vehicle detection, tracking, and classification using YOLOv5 and OpenCV.js**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![ONNX Runtime](https://img.shields.io/badge/ONNX-Runtime-green.svg)](https://onnxruntime.ai/)
[![OpenCV.js](https://img.shields.io/badge/OpenCV-4.x-red.svg)](https://docs.opencv.org/4.x/opencv.js)

[Live Demo](#) • [Features](#features) • [Installation](#installation) • [Architecture](ARCHITECTURE.md)

</div>

---

## Overview

**EagleEye** is a browser-based vehicle detection and classification system that processes traffic videos in real-time. It uses a YOLOv5 ONNX model for object detection, custom tracking algorithms, and intelligent classification to categorize vehicles into light, medium, and heavy classes.

### Key Features

- 🚗 **Real-time Detection**: Detects cars, trucks, buses, motorcycles, and bicycles
- 📊 **Smart Classification**: Categorizes vehicles as light, medium, or heavy based on size and type
- 🎯 **Line-Crossing Counter**: Tracks vehicles crossing a virtual counting line
- 🔄 **Object Tracking**: Maintains vehicle identity across frames using IoU-based tracking
- 🎨 **Beautiful UI**: Modern, gradient-rich interface with real-time statistics
- 🌐 **Browser-Based**: No server required - runs entirely in the browser
- ⚡ **WebAssembly Powered**: Uses ONNX Runtime Web for fast inference

---

## Demo

![EagleEye in action - detecting and classifying vehicles](docs/screenshots/demo.png)

*EagleEye detecting and classifying vehicles in real-time. The interface shows color-coded bounding boxes (cyan for light vehicles, yellow for medium, red for heavy) with live counts: 7 total vehicles detected, including 1 light, 6 medium, and 0 heavy vehicles.*

---

## Features

### Vehicle Detection
- Powered by **YOLOv5s** ONNX model
- Detects 5 vehicle types: cars, trucks, buses, motorcycles, bicycles
- Confidence threshold filtering (default: 35%)
- Non-Maximum Suppression (NMS) for clean detections

### Vehicle Classification
- **Light**: Motorcycles, bicycles, small cars
- **Medium**: Standard cars, small trucks
- **Heavy**: Large trucks, buses

Classification uses both vehicle type and relative size in frame.

### Object Tracking
- Custom IoU-based tracker
- Maintains vehicle identity across frames
- Handles occlusions and temporary disappearances
- Centroid distance fallback for improved matching

### Line-Crossing Detection
- Configurable counting line position (default: 60% from top)
- Bidirectional crossing detection
- Prevents duplicate counts
- Automatic reset on video rewind/seek

### User Interface
- Drag-and-drop video upload
- Real-time video playback with detections
- Interactive seek bar with rewind detection
- Live statistics dashboard
- Color-coded bounding boxes by vehicle class
- Responsive design

---

## Technology Stack

| Component | Technology |
|-----------|-----------|
| **Object Detection** | YOLOv5s (ONNX format) |
| **Inference Engine** | ONNX Runtime Web |
| **Computer Vision** | OpenCV.js 4.x |
| **Frontend** | Vanilla HTML/CSS/JavaScript |
| **Styling** | Custom CSS with gradients and animations |

---

## Installation

### Prerequisites

- Modern web browser (Chrome, Firefox, Edge, Safari)
- Git LFS installed (for cloning the model file)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/ranjeetreddy14/vehicle-counter.git
   cd vehicle-counter
   ```

2. **Install Git LFS** (if not already installed)
   ```bash
   git lfs install
   git lfs pull
   ```

3. **Verify model file**
   ```bash
   # Check that yolov5s.onnx is ~28MB
   ls -lh models/yolov5s.onnx
   ```

4. **Run locally**
   
   **Important**: You must use a local HTTP server (not `file://` protocol) to avoid CORS errors:
   
   ```bash
   # Option 1: Python HTTP server (recommended)
   python -m http.server 8000
   # Then visit http://localhost:8000
   
   # Option 2: Node.js http-server
   npx http-server -p 8000
   
   # Option 3: PHP built-in server
   php -S localhost:8000
   ```
   
   ⚠️ **Do not** open `index.html` directly in your browser - it will fail to load the model due to CORS restrictions.

---

## Usage

1. **Open the application** in your browser
2. **Upload a video** by clicking "Browse video" or dragging a file
3. **Wait for the model** to load (shown in header badge)
4. **Click "Start"** to begin processing
5. **Watch the magic** as vehicles are detected, tracked, and counted!

### Controls

- **Start**: Begin/resume video processing
- **Pause**: Pause video processing
- **Reset Counts**: Clear all counters (also auto-resets on rewind)
- **Seek Bar**: Navigate through the video timeline

### Tips

- Use traffic videos with clear vehicle visibility
- Videos with stable camera angles work best
- The counting line is positioned at 60% from the top (adjustable in code)
- Counts increment when vehicles cross the line in either direction

---

## System Design

```mermaid
flowchart TD
    A[Video Upload] --> B[Frame Extraction]
    B --> C[Preprocessing<br/>OpenCV.js]
    C --> D[YOLOv5 Inference<br/>ONNX Runtime]
    D --> E[Post-processing<br/>NMS + Filtering]
    E --> F[Object Tracking<br/>IoU-based]
    F --> G[Vehicle Classification<br/>Light/Medium/Heavy]
    G --> H[Line-Crossing Detection]
    H --> I[Canvas Rendering]
    I --> J[Update Counters]
    J --> K{Continue?}
    K -->|Yes| B
    K -->|No| L[End]
    
    style D fill:#7b5cff,color:#fff
    style F fill:#ff7edb,color:#fff
    style G fill:#56c4ff,color:#fff
```

*The system processes video frames in a continuous loop: extracting frames, running YOLOv5 detection, tracking vehicles across frames, classifying them by size, detecting line crossings, and rendering results in real-time.*

---

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for detailed technical documentation including:
- System architecture diagram
- YOLOv5 preprocessing pipeline
- Tracking algorithm details
- Classification logic
- Performance optimization strategies

---

## Configuration

Key parameters can be adjusted in `index.html`:

```javascript
const state = {
  inputSize: 640,      // Model input size (640x640)
  conf: 0.35,          // Confidence threshold (0-1)
  iou: 0.45,           // NMS IoU threshold (0-1)
  lineY: 0.60,         // Counting line position (0-1, from top)
};
```

---

## Browser Compatibility

| Browser | Status | Notes |
|---------|--------|-------|
| Chrome 90+ | ✅ Fully Supported | Best performance |
| Edge 90+ | ✅ Fully Supported | Best performance |
| Firefox 88+ | ✅ Supported | Good performance |
| Safari 14+ | ⚠️ Supported | Slower WebAssembly |

---

## Performance

- **Model**: YOLOv5s (~28MB, 7.2M parameters)
- **Inference Time**: ~50-150ms per frame (varies by browser/hardware)
- **Recommended**: Desktop/laptop with modern CPU
- **GPU Acceleration**: Not currently supported (WebGPU coming soon)

---

## Project Structure

```
vehicle-counter/
├── index.html              # Main application (HTML + CSS + JS)
├── models/
│   └── yolov5s.onnx       # YOLOv5s model 
├── docs/
│   └── screenshots/       # Demo images/videos
├── README.md              # This file
├── ARCHITECTURE.md        # Technical documentation
├── LICENSE                # MIT License
├── .gitignore            # Git ignore rules
└── .gitattributes        # Git LFS configuration
```

---

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## Credits

**Author**: [Ranjeet Reddy Manchana](https://github.com/ranjeetreddy14)

**Technologies**:
- [YOLOv5](https://github.com/ultralytics/yolov5) by Ultralytics
- [ONNX Runtime](https://onnxruntime.ai/) by Microsoft
- [OpenCV.js](https://docs.opencv.org/4.x/d5/d10/tutorial_js_root.html) by OpenCV Team

---

## Acknowledgments

Special thanks to the open-source community for providing the foundational technologies that made this project possible.

---

<div align="center">

**Made with ❤️ by Ranjeet Reddy Manchana**

[⭐ Star this repo](https://github.com/ranjeetreddy14/vehicle-counter) if you find it useful!

</div>
