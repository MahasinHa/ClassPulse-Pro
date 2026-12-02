# ClassPulse Pro — Smart Classroom Engagement & Analytics Platform

**Course:** Introduction to Software Engineering (130158) — Ariel University  
**Base Assignment:** Ex2 (Designing a Complex System)  
**Author:** Mahasin Hamood  
**Live Prototype (Ex2 Baseline):** [ClassPulse Demo](https://mahasinha.github.io/ClassPulse-Ex2/demo/)

---

## 1. Product Vision & Overview
**ClassPulse Pro** evolves the initial Ex2 prototype into a production-ready, end-to-end SaaS platform for university lecturers. It solves the challenge of passive large-hall lectures by combining automated computer-vision attendance tracking, real-time anonymous micro-polls (KISS), and AI-driven lecture synthesis into a single unified dashboard.

---

## 2. Product Specifications (Productization Goals)
* **Smart CV Attendance Engine:** Automated student headcount from classroom photos using tiled/grid inference (SAHI approach) to accurately detect distant faces in large auditoriums without manual threshold tuning, paired with automatic face-blurring for student privacy.
* **Persistent Multi-Course Backend:** Transitioning from client-side session state to a cloud database (Supabase/Firebase) supporting lecturer accounts, course management, and persistent lecture histories.
* **Frictionless Student Access (QR Flow):** Instant QR code generation per lecture session, allowing students to submit KISS feedback and questions from mobile devices without installation.
* **AI Lecture Synthesis & Reporting:** Automated summarization of lecture recordings/transcripts alongside student sentiment analysis, exportable as a structured **PDF Lecture Report**.

---

## 3. Development Roadmap & Milestones (4-Week Plan)

### Milestone 1: Computer Vision Optimization & Privacy (Week 1)
- [ ] Implement image tiling/grid slicing to improve small-face detection accuracy in large lecture halls.
- [ ] Add automated confidence calibration to eliminate manual threshold adjustments.
- [ ] Implement an optional **Privacy Blur** filter over detected faces post-count.

### Milestone 2: Cloud Persistence & Student QR Workflow (Week 2)
- [ ] Integrate cloud database storage for courses, lectures, attendance logs, and KISS poll responses.
- [ ] Build a dynamic QR code generator for live lecture sessions.
- [ ] Create a mobile-responsive student submission view linked to the active session ID.

### Milestone 3: Analytics Dashboard & PDF Export (Week 3)
- [ ] Develop historical attendance and engagement trend charts across semester weeks.
- [ ] Build a one-click **Export Lecture Report (PDF)** generator combining attendance metrics, AI video/text summaries, and top student questions.

### Milestone 4: Field Testing, Polish & Final Demo (Week 4)
- [ ] Conduct live classroom testing at Ariel University to benchmark CV accuracy and gather real metrics.
- [ ] Deploy the production build via GitHub Pages / cloud hosting.
- [ ] Record a comprehensive 2-minute product walkthrough video and finalize documentation.
