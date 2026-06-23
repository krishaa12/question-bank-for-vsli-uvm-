# RTL & Digital Design MCQ Bank

---

### Q1: D Flip-Flop Implementation Using 2:1 Multiplexers
**Difficulty:** Basic  
**Topic:** MUX-Based Logic Design  

**Question:**  
Which of the following multiplexer-based circuits correctly implements a rising-edge-triggered D Flip-Flop (D-FF) using only 2:1 multiplexers and no external logic gates? Let the clock signal be `CLK`, input be `D`, and output be `Q`. (Assume a 2:1 MUX has ports: `I0` selected when `S=0`, `I1` selected when `S=1`, and select input `S`).

A. Connect two 2:1 MUXes in cascade (Master-Slave):  
   - Master MUX: `I0 = Q_master`, `I1 = D`, `S = CLK`.  
   - Slave MUX: `I0 = Q`, `I1 = Q_master`, `S = CLK`.  
B. Connect two 2:1 MUXes in cascade (Master-Slave):  
   - Master MUX: `I0 = D`, `I1 = Q_master`, `S = CLK`.  
   - Slave MUX: `I0 = Q_master`, `I1 = Q`, `S = CLK`.  
C. Connect two 2:1 MUXes in cascade (Master-Slave):  
   - Master MUX: `I0 = Q_master`, `I1 = D`, `S = CLK`.  
   - Slave MUX: `I0 = Q_master`, `I1 = Q`, `S = CLK`.  
D. Connect two 2:1 MUXes in cascade (Master-Slave):  
   - Master MUX: `I0 = D`, `I1 = Q_master`, `S = CLK`.  
   - Slave MUX: `I0 = Q`, `I1 = Q_master`, `S = CLK`.  

**Correct Answer:** B  
**Explanation:**  
A rising-edge-triggered D-FF requires a master-slave configuration. When `CLK=0`, the master MUX must be transparent (passing `D` to `Q_master`, so select `S=CLK=0` selects `I0=D`), and the slave MUX must latch (holding `Q`, so select `S=CLK=0` selects `I1=Q`). When `CLK=1`, the master MUX latches (holding `Q_master`, so select `S=CLK=1` selects `I1=Q_master`), and the slave MUX becomes transparent (passing `Q_master` to `Q`, so select `S=CLK=1` selects `I0=Q_master`). This matches option B.

---

### Q2: XOR Gate Implementation Using 2:1 Multiplexers
**Difficulty:** Basic  
**Topic:** MUX-Based Logic Design  

**Question:**  
To implement a 2-input XOR gate ($Y = A \oplus B$) using only a single 2:1 multiplexer (with inputs `I0`, `I1`, select line `S`, and output `Y`), how should the inputs and select line be connected? (Assume both true and inverted literals of $A$ and $B$ are available).

A. `S = A`, `I0 = B`, `I1 = ~B`  
B. `S = A`, `I0 = ~B`, `I1 = B`  
C. `S = B`, `I0 = A`, `I1 = A`  
D. `S = A`, `I0 = 0`, `I1 = B`  

**Correct Answer:** A  
**Explanation:**  
The boolean equation for a 2:1 MUX is $Y = S \cdot I1 + \bar{S} \cdot I0$. Substituting $S = A$, $I0 = B$, and $I1 = \bar{B}$ yields $Y = A\bar{B} + \bar{A}B$, which is the exact definition of $A \oplus B$. Option B results in $Y = A B + \bar{A}\bar{B} = A \odot B$ (XNOR).

---

### Q3: Full Adder Design Using a 3:8 Decoder
**Difficulty:** Basic  
**Topic:** Decoder-Based Combinational Logic  

**Question:**  
A designer wants to implement a Full Adder (inputs $A$, $B$, and $Cin$; outputs $Sum$ and $Cout$) using a single active-high 3:8 decoder and two external OR gates. The decoder outputs are labeled $Y_0$ to $Y_7$, representing minterms $m_0$ to $m_7$ respectively (where the input binary select vector is $\{A, B, Cin\}$). Which of the following defines the correct inputs to the two OR gates?

