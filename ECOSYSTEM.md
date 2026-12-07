# Gaming-ecosysteem — leesbaar overzicht

## Voorbereid sub-master (nog niet canonical)

- **Meta_Gaming** — `cpaglebbeek/Meta_Gaming` — `/Users/christian/Documents/Gemini_Projects/Meta_Gaming`
- **Status:** skeleton-only, geen actieve consolidatie. Gaming-ecosysteem leeft canonical in `Meta_Master/PROJECTS.json`.

## Lid 1: SteamDeckMSX (4 repos)

| Repo | Rol | Lokale pad |
|---|---|---|
| Meta_SteamDeckMSX | Master/orchestratie | `/Users/christian/Documents/Gemini_Projects/Meta_SteamDeckMSX` |
| SteamDeckMSX_Native | Flatpak openMSX-fork op Deck | `/Users/christian/Documents/Gemini_Projects/SteamDeckMSX_Native` |
| SteamDeckMSX_Stream_Server | Sunshine + openMSX-headless op HC55 | `/Users/christian/Documents/Gemini_Projects/SteamDeckMSX_Stream_Server` |
| SteamDeckMSX_Stream_Client | Moonlight-config + Steam Input op Deck | `/Users/christian/Documents/Gemini_Projects/SteamDeckMSX_Stream_Client` |

Codenaam-thema: MSX-game-helden (BubbleBobble, Knightmare, VampireKiller, MetalGear...).

## Lid 2: AmigaHorse (4 repos)

Zie `Meta_Master/ECOSYSTEMS.md` voor volledige repo-lijst. Niet via Meta_Gaming geconsolideerd.

## Lid 3: DOSHorse (4 repos)

Zie `Meta_Master/ECOSYSTEMS.md` voor volledige repo-lijst. Niet via Meta_Gaming geconsolideerd.

## Lid 4: OrbitalEcho (2 repos)

| Repo | Zichtbaarheid | Rol | Lokale pad |
|---|---|---|---|
| OrbitalEcho | **PUBLIC** AGPL-3.0 | Engine + level-editor + cheat-engine (Rust Cargo workspace, 5 crates) | `/Users/christian/Documents/Gemini_Projects/OrbitalEcho` |
| OrbitalEcho_Disasm | **PRIVATE** proprietary | Disassembly-research van 4 Konami MSX ROMs (Nemesis 1/2/3 + Salamander) | `/Users/christian/Documents/Gemini_Projects/OrbitalEcho_Disasm` |

Werknaam intern: "Gradius Lives!". Codenaam-thema: shoot-em-up / arcade-pioneers (Jarvis, Iwatani, Yokoi, Bushnell, Bunten...).

## Lid: X68Horse (1 repo, sinds 07-12-2026)

| Repo | Zichtbaarheid | Rol | Lokale pad |
|---|---|---|---|
| X68Horse | private, GPL-2.0 | Sharp X68000 in de browser op icthorsecloud.nl/x600: px68k-libretro → WebAssembly, bibliotheek, save-states, telefoon-joystick, snelstart Nemesis '94 | `~/projects/X68Horse` |

## Cross-member relaties

- SteamDeckMSX speelt originele Konami-ROMs via openMSX-fork
- OrbitalEcho is moderne remake-engine — **geen runtime-koppeling** met SteamDeckMSX
- Beide kunnen op Steam Deck draaien (SteamDeckMSX als Flatpak emu, OrbitalEcho als native Rust binary)
- Disassembly-output uit OrbitalEcho_Disasm zou theoretisch SteamDeckMSX-emulator-tests kunnen voeden, maar geen actieve dependency
