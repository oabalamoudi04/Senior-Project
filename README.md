# AI-Powered Exam Generation and Grading System

**Senior Project · Computer Science Department, College of Engineering, Effat University**
Ohoud Alamoudi (S24109009) · Supervisors: Dr. Passent Elkafrawi and Dr. Malak Abdullah

One web platform that **generates, personalizes, secures and grades** exams. The instructor
uploads course material and a rubric, the AI generates the exam, and the instructor reviews
every question before publishing. Students take the exam under a soft lock or a Safe Exam
Browser hard lock; an external grading API grades all question types and writes feedback.
After each exam, every student sees their strengths and weaknesses, and their next exam
mixes easy, moderate and hard questions according to their previous performance.

> **Status:** Senior Project I (analysis, design, adaptive method and UI/UX mock-ups) is complete.
> The application (front end and back end) is built in Senior Project II.

## Features
- AI exam generation from the instructor's own material (count and question types chosen)
- Adaptive exams: easy / moderate / hard questions mixed for each student
- Mandatory instructor review, edit and regeneration before publishing
- Two security levels: soft lock (fullscreen, tab and focus detection, auto-submit) or Safe Exam Browser
- Grading of all question types and feedback through an external grading API, with retries
- Dashboards: grades, feedback, strengths and weaknesses, at-risk students, violation reports
- Saudi PDPL by design: pseudonymous IDs only are sent to external services

## Repository structure
```
docs/       Report, presentation, UML diagrams, UI/UX mock-ups and walkthrough video
analysis/   Performance analysis and adaptive level mix (added next)
backend/    REST API (Senior Project II)
frontend/   React single-page application (Senior Project II)
```

## Prototype walkthrough
A 76-second walkthrough of the UI/UX mock-ups (`docs/prototype_walkthrough.mp4`) follows one
exam end to end: create → review → publish → take under the soft lock → grade → feedback with
strengths and weaknesses. A live demo of the working system follows in Senior Project II.

## Design documents
| Document | File |
|---|---|
| Senior project report | `docs/Senior_Project_Report.pdf` |
| Final presentation | `docs/Final_Presentation.pdf` |
| Use case, sequence, DFD, state, class, ER, architecture diagrams | `docs/diagrams/` |
| UI/UX mock-ups | `docs/mockups/` |
| Prototype walkthrough video | `docs/prototype_walkthrough.mp4` |

## Architecture
Layered modular monolith: React SPA → REST API (Node.js or Python) → PostgreSQL.
The LLM (question generation) and the grading API (grading and feedback) are external
services reached through adapters, so either can be replaced by changing one class.

## Roadmap (Senior Project II)
1. UC1–UC3: authentication, course content, exam generation with three levels
2. UC4–UC6: review and publishing, exam taking, soft and hard lock
3. UC7: grading API integration with retry queue
4. UC8–UC9: dashboards with performance analysis
5. Testing (TC01–TC27), usability pilot (SUS ≥ 68), live demo video