A. $Sum = \sum OR(Y_1, Y_2, Y_4, Y_7)$ and $Cout = \sum OR(Y_3, Y_5, Y_6, Y_7)$  
B. $Sum = \sum OR(Y_0, Y_3, Y_5, Y_6)$ and $Cout = \sum OR(Y_3, Y_5, Y_6, Y_7)$  
C. $Sum = \sum OR(Y_1, Y_2, Y_4, Y_7)$ and $Cout = \sum OR(Y_1, Y_2, Y_4, Y_7)$  
D. $Sum = \sum OR(Y_3, Y_5, Y_6, Y_7)$ and $Cout = \sum OR(Y_1, Y_2, Y_4, Y_7)$  

**Correct Answer:** A  
**Explanation:**  
The truth table for a Full Adder has $Sum = 1$ for minterms $m_1, m_2, m_4, m_7$ (odd number of ones). $Cout = 1$ for minterms $m_3, m_5, m_6, m_7$ (two or three ones). An active-high decoder outputs a logic high at $Y_i$ when minterm $m_i$ is active. Therefore, ORing the outputs $\{Y_1, Y_2, Y_4, Y_7\}$ yields $Sum$, and ORing $\{Y_3, Y_5, Y_6, Y_7\}$ yields $Cout$.

---

### Q4: Mealy vs. Moore FSM Architectural Tradeoffs
**Difficulty:** Basic  
**Topic:** Finite State Machines  

**Question:**  
In a high-frequency ASIC design, what is the primary architectural trade-off when selecting a Moore machine over a Mealy machine for a control unit?

A. A Moore machine requires fewer states than a Mealy machine, but its outputs change in the middle of a clock cycle.  
B. A Moore machine's outputs are direct functions of the current state only, ensuring they are registered and glitch-free, but it may require an extra state and thus introduce a one-clock-cycle output latency compared to Mealy.  
C. A Mealy machine is immune to input glitches because its outputs are state-dependent, while a Moore machine propagates input glitches directly to its outputs.  
D. A Moore machine has higher logic depth in its next-state decoder, reducing the maximum achievable clock frequency compared to a Mealy machine.  

**Correct Answer:** B  
**Explanation:**  
In a Moore FSM, outputs are decoded solely from the current state registers, isolating outputs from input glitches and providing better timing closure. However, responding to an input event requires transitioning to a new state first, which introduces a 1-cycle latency. In contrast, a Mealy FSM decodes outputs using both the state and inputs, allowing immediate output updates within the same cycle but propagating input logic path delays and glitches directly to the outputs.

---

### Q5: Gray Code vs. Binary Code in Multi-Bit CDC Synchronization
**Difficulty:** Basic  
**Topic:** Clock Domain Crossing (CDC)  

**Question:**  
Why is Gray code preferred over binary code when passing a multi-bit counter (such as a FIFO read/write pointer) across an asynchronous clock domain boundary?

A. Gray code has higher noise margin on the physical routing tracks of the silicon.  
B. Gray code transitions exactly one bit at a time, ensuring that even if the destination clock domain samples during a transition, the sampled value is at worst off by only one count.  
C. Binary code requires twice the routing resources because of the carry-lookahead paths.  
D. Gray code contains parity bits that allow the receiving domain to automatically correct multi-bit metastability.  

**Correct Answer:** B  
**Explanation:**  
If a binary counter transitions from `0111` to `1000` (4 bits changing), skew on the clock or data routing paths will cause the destination domain's synchronizer to sample intermediate invalid values (e.g., `1111` or `0000`). Gray code ensures only 1 bit transitions per count increment (e.g., `0100` to `1100`). Thus, the destination domain either samples the old value or the new value, preventing corrupted/invalid state transitions.

