# How the repositories are named

The rules for new repositories. Existing public repositories keep their names, even where they
do not follow the rules: GitHub redirects renamed repositories, but other repositories embed
the kits under their names (`git subtree`), and many documents link to them.

## General

- Lower case, words joined by `-`. No capitals, no `_`.
- English (see the language rule in each repository: German only as an optional language pack).
- The repository name and the local folder name are the same.

## Machine names

One fixed name per machine, used in every repository name:

| Machine | Name in repository names |
|---|---|
| Atari 400/800/XL/XE | `atari-xl` |
| Atari ST | `atari-st` |
| Commodore 64 | `c64` |
| Apple II (II+, IIe, IIc) | `apple2` |
| Schneider/Amstrad CPC | `cpc` |
| IBM PC/AT and compatibles | `pc` |
| Sinclair QL | `ql` |
| ZX Spectrum | `zx-spectrum` |
| Commodore Amiga | `amiga` |
| TI-99/4A | `ti99-4a` |

Inside a repository, folders may use short forms (for example `clients/atari`, `clients/zx`);
each such folder's README names the machine in full.

## Kinds of repositories

| Kind | Pattern | Example |
|---|---|---|
| Development kit: compiler (and assembler, BASIC tools) + emulator + network, with a headless `make shot` | `development-kit-<machine>-and-<network>` | `development-kit-atari-xl-and-fujinet`, `development-kit-cpc-and-m4` |
| fujinet-lib's network calls on other network hardware | `fujinet-network-<machine>` | `fujinet-network-cpc` |
| Own FujiNet port: hardware and firmware that make a FujiNet for a machine | `fujinet-port-<machine>` | |
| Scripts that run one machine's emulator with FujiNet-PC | `<machine>-<emulator>-fujinet` | |
| A program for one machine | `<machine>-<what-it-is>` | `atari-xl-mqtt`, `cpc-telnet` |
| A game or program for several machines | its own name | `quest-of-the-four`, `retro-tron-battle`, `neon-grid` |
| An event | `<project>-<event>-<year>` | |

`<network>` is the network hardware the kit is built for (`fujinet`, `m4`, `spectranet`, ...),
even while that part of the kit is still being built; the kit's README says how far it is.

## Why `fujinet-port-<machine>`

A plain `fujinet-<machine>` reads like a project of the FujiNet team (whose repositories are
called `fujinet-firmware`, `fujinet-lib`, ...), and is easy to confuse with
`fujinet-network-<machine>`, which is only a library. `port` makes clear that it is an own port
of FujiNet to that machine, and the name sorts away from the libraries. Ports that were started
under the old pattern are renamed before they go public.

## Exceptions that stay

- `atari-fujinet-berlin-blues-bbs`: older than these rules.
- `retro-game-battle` and `retro-tron-battle`: public and linked from elsewhere.
- `fujinet-network-cpc` uses the short `cpc`, which is also the machine name, so it fits.
