# EagleEye - Technical Architecture

This document provides a detailed technical overview of the EagleEye vehicle detection and classification system.

---

## System Overview

EagleEye is a client-side web application that performs real-time vehicle detection, tracking, and classification on uploaded video files. The system runs entirely in the browser using WebAssembly-based inference and computer vision libraries.

```mermaid
graph TB
    A[Video Upload] --> B[Video Element]
    B --> C[Frame Extraction]
    C --> D[Preprocessing]
    D --> E[YOLOv5 Inference]
    E --> F[Post-processing]
    F --> G[Object Tracking]
    G --> H[Classification]
    H --> I[Line-Crossing Detection]
    I --> J[Visualization]
    J --> K[Canvas Rendering]
```

---

## Core Components

### 1. Video Processing Pipeline

**Frame Extraction**
- Frames extracted from HTML5 `<video>` element
- Canvas API used to capture frame data as ImageData
- Processing triggered by `requestAnimationFrame` loop

**Frame Rate**
- Adaptive: processes as fast as inference allows
- Typically 10-20 FPS depending on hardware

### 2. YOLOv5 Integration

**Model Specifications**
- **Architecture**: YOLOv5s (small variant)
- **Format**: ONNX (Open Neural Network Exchange)
- **Input**: `[1, 3, 640, 640]` (batch, channels, height, width)
- **Output**: `[1, 25200, 85]` (batch, detections, attributes)
- **Parameters**: 7.2M
- **Size**: ~28MB

**Preprocessing Pipeline**

```javascript
// 1. Color Conversion: RGBA → RGB
cv.cvtColor(mat, rgb, cv.COLOR_RGBA2RGB)

// 2. Letterbox Resize (maintain aspect ratio)
ratio = min(640 / width, 640 / height)
new_width = width * ratio
new_height = height * ratio

// 3. Padding (center image on 640x640 canvas with gray borders)
padded_image = create_canvas(640, 640, fill=114)
paste(resized_image, x=pad_x, y=pad_y)

// 4. Normalization: [0, 255] → [0, 1]
normalized = pixel_value / 255.0

// 5. Channel Reordering: HWC → CHW
tensor = transpose(normalized, [2, 0, 1])
```

**Inference**
- Runtime: ONNX Runtime Web (WebAssembly backend)
- Execution: Single-threaded CPU inference
- Optimization: Graph optimization enabled

**Post-processing**

1. **Decoding** (`decodeYolo`)
   - Parse output tensor `[1, 25200, 85]`
   - Extract: `[cx, cy, w, h, objectness, class_scores[80]]`
   - Compute final score: `objectness × max(class_scores)`
   - Filter by confidence threshold (default: 0.35)

2. **Vehicle Filtering**
   - Keep only vehicle classes: bicycle, car, motorcycle, bus, truck
   - COCO class indices: `[1, 2, 3, 5, 7]`

3. **Non-Maximum Suppression (NMS)**
   - IoU threshold: 0.45
   - Greedy algorithm: keep highest confidence, suppress overlaps
   - Prevents duplicate detections

4. **Coordinate Projection**
   - Reverse letterbox transformation
   - Map from 640×640 model space to original frame dimensions
   - Account for padding offsets

### 3. Object Tracking

**Algorithm**: Custom IoU-based tracker with centroid fallback

**Tracking Logic**

```javascript
class Tracker {
  tracks: Map<id, {bbox, cls, bucket, ttl, lastCentroid, lastSide}>
  
  update(detections):
    // 1. Match detections to existing tracks
    for detection in detections:
      best_match = find_best_track(detection)
      if best_match:
        update_track(best_match, detection)
      else:
        create_new_track(detection)
    
    // 2. Age out stale tracks (TTL mechanism)
    for track in tracks:
      if not_updated:
        track.ttl -= 1
      if track.ttl <= 0:
        remove_track(track)
}
```

**Matching Strategy**

1. **Primary**: IoU (Intersection over Union)
   - Threshold: 0.1
   - Measures bounding box overlap

2. **Fallback**: Centroid Distance
   - Threshold: 80 pixels
   - Handles fast-moving vehicles

3. **Tiebreaker**: Prioritize IoU, then distance

**Time-to-Live (TTL)**
- Initial: 10 frames
- Decrements when track not matched
- Allows temporary occlusions
- Removes stale tracks automatically

### 4. Vehicle Classification

**Classification Rules**

```javascript
function bucketFor(className, bbox, frameArea) {
  area = (bbox.width × bbox.height)
  ratio = area / frameArea
  
  switch (className) {
    case 'bus':
      return 'heavy'
    
    case 'truck':
      return ratio > 0.04 ? 'heavy' : 'medium'
    
    case 'car':
      return ratio > 0.025 ? 'medium' : 'light'
    
    case 'motorcycle':
    case 'bicycle':
      return 'light'
  }
}
```

**Classification Factors**
- **Vehicle Type**: Intrinsic class (bus always heavy)
- **Relative Size**: Bounding box area as % of frame
- **Adaptive**: Same vehicle type can be different classes based on distance

### 5. Line-Crossing Detection

**Counting Line**
- Position: 60% from top of frame (configurable)
- Visualization: Dashed white line

**Crossing Logic**

