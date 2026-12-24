<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/town-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/town-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/town-dark.svg">
  <img src="assets/town-light.svg" width="100%" alt="An illustrated town by Meghapranay Raparla, backend systems and computer vision. A shop stands for SmartStore ERP, a factory for ForgeVision, a signal tower for CaseSignal, and three towers have 34 lit windows, one for each merged pull request.">
</picture>

## Welcome to my town

Every building here is something I've worked on, and the sun sets when you switch GitHub to dark mode.

I'm a Computer Science student at Amrita Vishwa Vidyapeetham, graduating in 2028. I like problems where you can prove the answer: whether a store oversold, whether a measurement repeats, whether two support cases really share a cause. In 2026 I interned at Nordic Tech Design, in a five-person team building software that measures machined parts and finds surface defects. It caught a pit that manual inspection had missed.

**[Portfolio](https://pranayr710.github.io/academic-portfolio/)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/raparla-meghapranay/)**

## Inside the buildings

### 🏪 [SmartStore ERP](https://github.com/pranayr710/SmartStore-ERP)

A store backend that never sells stock it doesn't have. With 10 items in stock and everyone ordering at once, the original code accepted 85, 67 and 100 orders in three runs. I compared four fixes on one and two servers and showed why a Java lock stops working as soon as there is a second server. After the fix, every run sold exactly 10.

**Built with** Java, Spring Boot, MariaDB

### 🏭 [ForgeVision](https://github.com/pranayr710/forgevision)

A camera system that measures bolts and flags surface defects. Placing the calipers on the part, instead of at fixed positions, cut the spread of length readings from 21 µm to 4 µm (standard deviation). A team project with [Himesh Reddy Konda](https://github.com/HimeshReddyKonda) and Pradhumna Rahatkar.

**Built with** C++, OpenCV, PyTorch

### 📡 [CaseSignal](https://github.com/pranayr710/CaseSignal)

When one outage causes a burst of support cases, CaseSignal gathers them into one investigation. It explains every link it suggests, leaves the decision to a person, and tracks which customers still need a reply once the outage ends.

**Built with** Java 17, PostgreSQL, Salesforce

## The 34 lit windows

Each yellow window is a pull request that was merged into someone else's project.

| Tower | Windows | One to look at |
|:--|:-:|:--|
| 🟦 **OpenCV** | 18 | [Vectorized `cv::sum`](https://github.com/opencv/opencv/pull/30582) for 64-bit floating-point images |
| 🟩 **CCExtractor** | 12 | [Stopped video units over 32 KB being dropped](https://github.com/CCExtractor/ccextractor/pull/2364), which affected captions |
| 🟥 **Jenkins** | 4 | [One unreadable job no longer blocks the rest](https://github.com/jenkinsci/git-plugin/pull/4012) when a commit arrives |

## Outside the town

| Project | What it does |
|:--|:--|
| [NavDrishti](https://github.com/pranayr710/NavDrishti) | An offline Android guide that describes the surroundings aloud for blind pedestrians |
| [Robotic arm](https://github.com/pranayr710/robo_arm) | STM32 firmware in C for a 4-joint arm that picks, places and writes letters from eye blinks |
| [DayForge](https://github.com/pranayr710/DayForge) | A planner that runs on your own machine and helps you stay on the task you planned (team project) |
| [Lumina](https://github.com/pranayr710/lumina) | Drag-and-drop workflows for camera, audio and AI models that run on your computer (team project) |

## Toolbox

| Area | Tools |
|:--|:--|
| Languages | Java, Python, C, C++, TypeScript, Kotlin, SQL |
| Backend | Spring Boot, PostgreSQL, MariaDB, SQLite, Docker, JUnit |
| Vision | OpenCV, PyTorch |
