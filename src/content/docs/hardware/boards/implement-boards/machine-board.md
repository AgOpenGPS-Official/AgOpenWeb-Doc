---
title: 'Machine Board'
sidebar:
  label: 'Machine Board for relay control'
  order: 1
---

Machine boards are basically Arduino Nanos. AgOpenWeb reads them over
Ethernet only, so build the UDP version: it reads no USB or COM port (see
[Serial/COM ports](/hardware/faq/serial-com-ports/)).

You can find the UDP machine board here:
https://github.com/AgOpenGPS-Official/Boards/tree/main/ArduinoModules/UDP/Machine_UDP_v5

To get the UDP working you can find a guide here:
https://discourse.agopengps.com/t/setting-up-section-control-in-udp-version-5-6/9918/8

![image](./img/machine-board-schematic.png)