---

### Q6: Minimum 4:1 Multiplexers to Implement a 13:1 Multiplexer
**Difficulty:** Intermediate  
**Topic:** MUX-Based Logic Design  

**Question:**  
What is the minimum number of 2-input select line 4:1 multiplexers required to implement a 13:1 multiplexer without using any extra logic gates?

A. 4  
B. 5  
C. 6  
D. 7  

**Correct Answer:** B  
**Explanation:**  
To build a large MUX using smaller $N:1$ MUXes, we cascade them. Let's calculate for 4:1 MUXes.  
- Stage 1: We need to route 13 inputs. Since each MUX takes up to 4 inputs, we need $\lceil 13/4 \rceil = 4$ multiplexers. These 4 MUXes will process 13 inputs (leaving 3 input ports unused/tied to 0) and produce 4 outputs.  
- Stage 2: We must combine the 4 outputs of Stage 1 into 1 single output. Since a 4:1 MUX can take 4 inputs, we need exactly $\lceil 4/4 \rceil = 1$ multiplexer.  
Total MUXes required = $4 + 1 = 5$.

---

### Q7: 4:16 Decoder Implementation Using 3:8 Decoders
**Difficulty:** Intermediate  
**Topic:** Decoder-Based Logic Design  

**Question:**  
You are asked to implement a 4:16 active-high decoder using only active-high 3:8 decoders (each having a single active-high enable input `EN`). What is the minimum number of 3:8 decoders required, and how should the select inputs ($A_3, A_2, A_1, A_0$, where $A_3$ is the MSB) and the enable signals be configured?

A. Two 3:8 decoders. $A_2, A_1, A_0$ are connected to the select inputs of both decoders. The enable input of Decoder 0 is driven by $\overline{A_3}$ (via an external inverter), and the enable input of Decoder 1 is driven by $A_3$.  
B. Two 3:8 decoders. $A_3, A_2, A_1$ are connected to the select inputs of both decoders. The enable input of Decoder 0 is driven by $A_0$, and Decoder 1 by $\overline{A_0}$.  
C. Three 3:8 decoders. Two are used for decoding the lower 8 bits, and the third acts as a select controller for the enable lines.  
D. Two 3:8 decoders. No inverters are needed because we can tie one decoder's enable to `1` and the other's to `0`.  

**Correct Answer:** A  
**Explanation:**  
A 4:16 decoder has 4 input select lines. We can use two 3:8 decoders by routing the lower 3 bits ($A_2, A_1, A_0$) to the inputs of both decoders. The MSB ($A_3$) determines which decoder is active: when $A_3=0$, the first decoder (decoding $0-7$) is enabled; when $A_3=1$, the second decoder (decoding $8-15$) is enabled. Thus, Decoder 0's enable must be driven by $\overline{A_3}$ (which can be derived using an inverter, or if we want no gates, using a decoder with complementary enable pins, but under standard assumptions A is the correct design pattern).

---

### Q8: MOD-13 Synchronous Counter with Self-Correction
**Difficulty:** Intermediate  
**Topic:** Synchronous Counters  

**Question:**  
A designer implements a MOD-13 synchronous up-counter (counting from `0` to `12` in binary) using four D Flip-Flops. During a power-on glitch or ESD event, the counter enters state `14` (`1110` in binary). To ensure the counter is self-correcting and returns to the valid sequence within one clock cycle, what should the next-state logic be configured to do for the unused states (`13`, `14`, `15`)?

A. Unused states should be left as "don't cares" (`X`) in the Karnaugh map to minimize the next-state logic gates.  
B. Unused states must be explicitly mapped to transition to the start state `0000` (or another valid state like `0001`) on the next clock edge.  
C. The counter must be forced into a continuous reset state until an external hardware reset is asserted.  
D. Unused states should transition to themselves to preserve the state in case of a debugging capture.  

