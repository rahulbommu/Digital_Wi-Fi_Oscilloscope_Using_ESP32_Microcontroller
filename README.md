# 📡 Digital Wi-Fi Oscilloscope Using ESP32

A low-cost, portable, Wi-Fi-enabled digital oscilloscope built using the ESP32 microcontroller. The project captures analog signals in real time and visualizes them through a Python-based interface with advanced signal analysis features including Fast Fourier Transform (FFT) and Wavelet Transform.

---

## 📖 Overview

Traditional oscilloscopes are expensive and often inaccessible for students and hobbyists. This project provides an affordable alternative by combining the ESP32's built-in ADC with Python-based visualization and signal processing tools.

The oscilloscope wirelessly transmits sampled analog data over Wi-Fi, enabling users to monitor and analyze signals from any device connected to the network.

---

## ✨ Features

- 📈 Real-time voltage vs. time waveform visualization
- 🌐 Wi-Fi-based wireless data transmission
- ⚡ Fast Fourier Transform (FFT) for frequency-domain analysis
- 🌊 Wavelet Transform for time-frequency analysis
- 🎛 Interactive web-based oscilloscope interface
- 📦 Portable and low-cost hardware implementation
- 📊 Signal monitoring and visualization using Python

---

## 🛠 Technologies Used

### Hardware
- ESP32 Microcontroller
- Breadboard
- Analog Input Circuit
- Potentiometer
- Resistors
- USB Power Supply

### Software
- Python
- NumPy
- SciPy
- Matplotlib
- ESP32 Arduino Framework
- Web Interface

---

## ⚙️ Working Principle

1. The ESP32 samples analog input signals using its built-in 12-bit ADC.
2. Sampled data is transmitted wirelessly over Wi-Fi.
3. Python receives the incoming data stream.
4. The application visualizes the waveform in real time.
5. FFT is performed to analyze frequency components.
6. Wavelet Transform provides time-frequency analysis for transient signals.

---

## 📊 Signal Analysis

### Time Domain
- Live waveform plotting
- Voltage vs Time visualization

### Frequency Domain
- Fast Fourier Transform (FFT)
- Frequency spectrum analysis

### Time-Frequency Domain
- Wavelet Transform
- Analysis of non-stationary signals

---

## 🧪 Testing

The oscilloscope was tested using:

### 555 Timer (Astable Mode)
- Square wave generation
- Time-domain waveform
- FFT analysis
- Wavelet Transform

### Capacitor Discharge Circuit
- Exponential discharge waveform
- FFT visualization
- Signal analysis

---

## 📁 Project Structure

```
Digital-WiFi-Oscilloscope/
│
├── ESP32_Code/
│   └── ESP32 firmware
│
├── Python/
│   ├── Signal Receiver
│   ├── FFT Analysis
│   ├── Wavelet Analysis
│   └── Visualization
│
├── Images/
│
├── Report/
│   └── Project_Report.pdf
│
└── README.md
```

---

## 🚀 Getting Started

### Hardware Setup

1. Connect the ESP32 as per the circuit diagram.
2. Power the ESP32.
3. Connect the analog input signal.

### Software Setup

Clone the repository

```bash
git clone https://github.com/yourusername/Digital-WiFi-Oscilloscope.git
```

Install required packages

```bash
pip install numpy scipy matplotlib
```

Upload the ESP32 firmware using the Arduino IDE.

Run the Python application.

```bash
python main.py
```

Open the web interface or Python visualization window to monitor signals.

---

## 📈 Applications

- Electronics laboratories
- Embedded systems education
- Signal processing research
- IoT-based monitoring systems
- Circuit debugging
- Educational demonstrations
- Hobby electronics projects

---

## 🔮 Future Improvements

- Higher sampling rate
- Cloud data storage
- Mobile application support
- Machine Learning-based signal classification
- IoT platform integration
- OTA firmware updates
- Multi-channel oscilloscope support

---

## 📚 References

- ESP32 Technical Documentation
- NumPy Documentation
- SciPy Documentation
- Matplotlib Documentation
- Fast Fourier Transform (FFT)
- Wavelet Transform

---

## 👨‍💻 Contributors

- Rahul Krishna
- Avinash Nair
- Swaminath C
- Anek Sreedhar

---

## 📜 License

This project was developed as part of the Bachelor of Technology (Electronics and Communication Engineering) curriculum at Vellore Institute of Technology, Chennai.

This repository is intended for educational and research purposes.
