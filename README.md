# DRIVEGUARD AI 🚗

### Real-Time Driver Drowsiness Detection Using Computer Vision

DRIVEGUARD AI is a real-time driver drowsiness monitoring prototype developed using Python and computer vision. It analyses facial behaviour through a webcam to identify potential signs of driver fatigue and prolonged eye closure.

The system uses MediaPipe facial landmarks, Eye Aspect Ratio (EAR), Mouth Aspect Ratio (MAR), blink-frequency analysis and head-pose estimation to monitor driver behaviour.

It provides visual warnings and repeating audio alerts through both a desktop application and a Streamlit web dashboard.

The project also includes an experimental machine learning image-classification module, automated unit tests and performance benchmarking.

---

## Project Highlights

- Real-time facial landmark detection using MediaPipe.
- EAR-based eye-closure monitoring.
- Duration-based drowsiness detection.
- MAR-based yawn detection and counting.
- Blink-frequency analysis using a rolling 60-second window.
- Head-pose estimation: pitch, yaw and roll.
- Visual warnings during possible drowsiness.
- Repeating desktop audio alerts.
- Browser-based audio alerts using the Web Audio API.
- Automatic audio alert stopping when the detection status returns to a non-drowsy state.
- Face-tracking recovery.
- Streamlit dashboard with live webcam monitoring.
- Real-time monitoring metrics and performance information.
- Experimental HOG-based image classification using Random Forest and Linear SVM.
- Automated unit testing and performance benchmarking.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| OpenCV | Image processing and webcam operations |
| MediaPipe | Facial landmark detection |
| NumPy | Numerical operations |
| SciPy | Distance calculations |
| SoundDevice | Desktop audio alerts |
| Streamlit | Interactive monitoring dashboard |
| Streamlit-WebRTC | Browser webcam streaming |
| Web Audio API | Browser-based audio alerts |
| PyAV | Video frame processing |
| Scikit-learn | Machine learning experiments |
| scikit-image | HOG feature extraction |
| Matplotlib | Data visualization |
| unittest | Automated testing |

## Project Architecture

```text
Drowsiness-Detection/
│
├── assets/
│   └── models/
│       └── face_landmarker.task
│
├── backups/
│
├── dashboard/
│   ├── app.py
│   └── audio_component/
│       └── index.html
│
├── data/
│   └── ml/                  # Local generated data; excluded from Git
│
├── models/
│   └── ml/                  # Local trained models; excluded from Git
│
├── outputs/
│   ├── evaluation/
│   │   ├── manual_test_report.md
│   │   ├── automated_test_report.md
│   │   ├── performance_results.json
│   │   └── performance_results_detailed.json
│   │
│   └── ml/
│       ├── image_model_results.json
│       └── model_comparison_report.md
│
├── src/
│   ├── main.py
│   ├── camera.py
│   ├── face_detection.py
│   ├── eye_tracking.py
│   ├── ear_calculation.py
│   ├── drowsiness_detection.py
│   ├── yawn_detection.py
│   ├── head_pose.py
│   ├── alert_system.py
│   │
│   └── ml/
│       ├── feature_extraction.py
│       ├── prepare_image_dataset.py
│       ├── train_image_model.py
│       └── compare_models.py
│
├── tests/
│   ├── test_alert_system.py
│   ├── test_drowsiness_detection.py
│   ├── test_ear_calculation.py
│   ├── test_feature_extraction.py
│   ├── test_head_pose.py
│   └── test_yawn_detection.py
│
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/balagan1305/Driveguard-AI.git
cd Driveguard-AI
```

### 2. Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

Ensure the MediaPipe Face Landmarker model is available at:

```text
assets/models/face_landmarker.task
```

### 4. Run the Desktop Application

```bash
python -m src.main
```

Allow webcam access when prompted. Press `Q` to exit the application.

### 5. Run the Streamlit Dashboard

```bash
python -m streamlit run dashboard/app.py
```

Open the local URL displayed by Streamlit.

Allow browser camera access and select **START** to begin webcam monitoring.

To activate browser audio alerts, click **Enable Audio Alerts** once in the dashboard.

## Audio Alert System

DRIVEGUARD AI supports audio alerts in both desktop and browser-based monitoring modes.

### Desktop Audio Alerts

The desktop application uses SoundDevice to generate repeating audio warnings when configured drowsiness conditions are detected.

### Browser Audio Alerts

The Streamlit dashboard uses a custom browser component and the Web Audio API to generate audio warnings during live webcam monitoring.

**How browser audio alerts work:**

1. Start webcam monitoring in the dashboard.
2. Click **Enable Audio Alerts** to grant permission for browser audio playback.
3. The system monitors the live detection status.
4. Repeating beep alerts activate when the status becomes `DROWSINESS DETECTED` or `EYES CLOSED`.
5. Audio automatically stops when the status returns to `ALERT` or another non-drowsy state.

Browser audio requires an initial user interaction because browsers restrict automatic audio playback.

## How It Works

### 1. Facial Landmark Detection

MediaPipe Face Landmarker detects facial landmarks from webcam frames.

These landmarks are used to analyse eye movements, mouth movements and facial orientation.

### 2. Eye Aspect Ratio (EAR)

EAR measures the relationship between vertical and horizontal eye distances.

\[
EAR = \frac{d_1+d_2}{2d_h}
\]

Where:

- \(d_1\) and \(d_2\) represent vertical eye distances.
- \(d_h\) represents horizontal eye distance.

A decrease in EAR indicates possible eye closure. The system monitors the duration of eye closure to distinguish prolonged closure from ordinary blinking.

