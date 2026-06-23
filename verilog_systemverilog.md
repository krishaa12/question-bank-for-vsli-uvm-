# Verilog & SystemVerilog MCQ Bank

---

### Q21: SystemVerilog DataTypes and Logic State Representation
**Difficulty:** Basic  
**Topic:** Data Types  

**Question:**  
Which of the following statements is correct regarding the simulation behavior and characteristics of SystemVerilog data types (`int`, `integer`, `bit`, `logic`, and `wire`)?

A. `bit` is a 4-state type initialized to `X` by default, whereas `logic` is a 2-state type initialized to `0`.  
B. `int` is a 2-state, 32-bit signed integer type initialized to `0`, whereas `integer` is a 4-state, 32-bit signed type initialized to `X`.  
C. `wire` can be assigned inside procedural `always` blocks using non-blocking assignments.  
D. `logic` supports multiple active drivers (e.g., in a tri-state bus configuration) without compiler or simulation errors.  

**Correct Answer:** B  
**Explanation:**  
`int` is a 2-state signed 32-bit variable type initialized to `0` at $t=0$. `integer` is a legacy Verilog 4-state signed 32-bit variable type initialized to `X` by default. `logic` is a 4-state variable type initialized to `X` and does not support multiple structural drivers (it will cause a compilation error if driven by multiple sources, unlike `wire` which resolves multiple drivers).

---

### Q22: Task vs. Function Execution Semantics
**Difficulty:** Basic  
**Topic:** Tasks and Functions  

**Question:**  
A candidate wants to write a method that drives a handshake protocol on an interface. Under what condition is the candidate *forced* to implement this method as a SystemVerilog `task` rather than a `function`?

A. The method needs to return more than one output value.  
B. The method must be executed within an `always_comb` block.  
C. The method contains time-consuming statements (e.g., `@(posedge clk)`, `#10`, or `wait(ready)`).  
D. The method is defined inside a package and imported into multiple modules.  

**Correct Answer:** C  
**Explanation:**  
In SystemVerilog, a `function` must execute in zero simulation time. It cannot contain blocking statements, event control (`@`), delay controls (`#`), or wait statements (`wait`). If a method needs to block or consume simulation time (such as driving an interface over clock cycles), it *must* be implemented as a `task`. (Tasks can consume time, whereas functions cannot).

---

### Q23: Syntactic and Compile-Time Enforcements of Modports
**Difficulty:** Basic  
**Topic:** Interfaces & Modports  

**Question:**  
What is the primary compile-time benefit of defining `modports` inside a SystemVerilog interface?

A. Modports resolve clock-domain crossing setup/hold timing margins during gate-level simulation.  
B. Modports dynamically allocate FIFO memory channels for connected modules.  
C. Modports enforce signal directionality (input, output, inout, or ref) on the module connections, preventing illegal assignments at compile time.  
D. Modports allow tasks defined in modules to be imported by the interface.  

**Correct Answer:** C  
**Explanation:**  
Modports define the direction of signals inside an interface from the perspective of the connecting module. For example, a driver module can view `valid` as an `output` and `ready` as an `input`, while the monitor views both as `input`. The compiler enforces these directions, flagging an error if a module attempts to write to a signal marked as `input` in its modport.

---

### Q24: SystemVerilog Dynamic Arrays, Queues, and Associative Arrays
**Difficulty:** Basic  
**Topic:** Arrays  

**Question:**  
You need to model a sparse memory mapping of a 64-bit address space where only a few hundred non-contiguous memory locations will be written to and read from during simulation. Which array type is most memory-efficient and appropriate for this requirement?

A. A dynamic array: `bit [31:0] mem []`  
B. A fixed-size multidimensional array: `bit [31:0] mem [2**64]`  
C. An associative array: `bit [31:0] mem [bit [63:0]]`  
D. A queue: `bit [31:0] mem [$]`  

