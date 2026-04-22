Single-Axis Analog Solar Tracker
This project is an analog control system designed to automatically orient a solar panel toward the strongest light source. It uses Light Dependent Resistors (LDRs) and Operational Amplifiers (Op-Amps) to drive a motor without the need for a microcontroller.

System Overview
The circuit compares the light levels between two LDRs. If one LDR receives more light than the other, the circuit creates a voltage difference that triggers an H-Bridge motor driver to rotate the panel until the light levels are balanced.

Components Used
Sensors: 2x LDRs (Light Dependent Resistors) used as a bridge to detect light position.

Comparators/Error Amplifiers: LM324 Quad Op-Amp (U1 and U2).

Motor Driver: L298N H-Bridge Dual Bridge Driver (U3) to handle the motor's current and direction.

Actuator: DC Motor (representing the solar panel tracker arm).

Feedback/Tuning: Potentiometers (RV1, RV2) to calibrate sensitivity and reference voltages.

Signal Processing: Diodes (1N4148) and resistors for signal rectification and stability.

How it Works
Light Detection: The two LDRs are mounted with a divider between them. When the sun moves, one LDR falls into shadow while the other remains in the light.

Differential Comparison: The LM324 Op-Amps compare the voltage levels from both LDRs. The difference between these voltages represents the "error" (how far off-center the sun is).

Signal Amplification: The circuitry processes this error signal to determine which direction the motor needs to turn.

Motor Drive: The output signals are sent to the L298 motor driver.

If the left LDR has more light, the motor turns clockwise.

If the right LDR has more light, the motor turns counter-clockwise.

When both LDRs receive equal light, the error voltage is zero, and the motor stops.

Monitoring: The circuit includes virtual voltmeters and an oscilloscope to monitor the signal balance and motor output in real-time.

Connection Map
