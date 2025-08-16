# 🚢 Ship Motion Digital Twin

**Author:** Ojor Praise Chidera  
**Project:** Real-Time Ship Motion Monitoring System (Digital Twin)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Project Description](#project-description)
- [What Was Built](#what-was-built)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Components Breakdown](#components-breakdown)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Features](#features)
- [To-Do](#to-do)
- [Contributing](#contributing)
- [License](#license)

---

## 🧭 Overview

This project, developed by **Ojor Praise Chidera**, implements a comprehensive **Digital Twin** system for monitoring ship motion in real-time. A digital twin is a virtual representation of a physical system that mirrors its behavior, state, and characteristics. In this case, the system creates a real-time digital replica of a ship's motion, capturing and visualizing its orientation and movement dynamics.

The system continuously monitors a vessel's motion through multiple degrees of freedom (DOF), providing real-time feedback, data logging, and visualization capabilities. This enables enhanced situational awareness, improved maritime safety, and valuable insights for both operational and research purposes.

---

## 🎯 Project Description

### The Digital Twin Concept

A **Digital Twin** is a virtual model that accurately reflects a physical object or system. In this project, the physical ship (or vessel model) is equipped with sensors that continuously measure its motion, and this data is streamed to a digital representation that updates in real-time. This creates a "twin" of the physical vessel in the digital space, allowing for:

- **Real-time monitoring** of vessel orientation and motion
- **Historical data analysis** through logged sensor readings
- **Predictive insights** (future enhancement)
- **Remote monitoring** capabilities

### Motion Parameters Monitored

The system tracks three primary rotational degrees of freedom:

1. **Roll (φ)** - Side-to-side rotation around the longitudinal axis
   - Critical for stability assessment
   - Indicates lateral balance and potential capsizing risk

2. **Pitch (θ)** - Fore-and-aft rotation around the transverse axis
   - Shows bow/stern movement
   - Important for navigation and comfort

3. **Yaw (ψ)** - Rotation around the vertical axis
   - Represents heading changes
   - Essential for navigation and course tracking

These three parameters provide a complete description of the vessel's orientation in 3D space, enabling comprehensive motion analysis.

---

## 🔨 What Was Built

Ojor Praise Chidera developed a complete end-to-end system consisting of:

### 1. **Hardware Layer**
- **Arduino-based IMU Sensor System**
  - MPU6500 Inertial Measurement Unit (IMU) sensor
  - Real-time motion data acquisition
  - Serial communication interface
  - Sensor calibration and data preprocessing

### 2. **Data Acquisition & Communication Layer**
- **Python WebSocket Server** (`imu_server.py`)
  - Serial port communication with Arduino
  - Real-time data parsing and validation
  - WebSocket server for live data streaming
  - Data logging to CSV and text files
  - Multi-client support for concurrent connections

### 3. **Frontend Visualization Layer**
- **React-based Web Application**
  - Real-time IMU data display
  - 3D ship model visualization using Three.js
  - Interactive control panel for simulation parameters
  - Connection status monitoring
  - Responsive and modern UI design

### 4. **Network Communication**
- **Raspberry Pi to Arduino Communication**
  - Network-based sensor data retrieval
  - WiFi-enabled data transmission
  - Remote sensor access capabilities

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Physical Ship/Vessel                      │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Arduino + MPU6500 IMU Sensor                         │  │
│  │  - Roll, Pitch, Yaw Measurement                       │  │
│  │  - Serial Data Output (115200 baud)                   │  │
│  └──────────────────────────────────────────────────────┘  │
└───────────────────────┬─────────────────────────────────────┘
                        │ Serial/USB
                        ▼
┌─────────────────────────────────────────────────────────────┐
│              Python WebSocket Server                         │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  imu_server.py                                        │  │
│  │  - Serial Port Reader                                 │  │
│  │  - Data Parsing & Validation                          │  │
│  │  - CSV/Log File Writing                               │  │
│  │  - WebSocket Broadcasting (Port 8765)                 │  │
│  └──────────────────────────────────────────────────────┘  │
└───────────────────────┬─────────────────────────────────────┘
                        │ WebSocket (ws://)
                        ▼
┌─────────────────────────────────────────────────────────────┐
│              React Frontend Application                      │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Components:                                          │  │
│  │  - IMUDisplay.js (Real-time data display)             │  │
│  │  - Boat3D.js (3D visualization)                      │  │
│  │  - App.js (Main application)                         │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 💻 Technology Stack

### Hardware
- **Arduino** - Microcontroller platform
- **MPU6500** - 6-axis IMU sensor (3-axis accelerometer + 3-axis gyroscope)
- **Raspberry Pi** (optional) - Network gateway

### Backend
- **Python 3** - Server-side programming
- **pyserial** - Serial port communication
- **websockets** - Real-time WebSocket server
- **asyncio** - Asynchronous programming

### Frontend
- **React 18.2** - UI framework
- **Three.js 0.176** - 3D graphics library
- **@react-three/fiber 8.0** - React renderer for Three.js

### Development Tools
- **Create React App** - React project scaffolding
- **Node.js & npm** - Package management

---

## 🔧 Components Breakdown

### 1. Arduino Firmware (`vessel/IMU/IMU.ino`)

**Purpose:** Acquires motion data from the MPU6500 sensor and transmits it via serial communication.

**Key Features:**
- Initializes MPU6500 IMU sensor
- Performs automatic sensor calibration
- Calculates roll and pitch from accelerometer data
- Integrates gyroscope data for yaw calculation
- Outputs comma-separated values: `roll,pitch,yaw`
- Operates at 115200 baud rate
- 100ms sampling interval

**Technical Details:**
- Uses `MPU6500_WE` library for sensor communication
- Implements complementary filter for orientation calculation
- Normalizes yaw to 0-360 degree range
- Handles sensor initialization errors gracefully

### 2. Python WebSocket Server (`vessel/IMU/imu_server.py`)

**Purpose:** Acts as a bridge between hardware and frontend, processing and broadcasting sensor data.

**Key Features:**
- Serial port communication with Arduino
- Real-time data parsing and validation using regex
- WebSocket server on port 8765
- Multi-client connection support
- Dual logging system (CSV and plain text)
- Robust error handling and client management
- Asynchronous operation for high performance

**Technical Details:**
- Uses `asyncio` for concurrent operations
- Implements connection pooling for WebSocket clients
- Validates data format before processing
- Timestamps all data entries
- Handles client disconnections gracefully

**Data Format:**
- Input: `roll,pitch,yaw` (comma-separated floats)
- Output: JSON with `{roll, pitch, yaw, timestamp}`

### 3. React Frontend Application (`ns_frontend/`)

**Purpose:** Provides user interface for real-time monitoring and visualization.

#### Main Components:

**a) App.js**
- Main application container
- Manages control panel and visualization layout
- Handles simulation parameters (wave height, frequency, direction, towing speed)

**b) IMUDisplay.js**
- Real-time IMU data display component
- WebSocket client connection
- Connection status indicator
- Displays roll, pitch, and yaw values
- Integrates 3D boat visualization
- Auto-reconnects on connection loss

**c) Boat3D.js**
- 3D ship model visualization using Three.js
- Real-time orientation updates based on IMU data
- 3D scene with lighting and camera controls
- Responsive canvas rendering

### 4. Network Communication (`net/`)

**Purpose:** Enables remote sensor data acquisition over network.

**Files:**
- `rasp_get_arduino.py` - Basic serial communication test script
- `test_esp_wifi/` - ESP32 WiFi communication testing
- `testing_arduino_rasp/` - Arduino-Raspberry Pi communication testing

---

## 🚀 Installation & Setup

### Prerequisites

- Arduino IDE with MPU6500_WE library
- Python 3.7+ with pip
- Node.js 14+ and npm
- Hardware: Arduino board, MPU6500 sensor, USB cable

### Step 1: Hardware Setup

1. Connect MPU6500 to Arduino:
   - VCC → 3.3V
   - GND → GND
   - SDA → A4 (or SDA pin)
   - SCL → A5 (or SCL pin)

2. Upload `vessel/IMU/IMU.ino` to Arduino
3. Connect Arduino to computer via USB

### Step 2: Backend Setup

```bash
# Install Python dependencies
pip install pyserial websockets asyncio

# Navigate to IMU server directory
cd vessel/IMU

# Update SERIAL_PORT in imu_server.py if needed
# Default: '/dev/ttyACM0' (Linux) or 'COM3' (Windows)

# Run the WebSocket server
python imu_server.py
```

The server will start on `ws://0.0.0.0:8765`

### Step 3: Frontend Setup

```bash
# Navigate to frontend directory
cd ns_frontend

# Install dependencies
npm install

# Start development server
npm start
```

The application will open at `http://localhost:3000`

---

## 📖 Usage

### Basic Operation

1. **Start the WebSocket Server:**
   ```bash
   python vessel/IMU/imu_server.py
   ```
   You should see: `WebSocket server started on ws://0.0.0.0:8765`

2. **Start the Frontend:**
   ```bash
   cd ns_frontend
   npm start
   ```

3. **Connect Hardware:**
   - Ensure Arduino is connected and running the IMU firmware
   - Verify serial port connection in server logs

4. **View Real-time Data:**
   - Open browser to `http://localhost:3000`
   - Observe real-time roll, pitch, yaw values
   - Watch 3D boat model update with sensor data

### Advanced Features

**Data Logging:**
- CSV file: `vessel/IMU/imu_data.csv`
- Log file: `vessel/IMU/imu_data.log`
- Both files are automatically created and updated

**Network Configuration:**
- Update WebSocket URL in `IMUDisplay.js` for remote server
- Default: `ws://192.168.59.91:8765` (update to your server IP)

---

## ✨ Features

### Implemented Features

✅ **Real-time Motion Monitoring**
- Continuous sensor data acquisition
- Live orientation tracking (roll, pitch, yaw)
- High-frequency data updates (10 Hz)

✅ **3D Visualization**
- Interactive 3D ship model
- Real-time orientation updates
- Professional rendering with lighting

✅ **Data Logging**
- CSV format for analysis
- Timestamped entries
- Persistent storage

✅ **WebSocket Communication**
- Low-latency data streaming
- Multi-client support
- Automatic reconnection

✅ **User Interface**
- Modern, responsive design
- Real-time connection status
- Intuitive controls

✅ **Error Handling**
- Robust serial communication
- Client connection management
- Data validation

---

## 📝 To-Do

### Future Enhancements

Ojor Praise Chidera has identified two primary directions for advancing this digital twin system:

#### Option 1: AI/ML Integration (Proactive System)

**Vision:** Transform the system into a **proactive, predictive** digital twin using Artificial Intelligence and Machine Learning.

**Proposed Features:**

1. **Predictive Motion Analysis**
   - Train ML models on historical motion data
   - Predict future vessel motion based on current patterns
   - Forecast potential dangerous conditions before they occur
   - Early warning system for extreme motion events

2. **Anomaly Detection**
   - Unsupervised learning to identify unusual motion patterns
   - Detect sensor malfunctions or calibration drift
   - Identify abnormal sea conditions
   - Alert operators to potential issues

3. **Pattern Recognition**
   - Classify different sea states (calm, moderate, rough, extreme)
   - Recognize vessel-specific motion characteristics
   - Identify resonance frequencies and dangerous harmonics
   - Learn from operational history

4. **Machine Learning Models**
   - **LSTM/RNN Networks:** For time-series motion prediction
   - **CNN Models:** For pattern recognition in motion data
   - **Reinforcement Learning:** For optimal navigation strategies
   - **Ensemble Methods:** Combining multiple models for robustness

5. **Proactive Alerts**
   - Predict rollover risk before critical angles are reached
   - Forecast motion sickness conditions
   - Anticipate structural stress based on motion patterns
   - Recommend course/speed adjustments proactively

6. **Data-Driven Insights**
   - Motion response analysis (RAO - Response Amplitude Operator)
   - Statistical analysis of motion characteristics
   - Performance optimization recommendations
   - Fuel efficiency correlation with motion patterns

**Benefits of AI/ML Approach:**
- **Proactive:** Anticipates problems before they occur
- **Intelligent:** Learns from data and improves over time
- **Adaptive:** Adjusts to different vessels and conditions
- **Predictive:** Provides forecasts and recommendations

**Implementation Considerations:**
- Collect extensive training data from various sea conditions
- Develop robust ML pipeline for model training and deployment
- Real-time inference capabilities for live predictions
- Continuous learning from new data
- Model explainability for maritime operators

---

#### Option 2: Control System Integration (Reactive System)

**Vision:** Transform the system into a **reactive, control-oriented** digital twin with active motion compensation.

**Proposed Features:**

1. **Active Motion Control**
   - Implement active stabilizers (fins, gyroscopes)
   - Real-time control algorithms for motion reduction
   - Feedback control loops based on IMU data
   - Actuator control for roll/pitch compensation

2. **Control Algorithms**
   - **PID Controllers:** For precise motion regulation
   - **Model Predictive Control (MPC):** For optimal control strategies
   - **Adaptive Control:** Adjusting to changing conditions
   - **Feedforward Control:** Anticipating wave disturbances

3. **Motion Compensation Systems**
   - Active fin stabilizers control
   - Gyroscopic stabilizer integration
   - Ballast system automation
   - Rudder adjustments for motion reduction

4. **Real-time Control Loop**
   - High-frequency control updates (50-100 Hz)
   - Low-latency sensor-to-actuator pipeline
   - Safety interlocks and limits
   - Emergency shutdown protocols

5. **Performance Monitoring**
   - Control system effectiveness metrics
   - Motion reduction percentage
   - Energy consumption tracking
   - Actuator wear monitoring

6. **Safety Systems**
   - Automatic stabilization in extreme conditions
   - Fail-safe mechanisms
   - Manual override capabilities
   - Redundant sensor systems

**Benefits of Control Approach:**
- **Reactive:** Responds immediately to motion disturbances
- **Active:** Physically reduces vessel motion
- **Direct:** Provides tangible motion reduction
- **Immediate:** Real-time response to conditions

**Implementation Considerations:**
- Integration with vessel control systems
- Actuator hardware requirements
- Safety certification and validation
- Control system tuning and optimization
- Power consumption management

---

### Comparison: Proactive vs Reactive

| Aspect | AI/ML (Proactive) | Control (Reactive) |
|--------|-------------------|-------------------|
| **Approach** | Predict and prevent | Detect and respond |
| **Timeline** | Before events occur | During events |
| **Complexity** | High (ML models) | Medium (Control systems) |
| **Hardware** | Software-based | Requires actuators |
| **Cost** | Lower (software) | Higher (hardware) |
| **Benefits** | Early warnings, predictions | Direct motion reduction |
| **Use Case** | Decision support, planning | Active stabilization |

### Hybrid Approach (Future Consideration)

A **combined system** could leverage both approaches:
- **AI/ML** for prediction and decision support
- **Control Systems** for active motion reduction
- **Integration** where predictions inform control strategies
- **Synergy** between proactive planning and reactive control

---

## 🤝 Contributing

This project was developed by **Ojor Praise Chidera** as a comprehensive digital twin system for ship motion monitoring. Contributions, suggestions, and improvements are welcome.

### Areas for Contribution

- Additional sensor integration
- Enhanced visualization features
- Performance optimizations
- Documentation improvements
- Testing and validation
- AI/ML model development
- Control system implementation

---

## 📄 License

This project is developed by Ojor Praise Chidera. Please refer to the repository for specific licensing information.

---

## 👤 Author

**Ojor Praise Chidera**

This digital twin system represents a comprehensive approach to real-time ship motion monitoring, combining embedded systems and web technologies for a complete solution.

---

## 🙏 Acknowledgments

- MPU6500 sensor library developers
- React Three Fiber community
- WebSocket and async Python communities

---

**Last Updated:** 2024  
**Project Status:** Active Development  
**Version:** 1.0.0

---

> **Note:** This digital twin system provides a foundation for advanced maritime monitoring and can be extended with AI/ML capabilities for proactive insights or control systems for reactive motion compensation.