**Correct Answer:** C  
**Explanation:**  
Associative arrays model sparse memories because they do not allocate contiguous memory up front. Instead, they allocate memory dynamically for individual elements only when they are written to, using a lookup key (in this case, the 64-bit address index). A fixed-size array of size $2^{64}$ is compile-time impossible, a dynamic array requires allocating a large contiguous chunk which is impractical for a sparse 64-bit space, and a queue is optimized for FIFO insertion/removal rather than sparse lookups.

---

### Q25: Randomization of Non-Rand Variables
**Difficulty:** Basic  
**Topic:** Randomization  

**Question:**  
In a SystemVerilog class, a configuration variable `addr` is defined without the `rand` or `randc` keywords: `bit [31:0] addr;`. During a test, you need to randomize `addr` such that it falls within the range `[100:200]`. Which of the following code snippets correctly accomplishes this without modifying the class definition?

A. `assert(std::randomize(my_class_inst.addr) with {my_class_inst.addr inside {[100:200]};});`  
B. `my_class_inst.randomize(addr) with {addr inside {[100:200]};}`  
C. `my_class_inst.addr.randomize() with {addr inside {[100:200]};}`  
D. `assert(randomize(my_class_inst.addr) with {addr >= 100 && addr <= 200;});`  

**Correct Answer:** A  
**Explanation:**  
The scope resolution syntax `std::randomize(variable)` is a built-in function that allows randomizing any variable passed to it (including non-rand class variables or local variables), subject to inline constraints. Calling `class_inst.randomize()` only randomizes variables declared with the `rand` or `randc` qualifiers in that class.

---

### Q26: Stratified Event Queue Execution Flow
**Difficulty:** Intermediate  
**Topic:** Stratified Event Queue  

**Question:**  
Consider the following SystemVerilog code snippet:
```systemverilog
initial begin
  a = 1;
  #0;
  b = 1;
end
```
In which event queue regions are the assignments to `a` and `b` scheduled and executed?

A. Both `a = 1` and `b = 1` are executed in the Active region.  
B. `a = 1` is executed in the Active region, and `b = 1` is executed in the Inactive region.  
C. `a = 1` is executed in the Active region; the `#0` delay schedules the execution of `b = 1` in the Inactive region of the current time step.  
D. `a = 1` is executed in the Active region, and `b = 1` is executed in the Reactive region.  

**Correct Answer:** C  
**Explanation:**  
Blocking assignments are scheduled in the Active region. A `#0` delay suspends the current process and schedules its resumption in the Inactive region of the current time step. When the Active region becomes empty, events in the Inactive region are processed, meaning the assignment `b = 1` is executed in the Inactive region.

---

### Q27: Resolving Simulator Race Conditions in Procedural Blocks
**Difficulty:** Intermediate  
**Topic:** Race Conditions  

**Question:**  
Analyze the following code which contains a simulation race condition at the clock edge:
```systemverilog
// Module A
always @(posedge clk) begin
  q <= d;
end

// Module B
always @(posedge clk) begin
  y = q; // Race condition!
end
```
To guarantee that `y` always captures the old value of `q` (before the clock edge transition) across all IEEE-compliant simulators, how should the assignment in Module B be modified?

A. Change Module B to: `always @(posedge clk) y <= q;`  
B. Change Module B to: `always @(posedge clk) #1 y = q;`  
C. Change Module B to: `always @(negedge clk) y = q;`  
D. Change Module B to: `always_comb y = q;`  

**Correct Answer:** A  
**Explanation:**  
By changing the assignment in Module B to a non-blocking assignment (`y <= q;`), the simulator evaluates the right-hand side (`q`) in the Active region using its current value (which is the pre-edge value, since `q <= d` updates in the NBA region) and schedules the write to `y` in the NBA region. This eliminates the race condition and guarantees that `y` captures the old value of `q` before it is overwritten by `d`.

---

### Q28: Calling Tasks from Functions in SystemVerilog
**Difficulty:** Intermediate  
**Topic:** Tasks and Functions  

**Question:**  
Under the IEEE 1800-2017 SystemVerilog standard, can a `function` call a `task`, and what are the limitations?

