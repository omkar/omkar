# Omkar Nalamwar

Software architect and engineering manager. Led software teams at NASA JPL for twelve years; now building [CalculatedPath](https://calculatedpath.com).

## Projects

### CalculatedPath

College-planning platform for families: course planning and admission GPA tools.

https://github.com/user-attachments/assets/81ab903a-16fa-4417-b160-028f033e1d00

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://www.calculatedpath.com/signup-chart-dark.svg">
  <img src="https://www.calculatedpath.com/signup-chart.svg" width="880" alt="Chart of new CalculatedPath accounts per day since March 2026, with today, yesterday, last 30 days and total">
</picture>

- 1,000+ registered users, about 10,000 visitors a month
- Product, architecture, code and operations, end to end
- 723 pull requests, each gated by lint, typecheck, unit, database and end-to-end tests
- School course catalogs refresh daily; data ships as versioned releases with automatic rollback
- Next.js, TypeScript, PostgreSQL (Neon), GitHub Actions, Cloudflare R2

[calculatedpath.com](https://calculatedpath.com)

### LabTracker

Reads health lab report PDFs and tracks every result over time, flagging values outside the reference range.

https://github.com/user-attachments/assets/319722f6-5401-4244-ad49-27f3e75aa3d9

- Rule-based parser for each lab's layout, with OCR for scanned reports
- 810 tests; CI enforces 90% coverage and keeps personal data out of the repo
- Python, FastAPI, PostgreSQL, Tesseract

[github.com/omkar/labtracker](https://github.com/omkar/labtracker)

### MedTracker

Keeps a list of prescriptions, over-the-counter medicines and supplements, and prints a one-page summary for the clinician.

https://github.com/user-attachments/assets/fbf0260b-7eb9-4206-8333-03c53d2ba22b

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
