<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/covers/cover-dark.png">
  <img alt="Robotics Lesson Lab" src="assets/covers/cover-light.png">
</picture>

# Robotics Lesson Lab

A bilingual (English / Arabic) interactive lesson about how robots sense, think and act. Learners read a short explanation, test sensors, then solve block-programming challenges.

**[Live Demo](https://robotics-lesson-lab.vercel.app/)** · [Case Study](docs/Case-Study.md) · [النسخة العربية](#العربية)

## Features

- 12 coding challenges across 3 worlds: first steps, sensor experiments, loops and debugging
- Touch, distance and light sensor experiments
- Robot Builder: choose sensors, controller and actuators
- Block programming with a free experiment sandbox
- Quick quiz, key terms, badges and a certificate with the student’s name
- English and Arabic with RTL layout, light and dark themes, sound and read-aloud

## Screenshots

### Home page

| | Light | Dark |
|---|---|---|
| **English, desktop** | ![](assets/screenshots/desktop/home-en-light.png) | ![](assets/screenshots/desktop/home-en-dark.png) |
| **Arabic, desktop** | ![](assets/screenshots/desktop/home-ar-light.png) | ![](assets/screenshots/desktop/home-ar-dark.png) |

| EN · Light | EN · Dark | AR · Light | AR · Dark |
|---|---|---|---|
| <img src="assets/screenshots/mobile/home-en-light.png" width="200"> | <img src="assets/screenshots/mobile/home-en-dark.png" width="200"> | <img src="assets/screenshots/mobile/home-ar-light.png" width="200"> | <img src="assets/screenshots/mobile/home-ar-dark.png" width="200"> |

### Inside the lesson

| Challenges | Mission | Robot Builder | Free experiment |
|---|---|---|---|
| <img src="assets/screenshots/mobile/challenges-en-light.png" width="200"> | <img src="assets/screenshots/mobile/mission-en-light.png" width="200"> | <img src="assets/screenshots/mobile/robot-builder-en-light.png" width="200"> | <img src="assets/screenshots/mobile/free-experiment-en-light.png" width="200"> |

Desktop versions of these screens are in [`assets/screenshots/desktop`](assets/screenshots/desktop).

## Run locally

No build step and no dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

The project is static, so it deploys to Vercel with no build step: import the repository and keep the defaults (Framework Preset: Other, no build command, no output directory). `vercel.json` adds clean URLs, security headers and caching for `assets/`.

## Tech

HTML, CSS and vanilla JavaScript in a single file. Progress is saved in the browser with `localStorage`. Sound uses the Web Audio API and read-aloud uses the Web Speech API, so available voices depend on the device.

## Project structure

```
robotics-lesson-lab/
├── index.html              # the whole lesson (HTML, CSS, JavaScript)
├── 404.html                # custom not-found page
├── site.webmanifest        # web app manifest
├── robots.txt
├── sitemap.xml
├── vercel.json             # clean URLs, security and cache headers
├── assets/
│   ├── icons/              # favicon (svg, ico, png), Apple touch icon, PWA icons
│   ├── og/                 # Open Graph / Twitter share image (1200×630)
│   ├── covers/             # README covers, light and dark
│   └── screenshots/        # desktop/ and mobile/, EN · AR, light · dark
├── docs/
│   └── Case-Study.md
├── CHANGELOG.md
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
