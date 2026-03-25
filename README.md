THIRD EYE is an AI-powered smart security assistant designed to enhance traditional surveillance systems.
Instead of just recording video like normal CCTV cameras, THIRD EYE analyzes live visual and sensor data to detect and classify real-world entities such as humans, animals, and vehicles.

The system reduces false alarms by combining computer vision, motion sensing, and intelligent filtering, making security monitoring smarter, faster, and more reliable.

⸻

* Key Features

 ~Real-time detection of humans, animals, and vehicles
 ~Species identification for animals
 ~Vehicle type classification
 ~Automatic number plate recognition (OCR)
 ~Snapshot and short clip storage on detection
 ~Intelligent false alarm reduction
 ~Polite voice alert system
 ~Lightweight edge deployment support
 ~REST API backend for mobile / web integration

#System Architecture
Camera / Sensors → Edge AI Processing → Detection & Classification
                                ↓
                         Snapshot / Clip Storage
                                ↓
                         Cloud Sync & Mobile App

  #installation
    git clone https://github.com/yourusername/third-eye.git
cd third-eye

python3 -m venv venv
source venv/bin/activate

pip install -r requirements.txt

#Run the Project
python third_eye.py

Server runs at:
http://localhost:8000

#API Endpoints
Endpoint
Description
/api/cameras
List available cameras
/api/detections
View recent detections
/api/footage/{id}
View detection snapshot
/api/alert
Trigger voice alert
/api/savedframes
View stored frames