A. No, a function can never call a task under any circumstances.  
B. Yes, a function can call a task only if the task is declared as `automatic` and returns `void`.  
C. Yes, a function can call a task, but only if the task does not consume simulation time (i.e., it contains no delay, event, or wait statements). If the task does consume time, the behavior is undefined.  
D. Yes, a function can spawn a task inside a `fork-join_none` block, which schedules the task to run as a separate concurrent process that does not block the calling function.  

**Correct Answer:** D  
**Explanation:**  
A function cannot block the execution flow. Thus, it cannot call a task that consumes time directly. However, a function *can* call a task if it is spawned inside a `fork-join_none` block because `fork-join_none` returns immediately without waiting for the spawned process to execute or block. (Calling a non-blocking task is also permitted if it is cast to `void`, but only if that task does not block. Spawning it via `fork-join_none` is the standard way to run a time-consuming task from a function context).

---

### Q29: Dynamic Array Resizing Mechanics
**Difficulty:** Intermediate  
**Topic:** Arrays  

**Question:**  
Given the following code block, what will be the sizes of `arr` and the values of its elements after execution?
```systemverilog
int arr[];
initial begin
  arr = new[3];
  arr = '{10, 20, 30};
  arr = new[5](arr);
  arr[3] = 40;
end
```

A. Size of `arr` = 5; elements are `{10, 20, 30, 40, X}`  
B. Size of `arr` = 5; elements are `{10, 20, 30, 40, 0}`  
C. Size of `arr` = 5; elements are `{0, 0, 0, 40, 0}`  
D. A compilation error occurs because `new[5](arr)` is invalid syntax for dynamic arrays.  

**Correct Answer:** B  
**Explanation:**  
The syntax `new[5](arr)` allocates a new dynamic array of size 5 and copies the contents of the old array `arr` into the first 3 indices. The remaining 2 indices are initialized to their default value (since `arr` is of type `int` (2-state), the default is `0`). After setting `arr[3] = 40`, the elements are `{10, 20, 30, 40, 0}`.

---

### Q30: Class Casting Rules and Dynamics
**Difficulty:** Intermediate  
**Topic:** Class Casting  

**Question:**  
Consider the class hierarchy: `class Parent; ... endclass` and `class Child extends Parent; ... endclass`. Let `p` be a handle of type `Parent` and `c` be a handle of type `Child`. Which of the following assignments is syntactically valid but requires a dynamic cast (`$cast`) to succeed at runtime?

A. `p = c;`  
B. `c = p;`  
C. `$cast(p, c);`  
D. `$cast(c, p);` (where `p` currently points to an instance of `Child`)  

**Correct Answer:** D  
**Explanation:**  
- Upcasting (`p = c;`) assigns a derived class handle to a base class handle. This is always safe and allowed implicitly at compile time.  
- Downcasting (`c = p;`) assigns a base class handle to a derived class handle. The compiler blocks this because a Parent handle might not point to a Child instance. To bypass this compile check, a dynamic cast `$cast(c, p)` is used. At runtime, the simulator checks if the object currently pointed to by `p` is actually a `Child` (or subclass). Since it is, the cast succeeds.

---

### Q31: Shallow Copy vs. Deep Copy Behavior
**Difficulty:** Intermediate  
**Topic:** Class Copies  

**Question:**  
Class `Transaction` contains a handle to another class: `Header hdr;`. A shallow copy is performed: `tr2 = new tr1;`. If a testbench then modifies a member variable of `tr2.hdr` (e.g., `tr2.hdr.src_id = 5;`), how does this affect `tr1`?

A. `tr1` is unaffected because `tr2` is a copy of `tr1`.  
B. `tr1.hdr.src_id` also changes to 5 because a shallow copy only copies the class handle (reference) of nested objects, meaning both `tr1` and `tr2` point to the same `Header` object.  
C. A runtime Null Pointer Dereference error occurs because the nested handle `hdr` is not allocated in `tr2`.  
D. The compiler flags this as an error because nested class copies require the `deep` keyword.  

