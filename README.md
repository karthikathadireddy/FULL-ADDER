
# Full Adder using Verilog

## Objective

Design and simulate a 1-bit Full Adder using Verilog HDL.

## Description

A Full Adder is a combinational logic circuit that adds three binary inputs:
- A
- B
- Cin (Carry Input)

It produces two outputs:
- Sum
- Cout (Carry Output)

## Truth Table

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
|0|0|0|0|0|
|0|0|1|1|0|
|0|1|0|1|0|
|0|1|1|0|1|
|1|0|0|1|0|
|1|0|1|0|1|
|1|1|0|0|1|
|1|1|1|1|1|

## Boolean Equations

Sum = A ^ B ^ Cin

Carry = (A & B) | (B & Cin) | (Cin & A)

## Software Required

- Icarus Verilog
- GTKWave (optional)
- ModelSim (optional)

## Compilation

iverilog -o fulladder full_adder.v tb_full_adder.v

## Run

vvp fulladder

## View Waveform

gtkwave full_adder.vcd

## Expected Result

The outputs should match the Full Adder truth table for all input combinations.