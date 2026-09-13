# Biochemistry Graduate Programs — Student Portal

> **Official Student Portal & Academic Process Guide**  
> Department of Biochemistry, Faculty of Science, Mahidol University  
> Hosted statically via **GitHub Pages**.

---

## 📌 Overview

The **Student Portal** is a static web application designed to guide graduate students (both Master's and Doctoral candidates) through their academic journey from initial admission to final graduation.

It acts as a centralized knowledge base, interactive checklist, and resource hub providing step-by-step instructions, administrative timelines, forms, and official university guidelines.

---

## 🚀 Key Features & Structure

The portal is organized into two primary learning pathways plus supporting resources:

```
Student-Portal/
├── index.html                      # Main landing portal & entry point
├── styles.css                      # Global design system & theme tokens
├── analytics.js                    # Google Analytics (GA4) tracking script
│
├── new-students/                   # Pathway 1: Admission to Onboarding
│   ├── admission-process.html      # Application steps, timelines, requirements
│   ├── account-activation.html     # Mahidol internet account & email setup
│   ├── check-in.html               # Registration, student card, visa guide
│   ├── scholarships.html           # Available scholarships & financial support
│   └── study-plans.html            # Coursework roadmaps (M.Sc. & Ph.D.)
│
├── current-students/               # Pathway 2: Enrolled Study to Graduation
│   ├── course-timetable.html       # Class schedules & course registration
│   ├── eng-score-submission.html   # English exit exam criteria & submission
│   ├── publish-research.html       # Research publication & journal criteria
│   ├── education-proof.html        # Requesting transcripts & cert letters
│   ├── eform-submission-guide.html # Mahidol Graduate School e-Form guide
│   ├── graduation.html             # Final graduation checklist & ceremony
│   │
│   ├── thesis-process.html         # Master thesis navigation hub
│   └── thesis-process/             # Sub-steps of the thesis milestone
│       ├── ethics.html             # Research ethics approval
│       ├── gr1.html                # Thesis proposal appointment (GR.1)
│       ├── gr2.html                # Thesis proposal examination (GR.2)
│       ├── thesis-progress.html    # Semester progress report (GR.48)
│       ├── gr49.html               # Defense committee appointment (GR.49)
│       ├── gras39.html             # Thesis defense result (GRAS.39)
│       ├── turnitin.html           # Plagiarism checking with Turnitin
│       └── thesis-submission.html  # Final thesis format check & submission
│
└── download/                       # Downloadable assets & official documents
    ├── Thesis_Progress_Report_Form.docx
    ├── gria01-form.pdf
    ├── ra01-form.pdf
    ├── ra01-example.jpg
    ├── Seminar-Progress_Guide.png
    ├── visa-flyer.jpg
    └── examples-of-signature-pages.pdf
```

---

## 🛠️ Technology Stack

This project is built strictly as a **zero-dependency static web application**:

- **HTML5**: Semantic, accessible markup.
- **CSS3**: Vanilla CSS utilizing custom properties (CSS variables) in [`styles.css`](styles.css) with scoped inline styles for page-specific layouts.
- **JavaScript**: Pure vanilla JS for interactive elements (collapsible accordions, tabs, search/filters).
- **Icons**: [Lucide Icons](https://lucide.dev/) loaded via unpkg CDN (`https://unpkg.com/lucide@latest`).
- **Web Analytics**: Google Analytics 4 (Measurement ID: `G-4KETDPF2PD`) via [`analytics.js`](analytics.js).
- **Hosting**: Designed for zero-configuration deployment on **GitHub Pages**.

---

## 🌐 Local Development & Preview

Because this project uses standard static files, no compilation, bundler, or `npm install` is needed:

1. **Option A: Direct Browser Opening**
   - Double click [`index.html`](index.html) or any HTML file to view in any modern browser.

2. **Option B: Local Static Server (Recommended for correct relative path and icon rendering)**
   - Using VS Code: Install the **Live Server** extension and click **"Go Live"**.
   - Using Python:
     ```bash
     python -m http.server 8000
     ```
     Then open `http://localhost:8000` in your web browser.

---

## 📈 Analytics

Every page tracks page views and interactions via Google Analytics 4 (`analytics.js`).  
When adding a new page, include the analytics snippet at the very top of `<head>`:

```html
<!-- At root level: -->
<script src="analytics.js"></script>

<!-- In new-students/ or current-students/: -->
<script src="../analytics.js"></script>

<!-- In current-students/thesis-process/: -->
<script src="../../analytics.js"></script>
```

---

## 🤖 AI & Contributor Guidelines

For AI coding agents (Antigravity, Cursor, Claude, Copilot) or human developers making additions or modifications, please review [**`AGENTS.md`**](AGENTS.md) for strict design patterns, folder conventions, page templates, and styling tokens.
