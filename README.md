# 📌 Dynamic Temperature Regulator

The **Dynamic Temperature Regulator** is a microcontroller-based system designed to intelligently control fan speed based on ambient temperature. It combines automatic temperature sensing with manual user control to provide flexibility, efficiency, and improved user experience.

---

## 🎥 Demo Video

Watch the system transition between automatic sensing and manual override in real-time:

<video src="https://github.com/user-attachments/assets/211424d3-3494-4b58-908b-b3eedd95ea51" controls="controls" style="max-width: 100%; height: auto;">
  Your browser does not support the video tag.
</video>

---

## 🚀 How It Works

### 1. Temperature Sensing
At the core of the system is the **LM35 temperature sensor**, which produces an analog voltage directly proportional to the surrounding temperature ($10mV/°C$). This analog signal is read by the microcontroller through its built-in **Analog-to-Digital Converter (ADC)**.

### 2. Speed Control (PWM)
Based on the measured temperature, the microcontroller generates a **Pulse Width Modulation (PWM)** signal to drive the fan. 
* **High Temp:** PWM duty cycle increases $\rightarrow$ Faster fan speed.
* **Low Temp:** PWM duty cycle decreases $\rightarrow$ Slower fan speed/Energy saving.

### 3. Manual Override & UI
To enhance usability, the system includes a **manual control mode** via a potentiometer. 
* **Override Switch:** Allows seamless toggling between automatic and manual operation.
* **LED Indicators:** Provide real-time visual feedback for Low, Medium, and High temperature ranges.

---

## 🛠️ Technical Specifications

| Component | Function |
| :--- | :--- |
| **Microcontroller** | System Brain (Processing ADC & PWM) |
| **LM35** | Analog Temperature Sensing |
| **Potentiometer** | Manual Speed Input |
| **DC Fan** | Cooling Actuator |
| **LEDs** | Visual Status Indicators |

---

## 📂 Applications
This project demonstrates an effective integration of sensing and control, making it suitable for:
* **Smart Homes:** Automated climate control.
* **Embedded Systems Learning:** Practical application of ADC and PWM.
* **Energy Efficiency:** Intelligent cooling solutions that reduce power waste.

---