**Correct Answer:** B  
**Explanation:**  
Leaving unused states as "don't cares" can cause the synthesis tool to optimize the next-state logic such that the state transitions to another invalid state or gets stuck in an invalid loop (e.g., `14 -> 15 -> 14`). To ensure self-correction (robustness), all unused states must be explicitly forced to transition back into the valid count sequence (typically the reset state `0000`) on the next clock cycle.

---

### Q9: Overlapping vs. Non-Overlapping Sequence Detectors
**Difficulty:** Intermediate  
**Topic:** Sequence Detectors  

**Question:**  
An FSM is designed to detect the sequence `1001`. The input stream is `1001001`. What are the output waveforms for an overlapping sequence detector and a non-overlapping sequence detector, respectively, assuming outputs are asserted in the clock cycle where the final `1` is sampled?

A. Overlapping: outputs `1` at cycle 4 and cycle 7; Non-overlapping: outputs `1` at cycle 4 and cycle 7.  
B. Overlapping: outputs `1` at cycle 4; Non-overlapping: outputs `1` at cycle 4 and cycle 7.  
C. Overlapping: outputs `1` at cycle 4 and cycle 7; Non-overlapping: outputs `1` at cycle 4 only.  
D. Overlapping: outputs `1` at cycle 4 only; Non-overlapping: outputs `1` at cycle 4 only.  

**Correct Answer:** C  
**Explanation:**  
Input sequence: `1 0 0 1 0 0 1`.  
- Overlapping detector: The first `1001` completes at index 4 (output = 1). The last `1` of this sequence also acts as the first `1` of the next sequence. The stream continues: `[1] 0 0 1`, completing the second sequence at index 7 (output = 1).  
- Non-overlapping detector: The first `1001` completes at index 4 (output = 1). The detector then resets its search, meaning the `1` at index 4 cannot be reused. The remaining stream is `0 0 1`, which does not match `1001`, so no second output is asserted.

---

### Q10: Binary Multiplier Architecture and Timing
**Difficulty:** Intermediate  
**Topic:** Computer Arithmetic Design  

**Question:**  
When designing a parameterized $N \times N$ unsigned binary multiplier in Verilog, which of the following implementation architectures offers the shortest critical path delay (highest frequency) at the expense of silicon area?

A. Shift-and-Add multiplier controlled by a state machine.  
B. Carry-Save Multiplier (Wallace Tree) structure.  
C. Array Multiplier with Ripple-Carry Adders for intermediate sums.  
D. Booth-coded sequential multiplier.  

**Correct Answer:** B  
**Explanation:**  
A Wallace Tree multiplier uses carry-save adders to reduce the partial products in $O(\log N)$ stages, resulting in a significantly shorter critical path compared to an Array Multiplier (which has $O(N)$ delay due to ripple-carry propagation through rows). A Shift-and-Add multiplier is sequential and takes $N$ clock cycles, making its throughput very low.

---

### Q11: Clock Skew Impact on Setup and Hold Times
**Difficulty:** Intermediate  
**Topic:** Static Timing Analysis (STA)  

**Question:**  
In a synchronous design, the clock path to the launching flip-flop has a delay of $T_{c1}$, and the clock path to the capturing flip-flop has a delay of $T_{c2}$. Define clock skew as $T_{skew} = T_{c2} - T_{c1}$. How does a positive clock skew ($T_{skew} > 0$) affect the setup and hold timing margins of the data path between these two flip-flops?

A. It degrades both setup margin and hold margin.  
B. It improves both setup margin and hold margin.  
C. It improves setup margin (allowing a higher clock frequency) but degrades hold margin (increasing the risk of a hold violation).  
D. It degrades setup margin (requiring a lower clock frequency) but improves hold margin.  