### 3. Drowsiness Detection

The system monitors the average EAR against a configured threshold.

When the EAR remains below the threshold for the specified duration, the system identifies possible drowsiness.

The desktop application and dashboard provide visual warnings and audio alerts when their configured detection conditions are met.

### 4. Blink-Frequency Analysis

The system maintains a rolling 60-second blink history and calculates blink frequency per minute.

This provides an additional behavioural monitoring signal.

### 5. Mouth Aspect Ratio (MAR)

MAR measures mouth opening using facial landmark distances.

Sustained mouth opening beyond the configured threshold is classified as a possible yawn.

The system detects and counts yawns during monitoring.

### 6. Head-Pose Estimation

OpenCV pose estimation is used with facial landmarks to estimate head orientation.

The system calculates:

- Pitch
- Yaw
- Roll

These measurements provide additional information about head orientation. They are approximate estimates and require further real-world validation.

### 7. Machine Learning Experiment

An experimental image-classification pipeline was developed using the Driver Drowsiness Dataset (DDD).

The pipeline includes:

- Image resizing to 64 × 64 pixels.
- Histogram of Oriented Gradients (HOG) feature extraction.
- Random Forest classification.
- Linear Support Vector Machine classification.
- Grouped train/test splitting based on filename prefixes.

#### Experimental Model Results

| Metric | Random Forest | Linear SVM |
|---|---:|---:|
| Accuracy | 57.15% | 45.98% |
| Balanced Accuracy | 59.09% | 47.85% |
| ROC-AUC | 64.87% | 47.27% |

Random Forest performed better than Linear SVM in this experiment.

However, its Non-Drowsy recall was only 32.63%, indicating that the classifier has significant limitations.

**Important:** This image classifier is experimental and is not integrated into the live detection pipeline.

Still images do not directly provide temporal information such as blink frequency, eye-closure duration or yawn duration.

Filename groups are not verified driver identities, so this evaluation does not establish driver-independent generalisation.

The nine-feature extraction module provides a separate foundation for future work combining behavioural signals.

Detailed results are available in:

`outputs/ml/model_comparison_report.md`

## Detection Configuration

| Parameter | Value |
|---|---:|
| EAR Threshold | 0.23 |
| Eye Closure Duration | 1.5 seconds |
| MAR Threshold | 0.75 |
| Yawn Duration | 1.5 seconds |
| Audio Frequency | 800 Hz |
| Audio Duration | 0.2 seconds |
| Audio Volume | 0.2 |

These are initial prototype settings and may require calibration for different users, cameras and environments.

## Testing and Evaluation

### Automated Unit Testing

The project includes **33 automated unit tests** covering the main system components.

Test coverage includes:

- EAR calculation.
- Drowsiness detection and blink history.
- Yawn detection and counting.
- Alert system behaviour.
- Head-pose estimation.
- Machine learning feature extraction.

Run the tests using:

```bash
python -m unittest discover -s tests -v
```

**Latest recorded result: 33 tests passed.**

Test reports:

- `outputs/evaluation/automated_test_report.md`
- `outputs/evaluation/manual_test_report.md`

### Performance Benchmark

A 60-second benchmark was conducted on the development setup.

| Performance Metric | Result |
|---|---:|
| Test Duration | 60.01 seconds |
| Total Frames | 1,800 |
| Face Detection Rate | 96.83% |
| Average FPS | 29.99 |
| Average Detection Pipeline Latency | 11.32 ms |
| Average Total Frame Cycle Latency | 33.34 ms |
| P95 Total Frame Cycle Latency | 34.81 ms |

These results describe one benchmark run.

Face detection rate is not equivalent to drowsiness classification accuracy and does not establish real-world safety or reliability.

Detailed benchmark results are available in:

`outputs/evaluation/`

## Limitations

- Performance depends on webcam quality and lighting conditions.
- Glasses, facial occlusion and head movement may affect landmark detection.
- Speech can sometimes resemble sustained mouth opening.
- Detection thresholds may require individual calibration.
- Head-pose estimates require further real-world validation.
- The experimental image classifier has limited evaluation performance.
- Dataset filename groups are not confirmed driver identities.
- Extensive participant-based and real-world testing remains pending.
- Browser audio alerts require manual activation by the user.
- WebRTC webcam monitoring may depend on browser permissions and network connectivity.
- The prototype does not control vehicle steering, braking or other vehicle functions.

## Future Enhancements

- Testing across different participants and lighting conditions.
- Quantitative evaluation of drowsiness detection.
- Improved head-pose and behavioural analysis.
- Better machine learning approaches using suitable temporal data.
- Improved monitoring interface and reporting.
- Further optimisation of real-time video processing.
- Expanded testing across different webcam and browser environments.

## Safety Disclaimer

DRIVEGUARD AI is an educational computer vision research prototype.

It is not a certified automotive driver-monitoring system, medical device or vehicle-control system.

It cannot guarantee driver wakefulness or prevent accidents. It must never replace safe driving practices or certified vehicle safety systems.

## 🚀 Live Demo
**Streamlit Community Cloud account** [https://share.streamlit.io/?utm_source=chatgpt.com]
**Streamlit Dashboard:** To Open DRIVEGUARD AI [https://driveguard-ai-sri.streamlit.app/]

Launch the interactive dashboard to explore live webcam monitoring, facial behaviour analysis, real-time detection metrics and browser-based audio alerts.

## Author

**SRI DEVI BALAGAN**

- **GitHub:** https://github.com/balagan1305
- **LinkedIn:** https://linkedin.com/in/sri-devi-balagan-m-0662a22b4/