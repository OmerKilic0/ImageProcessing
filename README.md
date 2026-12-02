# Image Processing

A short Python and OpenCV script that opens your webcam and shows the live video in a window.

## Requirements

- Python 3
- A webcam
- OpenCV and NumPy:

```bash
pip install opencv-python numpy
```

## Running

```bash
python camera.py
```

A window named **Frame** shows the camera feed. Press **Esc** to close it.

## Notes

The script also creates an `output.mp4` video writer, but no frames are written to it yet, so the file stays empty. Saving the video is a possible next step.
