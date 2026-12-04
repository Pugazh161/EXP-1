## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | PUGAZH R| **Reg. No.:** | 26019319|
|---|---|---|---|
| **Date:** |4/3/26 | **Batch / Section:** | |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram
<img width="1600" height="1120" alt="image" src="https://github.com/user-attachments/assets/c6ceb75f-a843-4be6-b139-92af05386952" />




**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="1600" height="1238" alt="image" src="https://github.com/user-attachments/assets/bec27930-3c30-4cf3-8ac6-72580a0af660" />




**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1044" height="555" alt="image" src="https://github.com/user-attachments/assets/0958a8e3-beaa-468e-9500-e67e054d08f3" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1059" height="553" alt="image" src="https://github.com/user-attachments/assets/64fe4bb5-5027-43d0-b571-332ceb4b31d3" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |100 |16.68 |27.8 |55.6 |100.05 |
| pratical |100 |16.7 |27.8 |55.5 |100 |


### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| theoritical |100 |52.63 |-1.48 |1.85 |0.56 | 52.63|
| practical |100 | 52.6 |1.58 |1.05 |0.53 |52.6 |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1536" height="1158" alt="image" src="https://github.com/user-attachments/assets/458bf71f-82b3-4bef-a434-6102779c283e" />
<img width="1536" height="929" alt="image" src="https://github.com/user-attachments/assets/3f8e7b9d-f323-4cc0-a9ad-1b0ce6e7c6d5" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1536" height="1238" alt="image" src="https://github.com/user-attachments/assets/d368e619-aad7-4a0e-8b8d-2420630baf08" />
<img width="1536" height="1309" alt="image" src="https://github.com/user-attachments/assets/d2d16da1-1d9f-48ba-a454-d8a01bea90b9" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
