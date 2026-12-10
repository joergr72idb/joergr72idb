### Hi, I'm joergr72idb 👋

Old computers as full members of today's network - and using them to teach. Retro machines are
small enough to understand completely and documented down to the last pin, which makes them the
best way I know to learn (and teach) how computers really work.

#### How it fits together

```
  people             a course for trainees, built on these projects (private)
  things on the net  games, a mailbox, a telnet client, MQTT, demos
  the connection     FujiNet, Meatloaf, M4, Spectranet - and some ideas for new hardware
  the workbench      development kits for 8 machines: compiler, emulator, network emulation,
                     headless screenshots and an MCP server for AI agents
```

Each layer gives the one above it a reason to exist: the kits build the games, the games prove the
connections work, and the course explains all of it.

#### Games

- [**Quest of the Four**](https://github.com/joergr72idb/quest-of-the-four) - four houses, one aether
  core: a network role-playing game for four players, with clients for Atari XL, C64, Apple II,
  Schneider CPC, Atari ST, IBM PC/AT, Sinclair QL and ZX Spectrum; a tribute to Lord British's classic games
- [**Retro Tron Battle**](https://github.com/joergr72idb/retro-tron-battle) - network light-cycle duel
  for real Atari XL, C64 and Schneider CPC computers over WiFi, built for Classic Computing 2026
- [**Retro Game Battle**](https://github.com/joergr72idb/retro-game-battle) - its multi-game successor:
  Tron, Snake, Pong and Artillery on Atari, C64, CPC and Apple II
- [**NEON GRID**](https://github.com/joergr72idb/neon-grid) - light-cycle duel in the browser, with
  LAN-party and offline access-point mode

#### Mailbox and terminals

- [**Berlin Blues BBS**](https://github.com/joergr72idb/atari-fujinet-berlin-blues-bbs) - revival of a
  1987 club mailbox on an Atari XL with FujiNet; call it via telnet from a PC, Atari, C64 or CPC
- [**cpc-telnet**](https://github.com/joergr72idb/cpc-telnet) - telnet client for the Schneider CPC
  with the M4 board, made for the Berlin Blues BBS

#### Development kits

Self-contained toolchains with emulators that reach the network. Each has `make shot` (run a
program headless and save a picture of the screen) and `make mcp` (an MCP server, so an AI agent
can drive the emulator itself):

- [Atari XL + FujiNet](https://github.com/joergr72idb/development-kit-atari-xl-and-fujinet) -
  cc65, fujinet-lib, FastBasic, atari800 + FujiNet-PC
- [C64 + FujiNet](https://github.com/joergr72idb/development-kit-c64-and-fujinet) -
  cc65, fujinet-lib, VICE + FujiNet-PC (IEC)
- [Schneider CPC + M4](https://github.com/joergr72idb/development-kit-cpc-and-m4) -
  SDCC, RASM, iDSK, CPCSyntaxError, a C library for the M4
- [Apple II + FujiNet](https://github.com/joergr72idb/development-kit-apple2-and-fujinet) -
  cc65, fujinet-lib, cadius, FujiNet Go
- [Atari ST + STinG](https://github.com/joergr72idb/development-kit-atari-st-and-sting) -
  GCC 13 (mintelf), Hatari + EmuTOS; networking with STinG is the next step
- [IBM PC/AT + FujiNet](https://github.com/joergr72idb/development-kit-pc-and-fujinet) -
  Open Watcom, fujinet-lib, FreeDOS, 86Box + FujiNet-PC (RS232); IBM's ROMs are not included
- [Sinclair QL](https://github.com/joergr72idb/development-kit-ql-and-fujinet) -
  C68 (xtc68), vasm, sQLux with Minerva; the base for a FujiNet for the QL
- [ZX Spectrum + Spectranet](https://github.com/joergr72idb/development-kit-zx-spectrum-and-spectranet) -
  z88dk, the Spectranet libraries, Fuse with the Spectranet emulated

The first four run on macOS and Linux, the other four on Linux.

#### Libraries

- [**fujinet-network-cpc**](https://github.com/joergr72idb/fujinet-network-cpc) - fujinet-lib's
  network calls for the Schneider CPC with the M4 board: a program written for FujiNet on the
  Atari, C64 or Apple II uses the same calls on the CPC

#### Odds and ends

- [**Atari XL MQTT**](https://github.com/joergr72idb/atari-xl-mqtt) - an Atari XL with FujiNet
  publishes an MQTT topic to Home Assistant, straight from Atari BASIC
