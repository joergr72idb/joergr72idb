### Hi, I'm joergr72idb 👋

> **Made with AI:** most of what you find here was built together with Claude, Anthropic's AI
> assistant: much of the code, the documentation and the texts. The ideas, the hardware, the tests
> on real machines and the decisions about what goes in are mine. If you'd rather not spend your
> time on AI-assisted work, that's completely fine - thanks for stopping by!

Old computers as full members of today's network - and using them to teach. Retro machines are
small enough to understand completely and documented down to the last pin, which makes them the
best way I know to learn (and teach) how computers really work.

#### How it fits together

```
  people             a course for trainees, built on these projects
  things on the net  games, a mailbox, a telnet client, MQTT, demos
  the connection     FujiNet, Meatloaf, M4, Spectranet, TIPI - and some ideas for new hardware
  the workbench      development kits for 10 machines: compiler, emulator, network emulation,
                     headless screenshots and an MCP server for AI agents
```

Each layer gives the one above it a reason to exist: the kits build the games, the games prove the
connections work, and the course explains all of it.

#### The course

- [**Coaching**](https://github.com/joergr72idb/coaching) - the course for trainees that all of
  this is for. It starts with numbers, logic and bytes, goes on to 6502 assembly and a logic
  analyser on a real bus, wires gates in a browser simulator, has one lesson per machine, and then
  takes the projects below apart - ending with working like a project team: tags and releases,
  tests, going public, one program on nine machines. Nearly every exercise has been run on the
  kits below; the trainer sheets for the newest lessons say what hasn't been tried. 68 lessons in
  English, with a German version, each with notes, a trainer sheet and answers, in a small web app
  that needs nothing but Python. Its framework makes a course on any other topic, too.

  <img src="images/coaching-lesson.png" alt="A lesson in the course web app: the lesson on the left, the trainee's notes on the right" width="720">

#### Coming up 🛠️

Not everything is public yet. This is what's on the bench right now:

- **FujiNet hardware for the Schneider CPC** - a FujiNet that plugs into the CPC 6128's expansion
  port, for network and disks. The design follows the FujiNet team's own designs closely: an
  RP2350B on the computer's bus and an ESP32-S3 running the standard FujiNet firmware. That way
  I can focus on what the CPC needs. It already runs in the emulator. On the real modules, the
  ESP32-S3 has loaded our firmware onto the RP2350B and started it; next comes the breadboard,
  with a logic analyser on the bus, and then the CPC itself. Version
  2 of the carrier board is designed: it takes the two modules in sockets and connects to the CPC
  by a ribbon cable. The board still needs more time, and I need to improve my skills first 😉.
  My friend Jürgen has helped me a lot with it: he is coaching me here and leading me through the
  new world of making hardware.

  <img src="images/fujinet-cpc-carrier-v2.png" alt="FujiNet carrier board for the Schneider CPC, version 2, in 3D: the expansion-port connector on the left, the sockets for the two modules still empty" width="720">

#### Start here

- [**retro-getting-started**](https://github.com/joergr72idb/retro-getting-started) - the way in:
  the nine machines, the words you will meet, a step-by-step guide, and two scripts that fetch the
  kits and a ready VS Code with the workbench
- [**Retro Workbench**](https://github.com/joergr72idb/retro-workbench) - a Visual Studio Code
  extension on top of the kits: write a program once, then build it for many machines, run each
  one in its emulator and get a screenshot back, all from one project file. A new machine joins
  by importing its kit. Quest of the Four builds and runs this way on nine machines, and an AI
  assistant in VS Code can port a program from one machine to the others.

  <img src="images/retro-workbench-quest.png" alt="Quest of the Four in VS Code: eight machines built and screenshotted from one project file" width="720">

#### Games

- [**Quest of the Four**](https://github.com/joergr72idb/quest-of-the-four) - four houses, one aether
  core: a network role-playing game for four players, with clients for Atari XL, C64, Apple II,
  Schneider CPC, Atari ST, IBM PC/AT, Sinclair QL, ZX Spectrum, Commodore Amiga and TI-99/4A; a tribute to Lord British's classic games
- [**Retro Tron Battle**](https://github.com/joergr72idb/retro-tron-battle) - network light-cycle duel
  for real Atari XL, C64 and Schneider CPC computers over WiFi, built for Classic Computing 2026
- [**Retro Game Battle**](https://github.com/joergr72idb/retro-game-battle) - its multi-game successor:
  Tron, Snake, Pong and Artillery on Atari, C64, CPC and Apple II
- [**Solder Bugs**](https://github.com/joergr72idb/solder-bugs) - a small shooter for all nine machines
  from one C source, with a shared online high score list: bugs fall onto your workbench, the
  soldering iron shoots hot solder at them. A good starting point for a game of your own

  <img src="images/solder-bugs.png" alt="Solder Bugs on all nine machines, from the Atari XL to the Amiga" width="720">

- [**NEON GRID**](https://github.com/joergr72idb/neon-grid) - light-cycle duel in the browser, with
  LAN-party and offline access-point mode

#### Mailbox and terminals

- [**Berlin Blues BBS**](https://github.com/joergr72idb/atari-fujinet-berlin-blues-bbs) - revival of a
  1987 club mailbox on an Atari XL with FujiNet; call it via telnet from a PC, Atari, C64 or CPC
- [**cpc-telnet**](https://github.com/joergr72idb/cpc-telnet) - telnet client for the Schneider CPC
  with the M4 board, made for the Berlin Blues BBS

#### Hardware

- [**Poor man's FujiNet RS232**](https://github.com/joergr72idb/poorman-fujinet-rs232) - a serial
  FujiNet to build yourself, from an ESP32-S3 board, an RS232 module and four wires. It gives an old
  DOS PC network drives and an internet connection over its COM port. With it, an IBM ThinkPad 390E
  played Quest of the Four against a real Atari 130XE, C64 and CPC 6128. Firmware, wiring, a fix
  for the DOS driver and a boot floppy are included; tested on this one PC so far, and not an
  official FujiNet project

  <img src="images/poorman-fujinet-board.jpg" alt="The ESP32-S3 board and the RS232 module, joined by four wires" width="252"> <img src="images/poorman-fujinet-thinkpad.jpg" alt="An IBM ThinkPad 390E plays Quest of the Four over the self-built FujiNet" width="448">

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
  C68 (xtc68), GNU as, sQLux with Minerva; the base for a FujiNet for the QL
- [ZX Spectrum + Spectranet](https://github.com/joergr72idb/development-kit-zx-spectrum-and-spectranet) -
  z88dk, the Spectranet libraries, Fuse with the Spectranet emulated
- [Commodore Amiga + FujiNet](https://github.com/joergr72idb/development-kit-amiga-and-fujinet) -
  GCC 6.5 from amiga-gcc (vbcc optional on Linux), NDK 3.2, FS-UAE with AROS, FujiNet-PC on the serial port; aimed at the Amiga 500 and 2000
- [TI-99/4A + TIPI](https://github.com/joergr72idb/development-kit-ti99-4a-and-tipi) -
  GCC 14 for the TMS9900, libti99ALL, MAME with the TIPI emulated; new, tested in the emulator only;
  TI's ROMs are not included

The first nine run on Linux and macOS, and on Windows inside WSL2. The TI kit is for Linux so far and
not in the Retro Workbench's list yet.

#### Libraries

- [**fujinet-network-cpc**](https://github.com/joergr72idb/fujinet-network-cpc) - fujinet-lib's
  network calls for the Schneider CPC with the M4 board: a program written for FujiNet on the
  Atari, C64 or Apple II uses the same calls on the CPC
- [**fujinet-network-zx-spectrum**](https://github.com/joergr72idb/fujinet-network-zx-spectrum) - the
  same calls on the ZX Spectrum, on top of the Spectranet. TCP client and server work, HTTP comes
  next; tested in the emulator so far
- [**fujinet-network-ti99-4a**](https://github.com/joergr72idb/fujinet-network-ti99-4a) - the
  same calls on the TI-99/4A, on top of the TIPI. TCP client works; tested in the emulator only
- [**fujinet-ql**](https://github.com/joergr72idb/fujinet-ql) - an experiment: FujiNet for the
  Sinclair QL, in the emulator only so far

These four are my own projects, not official FujiNet projects.

#### Odds and ends

- [**Atari XL MQTT**](https://github.com/joergr72idb/atari-xl-mqtt) - an Atari XL with FujiNet
  publishes an MQTT topic to Home Assistant, straight from Atari BASIC
