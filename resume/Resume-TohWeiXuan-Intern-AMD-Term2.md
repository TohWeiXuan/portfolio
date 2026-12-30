# Toh Wei Xuan

Computer Science (Real-Time Interactive Simulation) student · Former Air Force Engineer
{.subtitle}

toh.weixuan@gmail.com · +65 82995285 · Singapore<br>[linkedin.com/in/wei-xuan-toh-091173436](https://www.linkedin.com/in/wei-xuan-toh-091173436) · [tohweixuan.github.io/portfolio](https://tohweixuan.github.io/portfolio/)
{.contact}

## Summary

Computer Science undergraduate at Singapore Institute of Technology, graduating 2028, applying for AMD's 2027 Term 2 internships in system level test, software automation, functional verification and post-silicon validation. I spent four years diagnosing F-16 electrical faults and helped build a wire-testing kit that halved a wiring check's time. I now build real-time C++ systems and internal tools, and wrote 13 automated tests for a crowd simulator.

<!--
One resume for 4 AMD 2027 Term 2 roles. Full text in Resume-TohWeiXuan-Intern-AMD-Term2.job.md.
1. System Level Test (SLT) Development of AMD Graphic Accelerator
2. Software development, AI and Automation
3. IC Design: Functional Verification
4. IC Design: Post-Silicon Validation
Shown by bullets: C++/C, scripting integration (Lua), automated testing, debugging, performance measurement, internal tools, Git, large datasets, hardware fault diagnosis, test-kit development.
On the candidate's word, no bullet shows them: Multimeter, PC Assembly, Linux (WSL).
Gaps, left off: Python, Perl/TCL, digital logic, SystemVerilog/UVM, coverage analysis, oscilloscope/BERT/VNA, AMD GPU architecture, ROCm, AI/ML, Copilot, pandas, n8n, RAG.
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

- Wrote 13 of the project's 91 Unreal automation tests in C++ for the people counter and station map I built, covering normal, negative (wrong way, turning back) and edge cases (a building missing from the database). The suite runs unattended from the command line.
- Built an all-Singapore station map for a real-time Mass Rapid Transit (MRT) crowd simulator from about 210 MB of map data in SQLite databases, loaded on background threads. Measured its cost at about 3 ms a frame (20.0 to 23.2 ms) while drawing 30,800 road segments and 2,100 buildings.
- Reworked a one-way people-per-minute counter over 5 versions: a gantry that blocked navigation, then a per-frame check of every agent against every plane, then pooled proxy spheres for agents near a plane only.

### Soot & Scoot — Engine Champion <span class="when">Sep 2025 – Apr 2026</span>

SIT team project · Team of 8 · 2D game · C++, OpenGL, ImGui, RTTR, Lua (sol2), CMake
{.org}

- Gave all 25 component types in the team's internal editor undo/redo with one generic command that snapshots components as JSON through RTTR runtime reflection, so new components get undo/redo with no extra code.
- Owned the core of the team's real-time C++/OpenGL application as top committer (472 of 1,454 commits in Git): designed the Entity Component System (ECS), main loop and event manager, and made 34 of the 50 CMake build changes.
- Integrated Lua scripting into the C++ application through sol2, used for player movement and the pause menu.

### Portal Mayhem — Weapons Programmer <span class="when">Sep 2024 – Nov 2024</span>

SIT team project · Team of 5 · C, CProcessing
{.org}

- Main author of the weapon system in plain C with no engine: 4 weapons, with projectile lifetimes in one shared entity array.

## Education

### Singapore Institute of Technology <span class="when">Sep 2024 – Aug 2028 (expected)</span>

Bachelor of Science (Honours) in Computer Science in Real-Time Interactive Simulation
{.org}

## Skills

- **Languages:** C++, C, Lua, SQL (SQLite) · **Spoken:** English (Fluent), Chinese (Native)
- **Testing & Debugging:** Automated Testing, Test Case Design, Fault Diagnosis, Performance Measurement
- **Hardware:** Multimeter, PC Assembly, Aircraft Electrical Systems, Test Kit Development
- **Software Engineering:** Internal Tools, Scripting Integration, ECS, Reflection & Serialization, Multithreading
- **Tools & Environments:** Git, CMake, Windows, Linux (WSL), Unreal Engine 5, OpenGL, ImGui
