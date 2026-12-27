# modem-emu documentation

## Start here

- [Architecture](architecture.md): the layout of the repository, and how a
  family and a core fit together
- [Usage](usage.md): installation, the command line and the tests

## Modem families

| Family | State |
|---|---|
| USRobotics Courier | Complete harness in [courier-emu](https://github.com/D-Modem/courier-emu), used here as a dependency |
| ZyXEL U-1496, Elite | ROM-function caller and TMS320C25 core |
| Telebit T2500, T3000 | TMS32010 core (not yet verified) |
| Hayes V-series Smartmodem 9600 | ADC reference model and a Z80 caller of the ROM's ADC routines |
| Microcom AX/9624c, DeskPorte | Analysis only |
| Rockwell (Apex Mobile Plus V.34, then other Rockwell modems) | The Apex firmware boots and answers AT commands. No modulation yet. |

- [USRobotics Courier](families/courier.md)
- [ZyXEL](families/zyxel.md)
- [Telebit](families/telebit.md)
- [Hayes](families/hayes.md), and the [U21 data pump ROM dump](families/hayes-u21-dump.md)
- [Microcom](families/microcom.md)
- [Rockwell](families/rockwell.md)

## Processor cores

- [TMS320C25](cores/c25.md): the core, the check against MAME, and the limits
- [Rockwell R65C19 / C39](cores/r65c19.md): the modem controller CPU of the Rockwell family

## Style

- [Documentation style](STYLE.md): the rules for Simplified Technical English
