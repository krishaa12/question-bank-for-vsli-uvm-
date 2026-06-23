# Design Verification / UVM Master MCQ Bank

This repository contains **100 high-quality, high-depth multiple-choice questions (MCQs)** designed to prepare candidates for senior and staff-level Design Verification (DV) interviews at top-tier semiconductor companies (such as AMD, NVIDIA, Qualcomm, Intel, Synopsys, and Cadence). 

Unlike standard textbook questions that test basic definitions, these MCQs focus on:
- **Implementation & Coding:** Real SystemVerilog, SVA, and UVM code snippets with subtle bugs or complex constraint behaviors.
- **Timing Analysis:** Complex Static Timing Analysis (STA), clock dividers, clock-gating checks, and clock skew constraints.
- **Clock Domain Crossing (CDC):** Analyzing metastability, multi-bit CDC vector issues, Gray code, and structural CDC failure modes.
- **Debugging & Methodology:** Root-causing simulation hangs, phase issues, scoreboard mismatches, and X propagation in gate-level simulations.

---

## Directory Structure

The bank is divided into 5 focused categories of 20 questions each:

1. **[RTL & Digital Design](file:///C:/Users/User/.gemini/antigravity/scratch/dv_uvm_mcq_bank/rtl_digital_design.md) (Q1 - Q20)**
   * Topics: MUX/Decoder logic, clock dividers, counters, sequence detectors, setup/hold/recovery/removal timing, max frequency calculation, clock skew, metastability, CDC, FIFO depth, Gray/Binary code, Mealy/Moore tradeoffs.
2. **[Verilog & SystemVerilog](file:///C:/Users/User/.gemini/antigravity/scratch/dv_uvm_mcq_bank/verilog_systemverilog.md) (Q21 - Q40)**
   * Topics: Stratified Event Queue, blocking vs. non-blocking, race conditions, task/function differences, dynamic arrays, queues, associative arrays, casting, shallow vs. deep copy, OOP & polymorphism, interfaces, modports, mailboxes, semaphores, constraints, fork-join control, callbacks.
3. **[SystemVerilog Assertions (SVA)](file:///C:/Users/User/.gemini/antigravity/scratch/dv_uvm_mcq_bank/assertions_sva.md) (Q41 - Q60)**
   * Topics: Sequences, properties, consecutive/non-consecutive repetition, implication operators (`|->`, `|=>`), immediate vs. concurrent, `disable iff`, FIFO status, one-hot, mutual exclusion, handshakes, X/Z checking, pulse width, clock period.
4. **[Universal Verification Methodology (UVM)](file:///C:/Users/User/.gemini/antigravity/scratch/dv_uvm_mcq_bank/uvm.md) (Q61 - Q80)**
   * Topics: Object vs. Component, build/connect phases, phase execution rules, factory overrides, `config_db` vs. `resource_db`, copy/clone/create, objections, sequencer arbitration, TLM connections, scoreboards, virtual interfaces, RAL, reporting, phase debugging.
5. **[Verification Debug & Real Interviews](file:///C:/Users/User/.gemini/antigravity/scratch/dv_uvm_mcq_bank/debug_real_interviews.md) (Q81 - Q100)**
   * Topics: X propagation, black-box IP verification, coverage hole debugging, randomization failures, scoreboard mismatches, CDC failures, SoC integration, DUT vs. TB isolation, intermittent failures, Ethernet MAC, RAM controller, arbitration logic, FIFO correctness, verification closure.

---

## Difficulty Distribution

The questions follow a strict difficulty split to match realistic interview experiences:
* **Basic (25% - 25 Questions):** Focuses on subtle language mechanics, basic digital logic implementation, and standard protocols.
* **Intermediate (50% - 50 Questions):** Focuses on standard verification patterns, debugging typical simulation errors, and writing realistic SVA/UVM structures.
* **Hard (25% - 25 Questions):** Focuses on gate-level simulation timing, complex clock domain crossing, advanced object-oriented design, custom UVM sequencer arbitration, and SoC-level integration debugging.

---

## Verification

An automated verification script is provided in the parent directory:
* `C:\Users\User\.gemini\antigravity\scratch\verify_mcqs.py`

This script parses all markdown files in this repository to verify that:
1. Exactly 100 questions are generated.
2. The format matches the specified template (difficulty, topic, 4 options A-D, correct answer, and explanation).
3. The difficulty distribution is exactly 25% Basic, 50% Intermediate, 25% Hard.
4. There are no duplicate questions or titles.