**Correct Answer:** B  
**Explanation:**  
A shallow copy (`new`) copies all properties of the class. For basic data types, it copies their values. For object handles, it copies the *handle* (reference) but does not duplicate the object itself. Therefore, both `tr1.hdr` and `tr2.hdr` point to the exact same memory location of the `Header` object. Modifying `tr2.hdr.src_id` affects `tr1.hdr.src_id`. A deep copy requires custom code that explicitly allocates a new nested object: `tr2.hdr = new tr1.hdr;`.

---

### Q32: Thread Control: fork-join vs. fork-join_any vs. fork-join_none
**Difficulty:** Intermediate  
**Topic:** Concurrency & Thread Control  

**Question:**  
Observe the following code block:
```systemverilog
initial begin
  fork
    begin #10; $display("Thread 1"); end
    begin #20; $display("Thread 2"); end
  join_any
  disable fork;
  $display("Done");
end
```
What is the sequence of printed messages and the simulation times at which they are printed?

A. At $t=10$: "Thread 1", "Done". At $t=20$: "Thread 2".  
B. At $t=10$: "Thread 1", "Done". Thread 2 is killed and does not print.  
C. At $t=10$: "Thread 1". At $t=20$: "Thread 2", "Done".  
D. At $t=10$: "Thread 1", "Thread 2", "Done".  

**Correct Answer:** B  
**Explanation:**  
`join_any` blocks the parent thread until *any* of the spawned threads complete. At $t=10$, Thread 1 completes. The parent thread resumes and immediately calls `disable fork`, which terminates all active child processes spawned by the current process block. Consequently, Thread 2 is terminated before it can complete at $t=20$. The statement "Done" is then printed at $t=10$.

---

### Q33: SystemVerilog Semaphores vs. Mailboxes
**Difficulty:** Intermediate  
**Topic:** Interprocess Communication  

**Question:**  
In a SystemVerilog testbench, what is the key functional difference between a `semaphore` and a `mailbox`?

A. A semaphore is used to pass data packets between two modules, whereas a mailbox is used to count clock cycles.  
B. A semaphore is a synchronization primitive used to manage shared resources (acting like a bucket of keys using `get()` and `put()`), whereas a mailbox is a message-passing queue used to transmit typed or untyped data objects between threads.  
C. A mailbox is always non-blocking, whereas a semaphore always blocks the thread until a key is available.  
D. Semaphores are restricted to module blocks, while mailboxes can only be used in program blocks.  

**Correct Answer:** B  
**Explanation:**  
- Semaphores represent shared resource locks (using a counter of keys). A process gets keys to access a resource and puts them back.  
- Mailboxes are FIFO-like queues used to transfer actual transactional objects (messages) between a producer thread (using `put`) and a consumer thread (using `get`).

---

### Q34: Limitations of randc variables
**Difficulty:** Intermediate  
**Topic:** Randomization Constraints  

**Question:**  
A designer uses the `randc` modifier for an 8-bit packet ID variable: `randc bit [7:0] pkt_id;`. During simulation, the designer calls `randomize()` 300 times. What is the expected behavior and limitation of `randc` here?

A. The variable will produce completely duplicate values every 8 cycles.  
B. The variable will cycle through all 256 unique permutations of the range `[0:255]` before any value is repeated. The second cycle of permutations starts on the 257th call.  
C. The compiler will crash if `randomize()` is called more than 256 times because `randc` memory allocation cannot exceed the bit-width.  
D. `randc` can only be used with 2-state variables of size 4 bits or less.  

**Correct Answer:** B  
**Explanation:**  
`randc` (random cyclic) guarantees that it will cycle through all possible values in its domain in a random order without repeating any value until all values have been chosen. For an 8-bit variable, there are $2^8 = 256$ unique values. After 256 calls, the permutation is exhausted, and the solver automatically starts a new random permutation of those 256 values.

---

### Q35: Callback Mechanism Design Pattern
**Difficulty:** Intermediate  
**Topic:** Verification Design Patterns  

**Question:**  
In SystemVerilog, how does the callback mechanism allow a test case to modify the behavior of a driver component in the environment without modifying the driver's original source code?

