# Toh Wei Xuan

Computer Science (Real-Time Interactive Simulation) student · Former Air Force Engineer
{.subtitle}

toh.weixuan@gmail.com · +65 82995285 · Singapore<br>[linkedin.com/in/wei-xuan-toh-091173436](https://www.linkedin.com/in/wei-xuan-toh-091173436) · [tohweixuan.github.io/portfolio](https://tohweixuan.github.io/portfolio/)
{.contact}

## Summary

Computer Science (Real-Time Interactive Simulation) undergraduate at Singapore Institute of Technology, graduating 2028, applying for the 2826-Generative AI Deployment in Air-Gapped Multi-Tenant Environment IWSP role at ST Engineering Training & Simulation Systems. After four years maintaining F-16 systems in the RSAF to strict technical procedure, I now build performance-critical C++ simulation systems: multithreaded streaming from 8 SQLite databases in about 3 ms a frame for a real-time crowd simulator, and the engine core that 7 other developers built on.

<!--
Posting: ST Engineering Training & Simulation Systems "2826-Generative AI Deployment in Air-Gapped Multi-Tenant Environment", IWSP, 3 May 2027 – 7 Apr 2028, Ang Mo Kio, deadline 28 Feb 2027. Full text in Resume-TohWeiXuan-IWSP-STEngineering.job.md (the printout cut off the last lines of the description and requirements).
Required: Singapore citizenship; BSc Computer Science in RTIS or IMGD.
Plus: Docker, Kubernetes; conceptual understanding of running LLMs and image/video generation models locally (vLLM, Ollama, ComfyUI).
Duties: air-gapped GenAI inference stack (local LLMs for code, diffusion for image/video), dynamic GPU scheduling and orchestration, multi-tenant isolation across classified projects, local API gateway + UI with authentication.
Shown by bullets: RTIS degree, simulation background (the company builds training and simulation systems), performance work under a compute budget (frame time, background threads, pooling, caching), core infrastructure other developers build on (ECS, event manager, CMake), internal tool UI (ImGui editor), working to strict procedure in a military environment (RSAF).
Gaps, left off because no bullet shows them: Docker, Kubernetes, vLLM, Ollama, ComfyUI, Python, Linux, GPU scheduling, diffusion models, REST APIs, authentication, network isolation, air-gapped deployment.
Portal Mayhem cut: nothing in it matches the posting.
-->

## Experience

### Air Force Engineer (Electrical Instruments) <span class="when">Aug 2019 – Aug 2023</span>

Republic of Singapore Air Force (RSAF) · Singapore
{.org}

- Helped build a wire-testing kit that cut an F-16 wiring check from 2–3 people and up to 3 hours to 1 person in about 1.5 hours.
- Diagnosed electrical and instrument faults on F-16 fighter aircraft for 4 years in a military operational environment, closing each to technical procedure with quality-control checks and leading teams of 3–4.

## Projects

### CROWDCRUSH — Simulation Programmer <span class="when">Sep 2026 – Present</span>

SIT team project · Team of 7 · Unreal Engine 5, C++, Mass Entity, SQLite, OpenStreetMap
{.org}

- Built an all-Singapore station map for a real-time Mass Rapid Transit (MRT) crowd simulator that queries about 210 MB of OpenStreetMap data in tiles on background threads from an index database plus 8 regional SQLite databases, re-querying only when the camera leaves the cached area. It draws 30,800 road segments, 2,100 buildings and 238 stations for about 3 ms a frame (20.0 to 23.2 ms).
- Built a one-way people-per-minute counter for Mass Entity agents, which have no collision. For performance, I replaced a per-frame check of every agent against every counting plane with pooled proxy spheres for agents near a plane only.
- Wrote automated tests for the map's geographic projection and database coverage.

### Soot & Scoot — Engine Champion <span class="when">Sep 2025 – Apr 2026</span>

SIT team project · Team of 8 · 2D game · C++, OpenGL, ImGui, RTTR, Lua (sol2), CMake
{.org}

- Owned the core of the team's real-time C++/OpenGL application as top committer (472 of 1,454 commits in Git): designed the Entity Component System (ECS), main loop and event manager the other 7 developers built on, and made 34 of the 50 CMake build changes.
- Gave all 25 component types in the team's internal editor undo/redo with one generic command that snapshots components as JSON through RTTR runtime reflection, so new components get undo/redo with no extra code.
- Integrated Lua scripting into the C++ application through sol2, used for player movement and the pause menu.

## Education

### Singapore Institute of Technology <span class="when">Sep 2024 – Aug 2028 (expected)</span>

Bachelor of Science (Honours) in Computer Science in Real-Time Interactive Simulation
{.org}

## Skills

- **Languages:** C++, C, Lua, SQL (SQLite) · **Spoken:** English (Fluent), Chinese (Native)
- **Systems:** Multithreading, Performance Optimisation, Frame-Time Measurement, Object Pooling, Caching
- **Software Engineering:** Event-Driven Architecture, ECS, Reflection & Serialization (JSON), Automated Testing, Internal Tools
- **Tools:** Git, CMake, OpenGL, ImGui, RTTR, Unreal Engine 5
- **Engineering Practice:** Fault Diagnosis, Technical Procedure & Quality Control
