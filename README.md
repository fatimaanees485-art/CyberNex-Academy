# CyberNex-Academy[README.md](https://github.com/user-attachments/files/35983764/README.md)
# CyberNEX_Acedemy — Modern Cybersecurity Learning Platform

**Project Type:** University Web Technologies Project  
**Project Developers:**  
1. **Amanullah Rahu** (Project Developer)  
2. **Anees Fatima** (Project Developer)  

---

## 1. Project Introduction
**CyberNEX_Acedemy** is a complete, interactive, frontend-only cybersecurity learning platform built using semantic **HTML5**, modern **CSS3**, and modular **Vanilla JavaScript**. It is designed to teach university and introductory IT students the core pillars of defensive cybersecurity, network protection, ethical assessment boundaries, web application security, cryptography, malware defense, digital forensics, cloud security, incident response, and digital privacy.

---

## 2. Key Platform Features
- **Interactive Learning Hub (`learn.html`):** 6 structured foundational cybersecurity modules with completion tracking and a 16-term real-time searchable cybersecurity glossary.
- **10 Complete Cybersecurity Courses (`courses.html`):** Full study modules featuring learning objectives, multi-part topic breakdowns, terminology tables, safe defensive scenarios, and real-time search/filtering by difficulty and completion status.
- **100 Multiple-Choice Questions (`quiz.html`):** Exactly 10 verified MCQs per course (100 total) with 4 options each, question-dot navigation, input validation, accurate grading, and detailed educational explanations.
- **Strict 80% Certificate Eligibility Rule (`certificate.html`):** Only students scoring **8/10, 9/10, or 10/10 (>= 80%)** unlock a course certificate. Scores of 0/10 through 7/10 do not unlock certificates, and editing URL query parameters cannot bypass verification.
- **Single-Page A4 Landscape Printable Certificate:** Features a navy-and-gold double border, recipient full name, exact course title, quiz score, stable Reference ID, completion date, and two distinct virtual developer signatures (**Amanullah Rahu** and **Anees Fatima**).
- **Personalized Student Dashboard (`dashboard.html`):** Dynamically calculates started courses, completed courses, average quiz scores, overall completion percentage, earned certificates, and recent learning activity per user.

---

## 3. Technology Stack & Restrictions Followed
- **HTML5:** Semantic structure, accessible form labels, ARIA live regions.
- **CSS3:** Custom properties, CSS Grid/Flexbox, responsive breakpoints, and `@page { size: A4 landscape; }` print media stylesheets.
- **Vanilla JavaScript:** Modular ES6+ scripts with zero external frameworks, no Node.js requirement, no backend database, and no paid APIs.
- **Client-Side Persistence:** `LocalStorage` and `SessionStorage` with per-user isolated keys and graceful JSON error recovery.

---

## 4. Folder Structure
```text
CyberNEX_Acedemy/
├── index.html
├── login.html
├── signup.html
├── dashboard.html
├── learn.html
├── courses.html
├── quiz.html
├── certificate.html
├── css/
│   ├── style.css
│   ├── auth.css
│   ├── dashboard.css
│   ├── learning.css
│   ├── quiz.css
│   └── certificate.css
├── js/
│   ├── data.js
│   ├── auth.js
│   ├── app.js
│   ├── learning.js
│   ├── courses.js
│   ├── quiz.js
│   ├── progress.js
│   └── certificate.js
├── assets/
│   ├── images/
│   └── icons/
├── docs/
│   ├── project-report.md
│   └── testing-checklist.md
└── README.md
