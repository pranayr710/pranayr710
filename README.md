<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" width="100%" alt="Meghapranay Raparla. Backend systems and computer vision."></picture>

I build software whose results can be checked: a store that never sells stock it doesn't have, a camera system that measures a bolt repeatably to a few microns, a support tool that shows why it linked two cases.

I'm studying Computer Science at Amrita Vishwa Vidyapeetham and graduate in 2028. In 2026 I interned at Nordic Tech Design, where I worked in a five-person team on software that measures machined parts and finds surface defects. It caught a pit that manual inspection had missed.

**[Portfolio](https://pranayr710.github.io/academic-portfolio/)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/raparla-meghapranay/)**

## Selected work

<table>
<tr>
<td width="46%"><a href="https://github.com/pranayr710/SmartStore-ERP"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/smartstore-dark.svg"><img src="assets/smartstore-light.svg" width="100%" alt="Orders accepted for 10 items in stock: 85, 67 and 100 before the fix, 10 in every run after it."></picture></a></td>
<td width="54%" valign="top">

### [SmartStore ERP](https://github.com/pranayr710/SmartStore-ERP)

A store backend that stays correct when everyone orders at once. I reproduced the overselling bug, compared four fixes on one and two servers, and showed why a Java lock stops working as soon as there is a second server.

`Java` `Spring Boot` `MariaDB`

</td>
</tr>
<tr>
<td width="46%"><a href="https://github.com/pranayr710/CaseSignal"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/casesignal-dark.svg"><img src="assets/casesignal-light.svg" width="100%" alt="Illustration: related support cases linked to one incident, with unrelated cases left alone."></picture></a></td>
<td width="54%" valign="top">

### [CaseSignal](https://github.com/pranayr710/CaseSignal)

Turns a burst of support cases into one investigation. It explains every link it suggests, leaves the decision to a person, and tracks which customers still need a reply after the outage ends.

`Java 17` `PostgreSQL` `Salesforce`

</td>
</tr>
<tr>
<td width="46%"><a href="https://github.com/pranayr710/forgevision"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/forgevision-dark.svg"><img src="assets/forgevision-light.svg" width="100%" alt="Length standard deviation fell from 21 to 4 micrometres."></picture></a></td>
<td width="54%" valign="top">

### [ForgeVision](https://github.com/pranayr710/forgevision)

Measures bolts and flags surface defects. Locating the calipers on the part, instead of at fixed positions, made length readings about five times more repeatable. Built with [Himesh Reddy Konda](https://github.com/HimeshReddyKonda) and Pradhumna Rahatkar.

`C++` `OpenCV` `PyTorch`

</td>
</tr>
</table>

## Open source

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/merged-dark.svg"><img src="assets/merged-light.svg" width="100%" alt="34 merged pull requests: 18 OpenCV, 12 CCExtractor, 4 Jenkins."></picture>

Each square is a merged pull request. Three good ones to start with:

- **OpenCV:** [vectorized `cv::sum`](https://github.com/opencv/opencv/pull/30582) for 64-bit floating-point images.
- **CCExtractor:** [stopped video units over 32 KB being dropped](https://github.com/CCExtractor/ccextractor/pull/2364), which affected caption extraction.
- **Jenkins Git plugin:** [one unreadable job no longer blocks the rest](https://github.com/jenkinsci/git-plugin/pull/4012) when a commit notification arrives.

## What I work with

**Languages:** Java, Python, C, C++, SQL, TypeScript
**Backend:** Spring Boot, PostgreSQL, MariaDB, SQLite, Docker, JUnit
**Vision:** OpenCV, PyTorch