**Correct Answer:** C  
**Explanation:**  
Positive clock skew means the clock arrives at the capture flip-flop *later* than at the launch flip-flop.  
- Setup check: $T_{launch} + T_{clk\_to\_q} + T_{dp} \le T_{clk} + T_{skew} - T_{setup}$. This means positive skew increases the available time for data propagation, improving the setup margin.  
- Hold check: $T_{launch} + T_{clk\_to\_q} + T_{dp} \ge T_{skew} + T_{hold}$. This means positive skew requires the data to remain stable longer, reducing the hold margin and increasing the risk of hold violations.

---

### Q12: Clock-to-Q Delay Variations and STA
**Difficulty:** Intermediate  
**Topic:** Static Timing Analysis (STA)  

**Question:**  
During Static Timing Analysis (STA), how does the tool handle the Clock-to-Q delay ($T_{co}$) variations of a flip-flop when performing setup and hold checks across Process, Voltage, and Temperature (PVT) corners?

A. It uses the maximum $T_{co}$ for hold checks and the minimum $T_{co}$ for setup checks.  
B. It uses the maximum $T_{co}$ for setup checks and the minimum $T_{co}$ for hold checks.  
C. It uses the average $T_{co}$ for both setup and hold checks to avoid pessimism.  
D. It ignores $T_{co}$ variations because clock-gating cells compensate for the delay.  

**Correct Answer:** B  
**Explanation:**  
To be pessimistic and guarantee design functionality:  
- Setup checks look at the worst-case slow scenario. Therefore, the maximum data path delay is used, which includes the maximum clock-to-Q delay ($T_{co, max}$).  
- Hold checks look at the worst-case fast scenario (race condition). Therefore, the minimum data path delay is used, which includes the minimum clock-to-Q delay ($T_{co, min}$).

---

### Q13: Mean Time Between Failures (MTBF) of CDC Synchronizers
**Difficulty:** Intermediate  
**Topic:** Clock Domain Crossing (CDC)  

**Question:**  
The formula for the Mean Time Between Failures (MTBF) of a 2-stage flip-flop synchronizer is given by:  
$$MTBF = \frac{e^{s \cdot T_{tr}}}{T_0 \cdot f_{clk} \cdot f_{data}}$$  
Where $T_{tr}$ is the resolving time available for metastability, $f_{clk}$ is the destination domain clock frequency, $f_{data}$ is the data toggle frequency, and $s$ and $T_0$ are technology-dependent parameters. If the destination clock frequency ($f_{clk}$) is doubled while keeping $f_{data}$ and the clock-to-synchronizer routing delay constant, what is the impact on MTBF?

A. MTBF is halved because $f_{clk}$ is in the denominator.  
B. MTBF remains unchanged because the technology parameters scale linearly.  
C. MTBF decreases exponentially because the settling time $T_{tr}$ (which is approximately $T_{clk} - T_{setup}$) is reduced.  
D. MTBF increases exponentially because higher frequencies cause faster electron transition rates.  

**Correct Answer:** C  
**Explanation:**  
Although $f_{clk}$ appears in the denominator, the most critical term is $T_{tr}$ in the exponent. Since $T_{tr}$ is the time available for the first synchronizer stage to resolve before the second stage samples it, it is bounded by the clock period ($T_{clk} = 1/f_{clk}$). Doubling the frequency cuts the clock period in half, drastically reducing $T_{tr}$. Because $T_{tr}$ is in the exponent ($e^{s \cdot T_{tr}}$), this results in an exponential decrease in the MTBF, making the synchronizer far more prone to failure.

---

### Q14: Setup and Hold Time Constraints under Clock Jitter
**Difficulty:** Intermediate  
**Topic:** Static Timing Analysis (STA)  

**Question:**  
How does clock jitter (short-term clock period variations) impact the setup and hold timing equations analyzed by an STA tool?

A. Jitter degrades both the setup timing margin and the hold timing margin.  
B. Jitter degrades the setup timing margin but does not affect the hold timing margin.  
C. Jitter does not affect the setup timing margin but degrades the hold timing margin.  
D. Jitter improves setup timing margin because it averages out the clock period.  