```javascript
for track in tracks:
  centroid_y = (bbox.top + bbox.bottom) / 2
  is_above = centroid_y < line_y
  
  if track.lastSide == null:
    track.lastSide = is_above
  
  if track.lastSide != is_above:  // Crossed!
    if not crossed_set.has(track.id):
      increment_counter(track.bucket)
      crossed_set.add(track.id)
    track.lastSide = is_above
```

**Features**
- **Bidirectional**: Counts both directions
- **Duplicate Prevention**: Each track counted once
- **Rewind Detection**: Auto-reset on video seek backward

### 6. Visualization

**Rendering Pipeline**

1. Draw video frame to canvas
2. Draw counting line (dashed)
3. For each tracked vehicle:
   - Draw bounding box (color by class)
   - Draw label with class, confidence, bucket

**Color Scheme**
- **Light**: `#56c4ff` (cyan)
- **Medium**: `#ffd166` (yellow)
- **Heavy**: `#ff6b6b` (red)

---

## Performance Optimization

### Strategies

1. **Model Selection**
   - YOLOv5s: Balanced speed/accuracy
   - Smaller than YOLOv5m/l/x

2. **Input Resolution**
   - 640×640: Standard YOLOv5 size
   - Lower resolution = faster inference

3. **Confidence Filtering**
   - Early rejection of low-confidence detections
   - Reduces NMS computation

4. **Efficient Tracking**
   - O(n×m) matching (n=detections, m=tracks)
   - Typically n,m < 50

5. **Canvas Optimization**
   - Direct pixel manipulation
   - Minimal DOM updates

### Bottlenecks

- **Inference**: 50-150ms per frame (CPU-bound)
- **Preprocessing**: ~5-10ms (OpenCV.js)
- **Post-processing**: ~2-5ms
- **Rendering**: ~2-5ms

**Total**: ~60-170ms per frame → 6-16 FPS

---

## Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Video
    participant Canvas
    participant OpenCV
    participant ONNX
    participant Tracker
    participant UI

    User->>Video: Upload & Play
    loop Every Frame
        Video->>Canvas: Extract Frame
        Canvas->>OpenCV: Get ImageData
        OpenCV->>OpenCV: Preprocess (640×640)
        OpenCV->>ONNX: Inference
        ONNX->>ONNX: Decode & NMS
        ONNX->>Tracker: Detections
        Tracker->>Tracker: Match & Update
        Tracker->>Tracker: Check Line Crossing
        Tracker->>Canvas: Draw Boxes
        Canvas->>UI: Update Counts
    end
```

---

## Configuration Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `inputSize` | 640 | Model input dimension (640×640) |
| `conf` | 0.35 | Confidence threshold (0-1) |
| `iou` | 0.45 | NMS IoU threshold (0-1) |
| `lineY` | 0.60 | Counting line position (0-1, from top) |
| `ttl` | 10 | Track time-to-live (frames) |

---

## Browser Compatibility

### WebAssembly Requirements
- ONNX Runtime Web requires WebAssembly support
- All modern browsers (2018+) supported

### Performance by Browser

| Browser | WASM Speed | Notes |
|---------|------------|-------|
| Chrome | ⚡⚡⚡ | Best WASM performance |
| Edge | ⚡⚡⚡ | Chromium-based, same as Chrome |
| Firefox | ⚡⚡ | Good, slightly slower |
| Safari | ⚡ | Slower WASM, improving |

---

## Future Enhancements

### Potential Improvements

1. **WebGPU Backend**
   - GPU acceleration for inference
   - 5-10× speedup potential

2. **Multi-Threading**
   - Web Workers for parallel processing
   - Offload preprocessing/post-processing

3. **Advanced Tracking**
   - DeepSORT or ByteTrack
   - Better occlusion handling

4. **Speed Estimation**
   - Calculate vehicle speeds
   - Requires camera calibration

5. **Directional Counting**
   - Separate left/right or up/down counts
   - Traffic flow analysis

6. **Model Quantization**
   - INT8 quantized model
   - Smaller size, faster inference

---

## Dependencies

### External Libraries

- **ONNX Runtime Web** (v1.14+)
  - Source: `https://cdn.jsdelivr.net/npm/onnxruntime-web/dist/ort.min.js`
  - License: MIT

- **OpenCV.js** (v4.x)
  - Source: `https://docs.opencv.org/4.x/opencv.js`
  - License: Apache 2.0

### Model

- **YOLOv5s**
  - Source: Ultralytics YOLOv5
  - License: GPL-3.0 (model), AGPL-3.0 (code)
  - Export: Custom ONNX export with RGB input

---

## Troubleshooting

### Common Issues

**Model fails to load**
- Check CORS policy (use local server, not `file://`)
- Verify `yolov5s.onnx` exists in `models/` directory
- Ensure Git LFS pulled the file correctly

**Slow performance**
- Lower confidence threshold (fewer detections)
- Use smaller video resolution
- Close other browser tabs
- Try Chrome/Edge for best performance

**Inaccurate counts**
- Adjust counting line position (`lineY`)
- Increase confidence threshold (reduce false positives)
- Ensure stable camera angle

---

<div align="center">

**For questions or issues, please open an issue on [GitHub](https://github.com/ranjeetreddy14/vehicle-counter/issues)**

</div>
