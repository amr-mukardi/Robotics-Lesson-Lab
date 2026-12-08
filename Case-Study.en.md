<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Robotics-Lesson-Lab-Dark.svg">
    <img src="Robotics-Lesson-Lab-Light.svg" alt="Robotics Lesson Lab cover" width="100%">
  </picture>
</p>

# Robotics Lesson Lab
## Turning a theoretical robotics topic into an interactive lesson

**[العربية](Case-Study.ar.md)** · [README](README.md) · [PDF](Robotics-Lesson-Lab-Case-Study.en.pdf)

**Live Demo:** [https://robotics-lesson-lab.vercel.app](https://robotics-lesson-lab.vercel.app)

### Portfolio card

**Robotics Lesson Lab** is a bilingual interactive lesson that transforms an introductory robotics topic into a hands-on learning experience. Learners explore robot components, step through the Sense–Think–Act cycle, experiment with simulated sensors, answer quick concept checks, and apply their understanding through visual programming challenges and a free-play activity.

**My role:** Instructional design · Learning activity design · UX/UI design · Front-end development · Interactive simulation · Arabic–English localisation.

**Technologies:** HTML5 · CSS3 · Vanilla JavaScript · SVG · Web Speech API · Web Audio API · LocalStorage.

---

## The challenge

A conventional lesson about robotics can become a list of definitions: sensor, controller, actuator, program. Those definitions are important, but learners may struggle to understand how the parts work together or how a program changes a robot's behaviour.

## The design response

I reorganised the topic as a short learning journey that moves from explanation to observation, experimentation, practice and creation:

1. **Concept introduction:** Explain what a robot is and introduce its key components.
2. **Visual explanation:** Let learners advance through the Sense–Think–Act cycle and see the role of each stage.
3. **Hands-on sensor experiment:** Learners choose touch, distance or light, change the input, and run the experiment. The lesson displays the sensor reading, the condition evaluated by the program, and the resulting robot action.
4. **Formative check:** Three short questions provide immediate feedback and a brief explanation, rather than simply marking an answer right or wrong.
5. **Applied coding:** Twelve challenges gradually introduce movement, turns, sensor conditions, loops and debugging.
6. **Open practice:** A free-play space lets learners construct and test their own block sequence.

## Interaction and learning details

- **Predict before running:** Learners are prompted to think about the outcome before watching the simulation.
- **Step-by-step feedback:** The robot moves through the grid while the active program block and sensor feedback are shown.
- **Meaningful sensor practice:** The touch, light and distance challenges each require the relevant sensor condition, rather than merely mentioning the sensor in the instructions.
- **Debugging as learning:** Incorrect routes and collisions become visible opportunities to inspect and revise a program.
- **Bilingual access:** The lesson supports Arabic RTL and English LTR layouts.

## My contribution

I developed the lesson concept and instructional sequence, translated the content into interactive activities, designed the interface and bilingual content, and implemented the programming workspace and browser-based simulation.

## Technical implementation

The lesson is delivered as one self-contained HTML file using HTML5, CSS3 and vanilla JavaScript. SVG is used for embedded visual elements; the Web Audio API generates optional sound effects; the Web Speech API provides read-aloud support when available; and LocalStorage keeps progress in the current browser. No framework, backend or external asset dependency is required.

## What this work demonstrates

- Converting abstract theory into observable and testable learning activities.
- Combining concise explanation, interactive visualisation, experimentation, formative questions, game-like challenges and open practice.
- Designing feedback that helps learners understand why an outcome happened.
- Connecting a lesson objective to the learner's actual actions in the simulation.
- Creating a bilingual learning interface with support for both reading directions.

## Scope

This project is intentionally presented as **one interactive lesson**, not a full learning platform. Robot movement and sensor readings are simulated in the browser. The lesson has no teacher account system, class roster, cloud synchronisation or connection to physical robotics hardware.
