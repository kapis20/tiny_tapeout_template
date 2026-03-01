<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project contains two separate digital circuits.

The first circuit is a **1-bit counter** built using a D flip-flop.  
The inverted output of the flip-flop is fed back into the D input, so the output toggles on every clock pulse.

The second circuit is a **2-to-4 decoder**.  
It takes two binary inputs and activates exactly one of four outputs:

- 00 -> Y0
- 01 -> Y1
- 10 -> Y2
- 11 -> Y3

The 1-bit counter output is shown on one LED.  
The 2-to-4 decoder outputs are shown on four separate LEDs.

## How to test


### 1-bit counter
- Apply the clock signal on `ui[0]`.
- Use `ui[1]` as reset if connected in the final design.
- Observe the counter output on `uo[0]`.
- The output should toggle on each clock pulse:
  - 0, 1, 0, 1, ...

### 2-to-4 decoder
- Set the decoder inputs using:
  - `ui[6]` = A
  - `ui[7]` = B
- Observe the outputs:
  - `uo[4]` = Y0
  - `uo[5]` = Y1
  - `uo[6]` = Y2
  - `uo[7]` = Y3

Expected decoder behavior:
- A=0, B=0 -> Y0 high
- A=0, B=1 -> Y1 high
- A=1, B=0 -> Y2 high
- A=1, B=1 -> Y3 high
