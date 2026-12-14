# GPIB-to-LAN-bridge

A small 2-layer board that puts one RS232 or GPIB lab instrument on Ethernet. It forwards the instrument's own commands over TCP; all logic lives in a server app (not covered here yet).

Board
MCU: RP2350A
Ethernet: WIZnet W5500 (SPI, hardware TCP/IP) + RJ45 MagJack
Power: USB-C 5 V or 802.3af PoE
GPIB: SN75160B + SN75162B; PCB edge fingers plug straight into the instrument (DNP)
RS232: MAX3243 with full handshake lines, DTE/DCE jumpers (DNP, shares GPIOs with GPIB)
LEDs: power, link/activity, client, TX, RX, fault
Enclosure: 3D-printed PETG-CF with an integrated D-shaped GPIB shroud
Goals
Cheap, compact, one box per instrument
Same board for RS232 or GPIB builds
Shows up as a standard LAN instrument (SCPI socket on TCP 5025)
Status

Schematic in progress.
