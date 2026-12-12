# DRIVEGUARD AI — Manual Testing & Evaluation Report

## 1. Project Overview

DRIVEGUARD AI is a computer-vision-based driver drowsiness monitoring prototype developed using Python, OpenCV and MediaPipe.

The system monitors facial landmarks, estimates eye closure using Eye Aspect Ratio (EAR), identifies sustained mouth opening using Mouth Aspect Ratio (MAR), estimates head orientation and provides audio and visual warnings when prolonged eye closure is detected.

## 2. Test Environment

| Component | Configuration |
|---|---|
| Device | MacBook Air M1 |
| Operating System | macOS |
| Programming Language | Python 3.14.3 |
| Computer Vision | OpenCV 5.1.0 |
| Face Landmark Detection | MediaPipe 1.3.0 |
| Numerical Processing | NumPy 2.5.5 |
| Audio | SoundDevice 0.5.6 |
| Input | Built-in webcam |
| Dashboard | Streamlit + WebRTC |

## 3. Functional Test Results

| Test ID | Test Scenario | Observed Result | Status |
|---|---|---|---|
| TC-01 | Webcam initialization | Camera opened and captured frames successfully | PASS |
| TC-02 | Face detection | 478 facial landmarks detected | PASS |
| TC-03 | Normal blinking | No false drowsiness warning observed | PASS |
| TC-04 | Prolonged eye closure | Warning triggered after sustained closure | PASS |
| TC-05 | Eye reopening | Drowsiness warning cleared after reopening | PASS |
| TC-06 | Audio alert | Audible beep verified | PASS |
| TC-07 | Mouth tracking | Mouth landmarks and MAR calculated | PASS |
| TC-08 | Yawn detection | Sustained mouth opening detected | PASS |
| TC-09 | Yawn counting | Yawn count incremented correctly | PASS |
| TC-10 | Face tracking loss | Detection recovered after face returned | PASS |
| TC-11 | Yawn count persistence | Count preserved during temporary tracking loss | PASS |
| TC-12 | Head movement tracking | Face tracking maintained during tested movements | PASS |
| TC-13 | Partial mouth occlusion | Tracking recovered after obstruction was removed | PASS |
| TC-14 | FPS monitoring | Live processing FPS displayed | PASS |
| TC-15 | Dashboard webcam connection | Browser webcam connected after camera permission was granted | PASS |
| TC-16 | Dashboard live video | Continuous webcam video displayed | PASS |
| TC-17 | Live EAR monitoring | EAR values changed during blinking | PASS |
| TC-18 | Dashboard drowsiness warning | Visual warning appeared during prolonged eye closure | PASS |
| TC-19 | Dashboard recovery | Visual warning disappeared after eye reopening | PASS |
| TC-20 | Live monitoring metrics | Blink and yawn metrics updated correctly | PASS |
| TC-21 | Head-pose estimation | SQPnP showed directional response, but occasional unstable readings remained | PARTIAL |

## 4. Detection Configuration

| Parameter | Configured Value |
|---|---:|
| EAR threshold | 0.23 |
| Eye closure duration | 1.5 seconds |
| MAR threshold | 0.75 |
| Yawn duration | 1.5 seconds |
| Audio frequency | 800 Hz |
| Audio duration | 0.2 seconds |
| Audio volume | 0.2 |
| Head-pose solver | SQPnP |

These are initial prototype settings and may require calibration across different users and conditions.

## 5. Automated Testing

The automated unit test suite completed successfully.

- Total automated tests: 33
- Passed: 33
- Failed: 0

Test execution:

`python -m unittest discover -s tests -v`

Python compilation also completed successfully using:

`python -m compileall -q src dashboard tests`

## 6. Performance Benchmark

A separate 60-second benchmark recorded:

| Metric | Observed Result |
|---|---:|
| Total frames | 1,800 |
| Frames with face detected | 1,743 |
| Face detection rate in this test | 96.83% |
| Average FPS | 29.99 |
| Average capture latency | 22.02 ms |
| Average detection pipeline latency | 11.32 ms |
| Average total processing cycle | 33.34 ms |

These measurements represent one benchmark run and do not establish overall real-world detection accuracy.

## 7. Evaluation Limitations

- Testing has been performed manually using the developer's webcam.
- Formal real-world accuracy, precision, recall and F1-score have not been established for the live detection system.
- Performance across multiple participants has not yet been evaluated.
- Lighting conditions, glasses and different camera positions require broader testing.
- Sustained mouth opening may also occur during speech; MAR-based detection cannot conclusively identify every true yawn.
- Head-pose estimation still exhibits occasional unstable readings during movement and requires further calibration.
- Experimental image-based ML models have not been integrated into the live detection pipeline.
- FPS observations are not a formal benchmark across different hardware configurations.

## 8. Overall Result

The current prototype successfully demonstrates webcam-based facial landmark tracking, eye closure monitoring, sustained mouth opening detection, yawn counting, audio alerts, dashboard visual warnings and live monitoring metrics in the tested environment.

The application passed all 33 automated unit tests, Python compilation checks and the recorded manual functional tests, with head-pose estimation retained as a partially validated experimental feature.

Further quantitative evaluation and testing under varied real-world conditions are required before making reliability or safety claims.

**Project Status:** Functional prototype — manual and automated testing completed; further formal evaluation pending.

**Safety Note:** DRIVEGUARD AI is an educational prototype, not a certified driver-monitoring or vehicle-control system. It must not be relied upon to prevent accidents or replace safe driving practices.