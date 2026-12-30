# 🔋 OpenBatt

**The open-source battery management ecosystem.** Open hardware and software to safely charge and discharge, monitor, protect and test your Li-ion and Li-Po packs.

<table>
  <tr>
    <td><a href="https://github.com/open-batt/openbatt-bms-7s-hardware"><img src="assets/bms_7s.jpg" alt="OpenBatt BMS 7S" /></a></td>
    <td><a href="https://github.com/open-batt/openbatt-cycler-200"><img src="assets/cycler_200.jpg" alt="OpenBatt Cycler 200" /></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/open-batt/openbatt-studio"><img src="assets/studio.jpg" alt="OpenBatt Studio" /></a></td>
    <td><a href="https://github.com/open-batt/openbatt-load-600-hardware"><img src="assets/load_600.jpg" alt="OpenBatt Load 600" /></a></td>
  </tr>
</table>

## The ecosystem

| Project | What it is |
|---|---|
| [OpenBatt BMS 7S](https://github.com/open-batt/openbatt-bms-7s-hardware) | Battery management board for 2 to 7 cells: protection, fuel gauge and cell balancing |
| [OpenBatt BMS Firmware](https://github.com/open-batt/openbatt-bms-firmware) | STM32 firmware for the BMS, with UART, I2C and CAN |
| [OpenBatt Cycler 200](https://github.com/open-batt/openbatt-cycler-200) | 200 W charger and discharger for battery testing, controlled by the BMS |
| [OpenBatt Load 600](https://github.com/open-batt/openbatt-load-600-hardware) | 600 W resistive load for discharge tests |
| [OpenBatt Studio](https://github.com/open-batt/openbatt-studio) | PC app to configure and monitor the BMS and update its firmware |

## How it fits together

The BMS 7S sits between your battery and your device. The Cycler 200 or the Load 600 helps it learn your battery, and Studio shows you what it's doing.

![Battery pack, OpenBatt BMS 7S, host and load connected together](assets/system.jpg)

## Get started

Visit [openbatt.dev](https://openbatt.dev).

## 🤖 AI usage

AI tools were used as an assistant in this project, for code cleanup, code reviews, documentation and analysis. See [AI_USAGE.md](AI_USAGE.md) for details.

## ❤️ Funding

This project is funded through [NGI0 Commons Fund](https://nlnet.nl/commonsfund), a fund established by [NLnet](https://nlnet.nl) with financial support from the European Commission's [Next Generation Internet](https://ngi.eu) program. 

[<img src="https://nlnet.nl/logo/banner.png" alt="NLnet foundation logo" width="20%" />](https://nlnet.nl)
[<img src="https://nlnet.nl/image/logos/NGI0_tag.svg" alt="NGI Zero Logo" width="20%" />](https://nlnet.nl/commonsfund)

We are very grateful to the NLnet team for helping us on our path, and we encourage you too to apply and get funds to build your project! 🚀
Learn more at the [NLnet project page](https://nlnet.nl/project/OpenBMS).
