# Facial Expression Demo

Explore how a facial expression classifier and a few hand-picked weights turn a sequence of images into a plotted score.

> **Interpretation matters.** The original interface calls this value a “threat level.” The model classifies visible expressions. The score has no demonstrated ability to establish someone’s intent, emotional state or dangerousness. Keep the experiment to consenting subjects and avoid decisions about people.

## Run the desktop demo

With Git and Python 3 installed, run the following from a terminal.

```sh
git clone https://github.com/danyalwg/Facial-Expression-Demo.git
cd Facial-Expression-Demo
python -m pip install opencv-python PyQt5 matplotlib rmn
python gui.py
```

Choose **Load File** and start with a still image. Try a short video to see the score change over time. **Open Webcam** starts a camera feed and **Stop Feed** ends it. **Export Report** saves the current summary as `threat_report.txt` in the chosen folder. Use a new folder to preserve an earlier report.

## How the score works

[gui.py](gui.py) uses OpenCV for frames, RMN for expression predictions, PyQt5 for controls and Matplotlib for the trace. The function `compute_threat_level_sentiment` combines weighted class contributions, face count and interaction terms. It applies a sigmoid to the scaled and shifted total, then blends the result with the previous value.

| Setting | Default | Effect |
| --- | --- | --- |
| `scaling` | 1.0 | Multiplies the weighted total |
| `bias` | 1.0 | Subtracted before the sigmoid |
| `smoothing` | 0.9 | Gives the previous score 90% weight when available |

The category boundaries are 0.40, 0.60 and 0.80. These are design choices. A change in framing, lighting or the number of faces can move the trace across a boundary.

## Check the result

Try the same clip with different lighting or framing and compare the exported summaries. If the camera fails, close other camera applications and check permissions. For startup errors run `python -c "import cv2, PyQt5, matplotlib, rmn"` in the same terminal to identify missing imports. Check model availability if RMN fails during initialization.

## License

The original project declares the MIT License.
