<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a PWM (pulse width modulation) generator with **8 selectable fixed duty cycles** and a
**selectable clock divider**.
 
An 8-bit counter runs from 0 to 255. The PWM output is high while the counter is below a threshold, and the
threshold is chosen by the `ui[7:0]` inputs. The PWM frequency is:
 
```
f_pwm = f_clk / (divider * 256)
```

### Duty cycle selection
 
Each `ui` input selects one fixed duty cycle. If several inputs are active at the same time, the one with the
**lowest index wins** (`ui[0]` has the highest priority). If no input is active, the PWM output stays low.
 
| Input   | Nominal duty | Threshold (of 256) | Actual duty |
|---------|--------------|--------------------|-------------|
| `ui[0]` | 15 %         | 38                 | 14.84 %     |
| `ui[1]` | 25 %         | 64                 | 25.00 %     |
| `ui[2]` | 35 %         | 89                 | 34.77 %     |
| `ui[3]` | 50 %         | 128                | 50.00 %     |
| `ui[4]` | 65 %         | 166                | 64.84 %     |
| `ui[5]` | 75 %         | 192                | 75.00 %     |
| `ui[6]` | 85 %         | 217                | 84.77 %     |
| `ui[7]` | 95 %         | 243                | 94.92 %     |
 
### Clock divider
 
`SEL1:SEL0` (`uio[2:1]`) select how many clock cycles each counter step lasts. The table shows the resulting PWM
frequency with a 25 MHz clock:
 
| SEL1:SEL0 | Divider | Period (clock cycles) | PWM frequency @ 25 MHz |
|-----------|---------|-----------------------|------------------------|
| 00        | /1      | 256                   | 97.66 kHz              |
| 01        | /8      | 2048                  | 12.21 kHz              |
| 10        | /64     | 16384                 | 1.526 kHz              |
| 11        | /512    | 131072                | 190.7 Hz               |
 
### Behavior details
 
- **EN** (`uio[0]`): while low, the counter and the prescaler are held at 0 and the PWM output is low. When EN goes
  high, the first PWM period starts immediately and has the exact full length.
- **Glitch-free changes**: the selected duty cycle and divider are captured only while EN is low or at the end of a
  PWM period. Changing `ui[7:0]` or `SEL1:SEL0` while running takes effect at the start of the next full period,
  so no period is ever shortened or stretched.
- **Synchronizers**: all inputs (`ui`, EN, SEL) and the reset go through 2-flip-flop synchronizers, so the
  response to an input change has a latency of a few clock cycles.
- **Registered outputs**: all outputs are registered with the same latency, so they are aligned with each other.
### Outputs
 
| Pin        | Signal                                                         |
|------------|----------------------------------------------------------------|
| `uo[0]`    | PWM                                                            |
| `uo[1]`    | PWM inverted                                                   |
| `uo[2]`    | End-of-period pulse (1 clock cycle, last cycle of the period)  |
| `uo[3]`    | Divider tick (one pulse per counter step)                      |
| `uo[4]`    | EN (synchronized)                                              |
| `uo[5]`    | Counter MSB                                                    |
| `uo[6]`    | At least one duty input is active                              |
| `uo[7]`    | More than one duty input is active                             |
 
The bidirectional pins `uio[7:3]` repeat PWM, PWM inverted, end-of-period pulse, counter MSB and divider tick.
`uio[2:0]` are inputs (EN, SEL0, SEL1).

## How to test

1. Apply a 25 MHz clock (or any other clock; the PWM frequency scales accordingly) and release the reset.
2. Set `uio[0]` (EN) to 1.
3. Set one of the `ui[7:0]` inputs high, for example `ui[3]` for 50 %. The PWM appears on `uo[0]` (and on
   `uio[3]`).
4. Change `uio[2:1]` (SEL1:SEL0) to select the PWM frequency.
5. Try raising several `ui` inputs at once: the lowest index wins and `uo[7]` goes high as a warning. With all
   `ui` inputs low, the PWM stays low and `uo[6]` is low.
A cocotb testbench is included in the `test` folder. It checks the duty cycle of each input, the priority logic,
the four clock dividers, EN and reset behavior, changes while running, and the pin mapping. Run it with `make -B`
inside `test`.
 
## External hardware
 
None is required. Useful for checking the result:
 
- An oscilloscope or logic analyzer on `uo[0]`.
- An LED with a series resistor on `uo[0]` to see the brightness change with the duty cycle (use the /64 or /512
  divider if you want to see it blink).
- Optionally, an RC low-pass filter on `uo[0]` to get an analog voltage proportional to the duty cycle.
