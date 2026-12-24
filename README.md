# 1.5V-to-9V DC-DC Voltage Booster Prototype (BD139)

[![YouTube Short](https://img.shields.io/badge/YouTube%20Short-Video-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/shorts/NziSlAwb8mY)
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg?style=flat)](LICENSE)

## Overview
A point-to-point (dead-bug) DC-DC voltage booster prototype powered by a 1.5V AA cell, using a BD139 transistor, a hand-wound ferrite toroid inductor, a 1N4007 diode, and filtering capacitors, probed on a digital multimeter.

- **Video Demonstration:** [YouTube Short (@TinkerVolt)](https://www.youtube.com/shorts/NziSlAwb8mY)
- **Bill of Materials:** [BOM.md](BOM.md)

## Photos
| Full Setup | Circuit Close-Up | Working Output |
| --- | --- | --- |
| <img src="dc-dc-booster_setup.jpg" width="220" alt="Full setup" /> | <img src="dc-dc-booster_circuit.jpg" width="220" alt="Circuit close-up" /> | <img src="dc-dc-booster_output.jpg" width="220" alt="Working output" /> |

## Components Used
- 1.5V AA battery (Eveready)
- BD139 NPN transistor (TO-126)
- Wound ferrite toroid inductor (12–15 turns)
- 1N4007 diode
- Electrolytic capacitors (220uF 16V, 470uF 16V)
- 22Ohm resistor
- L7809 regulator (shown in parts list)
- Digital multimeters for probing

## Working
1. The BD139 transistor switches current through the hand-wound ferrite toroid inductor from the 1.5V AA cell.
2. Inductive flyback pulses are rectified by the diode and smoothed by the output capacitors.
3. Bench testing shows multimeter probing of the boosted DC output.
