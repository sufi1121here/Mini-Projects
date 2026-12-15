# Web Platform & Architecture Lab ⚡

A modular engineering laboratory dedicated to **browser platform APIs, algorithmic runtimes, and client-side systems architecture** built with **pure Vanilla JavaScript (ES6+), HTML5, and CSS3**—with zero external npm dependencies.

## Core Engineering Principles
*   **Zero-Dependency Vanilla JavaScript:** Custom parsers, state reconciliation, and mathematical DSP synthesized directly on native browser engines.
*   **Native Browser Platform Standards:** Direct integration with Web Audio API, Canvas 2D, IndexedDB, and the HTML5 Drag & Drop API.
*   **Defensive & Secure Design:** Total elimination of dynamic evaluation (`eval()`), input sanitization, and strict floating-point precision normalization.
*   **Performance & Rendering:** Hardware-accelerated canvas redraws, drift-free lookahead audio scheduling, and in-place DOM patching to avoid layout thrashing.

## Showcase Projects

1. **[Simple Calculator](./Simple-Calculator/)**
   * **Core Focus:** Security, Lexical Tokenization & Compiler Precedence Parsing.
   * **Highlights:** Built with a regex lexical tokenizer and two-pass operator precedence parser, completely eliminating security risks associated with `eval()`. Features a live AST DevTools inspector with real-time token stream badges, step-by-step operator precedence execution tracing, precision float normalization, and physical keyboard support.

2. **[Reactive Mini-Framework](./Reactive-Mini-Framework/)**
   * **Core Focus:** Frontend Framework Architecture & Internal Mechanisms.
   * **Highlights:** A custom Virtual DOM library built from scratch (`h()` virtual node creation, recursive tree diffing, and in-place DOM patching), coupled with a reactive `useState()` hook. Eliminates naive `innerHTML = ''` wipes in favor of true node-level DOM reconciliation, featuring a live DevTools VNode inspector panel displaying active in-memory tree nodes, real DOM patch counts, and reconciliation latency telemetry.

3. **[Sorting Algorithm Visualizer](./Sorting-Visualizer/)**
   * **Core Focus:** Algorithmic Complexity, Hardware-Accelerated Rendering & Audio DSP.
   * **Highlights:** High-performance 60FPS visualizer utilizing the HTML5 Canvas API and Web Audio API tone synthesis. Features real-time animated step-throughs of Quick Sort, Merge Sort, Insertion Sort, Selection Sort, and Bubble Sort with live comparison counters, array mutation tracking, and dynamic Big-O complexity profiling.

4. **[Offline Notes App](./Offline-Notes-App/)**
   * **Core Focus:** Client-Side Persistence & Offline-First Engineering.
   * **Highlights:** Powered by native browser **IndexedDB** for asynchronous, transactional data storage. Features a live custom Markdown parser with split-view editing, debounced auto-saving (450ms), tag indexing and filtering, pinning, and JSON/Markdown backup and restore.

5. **[Interactive Kanban Board](./Kanban-Board/)**
   * **Core Focus:** Native Drag and Drop Physics & Multi-Dimensional State Synchronization.
   * **Highlights:** Built with native HTML5 Drag and Drop events (`dragstart`, `dragover`, `drop`) without third-party libraries. Features real-time viewport bounding calculations (`getBoundingClientRect`) to determine card insertion indices, priority tagging, and localStorage persistence.

6. **[Web Audio Studio](./Web-Audio-Synth/)**
   * **Core Focus:** Digital Signal Processing (DSP) & Real-Time Audio Clock Synchronization.
   * **Highlights:** Built with the HTML5 Web Audio API (`AudioContext`). Features procedural mathematical drum synthesis (zero external MP3s), Chris Wilson's lookahead clock scheduler for drift-free rhythm sequencing, an interactive piano synthesizer with ADSR envelopes, and a real-time Canvas oscilloscope.



