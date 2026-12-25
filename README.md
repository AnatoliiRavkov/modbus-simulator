<h1 align="center">Modbus Simulator</h1>

<p align="center">
  <b>Free Modbus slave (server) simulator for Windows 7–11</b><br>
  Test a SCADA, an HMI or a Modbus master without hardware: Modbus TCP and RTU, up to 84 unit IDs. No installation.
</p>

<p align="center">
  <a href="https://github.com/AnatoliiRavkov/modbus-simulator/releases/latest"><img src="https://img.shields.io/github/v/release/AnatoliiRavkov/modbus-simulator?label=version" alt="Latest version"></a>
  <a href="https://github.com/AnatoliiRavkov/modbus-simulator/releases"><img src="https://img.shields.io/github/downloads/AnatoliiRavkov/modbus-simulator/total?label=downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/platform-Windows%207%E2%80%9311-0e7490" alt="Platform">
  <img src="https://img.shields.io/badge/price-free-3C9A5F" alt="Free">
</p>

<p align="center">
  <a href="https://scadora.app/tools/modbus-simulator/"><b>Website</b></a> ·
  <a href="https://github.com/AnatoliiRavkov/modbus-simulator/releases/latest"><b>Download</b></a> ·
  <a href="#на-русском"><b>На русском</b></a>
</p>

![Modbus Simulator](docs/modbus-simulator.png)

This repository hosts **downloads and release notes only**. Modbus Simulator is free to use, including commercially.

## Download

Get `modbus-simulator-<version>-win7-x86.exe` from **[Releases](https://github.com/AnatoliiRavkov/modbus-simulator/releases/latest)** and run it: there is nothing to install. It is a 32-bit build that runs on 32- and 64-bit Windows 7 SP1, 8.1, 10 and 11. Every release lists the SHA-256 checksum. The file is not code-signed yet, so Windows SmartScreen may warn you: compare the checksum, then choose *More info → Run anyway*.

## What it does

- Modbus TCP and Modbus RTU over a COM port, with com0com instructions for a virtual COM pair
- Coils, Discrete Inputs, Holding and Input Registers; values edited in 11 formats with byte and word swap
- Up to 84 unit IDs, each with its own memory, switched on and off with one click; several TCP servers in tabs
- Value generators, custom sequences with a duration for each step, and models of a drive, a tank, a valve and a heater; links between registers
- RX/TX traffic log, write log with copying to Excel, TCP client list
- Simulation of real devices: response delay, TCP client limit, PDU limit, skipped replies, write protection, for all units or a single one
- Register files saved and loaded; English and Russian interface

## Feedback

Found a bug or missing a feature? Open an **[issue](https://github.com/AnatoliiRavkov/modbus-simulator/issues)** with the version, what you did and what happened.

## All Scadora repositories

| | What it is |
| --- | --- |
| **[Scadora](https://github.com/AnatoliiRavkov/scadora-releases)** | Free SCADA and HMI for Windows: screen editor, PLC drivers, alarms, trends, web HMI |
| **[Modbus Tools](https://github.com/AnatoliiRavkov/modbus-tools)** | Modbus master: poll and write devices over TCP, RTU and ASCII |
| **[Modbus Simulator](https://github.com/AnatoliiRavkov/modbus-simulator)** (this one) | Modbus slave simulator: test a SCADA or a master without hardware |
| **[Industrial OPC Bridge](https://github.com/AnatoliiRavkov/industrial-opc-bridge)** | OPC UA server for Modbus, Siemens S7, Omron, Mitsubishi, IEC 104, M-Bus and DLMS devices |
| **[Scadora OPC UA Client](https://github.com/AnatoliiRavkov/scadora-opc-ua-client)** | OPC UA client: browse, monitor, chart and write tags of any OPC UA server |

All tools: **[scadora.app/tools](https://scadora.app/tools/)**.

---

## На русском

**Modbus Simulator** — бесплатный симулятор Modbus slave (сервера) для Windows 7–11: проверка SCADA, HMI и Modbus-мастера без оборудования, Modbus TCP и RTU, до 84 адресов устройств. Установка не нужна. Здесь лежат только файлы для скачивания и описания версий.

- **Скачать:** [последняя версия](https://github.com/AnatoliiRavkov/modbus-simulator/releases/latest), страница на сайте — [scadora.app/ru/tools/modbus-simulator/](https://scadora.app/ru/tools/modbus-simulator/).
- **Ошибки и пожелания:** [Issues](https://github.com/AnatoliiRavkov/modbus-simulator/issues), можно на русском.
- **Другие программы:** [Scadora](https://github.com/AnatoliiRavkov/scadora-releases) (SCADA и HMI), [Modbus Tools](https://github.com/AnatoliiRavkov/modbus-tools), [Industrial OPC Bridge](https://github.com/AnatoliiRavkov/industrial-opc-bridge), [Scadora OPC UA Client](https://github.com/AnatoliiRavkov/scadora-opc-ua-client).