A. By using the UVM factory to override the driver with a completely new class.  
B. By defining a base callback class with virtual methods (hooks), registering it in the driver, calling these hook methods inside the driver's runtime tasks, and extending the callback class in the test to override those virtual hooks.  
C. By modifying the driver's internal variables directly from the test using hierarchical path references.  
D. By passing a mailbox containing configuration settings into the driver's constructor.  

**Correct Answer:** B  
**Explanation:**  
The callback pattern defines an interface class (the callback base class) with empty virtual methods (e.g., `pre_transmit()`, `post_transmit()`). The driver class holds a list of these callback objects and calls their hook methods at specific execution points. A test case can extend the callback class, implement custom behavior in the overridden methods, and register this class with the driver. When the driver runs, it executes the test's custom code at those hook points.

---

### Q36: Polymorphism and Virtual Method Binding
**Difficulty:** Hard  
**Topic:** Object-Oriented Programming  

**Question:**  
Consider the following SystemVerilog class declarations:
```systemverilog
class Packet;
  function void display();
    $display("Base Packet");
  endfunction
endclass

class BadPacket extends Packet;
  virtual function void display();
    $display("Bad Packet");
  endfunction
endclass

class ErrorPacket extends BadPacket;
  function void display();
    $display("Error Packet");
  endfunction
endclass

initial begin
  Packet p;
  BadPacket bp;
  ErrorPacket ep = new();
  
  p = ep;
  bp = ep;
  
  p.display();
  bp.display();
end
```
What does the simulation print?

A. "Base Packet" followed by "Error Packet"  
B. "Error Packet" followed by "Error Packet"  
C. "Base Packet" followed by "Bad Packet"  
D. "Error Packet" followed by "Bad Packet"  

**Correct Answer:** A  
**Explanation:**  
- `p` is a handle of type `Packet`. Since `Packet::display()` is *not* declared as `virtual`, the method resolution is determined at compile-time by the handle type itself (static binding). Thus, `p.display()` calls `Packet::display()`, printing "Base Packet".  
- `bp` is a handle of type `BadPacket`. In `BadPacket`, the `display()` method is declared as `virtual`. Once a method is declared as `virtual`, it remains virtual in all subclasses derived from it (like `ErrorPacket`). Therefore, calling `bp.display()` resolves at runtime to the actual object type (`ErrorPacket`), printing "Error Packet".

---

### Q37: Fibonacci Sequence Generation using Array Constraints
**Difficulty:** Hard  
**Topic:** Randomization Constraints  

**Question:**  
You are asked to write a constraint block in a SystemVerilog class to generate a sequence of 10 elements stored in a dynamic array `fib[]` such that the elements represent the Fibonacci sequence ($fib[i] = fib[i-1] + fib[i-2]$). Assume $fib[0] = 0$ and $fib[1] = 1$. Which of the following constraint blocks is correct and will successfully solve?

A.
```systemverilog
constraint c_fib {
  fib.size() == 10;
  fib[0] == 0;
  fib[1] == 1;
  foreach (fib[i]) {
    if (i > 1) {
      fib[i] == fib[i-1] + fib[i-2];
    }
  }
}
```
B.
```systemverilog
constraint c_fib {
  fib.size() == 10;
  fib[0] == 0;
  fib[1] == 1;
  foreach (fib[i]) {
    fib[i] == (i <= 1) ? i : fib[i-1] + fib[i-2];
  }
}
```
C.
```systemverilog
constraint c_fib {
  fib.size() == 10;
  fib[0] == 0;
  fib[1] == 1;
  solve fib.size() before fib;
  foreach (fib[i]) {
    if (i >= 2) {
      fib[i] == fib[i-1] + fib[i-2];
    }
  }
}
```
D. Both A and C are functionally correct and valid in SystemVerilog.  

**Correct Answer:** D  
**Explanation:**  
Both A and C correctly implement the constraints. The `foreach` loop iterates over the array indices. The condition `if (i > 1)` or `if (i >= 2)` restricts the recurrence relation to valid indices. Option C's `solve fib.size() before fib` is a good practice because it tells the solver to determine the size of the array before evaluating the array elements' constraints (though since `size() == 10` is state-independent, the solver handles this fine, making both valid). Option B is invalid because referencing `fib[i-1]` when `i=0` evaluates to `fib[-1]`, causing a runtime out-of-bounds constraint failure.

