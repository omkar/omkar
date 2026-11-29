# Omkar Nalamwar

Software architect and engineering manager. Led software teams at NASA JPL for twelve years; now building [CalculatedPath](https://calculatedpath.com).

## Projects

### CalculatedPath

College-planning platform for families: course planning and admission GPA tools.

<a href="https://github.com/user-attachments/assets/4eea9e3b-03ad-49f2-8cbc-dce286ff9628"><img src="media/calculatedpath-walkthrough.webp" width="700" alt="CalculatedPath walkthrough: a four-year course plan with a course added from the school's approved list, the student's GPA against admitted ranges at UC campuses, an activity in UC and Common App formats, and a college's billed cost for the year"></a>

- 800+ registered users, about 10,000 visitors a month
- Built and run solo: product, architecture, code and operations
- 723 pull requests, each gated by lint, typecheck, unit, database and end-to-end tests
- School course catalogs refresh daily; data ships as versioned releases with automatic rollback
- Next.js, TypeScript, PostgreSQL (Neon), GitHub Actions, Cloudflare R2

[calculatedpath.com](https://calculatedpath.com)

### LabTracker

Reads lab report PDFs and tracks every result over time, flagging values outside the reference range.

<a href="https://github.com/user-attachments/assets/0432ca28-b562-472f-8d81-6cc71bd2434b"><img src="https://raw.githubusercontent.com/omkar/labtracker/main/docs/media/walkthrough.webp" width="700" alt="LabTracker walkthrough: the results grid, a trend chart, and a scanned report checked line by line before saving"></a>

- Rule-based parser for each lab's layout, with OCR for scanned reports
- 810 tests; CI enforces 90% coverage and keeps personal data out of the repo
- Python, FastAPI, PostgreSQL, Tesseract

[github.com/omkar/labtracker](https://github.com/omkar/labtracker)

### MedTracker

Keeps a list of prescriptions, over-the-counter medicines and supplements, and prints a one-page summary for the clinician.

<a href="https://github.com/user-attachments/assets/879a6ddc-6765-4b9e-85e5-02668fd03b42"><img src="https://raw.githubusercontent.com/omkar/medtracker/main/docs/media/walkthrough.webp" width="700" alt="MedTracker walkthrough: adding a prescription and a supplement, checking a label against the bottle, and the printable summary sheet"></a>

- Search by name or barcode against NLM, FDA and NIH data
- Reads supplement label photos with Claude
- Next.js, TypeScript, Drizzle, Neon Postgres, Vitest, Playwright

[github.com/omkar/medtracker](https://github.com/omkar/medtracker)

### Chemistry Crush

Liquid-sorting puzzle game for iPhone.

<img src="images/chemistry-crush.webp" width="480" alt="Three Chemistry Crush screens: the start screen, an underwater level and a volcano level">

- React Native, Expo, TypeScript
- Sentry and Amplitude; Jest and Playwright tests

<a href="https://apps.apple.com/us/app/chemistry-crush/id6756895697"><img src="images/app-store-badge.svg" height="40" alt="Download on the App Store"></a>

### Irvine Housing Blog and TalkIrvine

- Started the Irvine Housing Blog in 2006; have owned the TalkIrvine forum since 2012
- Built the software behind a real estate brokerage with $150M+ in sales

[talkirvine.com](https://www.talkirvine.com)

## Background

- NASA Jet Propulsion Laboratory, Technical Group Supervisor (2013 – 2025): led software architecture and development teams building ground software for the Curiosity and Perseverance rovers and the Europa Clipper and Psyche missions
- M.S. Computer Science, Interactive Intelligence (now Artificial Intelligence), Georgia Tech · MBA, Information Technology, UC Irvine · B.S. Biochemistry, UC Riverside

[LinkedIn](https://www.linkedin.com/in/omkar-nalamwar/) · [calculatedpath.com](https://calculatedpath.com)
