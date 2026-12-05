# Murodov Narimonjon Muxtorovich

**AI/ML & Systems Software Engineer** specializing in **Edge Computer Vision**, **Real-Time Telemetry Pipelines**, **Embedded Systems**, and **Cross-Platform Engineering Software**.

I design and deploy end-to-end intelligent systems—from dataset curation and TensorRT model optimization on NVIDIA Jetson edge hardware to deterministic telemetry ingestion, binary protocol integration, and real-time ground visualization tools.

---

### Core Engineering Domains

* **Edge AI & Computer Vision:** Object detection pipelines (YOLO architectures), FP16 inference acceleration with TensorRT, hardware-accelerated video decoding via GStreamer/OpenCV, and dataset quality-assurance tooling.
* **Real-Time Telemetry & Data Pipelines:** High-frequency sensor and propulsion telemetry ingestion, binary framing (MAVLink 2.0, custom UDP/TCP protocols), SHA-256 data integrity verification, dropout detection, and zero-loss time-series logging.
* **Embedded & Hardware Systems:** Microcontroller firmware (C/C++, ESP32), flight controller integration (ArduPilot), UART/serial interfaces, MQTT cloud messaging, and PCB/hardware design.
* **Cross-Platform Desktop Engineering Tools:** Multi-threaded PyQt5 operator stations and real-time visualization dashboards packaged for Ubuntu Linux (`.deb`) and Windows (`.exe`).

---

### Featured Engineering Projects

#### 1. Edge AI & Data-Centric Computer Vision
* **[`uav-edge-vision`](https://github.com/narimonjonmurodov/uav-edge-vision)** — Onboard real-time 1080p object detection and telemetry synchronization pipeline running on NVIDIA Jetson AGX Orin with TensorRT 10, GStreamer, ArduPlane MAVLink, and TCP streaming.
* **[`yolo-dataset-labeling-tool`](https://github.com/narimonjonmurodov/yolo-dataset-labeling-tool)** — Local web-based YOLO dataset auditing and quality-assurance tool featuring interactive bounding-box inspection, boundary warnings, automated backups, and region redaction.

#### 2. Deterministic Telemetry & Propulsion Analytics
* **[`uav-dual-esc-realtime-telemetry`](https://github.com/narimonjonmurodov/uav-dual-esc-realtime-telemetry)** — Real-time dual-ESC telemetry acquisition pipeline bridging ArduPilot Lua scripting, atomic MAVLink 2.0 `TUNNEL` packets, and event-driven UDP JSON streaming.
* **[`esc-telemetry-studio`](https://github.com/narimonjonmurodov/esc-telemetry-studio)** — Cross-platform desktop telemetry analyzer providing 10 Hz live parameter plotting, signal-dropout diagnostics, and zero-loss CSV flight data recording.

#### 3. Ground Control & Sensor Integration
* **[`gcs`](https://github.com/narimonjonmurodov/gcs)** — Cross-platform PyQt5 Ground Control Station receiving SHA-256-verified aerial image crops and GPS telemetry over TCP with real-time map visualization and persistent session archiving.
* **[`siyi-zr10-gimbal-station`](https://github.com/narimonjonmurodov/siyi-zr10-gimbal-station)** — Cross-platform desktop control station and low-latency RTSP video client implementing the binary UDP SDK protocol for optical-zoom gimbal hardware.

---

### Technical Stack

| Category | Technologies & Tools |
| :--- | :--- |
| **Languages** | Python, C, C++, Lua, SQL, Bash |
| **AI / ML & Vision** | PyTorch, TensorFlow, Ultralytics YOLO, TensorRT, NVIDIA DeepStream, OpenCV, GStreamer, NumPy |
| **Systems & Protocols** | Linux (Ubuntu / JetPack), MAVLink 2.0, RTSP, TCP/UDP Sockets, MQTT, UART/Serial, AWS |
| **Application & Build** | PyQt5, Matplotlib/PyQtGraph, Git, Docker, Nuitka, `dpkg-deb`, Inno Setup |
| **Hardware & Control** | NVIDIA Jetson AGX Orin, ESP32, ArduPilot (Cube Orange / Pixhawk), PCB Design, Feedback Control |

---

### End-to-End System Architecture

```text
[Edge Sensors & Camera] ──► [Jetson Orin Edge Compute] ──► [Wireless Datalink] ──► [Ground Control & Analytics]
 • 1080p RTSP Video          • GStreamer + TensorRT 10      • TCP (SHA-256 Images)   • gcs (Map & Crop Archive)
 • Flight Controller         • MAVLink 2.0 Telemetry        • UDP (10 Hz Telemetry)  • esc-telemetry-studio
 • Dual ESC Sensors          • Real-Time Crop & Sync        • RTSP Video Stream      • siyi-zr10-gimbal-station
 ```

 ---