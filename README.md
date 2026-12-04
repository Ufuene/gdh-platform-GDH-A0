# Hybrid Digital Twin (GDH) Edge Platform

**A Hybrid Digital Twin for Real-Time Monitoring and Fault Diagnosis in Photovoltaic Systems**

[![Python](https://img.shields.io/badge/Python-3.13-blue.svg)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi-red.svg)](https://www.raspberrypi.com/)
[![Communication](https://img.shields.io/badge/Communication-MQTT-brightgreen.svg)](https://mqtt.org/)
[![Cloud](https://img.shields.io/badge/Cloud-AWS%20IoT%20Core-orange.svg)](https://aws.amazon.com/iot-core/)

## 1. Overview

The **Hybrid Digital Twin (GDH) Edge Platform** is an edge-based software platform developed for real-time monitoring, performance estimation, and fault diagnosis in photovoltaic (PV) systems.

The platform integrates machine learning models, local data acquisition, temporal data processing, and cloud connectivity to implement a hybrid digital twin architecture.

It runs on a Raspberry Pi Edge Gateway and receives operational measurements from an ESP32 through MQTT. The collected data are processed locally by two machine learning models:

- **ML1 – Reference Power Estimation:** estimates the expected power of the photovoltaic system under healthy operating conditions.
- **ML2 – Fault Diagnosis:** classifies detected anomalies using temporal information from the PV system.

The platform also supports dataset generation and communication with AWS IoT Core, enabling operational data to be transmitted to cloud infrastructure.

The project provides an implementation of an edge-cloud architecture for intelligent monitoring and fault diagnosis in photovoltaic systems.

## 2. System Architecture

The GDH Edge Platform follows a modular architecture in which data acquisition, communication, inference, dataset management, and cloud integration are separated into independent components.

### 2.1. Architecture Overview

```text
                PHOTOVOLTAIC SYSTEM
                         |
                         v
                       ESP32
                  Data Acquisition
                         |
                         | MQTT
                         v
                Local MQTT Broker
                   (Mosquitto)
                         |
                         v
                  MQTT Subscriber
                         |
                         v
                  Data Validation
                         |
                         v
                  Inference Runtime
                         |
                         v
                Inference Orchestrator
                         |
              +----------+----------+
              |                     |
              v                     v
          ML1 Service         Deviation Detector
              |                     |
              v                     v
        Reference Power          Power Deviation
          Estimation              Evaluation
                                    |
                                    v
                              ML2 Activation
                                    |
                                    v
                               ML2 Service
                                    |
                                    v
                              Fault Diagnosis
                                    |
                                    v
                            Inference Result
                                    |
                                    v
                             Dataset Manager
                                    |
                                    v
                           GDH Cloud Payload
                                    |
                                    v
                               AWS Publisher
                                    |
                                    | MQTT / TLS
                                    v
                              AWS IoT Core
                                    |
                                    v
                              Cloud Storage
                                  (S3)
```

### 2.2. Edge Gateway

The Raspberry Pi acts as the Edge Gateway and hosts the main application components:

- Local MQTT broker (Mosquitto).
- MQTT subscriber for ESP32 telemetry.
- Data validation and sample conversion.
- Machine learning inference services.
- Temporal window management.
- Dataset generation and management.
- AWS communication and data publishing.

The Edge Gateway performs the inference pipeline locally, reducing the need to transmit every measurement to the cloud for real-time diagnosis.

## 3. Machine Learning Architecture

The GDH architecture combines two machine learning models with complementary responsibilities.

### 3.1. ML1 – Reference Power Estimation

ML1 is a Random Forest regression model used to estimate the expected power of the photovoltaic system under healthy operating conditions.

The model receives three input features and generates the reference power:

\[
P_{\mathrm{ref}}(t)=ML1(X_t)
\]

where \(X_t\) represents the input feature vector used by ML1.

The estimated reference power is compared with the measured system power.

### 3.2. Deviation Detection

The platform calculates the difference between measured and estimated power:

\[
\Delta P(t)=P_{\mathrm{real}}(t)-P_{\mathrm{ref}}(t)
\]

The absolute deviation is evaluated against a configurable threshold.

When the deviation exceeds the threshold, the system activates the ML2 diagnosis process.

The current threshold configured in `main.py` is:

\[
\varepsilon=5.0
\]

### 3.3. ML2 – Fault Diagnosis

ML2 is a Random Forest classification model responsible for diagnosing anomalies identified by the deviation detection mechanism.

The model uses a temporal feature representation consisting of:

- 8 consecutive samples.
- 9 features per sample.
- 72 input features in total.

The classification labels are:

| Class | Meaning |
|---|---|
| 0 | Anomaly without partial shading |
| 1 | Partial Shading Condition (PSC) |

The temporal representation allows ML2 to consider the evolution of system measurements rather than relying exclusively on a single instantaneous sample.

## 4. Project Structure

The repository is organized into modular components:

```text
gdh-platform/
│
├── app/
│   ├── cloud/
│   ├── communication/
│   ├── config/
│   ├── data_manager/
│   ├── datasets/
│   ├── inference/
│   ├── model_manager/
│   └── utils/
│
├── config/
│   └── aws/
│
├── datasets/
│   ├── ml1/
│   └── ml2/
│
├── docs/
│
├── logs/
│
├── models/
│   ├── ml1/
│   │   └── RandomForest_ML1_CPU.pkl
│   │
│   └── ml2/
│       └── RandomForest_ML2_cpu.pkl
│
├── tests/
│
├── main.py
├── ml2_psc_test_window.json
├── pytest.ini
├── requirements.txt
└── README.md
```

### Main Components

| Directory | Responsibility |
|---|---|
| `app/cloud/` | AWS communication and cloud publishing |
| `app/communication/` | MQTT communication |
| `app/config/` | Application configuration |
| `app/data_manager/` | Sample buffering and temporal windows |
| `app/datasets/` | Dataset construction and management |
| `app/inference/` | ML1, ML2 and inference orchestration |
| `app/model_manager/` | Model loading, updating and rollback |
| `app/utils/` | Shared utilities |
| `models/` | Trained ML1 and ML2 models |
| `datasets/` | Dataset resources |
| `tests/` | Automated tests |

## 5. Technologies

The platform uses the following technologies:

| Technology | Purpose |
|---|---|
| Python | Main development language |
| Raspberry Pi | Edge computing platform |
| ESP32 | Sensor data acquisition |
| Mosquitto | Local MQTT broker |
| Paho MQTT | MQTT client communication |
| Scikit-learn | Machine learning models |
| Joblib | Model serialization and loading |
| NumPy | Numerical processing |
| Pandas | Data handling |
| AWS IoT Core | Cloud MQTT communication |
| AWS S3 | Cloud data storage |
| Boto3 | AWS SDK for Python |
| Pytest | Automated testing |

## 6. Requirements

The implementation was validated in the following environment:

- Raspberry Pi 3 Model B+.
- Debian GNU/Linux 13 (Trixie).
- Python 3.13.5.
- Mosquitto MQTT Broker.
- AWS IoT Core account and device credentials.

Python dependencies are listed in `requirements.txt`.

## 7. Installation

### 7.1. Clone the Repository

```bash
git clone https://github.com/Ufuene/gdh-platform-GDH-A0.git

cd gdh-platform-GDH-A0
```

### 7.2. Create a Virtual Environment

```bash
python3 -m venv .venv

source .venv/bin/activate
```

### 7.3. Install Dependencies

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

### 7.4. Configure the MQTT Broker

Install Mosquitto:

```bash
sudo apt update

sudo apt install mosquitto mosquitto-clients
```

Configure the local MQTT broker according to the network environment and the communication requirements of the ESP32 and Edge Gateway.

The application currently uses the following MQTT settings:

| Parameter | Value |
|---|---|
| Broker hostname | `gdh-edge.local` |
| Port | `1883` |
| Topic | `pv/data` |
| Client ID | `GDH_EDGE_SUBSCRIBER` |

The ESP32 and Raspberry Pi must be able to resolve the broker hostname and communicate over the same reachable network.

### 7.5. Configure AWS Connectivity

The cloud integration uses AWS IoT Core and MQTT over TLS.

The deployment requires the appropriate AWS IoT endpoint and device credentials.

**Important:** AWS certificates, private keys, and environment-specific configuration files are intentionally excluded from the public repository. Each deployment must provide its own credentials and configuration.

Never commit private keys, device certificates containing sensitive deployment information, or AWS secrets to the repository.

## 8. Running the Platform

Before starting the application, ensure that:

1. The MQTT broker is running.
2. The ESP32 can connect to the local MQTT broker.
3. The ML1 and ML2 model files are available in the expected locations.
4. AWS configuration and credentials are correctly configured if cloud publishing is required.

Start the application using:

```bash
python main.py
```

The application initializes the machine learning models, creates the inference pipeline, and starts the MQTT subscriber.

The Edge Gateway then waits for incoming telemetry messages from the ESP32.

## 9. Testing

The repository includes automated tests for the platform components and their integration.

Run the complete test suite:

```bash
pytest -v
```

To execute specific ML2 compatibility tests:

```bash
pytest -v \
tests/test_ml2_dataset_feature_contract.py \
tests/test_ml2_s3_edge_compatibility.py
```

The tests cover data structures, temporal feature construction, model compatibility, inference services, and other platform components.

## 10. Security Considerations

The GDH architecture distinguishes between local communication and cloud communication.

The cloud communication link uses MQTT over TLS with AWS IoT device authentication.

The local MQTT communication used in the experimental validation implementation was configured for operation within the same local network, using a hostname to identify the Raspberry Pi broker.

The experimental local MQTT configuration should not be interpreted as a production security configuration.

For production deployments, the local communication layer should be configured with appropriate authentication, encryption, access control, and network protection mechanisms.

Credentials and private keys must remain outside the public repository.

## 11. Current Implementation Scope

The public repository provides the implemented GDH Edge software platform, including:

- Modular Edge Gateway application.
- MQTT-based communication with the ESP32.
- ML1 reference power estimation.
- Power deviation detection.
- ML2 anomaly classification.
- Temporal window construction.
- Dataset management.
- AWS IoT Core integration.
- Trained ML1 and ML2 model artifacts.
- Automated software tests.

The repository represents the implementation developed for experimental validation of the Hybrid Digital Twin architecture.

## 12. Future Development

Potential future development directions include:

- Strengthening local MQTT security.
- Improving deployment automation.
- Extending edge-cloud model lifecycle management.
- Developing a web-based monitoring interface.
- Expanding system validation under additional operating conditions.

## 13. License

No open-source license has been specified in this repository yet.

Until a license is added, the repository should not be interpreted as granting unrestricted permission to redistribute, modify, or commercially use the software.

## 14. Acknowledgements

This project was developed as part of research activities in Electrical Engineering, focusing on Hybrid Digital Twin architectures, photovoltaic system monitoring, edge computing, and machine learning-based fault diagnosis.

---

**Repository:** [Ufuene/gdh-platform-GDH-A0](https://github.com/Ufuene/gdh-platform-GDH-A0)

**Project:** Hybrid Digital Twin (GDH) Edge Platform

**Author:** Ernesto Manuel Distinto Ufuene
