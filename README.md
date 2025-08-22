Smart-Inspect: AI & IoT-Based Quality Control System

Overview
Smart-Inspect is an AI + IoT-driven system designed for real-time defect detection in manufacturing lines. It integrates industrial cameras, PLCs, sensors, and embedded systems to automatically identify cracks, deformities, and other defects in packaging and molded parts.

This project is inspired by smart factory development and packaging innovation, helping manufacturers reduce inspection costs while improving product quality and sustainability.


 Features
AI-Powered Vision Inspection: Uses Vision Transformers (ViT) and CNNs for real-time defect classification.

IoT & PLC Integration: Connects sensors and PLCs to synchronize inspection with production lines.

AutoCAD + 3D CAD: Designed system housing and sensor placements for optimized accuracy.

Embedded Programming: Microcontroller-based defect flagging and actuator control.

Smart Factory Ready: Scalable architecture for Industry 4.0 automation.

Tech Stack
Languages: Python, C, Embedded C

AI/ML: PyTorch, TensorFlow, OpenCV

IoT/Embedded: Arduino, Raspberry Pi, PLC integration

CAD Tools: AutoCAD, Fusion 360 (2D/3D modeling)

Other: MQTT, REST APIs, SQL for defect log storage

System Flow
Product passes through inspection zone.

Camera + sensors capture images and data.

AI model (ViT/CNN) analyzes product features.

If defect detected → signal sent to PLC/microcontroller.

Actuator removes defective product from line.

Data logged for analytics and continuous improvement.

Project Structure
bash
Copy
Edit
Smart-Inspect/
│── CAD_Designs/         # AutoCAD + 3D models of setup
│── datasets/            # Industrial defect datasets
│── models/              # Trained ML models
│── src/                 # Source code (Python + Embedded C)
│── docs/                # Documentation + reports
│── README.md            # Project summary

Benefits for Industry
Faster inspections → higher throughput
Reduced manual labor costs
Improved defect detection accuracy
Data-driven process optimization
Supports sustainability by reducing waste