**Correct Answer:** B  
**Explanation:**  
- Setup checks occur between two successive clock edges (Launch at edge $N$, Capture at edge $N+1$). If jitter reduces the actual clock period of that cycle, setup violation can occur. Thus, jitter must be subtracted from the setup target.  
- Hold checks occur on the *same* clock edge (Launch at edge $N$, Capture at edge $N$). Since both launch and capture are triggered by the exact same clock event, any absolute shift in that edge (jitter) affects both flip-flops simultaneously. Therefore, clock jitter does not affect hold timing checks.

---

### Q15: Odd Clock Divider Design (Divide-by-3)
**Difficulty:** Intermediate  
**Topic:** Clock Dividers  

**Question:**  
To generate a glitch-free divide-by-3 clock with an exact 50% duty cycle from a high-frequency source clock `clk_in`, which of the following RTL design methodologies is correct?

A. Use a 2-bit counter that increments on the rising edge of `clk_in`. Use a combinational decoder to generate a clock that is high for 1.5 cycles.  
B. Design two intermediate clocks: `clk_p` (which is high for 1 cycle and low for 2 cycles, shifting on the rising edge of `clk_in`) and `clk_n` (which is the same as `clk_p` but shifts on the falling edge of `clk_in`). Then, OR these two clocks together (`clk_out = clk_p | clk_n`).  
C. Design two intermediate clocks: `clk_p` (high for 1 cycle, low for 2 cycles, shifting on the rising edge of `clk_in`) and `clk_n` (same as `clk_p` but shifting on the falling edge of `clk_in`). Then, AND these two clocks together (`clk_out = clk_p & clk_n`).  
D. Generate a divide-by-6 clock using a standard counter and pass it through a PLL.  

**Correct Answer:** B  
**Explanation:**  
For a divide-by-3 clock:  
- `clk_p` has a duty cycle of 33.3% (high for 1 reference cycle, low for 2 reference cycles, triggered on rising edge).  
- `clk_n` has the same waveform but is triggered on the falling edge of `clk_in` (shifted by 0.5 cycles).  
- ORing them together: `clk_out = clk_p | clk_n`. The high phase starts with the rising edge of `clk_p` and extends to the falling edge of `clk_n`. Total high duration is $1.0 + 0.5 = 1.5$ reference clock cycles. The total period is 3 reference clock cycles. Thus, the duty cycle is $1.5 / 3 = 50\%$.

---

### Q16: Gated Clock Verification and STA Debugging
**Difficulty:** Hard  
**Topic:** Clock Gating & Timing Analysis  

**Question:**  
A clock gating cell is implemented using a latch-based design: an active-low latch followed by an AND gate (where the latch input is `EN` and clock input is `CLK`). During gate-level simulation, you observe a glitch on the gated clock line `gclk` when `EN` transitions from `0` to `1`. What timing violation occurred, and how is it resolved in STA?

```
          +---+
EN ------| D |      +---+
         |   |------|   \
CLK --o--| G |      |    )--- gclk
      |  +---+      |   /
      +-------------|  +---+
                    +---+
```

A. A setup violation occurred at the AND gate because the enable path was too slow; resolve it by adding delay to the `CLK` path.  
B. A hold violation occurred at the latch because `EN` changed too close to the falling edge of `CLK`; resolve it by defining `gclk` as a generated clock in the SDC.  
C. A setup/hold violation occurred on the clock-gating check at the AND gate because the output of the latch changed while `CLK` was high; resolve it by ensuring the setup/hold time of the latch is met relative to the rising edge of the clock.  
D. A setup violation occurred on the enable input of the latch relative to the falling edge of `CLK`, causing the latch output to transition while `CLK` is high. Resolve this by placing a setup constraint (`set_clock_gating_check`) to ensure the latch output stabilizes before `CLK` goes high.  

