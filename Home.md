![](https://drive.google.com/file/d/1yXs_tOWs_mTmlEYScLvLkUFyxO5VA-ru/view?usp=share_link)
# RTL DESIGN
## What is RTL design?

* RTL design or Register Transfer Level design is a method by which we can transfer data from one register to another
* RTL (Register-Transfer Level) design is a methodology used in digital circuit design that describes the behavior of a digital circuit at the register-transfer level of abstraction
* This means that the digital circuit is described in terms of registers, transfer functions, and combinational logic
* Constructing a digital design using Combinational and Sequential circuits in HDL like Verilog or VHDL which can model logical and hardware operation

## Why RTL is needed?

* For understanding the complex operation performed in any digital systems we should understand RTL first
* RTL design allows designers to create digital circuits that are easier to understand, debug, and verify
* It also allows for faster design iteration, as changes can be made at the RTL level rather than requiring changes to be made at the gate level
* Register-transfer-level abstraction is used in HDL to create high-level representations of a circuit, from which lower-level representations and ultimately actual wiring can be derived

## When to use RTL design?

As long as the system is simple there will not be any problem with the design but as the design becomes more complex we need to partition the whole system into smaller subsystems called modules. Modules are constructed using registers, multiplexers, decoders, etc. At this time RTL design is used. 

RTL (Register-Transfer Level) design is a digital design technique used to create complex digital circuits. Here are a few examples of RTL design:

1. Adder/Subtractor: An RTL design of an adder/subtractor circuit can perform both addition and subtraction operations on binary numbers
2. Finite State Machine (FSM): RTL designs of FSMs are commonly used in digital systems that require sequential logic, such as in control units of processors
3. Multiplexer (MUX): An RTL design of a multiplexer selects one input from multiple inputs based on the control signals

## RTL design tools:
* Xilinx/AMD- Vivado
* Intel /Altera -Quartus
* Synopsys -RTL Architect
* Cadence -Genus


RTL method uses a set of expressions and statements to resemble the statements used in the programming language.
In digital systems if we have to perform any operation we have to specify some things:

* Set of registers in the system.
* Binary–coded information in the registers.
* Operation performed.
* Inter register transfer operation
* Arithmetic operation
* Logical operation
* Shift operation
* Control functions.     

Let us consider an example of d flip-flop :

![verilog](https://user-images.githubusercontent.com/73732585/223394112-f62bad31-f2b5-4ccb-bbb7-df28a93e2f56.png)
<br>Fig 1. Verilog Code of D Flip-Flop

 
<br>

![RTL-schematic-diagram-of-D-flipflop](https://user-images.githubusercontent.com/73732585/223396900-48f1e5be-5c60-44fe-a3f6-fcecae6365f6.png)
<br>Fig 2. RTL schematic diagram of D flipflop 


