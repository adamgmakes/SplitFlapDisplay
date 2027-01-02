Breaking: the RS-485 pins differ from v4, so the basic AdamG firmware is not compatible.  
You must used the UniversalFirmware for this revision of the board 
([https://github.com/avandeputte/SplitFlapUniversalFirmware](https://github.com/avandeputte/SplitFlapUniversalFirmware))

## Driver board v5

Revision of driver-v4. Board outline (30 × 60 mm), connector positions (J2–J8 bus, J3 motor, J4 Hall, J1 UPDI, J5 IO) and the motor/Hall/stepper wiring are unchanged.

### Power input
- Replaced the R1 0 Ω link with F1 (750 mA / 24 V polyfuse, 1812) followed by D3 (SS34 Schottky, SMA) for short-circuit and reverse-polarity protection
- C1 bulk cap: 100 µF 10 V (5 × 5.4 mm) → 100 µF 25 V (6.3 × 5.4 mm, polarised footprint)
- C4 on VBUSF: 10 µF 10 V 0603 → 10 µF 25 V 0805
- C2 (470 nF) moved from the input pin to between the fuse and diode

### Decoupling and RS-485 line states
- Added C11 (100 nF) at U1 VDD and C10 (100 nF) at U3 VCC
- Added R3 (10 k) pull-down on DE/RE so the transceiver listens during reset
- Added R4 (10 k) pull-up on RXD so RX idles high while transmitting

### Footprints and parts
- U2 ULN2003ADR: SOIC-16W (5.3 mm) → SOIC-16 (3.9 mm), matching the D package
- U3 RS-485 transceiver: SN65HVD72DR on SOIC-8 5.3 mm → THVD1400DR (C3235232) on SOIC-8 3.9 mm
- U5/U6 LDOs: Tech Public SPX3819 clones → MaxLinear SPX3819 (C9055, C13417)
- Status LED resistor: 60 Ω (~23 mA) → 470 Ω (~3 mA)
- Header pins J1, J2, J5–J8 marked DNP (hand-soldered)
- Removed the "Designed by: AdamGMakes" silkscreen

### MCU pin map (ATtiny1616)
RS-485 moved to the USART0 alternate pins (TxD, RxD, XDIR); IO1/IO2 take the freed pins. PC0 is tied to GND as a board-revision strap (floating on v4).

| Signal | v4 | v5 |
|---|---|---|
| RS-485 TX (DI) | PA5 | PA1 |
| RS-485 RX (RO) | PA7 | PA2 |
| RS-485 DE/RE | PA6 | PA4 |
| IO1 | PA2 | PA7 |
| IO2 | PA1 | PA5 |
| PC0 | unused | GND (board-ID strap) |
| Unused | PA4, PB4, PC0 | PA6, PB4 |

Unchanged: IO3–IO5 (PC3, PC2, PC1), ULN IN1–IN4 (PB0–PB3), Hall (PB5), status LED (PA3), UPDI (PA0).

### Compatibility
Breaking: the RS-485 pins differ from v4, so existing firmware and the bus bootloader need a v5 pin map to communicate on this board.
