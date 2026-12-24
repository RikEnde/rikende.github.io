---
layout: post
title:  "Disassembling machine code with Opus and Astra"
date:   2026-12-24 12:00:00 -0500
tags: [ai,vibe-coding,6502,acorn,electron,bbc]
---

This is going to be a low effort post that's almost entirely copy & pasted from an interaction with the machine. 
Opus and Astra both did pretty much the same. Here is a dashing opening paragraph, to draw the reader in: 


> What does this do?

```
A91620EEFFA90220EEFFA200BD192220EEFFE8E00AD0F5A9ED8572A9128573A9008589A930858AA
987858BA97D858CA900858FA5898D6C21A58A8D6D21A58B8D6F21A58C8D7021A9668570A9DE8571
A900858EA90085748575857685778588A575100E38A900E574857CA900E5754C7720A574857CA57
5857DC92090034C4A21A577100E38A900E576857EA900E5774C9820A576857EA577857FC9209003
4C4A21A57C85808582A57D8581858320E821A204200F22A5858578A5868579A57E85808582A57F8
581858320E821A204200F22A585857AA586857B18A578657AA579657BC94090034C4A21A57C8580
A57D8581A57E8582A57F858320E821A203200F22A5754577100D38A900E5858585A900E58685861
8A58565728576A5866573857738A578E57A8574A579E57B857518A57465708574A57565718575E6
88A588C920F0034C5F20A900F00DA588C9079005E9074C4C216901AAA58E4AB008BD2322858D4C8
D21BD23224A058D8D00308D003018AD6C2169088D6C219003EE6D2118AD6F2169088D6F219003EE
702118A570694885709002E671E68EA58EC9A0F0034C532038A572E9268572B002C673A201A000A
58F2907C907D004A279A0028684848518A58965848589A58A6585858A38A58BE584858BA58CE585
858CE68FA58FC980F0034C332060A90085868587A01046836682900D18A58665808586A58765818
587668766866685668488D0E260468766866685CAD0F760170100000000000000000002080A2022
282A
```

> this is taking a while. are you running the actual program in an emulator or what?

(hint: yes)

![Output](/images/2026-12-24/mandelbrot.png){: width="320"}

This is a **Mandelbrot set renderer for the BBC Micro**: 555 bytes of 6502 machine code, assembled for `$2000` (`CALL &2000`). In the emulator it ran to completion, returned cleanly, and left the picture in screen RAM, which was then decoded to `o.png`.

#### Setup (`$2000`)

- It sends VDU 22,2 through OSWRCH (`$FFEE`) to select MODE 2, which is 160×256 with 8 solid colours and screen RAM at `$3000–$7FFF`.
- It then sends VDU 23,1,0… to turn the cursor off.

#### Main loops (`$2033`, `$2053`)

- Numbers are signed 4.12 fixed point.
- **Real axis:** starts at `$DE66` ≈ −2.10, with a step of `$0048` ≈ 0.0176 over 160 columns, ending near +0.70.
- **Imaginary axis:** starts at `$12ED` ≈ +1.18, with a step of −`$0026` ≈ −0.0093 over 128 rows, ending just above 0.

#### Iteration (`$205F`)

- This is the standard z² + c, with a maximum of 32 iterations.
- It exits when \|x\| ≥ 2, \|y\| ≥ 2 or x² + y² ≥ 4.
- Points that never escape are black. The rest get colour `(n mod 7) + 1`.

#### Multiply (`$21E8`, `$220F`)

- `$21E8` is a 16×16→32 unsigned shift-and-add multiply on absolute values, with the sign of xy fixed up afterwards.
- `$220F` shifts the product right by X bits. Combined with taking the result from byte 1, X=4 gives `>>12`. The cross term uses X=3, which gives 2xy without a separate doubling.

#### Optimisations

- **Symmetry:** it computes only the top half and writes each byte to a mirrored row as well. The mirror is exact, since the last computed row is half a step above the real axis.
- **Self-modifying code:** the two `STA $3000` instructions at `$216B` and `$216E` have their operands patched as the screen pointers advance.
- **Pixel packing:** the table at `$2223` holds MODE 2 left-pixel bit patterns. The right pixel is the same value shifted right by one, ORed in.
- **Row stepping:** the pointer moves by 1 within a character row and by `$279` (633) every eighth line, to suit the BBC's character-cell screen layout.

#### Performance

The run took about 657.5 million cycles, or roughly **5.5 minutes** on a 2 MHz BBC Micro, ignoring interrupt overhead. The obvious speedups are a table-of-squares multiply and a cardioid/period-2 bulb test, since the black interior always uses all 32 iterations.


> what did you run it on?

#### Test environment

The code was run on **py65**, a 6502 emulator written in pure Python, in a Linux cloud sandbox. I used its NMOS 6502 core (`py65.devices.mpu6502`).

- **Memory:** a flat 64 KB of RAM with your 555 bytes loaded at `$2000`. There was no MOS ROM, BASIC, video hardware or interrupts.
- **OS calls:** when the PC hit `$FFEE`, my script logged the accumulator and simulated the `RTS`. The logged bytes were 22, 2, 23, 1 and then eight zeros.
- **Exit:** I put a fake return address on the stack so the final `RTS` landed at `$8000`, which stopped the run after 168,756,176 instructions.
- **Display:** a short Python script decoded `$3000–$7FFF` using the MODE 2 layout and wrote the PNG, scaled to 960×768.

The mode change and cursor-off therefore never actually executed. I inferred the BBC Micro and MODE 2 from the VDU codes, the `$FFEE` calls and the screen addressing, and the coherent image supports that. The 5.5 minutes is py65's cycle count divided by 2 MHz, not a measured time.

For a full-machine check, load it at `&2000` in an emulator such as BeebEm, b2 or jsbeeb and run `CALL &2000`.