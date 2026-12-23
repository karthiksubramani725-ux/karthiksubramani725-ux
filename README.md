Karthik Subramani — Game Systems & Tools Engineer

M.Sc. Computer Science | Core Stack: C++ (C++17/20), Python, Win32 API, Unreal Engine 5 (UE5)
Focus Areas: Low-Level Memory Analysis • Engine & Diagnostic Tools • Game Economy & Difficulty Telemetry

Portfolio & IP Policy

To respect third-party intellectual property, proprietary engine codebases, and unreleased project builds, raw game source code and visual captures are withheld from public repositories. Below are architectural breakdowns, memory telemetry benchmarks, and deterministic simulation models demonstrating production engineering standards. Full code walkthroughs and live profiler sessions are available upon request during technical interviews.

Featured Systems & Technical Case Studies


1. Win32 Low-Level Memory Profiler & Process Inspector

A native Windows diagnostic tool built using the Win32 API to inspect live process memory, detect heap fragmentation, and monitor frame-time spikes without engine overhead.
• Architecture: Utilizes ReadProcessMemory, VirtualQueryEx, and custom hook instrumentation to map memory regions, track pointer chains, and log allocation patterns in real time.
• Key Metrics & Impact:
	• Isolated memory leaks and pointer-resolution bottlenecks across multi-threaded game loops with minimal CPU overhead.
	• Implemented custom arena and pool allocators in C++ to reduce per-frame heap allocations from ~1,400 to <15 during peak entity spawning.
	• Cut worst-case frame-time spikes by 28% via cache-aligned Structure-of-Arrays (SoA) data layouts.
Hide Code
Download diagram SVG
ASCII
[Target Game Process] ──▶ [Win32 API Memory Inspector] ──▶ [Ring-Buffer Telemetry Log]
                                    │                                   │
                        (VirtualQueryEx / Hooks)             (Offline Python Analyzer)
Use code with caution.

2. Unreal Engine 5 (UE5) Gameplay Systems & State Architecture

Modular C++ gameplay framework developed in UE5 focusing on deterministic state transitions, resource management, and tension/pacing triggers.
• Architecture: Built decoupled C++ subsystems and data-driven Finite State Machines (FSMs) using lightweight ID handles rather than raw object references to prevent dangling pointers and simplify state serialization.
• Key Metrics & Impact:
	• Eliminated Blueprint-tick bottlenecks by migrating hot gameplay loops and AI state evaluations to native C++.
	• Structured data tables (UDataAsset / JSON) to allow rapid iteration on encounter pacing and resource scarcity without recompilation.
Show Code
Download diagram SVG

3. Dynamic Economy & Difficulty Telemetry Simulator

An automated Monte Carlo simulation suite used to stress-test progression curves, currency sinks/sources, and adaptive difficulty scaling.
• Architecture: Decoupled headless simulation runner written in C++ with Python statistical aggregation, executing 10,000+ simulated player runs across varying skill profiles.
• Key Metrics & Impact:
	• Identified and resolved a late-game currency inflation bottleneck within 48 hours of system integration.
	• Modeled adaptive difficulty bounds using exponential moving averages (EMA) of player damage-taken vs. Time-to-Kill (TTK) ratios, keeping win-rate variance within ±4% across target cohorts.
Show Code
Download diagram SVG

Core Technical Stack

• Languages: C++ (C++17/20), Python, C#, SQL
• Systems & Low-Level: Win32 API (VirtualQueryEx, ReadProcessMemory, DLL/API Hooking), Custom Memory Allocators, Data-Oriented Design (DOD), Multithreading
• Engine & Tools: Unreal Engine 5 (C++ Gameplay Framework, Subsystems, Profiling), RenderDoc, Visual Studio Profiler, Git

Technical Verification & Contact

• Code Walkthroughs: Private repository access or screen-share architecture reviews available for hiring teams.
• Target Roles: New-Graduate / Junior Game Systems Programmer, Engine & Tools Programmer, Gameplay Systems Engineer.
