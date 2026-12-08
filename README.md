<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Robotics-Lesson-Lab-Dark.svg">
    <img src="Robotics-Lesson-Lab-Light.svg" alt="Robotics Lesson Lab cover" width="100%">
  </picture>
</p>

# Robotics Lesson Lab

A bilingual (Arabic / English) interactive lesson that turns an introductory robotics topic into a hands-on learning experience. Learners explore robot components, step through the **Sense → Think → Act** cycle, experiment with simulated sensors, answer quick concept checks, and then apply what they learned through visual programming challenges and a free-play activity.

> **Scope:** this project is intentionally **one interactive lesson**, not a full learning platform. Robot movement and sensor readings are simulated in the browser.

**Live Demo:** [https://robotics-lesson-lab.vercel.app](https://robotics-lesson-lab.vercel.app)

**Case study:** [English](Case-Study.en.md) ([PDF](Robotics-Lesson-Lab-Case-Study.en.pdf)) · [العربية](Case-Study.ar.md) ([PDF](Robotics-Lesson-Lab-Case-Study.ar.pdf))

---

## Highlights

- **Concept → experiment → practice → creation:** a short learning journey rather than a list of definitions.
- **Sense–Think–Act walkthrough:** a visual, step-by-step explanation of how a robot works.
- **Sensor lab:** choose a touch, distance or light sensor, change the input, and see the reading, the condition the program evaluates, and the robot's resulting action.
- **Formative check:** three short questions with immediate feedback and a brief explanation.
- **12 coding challenges:** block-based programming that gradually introduces movement, turns, sensor conditions, loops and debugging.
- **Free-play space:** build and test your own block sequence.
- **Bilingual:** Arabic (RTL) and English (LTR) layouts.
- **Light and dark themes**, optional sound effects, and read-aloud support where the browser provides it.

## Getting started

No installation or build step is needed.

1. Download or clone this repository.
2. Open `Robotics-Lesson-Lab.html` in a modern web browser, or try the [Live Demo](https://robotics-lesson-lab.vercel.app).

The lesson is a single, self-contained HTML file and works offline.

## Technologies

| Area | Technology |
| --- | --- |
| Structure & styling | HTML5, CSS3 |
| Logic & simulation | Vanilla JavaScript (no framework) |
| Graphics | Inline SVG |
| Sound effects | Web Audio API |
| Read-aloud | Web Speech API (when supported by the browser) |
| Progress | LocalStorage (per browser) |

## Project structure

```text
Robotics-Lesson-Lab/
├── Robotics-Lesson-Lab.html        # The complete lesson (HTML, CSS, JS, SVG)
├── Robotics-Lesson-Lab-Dark.svg    # Cover image (dark)
├── Robotics-Lesson-Lab-Light.svg   # Cover image (light)
├── README.md                       # This file
├── Case-Study.en.md                # Case study (English)
├── Case-Study.ar.md                # Case study (Arabic)
├── Robotics-Lesson-Lab-Case-Study.en.pdf   # Case study PDF (English)
└── Robotics-Lesson-Lab-Case-Study.ar.pdf   # Case study PDF (Arabic)
```

## Limitations

- Robot movement and sensor readings are **simulated**; there is no connection to physical robotics hardware.
- No teacher accounts, class rosters or cloud synchronisation.
- Progress is stored locally in the current browser through LocalStorage.
- Read-aloud depends on the browser's Web Speech API support and available voices.

## Credits

Designed and developed by **AMR AL-MUKARDI**.
