# modem-emu

[![part of D-Modem suite](https://raw.githubusercontent.com/D-Modem/brand/main/badges/d-modem-suite.svg)](https://github.com/D-Modem)

modem-emu runs the original firmware of old modems in software.

D-Modem uses these emulators to test interoperability with modems that are
rare or broken. Each modem family has its own folder. The families share the
CPU and DSP cores.

- USRobotics Courier, through [courier-emu](https://github.com/D-Modem/courier-emu)
- ZyXEL U-1496 and Elite
- Telebit T2500 and T3000
- Hayes V-series Smartmodem 9600
- Rockwell modems, starting with the Apex Mobile Plus V.34
- Microcom AX/9624c and DeskPorte (analysis only)

## Quick start

```sh
pip install -e '.[execute]'      # add ,courier for the Courier family
modem-emu list
```

The firmware images are not in this repository. Get them from
[firmware](https://github.com/D-Modem/firmware).

## Documentation

- [docs/](docs/README.md): the architecture, the usage, and the state of
  each modem family and processor core

## The D-Modem suite

| Repository | What it is |
| --- | --- |
| [D-Modem](https://github.com/D-Modem/D-Modem) | The open V.92 softmodem: dmodemd, libdmodem and the Asterisk, FreeSWITCH and ARI modules |
| [app](https://github.com/D-Modem/app) | The D-Modem app for Android and iOS: a dial-up modem on a SIP call |
| [gui](https://github.com/D-Modem/gui) | The D-Modem desktop app for Windows, macOS, Linux and Haiku, with the modem built in |
| [hardware](https://github.com/D-Modem/hardware) | pico-serial: RP2040 serial adapters and phone-line USB sticks |
| [login](https://github.com/D-Modem/login) | dmodem-login: the login, menu and LDAP provider for dial-up callers |
| [bbs](https://github.com/D-Modem/bbs) | A bulletin board for telnet, SSH, TN3270, TN5250 and modem callers |
| [pbx](https://github.com/D-Modem/pbx) | D-PBX: a telephone system for modems, fax, dial-up providers and bulletin boards |
| [brand](https://github.com/D-Modem/brand) | Logos, colours, type, the naming guide and the shared website theme |

## Licence

AGPL-3.0-only ([LICENSE](LICENSE)), or a commercial licence from the D-Modem
Authors ([COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md)). Contributions come
with a contributor agreement ([CONTRIBUTING.md](CONTRIBUTING.md)). The
firmware images belong to their owners and are not under these terms.
