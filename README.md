# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1360" height="640" alt="line_regulation_circuit" src="https://github.com/user-attachments/assets/6b2f5988-8632-41a4-aafb-36e3e3fe6f80" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1360" height="640" alt="load_regulation_circuit" src="https://github.com/user-attachments/assets/97efc501-0578-4475-acfd-8254ee5abc9f" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1182" height="652" alt="Screenshot 2026-11-30 192231" src="https://github.com/user-attachments/assets/6ae5b2de-ad50-4926-9b7f-f1b303f7bb70" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1225" height="727" alt="Screenshot 2026-11-30 192322" src="https://github.com/user-attachments/assets/17c9a3e0-7ebf-4050-85c5-4eedb7a042b5" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 50 Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |6 |1.20 |
| 2 |8 |1.60 |
| 3 |10 |2.00 |
| 4 |12 |2.40 |
| 5 |14 |2.80 |
| 6 |16 |3.20 |
| 7 |18 |3.60 |
| 8 |20 |4.00 |

### B. Load regulation (Vin = 20 V, constant)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |1000 |6.29 |
| 2 |800 |6.29 |
| 3 |600 |6.29 |
| 4 |400 |6.28 |
| 5 |300 |6.28 |
| 6 |200 |6.27 |
| 7 |150 |6.26 |
| 8 |100 |6.22 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1360" height="880" alt="model_graph" src="https://github.com/user-attachments/assets/b58080e1-495a-49a2-acca-9f7dcab143e2" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1360" height="880" alt="model_graph_load" src="https://github.com/user-attachments/assets/f898dd50-154f-43b5-85c6-1106df4a1bf4" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
