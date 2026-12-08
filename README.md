# 3-Bit Custom Synchronous Counter Using Digital Logic ICs

**Course:** EE 118, Digital Logic Design | San José State University
**Hardware:** CD4013, CD4027, 74HC-series logic ICs, Arduino Mega 2560
**Concepts:** Sequential logic, flip-flops, Karnaugh maps, Boolean algebra, synchronous counters

[![Breadboard build](breadboard.jpg)](https://youtu.be/owthBbYgjRM)

[Watch the demo video](https://youtu.be/owthBbYgjRM)

## Overview

Designed and built a custom 3-bit synchronous counter on a breadboard using flip-flops, logic gates and integrated circuits. The counter follows a predefined seven-state sequence instead of ordinary binary counting. The three state bits use three different flip-flop types: a D flip-flop for Q2, an SR flip-flop for Q1 and a T flip-flop for Q0. The SR and T flip-flops were built from JK flip-flops.

I also programmed an Arduino Mega 2560 to reproduce and verify the same sequence on three LEDs.

## Counter Sequence

**7 → 1 → 5 → 2 → 6 → 3 → 4 → 7**

In binary: **111 → 001 → 101 → 010 → 110 → 011 → 100 → 111**

| Output | Bit | Flip-flop |
|---|---|---|
| Q2 | MSB | D |
| Q1 | Middle | SR (built from JK) |
| Q0 | LSB | T (built from JK) |

All flip-flops share one clock, so the design is synchronous. An initialization input sets the starting state to `111`.

## State-Transition Table

| Present state | Next state | Decimal |
|---|---|---|
| 111 | 001 | 7 → 1 |
| 001 | 101 | 1 → 5 |
| 101 | 010 | 5 → 2 |
| 010 | 110 | 2 → 6 |
| 110 | 011 | 6 → 3 |
| 011 | 100 | 3 → 4 |
| 100 | 111 | 4 → 7 |
| 000 | XXX | Unused (don't care) |

The unused state was treated as a don't-care during Karnaugh-map minimization.

## Flip-Flop Implementation

- **D flip-flop (Q2):** CD4013 dual D flip-flop IC.
- **SR flip-flop (Q1):** one JK flip-flop in a CD4027 with J = S and K = R. The excitation equations prevent the invalid S = R = 1 input.
- **T flip-flop (Q0):** the second JK flip-flop in the CD4027 with J = K = T.

Using the CD4027 put two different flip-flop functions in a single dual-JK IC.

## Logic Equations (from Karnaugh maps)

| Input | Equation |
|---|---|
| D2 | NOT[Q2 · (Q1 + Q0)] |
| S1 | Q2 · Q1' |
| R1 | Q1 · Q0 |
| T0 | Q2 XOR (Q1 · Q0) |

An equivalent all-D-flip-flop version was also worked out:

- D2 = NOT[Q2 · (Q1 + Q0)]
- D1 = Q2 · Q1' + Q1 · Q0'
- D0 = Q0 XOR [Q2 XOR (Q1 · Q0)]

## Hardware: Eight-IC Breadboard Build

| IC | Qty | Function |
|---|---:|---|
| CD4013 | 2 | D flip-flops storing the state bits |
| 74HC00 | 1 | NAND logic |
| 74HC08 | 1 | AND logic |
| 74HC32 | 1 | OR logic |
| 74HC86 | 1 | XOR logic |
| 74HC04 | 1 | Inversion and LED interfacing |
| 74HC14 | 1 | Schmitt-trigger clock conditioning |
| **Total** | **8** | |

Layout across three breadboard sections:

| Section | ICs |
|---|---|
| Left | CD4013 (Q2, Q0), 74HC00, 74HC32 |
| Middle | CD4013 (Q1), 74HC08, 74HC86 |
| Right | 74HC04, 74HC14 |

Flip-flop outputs feed back into the combinational logic. The logic computes the next state, and the flip-flops load it on the active clock edge. A 74HC14 Schmitt-trigger inverter cleans up the clock signal.

## LED Output

| Bit | LED | Weight |
|---|---|---|
| Q2 | Yellow | 4 |
| Q1 | White | 2 |
| Q0 | Blue | 1 |

Current-limiting resistors protect each LED. DIP switches set inputs on the breadboard.

## Arduino Mega 2560 Implementation

Written in C/C++ to reproduce the seven-state sequence as a separate check of the design.

| Pin | Function |
|---|---|
| D2 | Q2 (yellow LED) |
| D3 | Q1 (white LED) |
| D4 | Q0 (blue LED) |
| D5 | INIT switch |
| D7 | Digital clock output |

The program stores the sequence in a state array, starts at `111`, extracts each state bit with bitwise operations, and advances about once per second using `millis()` timing. The INIT switch resets the sequence.

## Skills Demonstrated

- **Digital design:** sequential circuits, synchronous counters, D/JK/SR/T flip-flops, excitation tables, JK-to-SR and JK-to-T conversion, state-transition tables, K-map minimization, Boolean algebra, De Morgan's theorem
- **Hardware:** breadboard assembly, digital ICs, clock conditioning, logic-level signals, LED output circuits, power distribution and grounding
- **Embedded:** Arduino Mega 2560, C/C++, digital I/O, bitwise operations, state-based programming, `millis()` timing

## Author

Shrey Pathak, B.S. Electrical Engineering, San José State University
