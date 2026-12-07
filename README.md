# Final Project (Logic Networks Project – *Reti Logiche*)

**Prof. Fabio Salice**

Federico Garzia 

## Contents

- [1 Introduction](#1-introduction)
  - [1.1 Project Aim](#11-project-aim)
- [2 Architecture](#2-architecture)
  - [2.1 State Diagram](#21-state-diagram)
  - [2.2 Datapath](#22-datapath)
  - [2.3 Description of the FSM States](#23-description-of-the-fsm-states)
- [3 Experimental Results](#3-experimental-results)
  - [3.1 Development](#31-development)
  - [3.2 Synthesis](#32-synthesis)
  - [3.3 Simulations](#33-simulations)
- [4 Conclusions](#4-conclusions)

---

## 1 Introduction

### 1.1 Project Aim

Given a sequence K of words W whose value is between 0 and 255, stored starting from a specified address ADD, every 2 bytes, the aim of the module is to return a new sequence, completed with respect to the missing bytes, such that:

1. every 0 is replaced by the last non-zero value read
2. every word W is followed, in the next free byte, by a credibility value C equal to 31 every time a non-zero W is encountered, while otherwise it is decremented by 1.

C cannot drop below 0 and is reinitialized to 31 whenever a W with a non-zero value is encountered. Furthermore, if the first value of the sequence is 0, it will not be replaced, and C will start from 0. This will hold for all the values of the sequence until a non-zero value is reached.

To give an example, the sequence K:

```text
0 0 0 0 255 0 34 0 0 0 64 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 12 0 134 0
```

becomes:

```text
0 0 0 0 255 31 34 31 34 30 64 31 64 30 64 29 64 28 64 27 64 26 64 25 64 24
64 23 64 22 64 21 64 20 64 19 64 18 64 17 64 16 64 15 64 14 64 13 64 12
64 11 64 10 64 9 64 8 64 7 64 6 64 5 64 4 64 3 64 2 64 1 64 0 64 0 64 0 134 31
```

---

## 2 Architecture

### 2.1 State Diagram

<!-- IMAGE: FSM state diagram (IDLE, START, INIT, READ, LOAD, WRITE_W, WRITE_C, UPDATE, DONE) -->
![FSM state diagram](docs/images/fsm-state-diagram.png)

### 2.2 Datapath

<!-- IMAGE: datapath schematic (address register, counter register, credibility register, input register, multiplexers) -->
![Datapath](docs/images/datapath.png)

### 2.3 Description of the FSM States

#### 2.3.1 `IDLE`

`IDLE` is the initial state; it waits for the `i_start` signal to go high. When this happens, it moves to the next state.

#### 2.3.2 `START`

`START` is the state where the computation begins; it sets the word counter register and the credibility value register to their respective initial values.

#### 2.3.3 `INIT`

In `INIT` the load signals of the input and address registers are set high, so as to have the correct values at the next clock cycle.

#### 2.3.4 `READ`

`READ` is the state where the current word is stored.

#### 2.3.5 `LOAD`

In `LOAD` the write enable signal is set high to allow writing to memory.

#### 2.3.6 `WRITE_W`

In the `WRITE_W` state either the last valid word read, that is, the last non-zero one, is rewritten. The counter is also checked, and if it has reached zero, the `o_done` signal is set high and `DONE` is set as the next state.

#### 2.3.7 `WRITE_C`

In the `WRITE_C` state the current credibility value is written instead, which depends on when the last valid word was read.

#### 2.3.8 `UPDATE`

The `UPDATE` state updates the credibility and address registers, after which the machine returns to the `READ` state.

#### 2.3.9 `DONE`

`DONE` is reached when the processing has finished; it then waits for `i_start` to return to the low value, after which it sets `IDLE` as the next state, thus putting the machine in a state ready for a new processing run.

---

## 3 Experimental Results

### 3.1 Development

The initial development phase led to the design of the datapath shown previously, from which the use of four registers can be seen, three of which are used as counters, each written in VHDL as a separate process. Several multiplexers were also implemented, using the `select` construct, to ensure the correct operation of the module. Afterwards, the state machine was written in a separate process, which used the values of the four registers to create an algorithm that satisfied the specification.

### 3.2 Synthesis

The developed component is therefore correctly synthesized and implemented on the FPGA `xc7a200tfbg484-1`; below are excerpts of the Vivado synthesis reports.

<!-- IMAGE: excerpt of the Vivado Timing Report -->
![Timing Report (Vivado)](docs/images/synthesis-timing-report.png)

<!-- IMAGE: excerpt of the resource utilization report (Slice LUTs, Slice Registers, etc.) -->
![Resource utilization (Vivado)](docs/images/synthesis-utilization-report.png)

The reports show that the clock specification (20 ns) has been met, and that no latches have been inferred.

### 3.3 Simulations

In addition to the provided test, others were carried out to verify the correct operation of the module even in edge cases.

#### Initial test

The first is a test with regular input and parameters, which shows that the component behaves as expected.

<!-- IMAGE: initial test waveform (part 1: start of the simulation) -->
![Initial test – start](docs/images/sim-initial-test-1.png)

<!-- IMAGE: initial test waveform (part 2: end of the simulation, o_done high) -->
![Initial test – end](docs/images/sim-initial-test-2.png)

#### Input with 31 or more consecutive zeros

This test was made to verify that, as per the specification, the credibility value never drops below zero. In the second part it can be seen how, once zero is reached, **C** remains stable on it until another non-zero word is encountered.

<!-- IMAGE: waveform, first part (C decrementing) -->
![31 or more consecutive zeros – part 1](docs/images/sim-31-zeros-1.png)

<!-- IMAGE: waveform, second part (C stable at zero) -->
![31 or more consecutive zeros – part 2](docs/images/sim-31-zeros-2.png)

#### Consecutive execution without RESET

This test verifies that after a first processing run, the component is ready for another one, should the `i_start` signal go high again.

<!-- IMAGE: waveform, first processing run -->
![Consecutive execution without RESET – first run](docs/images/sim-consecutive-1.png)

<!-- IMAGE: waveform, second processing run -->
![Consecutive execution without RESET – second run](docs/images/sim-consecutive-2.png)

#### Input with leading 0

This test verifies that if the first input value is zero, it is propagated until a valid word is encountered, and the credibility value also stays at zero until the first non-zero value.

<!-- IMAGE: waveform of the leading-zero test -->
![Input with leading 0](docs/images/sim-leading-zero.png)

#### Input of only zeros

This test instead evaluates the case of an input made up only of zeros.

<!-- IMAGE: waveform of the all-zeros test -->
![Input of only zeros](docs/images/sim-all-zeros.png)

#### Z = 0

This test evaluates the reaction of the component when the number of words (z) is zero. It can be observed that it behaves as it should, namely by raising `o_done` at the first iteration and ending the processing.

<!-- IMAGE: waveform of the Z = 0 test -->
![Z = 0](docs/images/sim-z-zero.png)

---

## 4 Conclusions

The development of this project involved many challenges and required a deep knowledge of the subject; different design choices lead to significantly different results, so the application of the course theory was fundamental.
