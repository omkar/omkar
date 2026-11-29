# Omkar Nalamwar

Software architect focused on CI/CD, DevSecOps and platform engineering. Twelve years at NASA JPL leading software architecture and application teams for Mars and deep-space missions; now building and operating [CalculatedPath](https://calculatedpath.com) end to end.

## Projects

### CalculatedPath

A college-planning platform for families, which I build and run as a one-person platform team. Next.js, TypeScript, PostgreSQL. The code is private, so this is how it is built and shipped.

- **Pull-request gates.** Every change runs lint, typecheck, unit, database and Playwright end-to-end tests, plus dead-code checks, before it can merge. About 3,170 commits and 723 pull requests have gone through these gates.
- **Isolated environments.** Each change gets its own git worktree and its own Neon database branch, so tests never share data.
- **Release automation for data.** Datasets ship as immutable, versioned artifacts in Cloudflare R2 behind per-environment pointers. Releases promote staging to production, support dry runs, verify by reading back what production serves, and roll back automatically. Fault injection in staging exercises the rollback path.
- **Secure delivery.** Least-privilege token permissions on every workflow, environment-scoped secrets, read-only keys for test runs, production releases only from `main`, frozen lockfiles and weekly OSV vulnerability scans.
- **Operations.** A daily heartbeat checks pipeline and data freshness. Failed runs open one tracking issue that closes itself after a clean rerun, and a retention job prunes old releases.

13 GitHub Actions workflows · 65 schema migrations · 386 test files · 30+ specs and runbooks

[calculatedpath.com](https://calculatedpath.com)

### LabTracker

Reads lab report PDFs, keeps every result over time and flags values outside the reference range. A rule-based parser handles each lab's layout, scans are read with OCR, and nothing is sent to an AI service. Python, FastAPI, PostgreSQL, Tesseract. 810 Pytest tests, and CI runs lint, type checks, a 90% coverage floor and a check that keeps personal details out of the repo.

[github.com/omkar/labtracker](https://github.com/omkar/labtracker)

### MedTracker

Keeps a list of a person's prescriptions, over-the-counter medicines and supplements and prints a one-page summary for their clinician. Uses NLM, FDA and NIH data, and reads supplement label photos with Claude. Not deployed yet. Next.js, TypeScript, Drizzle with Neon Postgres, Vitest and Playwright.

[github.com/omkar/medtracker](https://github.com/omkar/medtracker)

### Chemistry Crush

A puzzle game for iPhone where you sort colored liquids between test tubes. React Native with Expo, TypeScript, Express, Sentry and Amplitude, tested with Jest and Playwright. The code is private.

[App Store](https://apps.apple.com/us/app/chemistry-crush/id6756895697) · [chemistrycrush.com](https://chemistrycrush.com)

### TalkIrvine

An Irvine community forum that I have owned since 2012. It grew out of the Irvine Housing Blog, which I started in 2006.

[talkirvine.com](https://www.talkirvine.com)

## Background

- NASA Jet Propulsion Laboratory, Technical Group Supervisor (2013 – 2025): architecture review boards for multi-mission ground software and Deep Space Network upgrades
- M.S. Computer Science, Interactive Intelligence (now Artificial Intelligence), Georgia Tech · MBA, Information Technology, UC Irvine · B.S. Biochemistry, UC Riverside

[LinkedIn](https://www.linkedin.com/in/omkar-nalamwar/) · [calculatedpath.com](https://calculatedpath.com)