**Correct Answer:** D  
**Explanation:**  
In an active-low latch + AND gate clock gating cell, the enable signal `EN` must be captured by the latch on the falling edge of `CLK`. If the enable input setup time is violated relative to the falling edge of `CLK`, the latch output will transition *after* the falling edge of `CLK` (potentially while `CLK` is still high or during its transitions), causing the AND gate output to glitch. In STA, this is constrained using `set_clock_gating_check -setup`, which ensures `EN` is stable before the latch gates the clock.

---

### Q17: Clock Frequency Calculation under Timing Constraints
**Difficulty:** Hard  
**Topic:** Static Timing Analysis (STA)  

**Question:**  
Calculate the maximum operating clock frequency ($F_{max}$) for a synchronous data path between two flip-flops ($FF_1$ and $FF_2$) given the following parameters:  
- Source Clock path delay to $FF_1$ ($T_{c1}$) = $1.2\text{ ns}$  
- Destination Clock path delay to $FF_2$ ($T_{c2}$) = $0.8\text{ ns}$  
- Flip-Flop Clock-to-Q delay ($T_{co}$) = $[0.2\text{ ns} \text{ min}, 0.5\text{ ns} \text{ max}]$  
- Flip-Flop Setup time ($T_{setup}$) = $0.3\text{ ns}$  
- Flip-Flop Hold time ($T_{hold}$) = $0.1\text{ ns}$  
- Combinational data path propagation delay ($T_{pd}$) = $[1.5\text{ ns} \text{ min}, 3.05\text{ ns} \text{ max}]$  
- Clock Jitter ($T_{jitter}$) = $0.15\text{ ns}$  

A. $217.4\text{ MHz}$  
B. $227.2\text{ MHz}$  
C. $243.9\text{ MHz}$  
D. $263.1\text{ MHz}$  

**Correct Answer:** B  
**Explanation:**  
The setup timing equation is:  
$$T_{clk} + T_{c2} - T_{c1} \ge T_{co, max} + T_{pd, max} + T_{setup} + T_{jitter}$$  
Substituting the given values:  
$$T_{clk} + 0.8\text{ ns} - 1.2\text{ ns} \ge 0.5\text{ ns} + 3.05\text{ ns} + 0.3\text{ ns} + 0.15\text{ ns}$$  
$$T_{clk} - 0.4\text{ ns} \ge 4.0\text{ ns}$$  
$$T_{clk} \ge 4.4\text{ ns}$$  
$$F_{max} = \frac{1}{4.4\text{ ns}} = 227.27\text{ MHz}$$  
This matches Option B.

---

### Q18: Asynchronous FIFO Depth Calculation
**Difficulty:** Hard  
**Topic:** FIFO Buffer Design  

**Question:**  
An asynchronous FIFO is used to buffer data packets between two clock domains:  
- Write clock frequency ($f_w$) = $200\text{ MHz}$  
- Read clock frequency ($f_r$) = $70\text{ MHz}$  
- A burst size of $120$ data items is written continuously to the FIFO.  
- During a burst, there are no idle cycles between writes (1 write per clock cycle).  
- The read side can read at most 1 item every 3 read clock cycles (due to interface overhead).  
- Assume that the write and read clocks have no jitter, but the start of the write burst and the start of the read operation are completely unsynchronized.  
What is the minimum FIFO depth required to prevent data overflow under the worst-case timing scenario?

A. 78  
B. 92  
C. 106  
D. 112  

**Correct Answer:** C  
**Explanation:**  
The time to write 120 items is $T_{burst} = 120 \times (1 / 200\text{ MHz}) = 600\text{ ns}$.  
The read period is $T_r = 1 / 70\text{ MHz} \approx 14.285\text{ ns}$. Reading 1 item requires 3 read cycles, which takes $3 \times 14.285\text{ ns} = 42.857\text{ ns}$.  
During the $600\text{ ns}$ write burst, the minimum number of items read under the worst-case asynchronous phase offset is:  
$$\text{Reads}_{min} = \lfloor \frac{600\text{ ns}}{42.857\text{ ns}} \rfloor = 14 \text{ items}$$  
Thus, the minimum FIFO depth to prevent overflow is:  
$$\text{FIFO Depth} = 120 - 14 = 106\text{ items}$$  
This matches Option C.

