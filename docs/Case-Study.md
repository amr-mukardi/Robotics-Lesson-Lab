# Case Study: Robotics Lesson Lab

**Designer and developer:** AMR AL-MUKARDI · **[Live Demo](https://robotics-lesson-lab.vercel.app/)** · [النسخة العربية](#دراسة-الحالة)

## Overview

Robotics Lesson Lab is a bilingual, browser-based lesson for beginners. It introduces one core idea, the robot loop of **sense, think and act**, and then lets learners apply it without any physical hardware.

## The challenge

Robotics is hands-on, but kits are not always available, and reading definitions does not show how a sensor changes what a robot does. The design goal is to make that cause and effect visible and safe to experiment with.

## Learning objectives

By the end of the lesson, learners should be able to:

1. Explain the roles of sensors, controllers and actuators.
2. Describe how a robot senses and responds.
3. Build a program from a sequence of blocks.
4. Use a sensor condition and a repeat instruction.
5. Predict a result, then find and fix an error.

## Learning journey

| Stage | What the learner does |
|---|---|
| Explore | Reads a short explanation of the robot loop and its parts |
| Experiment | Changes what a sensor detects and watches the decision change |
| Check | Answers three questions with immediate explanations |
| Build | Chooses the robot’s sensor, controller and actuator |
| Practise | Solves 12 block-programming missions |
| Create | Tests own ideas in the free experiment grid |

## Mission progression

| World | Focus |
|---|---|
| 1. First steps | Moving, turning, first debugging task |
| 2. Sensor experiments | Touch, light and distance conditions, debugging |
| 3. Loops and debugging | Repetition, longer routes, fixing a loop |

Missions unlock in order, so each one builds on the previous.

## Design decisions

- **Predict before running.** Learners are invited to guess where the robot will stop, then compare. The step can be skipped.
- **Errors as information.** Step-by-step execution, sensor readings and three debugging missions encourage learners to trace the cause.
- **Graduated hints.** Each mission offers hints one at a time.
- **Feedback on efficiency.** Stars depend on the number of blocks used.
- **Motivation.** Badges and a certificate with the student’s name mark progress.

## Accessibility and inclusion

- English (default) and Arabic with right-to-left layout
- Light (default) and dark themes
- Responsive layout for phones and desktops
- Read-aloud (depends on the voices on the device), sound toggle and a larger presentation mode

## Technology and privacy

A single HTML file with CSS and vanilla JavaScript, with no build step and no external libraries. Progress and the student’s name stay in the browser’s `localStorage`; there are no accounts or server.

## Limitations and next steps

- The simulation is a simplified grid and does not model real sensor noise or motor behaviour.
- Progress does not sync between devices, and the certificate is not a verified credential.
- A sensible next step is a small classroom trial: compare answers before and after the lesson and observe where learners need help.

---

<div dir="rtl">

## دراسة الحالة

**مختبر درس الروبوتات** درس تفاعلي باللغتين العربية والإنجليزية للمبتدئين، من تصميم وتطوير **عمرو المكردي**.

### التحدي

الروبوتات مجال عملي، لكن الأدوات لا تتوفر دائمًا، وقراءة التعريفات لا تُظهر كيف يغيّر المستشعر سلوك الروبوت. لذلك تجعل التجربة هذه العلاقة مرئية وقابلة للتجريب دون أي عتاد.

### أهداف التعلّم

- شرح وظائف المستشعرات والمتحكم والمشغّلات.
- وصف كيف يستشعر الروبوت ويستجيب.
- بناء برنامج من كتل متسلسلة، واستخدام الشرط والتكرار.
- توقّع النتيجة، ثم اكتشاف الخطأ وتصحيحه.

### رحلة المتعلّم

شرح قصير لحلقة الروبوت، ثم تجربة المستشعرات، ثم ثلاثة أسئلة مع تفسير فوري، ثم بناء الروبوت، ثم ١٢ مهمة في ثلاثة عوالم (الحركة، والمستشعرات، والتكرار وتصحيح الأخطاء)، وأخيرًا التجربة الحرة.

### المميزات

- توقّع مكان توقف الروبوت قبل التشغيل (مع إمكانية التخطي).
- تنفيذ خطوة بخطوة وتلميحات متدرجة.
- نجوم وشارات وشهادة باسم الطالب.
- الإنجليزية والوضع الفاتح افتراضيًا، مع العربية والوضع الداكن.
- يعمل على الجوال والحاسوب، وتبقى البيانات في المتصفح.

### القيود والخطوة التالية

المحاكاة شبكة مبسّطة، ولا تتم مزامنة التقدم بين الأجهزة، والشهادة ليست وثيقة موثّقة. الخطوة المقترحة تجربة صفية صغيرة تقارن إجابات الطلاب قبل الدرس وبعده.

</div>
