# Subsystem: RealSense Camera

## Update — 13 May 2026

Added from today's `948d5b0` update:

- Fruit detection is now masked to the locked 4-corner grid, so faces, hands, walls, and anything outside the cutting board are ignored before contour detection.
- Red HSV thresholds were tightened to high saturation (`S >= 170`) to reject skin-coloured false positives. Small or wispy blobs are filtered with `MIN_AREA_PX = 400` and `MIN_SOLIDITY = 0.70`.
- Detected fruit now stores fractional grid coordinates (`grid_xy`), frame centroid, covered cells, contour area, and shape angle. The cut target can therefore use the fruit centroid, not just the origin cell.
- The GUI publishes JPEG camera frames at quality `60` every second frame to `safety_node` from **all camera sources** as soon as the camera starts — the safety node no longer waits for the grid to be defined before receiving frames. The locked zone is published immediately on grid lock and refreshed every 15 frames.
- Hand detection now trips only when the palm centre is inside the grid or enough palm/hand landmarks are inside the zone, reducing fingertip-only false triggers.

---

## Purpose

The camera subsystem captures a live video feed from an Intel RealSense D435i (or a standard webcam), overlays a perspective-corrected 14 x 4 grid on the image, detects red fruit within the grid, and maps detected fruit positions to robot grid cell names for autonomous cutting.

---

## Key Files

| File | Role |
|------|------|
| `fruitninja/real_gui_points.py` | Contains `CameraWorker` — frame capture, grid overlay, colour detection |
| `OpenCV/colour_detection.py` | Standalone OpenCV HSV colour detection utility and grid overlay |

---

## Inputs and Outputs

| I/O | Description |
|-----|-------------|
| **Input** | Live video frames from RealSense D435i, webcam, fisheye camera, or Osmo DJI Pocket 3 |
| **Output** | Annotated camera image displayed in the GUI |
| **Output** | List of detected grid cells (`origin_cell` and `covered_cells`) passed to the cut queue |

---

## Camera Sources

The GUI supports four camera sources selectable from a dropdown:

| Source | Notes |
|--------|-------|
| Webcam | Default USB webcam (index 0) |
| RealSense D435i | Intel depth camera via `pyrealsense2` SDK |
| Fisheye | Wide-angle USB camera |
| Osmo DJI Pocket 3 | Action camera over USB |

---

## Grid Definition Workflow

1. Press **Start Camera** in the GUI and select the desired source.
2. Press **Define Grid** and click four corner points on the live image in the following order:
   - Top-Left (TL)
   - Top-Right (TR)
   - Bottom-Right (BR)
   - Bottom-Left (BL)

   > The system auto-sorts the corners, so exact click order is not critical.

3. A **14 x 4 bilinear perspective grid** is drawn on the live feed, warping the grid to match the camera angle.
4. Cell boundaries are computed by bilinear interpolation across the four defined corners.

---

## Colour Detection

Fruit detection uses **OpenCV HSV masking** to isolate red objects.

### HSV Thresholds

Because red wraps around the HSV hue wheel, two ranges are combined:

| Channel | Range 1 | Range 2 |
|---------|---------|---------|
| Hue (H) | 0 – 8 | 172 – 180 |
| Saturation (S) | 170 – 255 | 170 – 255 |
| Value (V) | 90 – 255 | 90 – 255 |

The high saturation floor (≥ 170) is intentional — it rejects skin, wood, and walls, which cluster around S 30–130 in HSV. Only deeply saturated reds (ripe fruit) pass the gate.

```python
mask1 = cv2.inRange(hsv, (0,   170, 90), (8,   255, 255))
mask2 = cv2.inRange(hsv, (172, 170, 90), (180, 255, 255))
mask  = cv2.bitwise_or(mask1, mask2)
```

### Detection Logic

For each contour found in the mask:
1. Compute the **centroid** of the contour.
2. Check whether the centroid falls inside any grid cell polygon.
3. If yes, record the cell as the **origin cell**.
4. Compute the bounding box of the contour and find all grid cells it overlaps to determine **covered cells**.
5. Pass the full set of covered cells to the cut queue when **Cut Detected Fruit** is pressed.

---

## Running the Camera Subsystem Independently

The standalone colour detection utility can be run without the robot or ROS:

```bash
cd ~/ros2_ws/src/FruitNinja
python3 OpenCV/colour_detection.py
```

Controls (in the OpenCV window):

| Key | Action |
|-----|--------|
| `S` | Save current frame to disk |
| `Q` | Quit |

To test RealSense connectivity outside of ROS:

```bash
python3 - <<'EOF'
import pyrealsense2 as rs
pipeline = rs.pipeline()
config = rs.config()
config.enable_stream(rs.stream.color, 640, 480, rs.format.bgr8, 30)
pipeline.start(config)
print("RealSense pipeline started successfully")
pipeline.stop()
EOF
```

---

## Configurable Settings

| Parameter | Default | Description |
|-----------|---------|-------------|
| HSV lower red (range 1) | `(0, 170, 90)` | Lower bound for first red hue range |
| HSV upper red (range 1) | `(8, 255, 255)` | Upper bound for first red hue range |
| HSV lower red (range 2) | `(172, 170, 90)` | Lower bound for second red hue range |
| HSV upper red (range 2) | `(180, 255, 255)` | Upper bound for second red hue range |
| Grid columns | 14 | Number of columns (A-N) |
| Grid rows | 4 | Number of rows (1-4) |
| Camera index (webcam) | 0 | OpenCV device index |
| Frame rate | 30 FPS | RealSense pipeline frame rate |

---

## Known Limitations and Assumptions

- Detection is **colour-based only** (HSV masking). Non-red fruit (e.g. green apples, bananas) will not be detected by default. Adjusting the HSV thresholds is required for other fruit colours.
- The grid overlay is a **planar perspective warp**. It assumes the cutting board is flat and the camera does not move after grid definition. If the camera is bumped, the grid must be redefined.
- The `pyrealsense2` library is **optional**. If it is not installed, the RealSense source option is hidden and falls back to webcam.
- Fruit smaller than the minimum contour area threshold will be ignored. Very small pieces of fruit may not be detected.
- Lighting conditions significantly affect HSV detection accuracy. The system was calibrated under lab fluorescent lighting. Direct sunlight or coloured ambient light may require threshold adjustment.
