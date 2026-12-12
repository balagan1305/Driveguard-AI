# DRIVEGUARD AI 🚗

### Real-Time Driver Drowsiness Detection Using Computer Vision

DRIVEGUARD AI is an educational computer vision prototype that monitors facial behaviour through a webcam to identify possible signs of driver drowsiness.

The system uses MediaPipe facial landmarks, Eye Aspect Ratio (EAR), Mouth Aspect Ratio (MAR), blink-frequency analysis and head-pose estimation. It provides visual warnings and desktop audio alerts when configured detection conditions are met.

The project also includes a Streamlit monitoring dashboard and an experimental machine learning image-classification module.

## Project Highlights

- Real-time facial landmark detection using MediaPipe.
- EAR-based eye-closure monitoring.
- Duration-based drowsiness detection.
- MAR-based yawn detection and counting.
- Blink-frequency analysis using a rolling 60-second window.
- Head-pose estimation: pitch, yaw and roll.
- Visual warnings and repeating desktop audio alerts.
- Automatic alert stopping when eyes reopen.
- Face-tracking recovery.
- Streamlit dashboard with live monitoring metrics.
- Experimental HOG-based image classification using Random Forest and Linear SVM.
- Automated unit tests and performance benchmarking.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| OpenCV | Image and webcam processing |
| MediaPipe | Facial landmark detection |
| NumPy | Numerical operations |
| SciPy | Distance calculations |
| SoundDevice | Desktop audio alerts |
| Streamlit | Monitoring dashboard |
| Streamlit-WebRTC | Experimental browser video processing |
| Scikit-learn | Machine learning experiments |
| scikit-image | HOG feature extraction |
| Matplotlib | Data visualization |
| unittest | Automated testing |

## Project Architecture

