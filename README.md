<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-dark.png">
  <img alt="Robotics Lesson Lab" src="assets/cover-light.png">
</picture>

# Robotics Lesson Lab

A bilingual (English / Arabic) interactive lesson about how robots sense, think and act. Learners read a short explanation, test sensors, then solve block-programming challenges.

**[Live Demo](https://robotics-lesson-lab.vercel.app/)** · [Case Study](Case-Study.md) · [النسخة العربية](#العربية)

## Features

- 12 coding challenges across 3 worlds: first steps, sensor experiments, loops and debugging
- Touch, distance and light sensor experiments
- Robot Builder: choose sensors, controller and actuators
- Block programming with a free experiment sandbox
- Quick quiz, key terms, badges and a certificate with the student’s name
- English and Arabic with RTL layout, light and dark themes, sound and read-aloud

## Screenshots

| English | العربية |
|---|---|
| ![Home, English](assets/screenshots/home-en.png) | ![Home, Arabic](assets/screenshots/home-ar.png) |

| Mission | Free experiment | Robot Builder |
|---|---|---|
| ![Mission](assets/screenshots/mission.png) | ![Sandbox](assets/screenshots/sandbox.png) | ![Robot Builder](assets/screenshots/robot-builder.png) |

## Run locally

No build step and no dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Tech

HTML, CSS and vanilla JavaScript in a single file. Progress is saved in the browser with `localStorage`. Sound uses the Web Audio API and read-aloud uses the Web Speech API, so available voices depend on the device.

## Project structure

```
├── index.html
├── assets/
│   ├── cover-light.png
│   ├── cover-dark.png
│   └── screenshots/
├── Case-Study.md
├── LICENSE
└── README.md
```

## العربية

**مختبر درس الروبوتات** تجربة تعليمية تفاعلية باللغتين العربية والإنجليزية، يتعلّم فيها الطالب كيف تستشعر الروبوتات وتفكّر وتتصرّف.

- ١٢ تحديًا برمجيًا موزعة على ٣ عوالم
- تجارب مستشعرات اللمس والمسافة والضوء
- بناء الروبوت وتجربة حرة بالبرمجة بالكتل
- أسئلة سريعة وشارات وشهادة إنجاز

**[رابط المعاينة الحية](https://robotics-lesson-lab.vercel.app/)**

## Author

Designed and developed by **AMR AL-MUKARDI**.

## License

[MIT](LICENSE)
