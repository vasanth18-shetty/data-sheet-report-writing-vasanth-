Sure — here’s a well-structured **datasheet-based report** for **both topics** (you can choose either one for submission).

---

# **REPORT ON L293D MOTOR DRIVER IC**

---

## **1. Introduction**

The **L293D** is a popular **motor driver IC** used to control the direction and speed of DC motors and stepper motors in robotics and embedded systems. It acts as an interface between low-current control signals (from microcontrollers like Arduino, Raspberry Pi, etc.) and high-current loads such as motors.

---

## **2. Basic Specifications (from Datasheet)**

| Parameter                     | Description             |
| ----------------------------- | ----------------------- |
| Supply Voltage (Vcc1 – Logic) | 4.5V – 5.5V             |
| Supply Voltage (Vcc2 – Motor) | 4.5V – 36V              |
| Output Current (per channel)  | 600 mA (max 1.2A peak)  |
| Input Logic Voltage           | TTL Compatible          |
| Enable Pins                   | Active HIGH             |
| Internal Diodes               | For Back-EMF Protection |
| Package                       | 16-pin DIP / SOIC       |

---

## **3. Internal Architecture and Working Principle**

The L293D consists of **two H-Bridge circuits**, which can independently control **two DC motors**.

### **H-Bridge Configuration**

An **H-Bridge** is a circuit that allows a voltage to be applied across a load in either direction.
It consists of **four switches (transistors)** arranged in an ‘H’ pattern.
By turning ON specific pairs of transistors, the current through the motor can be reversed — changing the motor’s rotation direction.

| Input A | Input B | Output  | Motor Direction  |
| ------- | ------- | ------- | ---------------- |
| 1       | 0       | Forward | Clockwise        |
| 0       | 1       | Reverse | Counterclockwise |
| 0       | 0 or 1  | 1       | Stop / Brake     |

---

## **4. ICs Used in L293D**

The L293D integrates **Darlington transistor pairs** and **clamp diodes** for each channel.
It uses **bipolar transistors** in a totem-pole configuration to handle higher current loads than standard logic circuits.

* **Logic Section:** Operates at 5V, compatible with TTL logic levels.
* **Driver Section:** Uses higher voltage (up to 36V) for motor supply.
* **Protection Diodes:** Protect the IC from voltage spikes caused by motor back-EMF.

---

## **5. Pulse Width Modulation (PWM) Control**

PWM is used to control the **speed** of the DC motor.

* The **Enable pins (EN1, EN2)** act as PWM control inputs.
* By applying a PWM signal from a microcontroller to the enable pin, the motor’s effective voltage is varied.
* **Duty cycle** of the PWM determines the average voltage → thus, motor speed.

---

## **6. Pin Configuration**

| Pin   | Name | Description                                        |
| ----- | ---- | -------------------------------------------------- |
| 1     | EN1  | Enable for Motor 1 (active HIGH, can be PWM input) |
| 2     | IN1  | Logic input 1                                      |
| 3     | OUT1 | Motor 1 terminal                                   |
| 4,5   | GND  | Ground                                             |
| 6     | OUT2 | Motor 1 terminal                                   |
| 7     | IN2  | Logic input 2                                      |
| 8     | Vcc2 | Motor supply voltage                               |
| 9     | EN2  | Enable for Motor 2                                 |
| 10    | IN3  | Logic input 3                                      |
| 11    | OUT3 | Motor 2 terminal                                   |
| 12,13 | GND  | Ground                                             |
| 14    | OUT4 | Motor 2 terminal                                   |
| 15    | IN4  | Logic input 4                                      |
| 16    | Vcc1 | Logic supply (5V)                                  |

---

## **7. Applications**

* Robotics (controlling wheels, arms)
* Line-following and obstacle-avoiding robots
* Stepper motor drivers
* Automation systems

---

## **8. Advantages**

* Dual H-Bridge on a single chip
* Built-in back-EMF diodes
* TTL logic compatibility
* Compact and cost-effective

---

## **9. Limitations**

* Limited current handling (600mA continuous)
* Generates heat at higher loads
* Not suitable for large motors

---

# **Alternative Report: MQ-135 Gas Sensor**

---

## **1. Introduction**

The **MQ-135** is an **air-quality gas sensor** used to detect various harmful gases such as **ammonia (NH₃), nitrogen oxides (NOₓ), alcohol, benzene, smoke, and carbon dioxide (CO₂)**. It provides an analog output corresponding to the gas concentration in ppm (parts per million).

---

## **2. Sensor Specifications (from Datasheet)**

| Parameter               | Value                    |
| ----------------------- | ------------------------ |
| Power Supply            | 5V DC                    |
| Heater Voltage (VH)     | 5V ± 0.2V AC/DC          |
| Load Resistance (RL)    | 10 kΩ (adjustable)       |
| Sensing Resistance (Rs) | 30kΩ – 200kΩ (clean air) |
| Heater Consumption      | < 800 mW                 |
| Concentration Range     | 10 – 1000 ppm            |

---

## **3. Working Principle**

The MQ-135 operates on the **chemiresistor principle**:

* The sensor element (SnO₂ – tin dioxide) changes its resistance when exposed to certain gases.
* The change in resistance is converted into a voltage signal across the load resistor (RL).
* Higher gas concentration → lower resistance (Rs).

---

## **4. Calibration**

Calibration is required to determine the **ratio Rs/R₀**, where:

* **Rs** = sensor resistance at given gas concentration
* **R₀** = sensor resistance in clean air

Datasheet provides a logarithmic relationship between **Rs/R₀** and **ppm** for different gases.
Using the curve, the sensor can be calibrated for a specific gas (e.g., CO₂, NH₃, Alcohol, etc.).

---

## **5. Freundlich Absorption Theorem**

The gas adsorption follows the **Freundlich isotherm**, which states:

[
\frac{Rs}{R_0} = a \times (C)^{-b}
]

Taking logarithm on both sides:

[
\log\left(\frac{Rs}{R_0}\right) = \log(a) - b \log(C)
]

This gives a **straight-line graph** on a log–log scale, where:

* **C** = Gas concentration (ppm)
* **Rs/R₀** = Sensor resistance ratio
* **Slope (−b)** indicates sensitivity
* **Intercept (a)** indicates calibration constant

### **Graph Description**

* X-axis: log(Gas Concentration)
* Y-axis: log(Rs/R₀)
* Each gas (CO₂, NH₃, Benzene, etc.) has its own line.

---

## **6. Applications**

* Indoor air quality monitoring
* Environmental pollution measurement
* Smart home air sensors
* Industrial safety systems

---

## **7. Advantages**

* Sensitive to multiple gases
* Low-cost and easy to interface with Arduino
* Analog output proportional to concentration

---

## **8. Limitations**

* Requires pre-heating (24–48 hours for stabilization)
* Non-selective (detects multiple gases)
* Needs periodic calibration

---

# ✅ **Conclusion**

Both the **L293D** and **MQ-135** are versatile and widely used components in embedded systems and IoT projects.

* **L293D** enables efficient motor control through **H-Bridge** and **PWM** principles.
* **MQ-135** provides accurate gas detection based on **resistive sensing** and follows the **Freundlich adsorption theorem** for calibration.

---

Would you like me to format this report into a **ready-to-submit Word or PDF document** (with diagrams like H-Bridge schematic or Freundlich graph)?
