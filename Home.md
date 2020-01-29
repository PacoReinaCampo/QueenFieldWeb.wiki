# ABSTRACTION LEVELS

1. **System Level (SystemC/SystemVerilog)**
* **SystemC System Description Language**

https://en.wikipedia.org/wiki/SystemC

* **SystemVerilog System Description Language**

https://en.wikipedia.org/wiki/SystemVerilog

2. **Behavioral & Register Transfer Level (VHDL/Verilog)**
* **VHDL Hardware Description Language**

https://en.wikipedia.org/wiki/VHDL

* **Verilog Hardware Description Language**

https://en.wikipedia.org/wiki/Verilog

3. **Logical Gate Level**
4. **Physical Gate Level**
5. **Switch Level (GDS)**

https://en.wikipedia.org/wiki/GDSII

# OPEN SOURCE TOOLS

1. **Modeling System Level Hardware**

A System Design Language Editor is any editor that allows to generate software code. A System Design Language is a formal language, which comprises a Programming Language (input), producing a Hardware Description (output). Programming languages are used in computer programming to implement algorithms. The description of a programming language is  split into the two components of syntax (form) and semantics (meaning).

https://github.com/emacs-mirror/emacs

2. **Simulating System Level Hardware**

A System Description Language Simulator (translator) is a computer program that translates computer code written in a Programming Language (the source language) into a Hardware Design Language (the target language). The compiler is primarily used for programs that translate source code from a high-level programming language to a low-level language to create an executable program.

https://github.com/verilator/verilator

3. **System Description Language Verifier**

A UVM standard improves interoperability and reduces the cost of repurchasing and rewriting IP for each new project or Electronic Design Automation tool. It also makes it easier to reuse verification components. The UVM Class Library provides generic utilities, such as component hierarchy, Transaction Library Model or configuration database, which enable the user to create virtually any structure wanted for the testbench.

https://github.com/PacoReinaCampo/UVM

4. **Describing Register Transfer Level Hardware**

A Hardware Description Language Editor is any editor that allows to generate hardware code. Hardware Description Language is a specialized computer language used to describe the structure and behavior of digital logic circuits. It allows for the synthesis of a HDL into a netlist, which can then be synthesized, placed and routed to produce the set of masks used to create an integrated circuit.

https://github.com/emacs-mirror/emacs

5. **Simulating Register Transfer Level Hardware**

A Hardware Description Language Simulator uses mathematical models to replicate the behavior of an actual hardware device. Simulation software allows for modeling of circuit operation and is an invaluable analysis tool. Simulating a circuit’s behavior before actually building it can greatly improve design efficiency by making faulty designs known as such, and providing insight into the behavior of electronics circuit designs.

https://github.com/ghdl/ghdl

https://github.com/steveicarus/iverilog

6. **Synthesizing Register Transfer Level Hardware**

A Hardware Description Language Synthesizer turns a RTL implementation into a Logical Gate Level implementation. Logical design is a step in the standard design cycle in which the functional design of an electronic circuit is converted into the representation which captures logic operations, arithmetic operations, control flow, etc. In EDA parts of the logical design is automated using  synthesis tools based on the behavioral description of the circuit.

https://github.com/YosysHQ/yosys

7. **Optimizing Register Transfer Level Hardware**

A Hardware Description Language Optimizer finds an equivalent representation of the specified logic circuit under specified constraints (minimum area, pre-specified delay). This tool combines scalable logic optimization based on And-Inverter Graphs (AIGs), optimal-delay DAG-based technology mapping for look-up tables and standard cells, and innovative algorithms for sequential synthesis and verification.

https://github.com/YosysHQ/yosys

8. **Verifying Register Transfer Level Hardware**

A Hardware Description Language Verifier proves or disproves the correctness of intended algorithms underlying a hardware system with respect to a certain formal specification or property, using formal methods of mathematics. Formal verification uses modern techniques (SAT/SMT solvers, BDDs, etc.) to prove correctness by essentially doing an exhaustive search through the entire possible input space (formal proof).

https://github.com/YosysHQ/SymbiYosys

9. **Planning Switch Level Hardware**

A Floor-Planner of an Integrated Circuit (IC) is a schematic representation of tentative placement of its major functional blocks. In modern electronic design process floor-plans are created during the floor-planning design stage, an early stage in the hierarchical approach to Integrated Circuit design. Depending on the design methodology being followed, the actual definition of a floor-plan may differ.

https://github.com/RTimothyEdwards/magic

10. **Placing Switch Level Hardware**

A Standard Cell Placer takes a given synthesized circuit netlist together with a technology library and produces a valid placement layout. The layout is optimized according to the aforementioned objectives and ready for cell resizing and buffering, a step essential for timing and signal integrity satisfaction. Physical design flow are iterated a number of times until design closure is achieved.

https://github.com/RTimothyEdwards/graywolf

11. **Timing Switch Level Hardware**

A Standard Cell Timing-Analizer is a simulation method of computing the expected timing of a digital circuit without requiring a simulation of the full circuit. High-performance integrated circuits have traditionally been characterized by the clock frequency at which they operate. Measuring the ability of a circuit to operate at the specified speed requires an ability to measure, during the design process, its delay at numerous steps.

https://github.com/The-OpenROAD-Project/OpenSTA

12. **Routing Switch Level Hardware**

A Standard Cell Router takes pre-existing polygons consisting of pins on cells, and pre-existing wiring called pre-routes. Each of these polygons are associated with a net. The primary task of the router is to create geometries such that all terminals assigned to the same net are connected, no terminals assigned to different nets are connected, and all design rules are obeyed.

https://github.com/RTimothyEdwards/qrouter

13. **Simulating Switch Level Hardware**

A Standard Cell Simulator treats transistors as ideal switches. Extracted capacitance and lumped resistance values are used to make the switch a little bit more realistic than the ideal, using the RC time constants to predict the relative timing of events. This simulator represents a circuit in terms of its exact transistor structure but describes the electrical behavior in a highly idealized way.

https://github.com/RTimothyEdwards/irsim

14. **Verifying Switch Level Hardware LVS**

A Standard Cell Verifier compares netlists, a process known as LVS (Layout vs. Schematic). This step ensures that the geometry that has been laid out matches the expected circuit. The greatest need for LVS is in large analog or mixed-signal circuits that cannot be simulated in reasonable time. LVS can be done faster than simulation, and provides feedback that makes it easier to find errors.

https://github.com/RTimothyEdwards/netgen

15. **Checking Switch Level Hardware DRC**

A Standard Cell Checker is a geometric constraint imposed on Printed Circuit Board (PCB) and Integrated Circuit (IC) designers to ensure their designs function properly, reliably, and can be produced with acceptable yield. Design Rules for production are developed by hardware engineers based on the capability of their processes to realize design intent. Design Rule Checking (DRC) is used to ensure that designers do not violate design rules.

https://github.com/RTimothyEdwards/magic

16. **Printing Switch Level Hardware GDS**

A Standard Cell Editor allows to print a set of standard cells. The standard cell methodology is an abstraction, whereby a low-level VLSI layout is encapsulated into a logical representation. A standard cell is a group of transistor and interconnect structures that provides a boolean logic function (AND, OR, XOR, XNOR, inverters) or a storage function (flipflop or latch).

https://github.com/RTimothyEdwards/magic