---

### Q38: Clocking Block Semantics and Stratified Event Queue Interaction
**Difficulty:** Hard  
**Topic:** Clocking Blocks & Event Queue  

**Question:**  
How do SystemVerilog `clocking blocks` prevent testbench-to-DUT setup/hold race conditions? In which regions of the Stratified Event Queue are the clocking block inputs sampled and outputs driven?

A. Inputs are sampled in the Active region, and outputs are driven in the NBA region.  
B. Inputs are sampled in the Pre-Active region, and outputs are driven in the Postponed region.  
C. Inputs are sampled in the Preponed region of the current time step (capturing stable values before any clock edge triggers), and outputs are driven into the NBA (Non-Blocking Assignment) region.  
D. Inputs are sampled in the Observed region, and outputs are driven in the Re-Active region.  

**Correct Answer:** C  
**Explanation:**  
To prevent race conditions:  
- Clocking block inputs with default skew (e.g., `1step`) are sampled in the **Preponed** region of the current time step. This captures the state of the signals immediately before the time step begins (ensuring they are stable and unaffected by clock edge transitions).  
- Clocking block outputs are driven with a non-blocking assignment delay, which schedules them to be updated in the **NBA** region, preventing write-before-read races at the DUT inputs.

---

### Q39: Why Interfaces Cannot Replace Mailboxes
**Difficulty:** Hard  
**Topic:** Testbench Architecture  

**Question:**  
A designer argues that because SystemVerilog `interfaces` can bundle signals and support task/function calling (via modports), they can completely replace `mailboxes` for communication between testbench components like Generators and Drivers. Why is this argument incorrect?

A. Interfaces are static design units elaborated at compile time, meaning they cannot support dynamic data routing, thread blocking synchronization, or queueing of dynamic transaction class objects (`uvm_sequence_item`) between asynchronous verification processes.  
B. Interfaces cannot be passed to class objects as handles.  
C. Mailboxes are synthesizable into hardware registers, whereas interfaces are strictly simulation-only constructs.  
D. Interfaces do not support virtual methods, which are required for polymorphism in driver connections.  

**Correct Answer:** A  
**Explanation:**  
SystemVerilog interfaces represent static physical wires and logical connections elaborated at compile time. They cannot hold dynamic queues of class-based objects or provide thread synchronization (like a mailbox blocking a generator when full and releasing it when empty). Mailboxes are dynamic software objects managed at runtime to coordinate communication between asynchronous threads.

---

### Q40: Multi-Dimensional Dynamic Array Size Randomization
**Difficulty:** Hard  
**Topic:** Randomization Constraints  

**Question:**  
You want to randomize a two-dimensional dynamic array `bit [7:0] data[][]` such that:  
1. The outer array has a size of 5.  
2. Each inner array has a size that is exactly twice the index of the outer array (i.e., `data[i].size() == 2 * i`).  
Which of the following constraint blocks is correct?

A.
```systemverilog
constraint c_size {
  data.size() == 5;
  foreach (data[i]) {
    data[i].size() == 2 * i;
  }
}
```
B.
```systemverilog
constraint c_size {
  data.size() == 5;
  foreach (data[i, j]) {
    data[i].size() == 2 * i;
  }
}
```
C.
```systemverilog
constraint c_size {
  data.size() == 5;
  foreach (data[i]) {
    data[i].size() == 2 * data[i];
  }
}
```
D. Multi-dimensional array sizes cannot be constrained in SystemVerilog; they must be resized using `new[]` inside the `pre_randomize()` function.  

**Correct Answer:** A  
**Explanation:**  
In SystemVerilog, the size of nested dynamic arrays can be constrained directly inside a `foreach` loop over the outer array. The variable `i` is the index of the outer array, which is resolved by the solver. Thus, `data[i].size() == 2 * i` is valid and correct. Option B is incorrect because `foreach(data[i, j])` iterates over elements rather than outer array keys, and Option C attempts to use the array content (`data[i]`) instead of the index `i` to constrain size.
