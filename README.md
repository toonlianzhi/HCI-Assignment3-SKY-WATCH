# SKY WATCH — Pixel Vigilance Lab

**HCI Assignment 3 | Autumn 2026 | Version 1.2**

## 1. Project Overview

SKY WATCH is a gamified Psychomotor Vigilance Test (PVT) prototype designed as a first-person pixel-art fighter aircraft game. It aims to improve user engagement through contextualized interaction while measuring sustained attention and reaction-time performance.

## 2. Live Prototype

[Play SKY WATCH](https://toonlianzhi.github.io/HCI-Assignment3-SKY-WATCH/)

The game runs directly in a web browser without requiring installation or registration. A desktop computer with a mouse is recommended.

## 3. How to Play

1. Start the three-minute patrol mission.
2. Observe the sky from the aircraft cockpit.
3. Click on enemy aircraft as quickly as possible when they appear.
4. Avoid firing when no aircraft is present.
5. Review the performance summary after completing the mission.
6. Download the experimental data as a CSV file.

## 4. Experimental Mechanics

| Parameter | Setting |
|---|---|
| Session duration | 180 seconds |
| Random stimulus interval | 1–3 seconds |
| Stimulus | Approaching enemy aircraft |
| Response method | Mouse click |
| Reaction-time unit | Milliseconds |
| False-start threshold | RT < 100 ms or premature input |
| Lapse threshold | RT ≥ 500 ms |
| Timeout | 6,000 ms |
| Data export | Excel-compatible CSV |

## 5. Interactive Design

- First-person pixel-art cockpit
- Randomized enemy aircraft locations
- Approaching target animations
- Immediate reaction-time feedback
- Pixel-art explosion effects
- Single red warning flash for premature firing
- Double red warning flash for timeout and wingman intervention
- End-of-session PVT performance summary

## 6. HCI Concepts

The prototype incorporates gamification, visual search, cognitive load, and Fitts's Law into a PVT-based interactive environment.

The simplified cockpit reduces unnecessary visual distractions, while contextualized feedback transforms incorrect responses into meaningful game events.

## 7. Research Considerations

Unlike a conventional PVT, SKY WATCH requires visual search, cursor movement, and target acquisition. Therefore, the recorded reaction times include additional perceptual and motor components and should not be interpreted as directly equivalent to conventional PVT measurements.

The six-second timeout is a game-specific design parameter rather than a universal PVT standard.

## 8. Technical Implementation

- HTML5
- CSS
- JavaScript
- Canvas API
- Performance API
- GitHub Pages

All game components are integrated into `index.html`. No external libraries or backend servers are required.

Experimental data is processed locally in the browser and can be exported as a CSV file.

## 9. Repository Structure

- `index.html` — Complete source code for SKY WATCH V1.2
- `README.md` — Project documentation

## 10. Version History

- V1.0 — Initial functional prototype
- V1.1 — Enhanced aircraft approach animation and timeout warning
- V1.2 — Added premature-firing warning feedback
