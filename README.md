<img src="assets/header.svg" width="100%" alt="Meghapranay Raparla. Backend systems and computer vision.">

I build software whose results can be checked: a store that never sells stock it doesn't have, a camera system that measures a bolt repeatably to a few microns, a support tool that shows why it linked two cases.

I'm studying Computer Science at Amrita Vishwa Vidyapeetham and graduate in 2028. In 2026 I interned at Nordic Tech Design, in a five-person team building software that measures machined parts and finds surface defects. It caught a pit that manual inspection had missed.

**[Portfolio](https://pranayr710.github.io/academic-portfolio/)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/raparla-meghapranay/)**

## Selected work

<a href="https://github.com/pranayr710/SmartStore-ERP"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/smartstore-dark.svg"><img src="assets/smartstore-light.svg" width="100%" alt="Orders accepted for 10 items in stock: 85, 67 and 100 before the fix, 10 in every run after it."></picture></a>

### [SmartStore ERP](https://github.com/pranayr710/SmartStore-ERP)

A store backend that stays correct when everyone orders at once. I reproduced the overselling bug, compared four fixes on one and two servers, and showed why a Java lock stops working as soon as there is a second server.

**Built with** Java, Spring Boot, MariaDB

<br>

<a href="https://github.com/pranayr710/CaseSignal"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/casesignal-dark.svg"><img src="assets/casesignal-light.svg" width="100%" alt="Illustration: five related support cases joined into one investigation, three unrelated ones left alone."></picture></a>

### [CaseSignal](https://github.com/pranayr710/CaseSignal)

Turns a burst of support cases into one investigation. It explains every link it suggests, leaves the decision to a person, and tracks which customers still need a reply after the outage ends.

**Built with** Java 17, PostgreSQL, Salesforce

<br>

<a href="https://github.com/pranayr710/forgevision"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/forgevision-dark.svg"><img src="assets/forgevision-light.svg" width="100%" alt="Standard deviation of length readings fell from 21 to 4 micrometres."></picture></a>

### [ForgeVision](https://github.com/pranayr710/forgevision)

Measures bolts and flags surface defects. Locating the calipers on the part, instead of at fixed positions, made length readings about five times more repeatable. A team project with [Himesh Reddy Konda](https://github.com/HimeshReddyKonda) and Pradhumna Rahatkar.

**Built with** C++, OpenCV, PyTorch

## Open source

<img src="assets/merged.svg" width="100%" alt="34 merged pull requests: 18 OpenCV, 12 CCExtractor, 4 Jenkins.">

Each square is a merged pull request. Three good ones to start with:

- **OpenCV:** [vectorized `cv::sum`](https://github.com/opencv/opencv/pull/30582) for 64-bit floating-point images.
- **CCExtractor:** [stopped video units over 32 KB being dropped](https://github.com/CCExtractor/ccextractor/pull/2364), which affected caption extraction.
- **Jenkins Git plugin:** [one unreadable job no longer blocks the rest](https://github.com/jenkinsci/git-plugin/pull/4012) when a commit notification arrives.

## What I work with

| Area | Tools |
|---|---|
| **Languages** | Java, Python, C, C++, SQL, TypeScript |
| **Backend** | Spring Boot, PostgreSQL, MariaDB, SQLite, Docker, JUnit |
| **Vision** | OpenCV, PyTorch |
