# FloodEngine
India Innovates 2026
besed on our project create readme file for github
FloodEngine
Ward-level AI-GIS-IoT flood prediction system for Prayagraj. Predicts 2,500+ street-level micro-hotspots using IMD rainfall, SRTM elevation (1m accuracy), OSM drainage + XGBoost ML (95% accuracy). Delivers dynamic 0-100 Pre-Monsoon Readiness Score with auto-deploy alerts & ESP32 real-time validation. Targets ₹10,000 Cr annual urban flood losses.
​

[ [ [

✨ Features
Street-Level Precision: 2,500+ GIS pins vs. city averages (80% damage reduction).
​

Readiness Score: Dynamic 0-100 metric auto-triggers "Deploy 5 trucks to Ward X".
​

Live IoT Validation: ESP32 ultrasonic sensors simulate rain → real-time score drops.
​

Auto-Action Dashboard: Alerts municipal teams 6-12hr early (70% faster response).
​

Prayagraj-Specific: Flat terrain + poor drainage modeling beats HEC-HMS baseline.
​

📁 Project Structure
text
FloodEngine/
├── data/              # IMD rainfall, SRTM DEM, Prayagraj OSM
├── models/            # Trained XGBoost flood risk models
├── src/
│   ├── data_fusion.py # IMD+SRTM+OSM preprocessing
│   ├── xgboost_predict.py # 95% acc flood hotspot model
│   ├── readiness_score.py # 0-100 ward scoring
│   ├── iot_esp32.py   # MQTT real-time water level
│   └── dashboard.py   # Streamlit auto-alerts
├── notebooks/         # EDA + model training
├── demo/              # Live ESP32 simulation
├── requirements.txt
└── README.md
🚀 Quick Start
Prerequisites
Python 3.9+

ESP32 dev board + ultrasonic sensor

Free APIs: IMD Weather, Bhuvan GIS

bash
# Clone & install
git clone https://github.com/shivamgupta79/FloodEngine
cd FloodEngine
pip install -e .          # editable install
pip install -r requirements.txt
Run Prediction Pipeline
bash
# Train/evaluate model
python src/train_model.py

# Live dashboard + IoT
streamlit run src/dashboard.py

# ESP32 sensor simulation
python src/iot_esp32.py
Demo: Scan QR or visit http://localhost:8501 → See Prayagraj heatmap + readiness scores updating live.

🛠 Tech Stack
Category	Tools
ML	XGBoost, scikit-learn (95% accuracy)
​
GIS	QGIS, Folium, OSM drains
​
IoT	ESP32 Ultrasonic + MQTT
​
Backend	Streamlit, Flask, Firebase
​
Data	IMD (data.gov.in), SRTM (USGS), Bhuvan APIs
​
Score Formula:
Readiness
=
0.4
×
Risk
+
0.3
×
Elevation
+
0.3
×
Drainage
Readiness=0.4×Risk+0.3×Elevation+0.3×Drainage
​

📊 Results
Metric	Value	vs. Baseline
Accuracy	95%	+15% HEC-HMS
​
Response Time	70% faster	Manual surveys
​
Granularity	2,500 streets	City avg (80% miss)
​
Prediction Lead	6-12 hours	Reactive systems
​
Live Demo: ESP32 rain simulation → Score drops → Auto-alert "Ward 5: Deploy 5 trucks".

🔄 Differentiation
Feature	FloodAI 2024
​	Gorakhpur EWS
​	Ours
Scale	City	Ward	Street-level
Innovation	Depth predict	Basic alerts	Auto-deploy score
Validation	None	Sensors	Live ESP32
Location	Generic	Gorakhpur	Prayagraj-specific
🛠 Development Roadmap
✅ Ward-level XGBoost (95% acc)

✅ ESP32 IoT validation

✅ Streamlit dashboard

🔄 Phase 2: 6-12hr timeline predict + citizen app
​

🔄 Phase 3: Web3 sensor incentives
