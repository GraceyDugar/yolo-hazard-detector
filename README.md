# YOLO Hazard Detector

Real-time road hazard detection system using YOLOv8 
that fires severity-graded safety alerts.

## Results
Detected 12 hazards in a single image including buses, 
people, cars, trucks and bicycles with a severity 
score of 58.3 — triggering HIGH severity alert.

## How it works
YOLOv8 detects objects in the image. Each detected 
object has a hazard weight based on danger level. 
Total score determines alert severity.

## Severity Levels
- HIGH (25+)   → BRAKE IMMEDIATELY
- MEDIUM (12+) → SLOW DOWN  
- LOW          → PROCEED WITH CAUTION

## Tech Stack
- Python
- YOLOv8 (Ultralytics)
- OpenCV
- Google Colab (T4 GPU)

## Future Scope
- Extend to underground mining hazard detection
- Real-time webcam feed integration
- GPS-tagged alert logging