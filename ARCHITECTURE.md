# Meta_Gaming — Architectuur

## Doel

Orchestratie-laag boven game-projecten. Niet zelf code, wel:
- Gemeenschappelijke principes (zie PRINCIPLES.md)
- Cross-member-relaties documenteren
- Status van alle members op één plek (STATUS.md)
- Sessie-context voor Claude Code via CLAUDE.md

## Conceptueel

```
Meta_Master
  └── Meta_Gaming  (deze repo)
        ├── SteamDeckMSX ecosysteem (4 repos)
        │     └── speelt originele Konami-ROMs via openMSX
        └── OrbitalEcho ecosysteem (2 repos)
              ├── OrbitalEcho (public engine/editor/cheat)
              └── OrbitalEcho_Disasm (private RE-research)
```

## Logisch

Twee onafhankelijke maar genre-verwante projecten:
1. **Emulator-pad** (SteamDeckMSX): bestaande ROMs, bestaande emulator, modern frontend
2. **Remake-pad** (OrbitalEcho): nieuwe engine in Rust, geïnformeerd door RE van originele ROMs, met eigen assets

Verbindende as: **MSX shoot-em-up erfgoed**.

## Fysiek

- Alle repos op GitHub onder `cpaglebbeek/`
- Lokaal in `/Users/christian/Documents/Gemini_Projects/`
- Geen shared HC55-services in v0.0.1 (toekomstig mogelijk: SteamDeckMSX Stream_Server + OrbitalEcho web-demo op icthorse.nl — pas in v0.5+)

## Niet binnen scope Meta_Gaming v0.0.1

- Geen CI/CD orchestratie
- Geen cross-member build-pipeline
- Geen shared asset-pipeline
- Geen monorepo-conversie
