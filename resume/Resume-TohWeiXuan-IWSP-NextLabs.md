# Toh Wei Xuan

Computer Science (Real-Time Interactive Simulation) student · Former Air Force Engineer
{.subtitle}

toh.weixuan@gmail.com · +65 82995285 · Singapore<br>[linkedin.com/in/wei-xuan-toh-091173436](https://www.linkedin.com/in/wei-xuan-toh-091173436) · [tohweixuan.github.io/portfolio](https://tohweixuan.github.io/portfolio/)
{.contact}

## Summary

Computer Science (Real-Time Interactive Simulation) undergraduate at Singapore Institute of Technology, graduating 2028, applying for the Software Engineer Intern (Test Automation) IWSP role at NextLabs. After four years diagnosing F-16 faults in the RSAF and checking each fix against technical procedure, I now write automated tests for my own C++ systems, including 13 Unreal automation tests covering normal, negative and edge cases for a real-time crowd simulator.

<!--
Posting: NextLabs International "Software Engineer Intern (Test Automation)", QA team (QA 705), IWSP, 3 May 2027 – 7 Apr 2028, $2,000, Job ID 26008945, deadline 28 Feb 2027. Full text in Resume-TohWeiXuan-IWSP-NextLabs.job.md.
Required: BSc Computer Science in RTIS or IMGD.
Duties: requirement analysis, QA strategies and test plans, test cases covering positive/negative/boundary/exception scenarios, test data (data-driven, across configurations), automated tests for web apps, REST APIs and backend services, Python/Pytest/Playwright/BDD frameworks, functional/regression/integration/system/E2E testing, installation and compatibility testing on Windows and Linux, environments with VMs, databases and cloud.
Shown by bullets: automated tests written for own code with normal, negative and edge cases (13 of CROWDCRUSH's 91 Unreal automation tests: Throughput x8, StationMap x5), unattended command-line test runs, a database lookup tested for a missing record, SQLite databases, fault diagnosis and quality control to procedure (RSAF), test-kit development, build configuration (CMake), Windows.
Linux (WSL) is listed in Skills on the candidate's word; no bullet shows it.
Gaps, left off because no bullet shows them: Python, Pytest, Playwright, BDD, REST API testing, web app testing, virtual machines, cloud, installation/upgrade testing, formal test plans.
Cut: Portal Mayhem (no QA match); Soot & Scoot navigation and Lua bullets (space).
-->

## Experience

### Air Force Engineer (Electrical Instruments) <span class="when">Aug 2019 – Aug 2023</span>

Republic of Singapore Air Force (RSAF) · Singapore
{.org}

- Helped build a wire-testing kit that cut an F-16 wiring check from 2–3 people and up to 3 hours to 1 person in about 1.5 hours.
- Diagnosed electrical and instrument faults on F-16 fighter aircraft for 4 years through systematic troubleshooting, verifying each fix to technical procedure with quality-control checks and leading teams of 3–4.

## Projects

### CROWDCRUSH — Simulation Programmer <span class="when">Sep 2026 – Present</span>

SIT team project · Team of 7 · Unreal Engine 5, C++, Mass Entity, SQLite, OpenStreetMap
{.org}

- Wrote 13 of the project's 91 Unreal automation tests in C++ for the throughput counter and station map I built, covering normal crossings, negative cases (wrong way, turning back, walking beside the plane) and edge cases (a gate dragged over a standing agent, a pooled sphere released inside the plane, a building missing from the database). The suite runs unattended from the command line.
- Built a one-way people-per-minute counter for Mass Entity agents, which have no collision. For performance, I replaced a per-frame check of every agent against every counting plane with pooled proxy spheres for agents near a plane only.
- Built an all-Singapore station map for a real-time Mass Rapid Transit (MRT) crowd simulator that queries about 210 MB of OpenStreetMap data on background threads from an index database plus 8 regional SQLite databases. It draws 30,800 road segments, 2,100 buildings and 238 stations for about 3 ms a frame.

### Soot & Scoot — Engine Champion <span class="when">Sep 2025 – Apr 2026</span>

SIT team project · Team of 8 · 2D game · C++, OpenGL, ImGui, RTTR, Lua (sol2), CMake
{.org}

- Gave all 25 component types in the team's internal editor undo/redo with one generic command that snapshots components as JSON through RTTR runtime reflection, so new components get undo/redo with no extra code.
- Owned the core of the team's real-time C++/OpenGL application as top committer (472 of 1,454 commits in Git): designed the Entity Component System (ECS), main loop and event manager the other 7 developers built on, and made 34 of the 50 CMake build changes.

## Education

### Singapore Institute of Technology <span class="when">Sep 2024 – Aug 2028 (expected)</span>

Bachelor of Science (Honours) in Computer Science in Real-Time Interactive Simulation
{.org}

## Skills

- **Languages:** C++, C, Lua, SQL (SQLite) · **Spoken:** English (Fluent), Chinese (Native)
- **Testing & QA:** Automated Testing (Unreal Automation), Test Case Design (Positive, Negative, Edge Cases), Fault Diagnosis, Technical Procedure & Quality Control
- **Software Engineering:** ECS, Event-Driven Architecture, Reflection & Serialization (JSON), Multithreading, Object Pooling
- **Tools & Environments:** Git, CMake, Windows, Linux (WSL), Unreal Engine 5, OpenGL, ImGui