```text
Drowsiness-Detection/
├── assets/
│   └── models/
│       └── face_landmarker.task
├── backups/
├── dashboard/
│   └── app.py
├── data/
│   └── ml/                  # Local generated data; excluded from Git
├── models/
│   └── ml/                  # Local trained model; excluded from Git
├── outputs/
│   ├── evaluation/
│   │   ├── manual_test_report.md
│   │   ├── automated_test_report.md
│   │   ├── performance_results.json
│   │   └── performance_results_detailed.json
│   └── ml/
│       ├── image_model_results.json
│       └── model_comparison_report.md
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
│   └── ml/
│       ├── feature_extraction.py
│       ├── prepare_image_dataset.py
│       ├── train_image_model.py
│       └── compare_models.py
├── tests/
│   ├── test_alert_system.py
│   ├── test_drowsiness_detection.py
│   ├── test_ear_calculation.py
│   ├── test_feature_extraction.py
│   ├── test_head_pose.py
│   └── test_yawn_detection.py
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/balagan1305/Driveguard-AI.git
cd Driveguard-AI
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

Ensure the MediaPipe Face Landmarker model is available at:

```text
assets/models/face_landmarker.task
```

### 4. Run the desktop application

```bash
python -m src.main
```

Allow webcam access when prompted. Press `Q` to exit.

### 5. Run the Streamlit dashboard

```bash
python -m streamlit run dashboard/app.py
```

Open the local URL displayed by Streamlit. Browser-based webcam monitoring uses WebRTC and remains experimental pending final verification.

## How It Works

### 1. Facial Landmark Detection

MediaPipe Face Landmarker detects facial landmarks from webcam frames. The system uses these landmarks to analyse eye and mouth movements.

### 2. Eye Aspect Ratio (EAR)

EAR measures the relationship between vertical and horizontal eye distances.

\[
EAR = \frac{d_1+d_2}{2d_h}
\]

A decrease in EAR indicates possible eye closure. The system monitors closure duration to distinguish prolonged closure from ordinary blinking.

### 3. Drowsiness Detection

When the average EAR remains below the configured threshold for the specified duration, the system identifies possible drowsiness.

The desktop application activates a visual warning and repeating audio alert. The alert stops when the eyes reopen.

### 4. Blink-Frequency Analysis

The system maintains a rolling 60-second blink history and calculates blink frequency per minute. This provides an additional behavioural monitoring signal.

### 5. Mouth Aspect Ratio (MAR)

MAR measures mouth opening using facial landmark distances. Sustained mouth opening beyond the configured threshold is classified as a possible yawn. Detected yawns are counted.

### 6. Head-Pose Estimation

OpenCV pose estimation is used with facial landmarks to estimate:

- Pitch
- Yaw
- Roll

These angles provide additional information about head orientation. They are approximate estimates and require further real-world validation.

### 7. Machine Learning Experiment

An experimental image-classification pipeline was developed using the Driver Drowsiness Dataset (DDD).

The pipeline:
- Resizes images to 64 × 64 pixels.
- Extracts Histogram of Oriented Gradients (HOG) features.
- Compares Random Forest and Linear SVM classifiers.
- Uses grouped train/test splitting based on filename prefixes.

#### Experimental results

| Metric | Random Forest | Linear SVM |
|---|---:|---:|
| Accuracy | 57.15% | 45.98% |
| Balanced accuracy | 59.09% | 47.85% |
| ROC-AUC | 64.87% | 47.27% |

Random Forest performed better than Linear SVM in this experiment. However, its Non-Drowsy recall was only 32.63%, indicating a high false-positive rate.

**Important:** This image classifier is an experimental component and is not integrated into the live detection pipeline. Still images do not directly provide temporal information such as blink frequency, eye-closure duration or yawn duration. Filename groups are not verified driver identities, so the evaluation does not establish driver-independent generalization.

The nine-feature extraction module is a separate foundation for future work combining behavioural signals.

Detailed results: `outputs/ml/model_comparison_report.md`.

## Detection Configuration

| Parameter | Value |
|---|---:|
| EAR threshold | 0.23 |
| Eye closure duration | 1.5 seconds |
| MAR threshold | 0.75 |
| Yawn duration | 1.5 seconds |
| Audio frequency | 800 Hz |
| Audio duration | 0.2 seconds |
| Audio volume | 0.2 |

These are initial prototype settings and may require calibration for different users and environments.

## Testing and Evaluation

### Automated Testing

The project currently includes **33 automated unit tests** covering:

- EAR calculation.
- Drowsiness detection and blink history.
- Yawn detection and counting.
- Alert system behaviour.
- Head-pose estimation.
- ML feature extraction.

Run the tests:

```bash
python -m unittest discover -s tests -v
```

Latest recorded result: **33 tests passed**.

See `outputs/evaluation/automated_test_report.md` for the recorded test report and `outputs/evaluation/manual_test_report.md` for manual functional testing notes.

### Performance Benchmark

A 60-second benchmark was conducted on the development setup.

| Metric | Result |
|---|---:|
| Test duration | 60.01 seconds |
| Total frames | 1,800 |
| Face detection rate | 96.83% |
| Average FPS | 29.99 |
| Average detection pipeline latency | 11.32 ms |
| Average total frame cycle latency | 33.34 ms |
| P95 total frame cycle latency | 34.81 ms |

These results describe one benchmark run. Face detection rate is not equivalent to drowsiness classification accuracy and does not establish real-world safety or reliability.

Detailed results are available in `outputs/evaluation/`.

## Limitations

- Performance depends on webcam quality and lighting conditions.
- Glasses, facial occlusion and head movement may affect landmark detection.
- Speech can sometimes resemble sustained mouth opening.
- Detection thresholds may require individual calibration.
- Head-pose estimates require further real-world validation.
- The experimental image classifier has limited evaluation performance.
- Dataset filename groups are not confirmed driver identities.
- Extensive participant-based and real-world testing remains pending.
- Browser-based webcam integration is still undergoing verification.
- The prototype does not control vehicle steering, braking or other functions.

## Future Enhancements

- Final browser webcam verification.
- Testing across different participants and lighting conditions.
- Quantitative evaluation of drowsiness detection.
- Improved head-pose and behavioural analysis.
- Better machine learning approaches using suitable temporal data.
- Improved monitoring interface and reporting.

## Safety Disclaimer

DRIVEGUARD AI is an educational computer vision research prototype. It is not a certified automotive driver-monitoring system, medical device or vehicle-control system.

It cannot guarantee driver wakefulness or prevent accidents. It must never replace safe driving practices or certified vehicle safety systems.

## Author

**SRI DEVI BALAGAN**

- GitHub: https://github.com/balagan1305
- LinkedIn: https://linkedin.com/in/sri-devi-balagan-m-0662a22b4/