---

### Q19: Divide-by-5 Clock Design with 50% Duty Cycle
**Difficulty:** Hard  
**Topic:** Clock Dividers  

**Question:**  
To implement a divide-by-5 clock with an exact 50% duty cycle from a high-frequency clock `clk` without using a PLL, a designer uses a 3-bit synchronous counter (`count[2:0]`) that counts from `0` to `4` (resetting to `0` on the next cycle). Which of the following boolean equations for `clk_out` correctly implements the 50% duty cycle clock, assuming the flip-flops trigger on the rising edge of `clk` and the output must be glitch-free?

A. `clk_out = (count == 0) | (count == 1)`  
B. Generate `clk_p` which is high when `count` is `0` or `1` (on the rising edge of `clk`), and `clk_n` which is the same as `clk_p` but registered on the falling edge of `clk`. Then set `clk_out = clk_p | clk_n`.  
C. Generate `clk_p` which is high when `count` is `0` or `1` (on the rising edge of `clk`), and `clk_n` which is the same as `clk_p` but registered on the falling edge of `clk`. Then set `clk_out = clk_p & clk_n`.  
D. `clk_out = count[2]`  

**Correct Answer:** B  
**Explanation:**  
A divide-by-5 clock has a period of 5 input clock cycles. A 50% duty cycle requires the output to be high for exactly 2.5 cycles and low for 2.5 cycles.  
- `clk_p` is generated on the rising edge of `clk` and is high for 2 cycles (e.g., when `count` is `0` or `1`) and low for 3 cycles.  
- `clk_n` is the same signal but shifted by 0.5 cycles using a falling-edge register.  
- By ORing `clk_p` and `clk_n`, the high phase starts at the rising edge of `clk_p` and ends at the falling edge of `clk_n` (2.5 cycles total). This achieves a glitch-free 50% duty cycle clock. (If we ANDed them, the high phase would be $2.0 - 0.5 = 1.5$ cycles).

---

### Q20: Multi-Bit CDC Synchronization Failures under Skew
**Difficulty:** Hard  
**Topic:** Clock Domain Crossing (CDC)  

**Question:**  
A designer is crossing a multi-bit control vector representing a state index from a $100\text{ MHz}$ clock domain to an asynchronous $25\text{ MHz}$ clock domain. Although the designer converted the state index to Gray code before passing it through a standard 2-stage flip-flop synchronizer in the receiver domain, the system still intermittently reads corrupted states. What is the root cause of this failure?

A. Gray code only prevents metastability for sequential counter values (where the value increases/decreases by exactly 1); if the state index jumps non-sequentially (e.g., from State 2 to State 4), multiple bits will change simultaneously, causing skew-induced corruption.  
B. The 2-stage synchronizer is too slow to resolve the metastability of Gray coded signals because Gray code has higher propagation delay than binary code.  
C. The receiver clock domain frequency ($25\text{ MHz}$) is lower than the sender frequency ($100\text{ MHz}$), which violates the Nyquist rate for synchronizers.  
D. The Gray-to-binary decoder in the receiver domain has a race condition in its XOR gates.  

**Correct Answer:** A  
**Explanation:**  
Gray code only guarantees a single-bit transition between *consecutive* integers. In state machines or control logic, transitions often jump non-sequentially (e.g., state `010` to `101`). When multiple bits change simultaneously, routing skew across the bus lines will cause the receiver's synchronizers to sample the bits at different times, resulting in corrupted intermediate states. For non-sequential multi-bit signals, one must use a handshake protocol, a FIFO, or a net-delay-constrained mux-synchronizer.
