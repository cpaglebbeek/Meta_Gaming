---
date: 2026-06-01
session_type: newp
resume: gradius_lives_orbital_echo_init
status: closed
project: Meta_Gaming
trigger: newp "Gradius Lives!" remake — Konami Nemesis-familie decompilen
---

# Sessie 2026-06-01 — Meta_Gaming + OrbitalEcho init

## Trigger

Christian: `newp "Gradius Lives!" remake of Konami's Gradius, MSX's Nemesis. De Basis: alle Konami roms voor de msx, Nemesis, nemesis2, nemesis3, salamander, decompilen en deterministisch vastleggen hoe deze geprogrammeerd zijn. Ik lever de .rom bestanden.`

## Doorlopen fases

- Fase 0: /verifyrules — naleefrapport opgeleverd, geen blokkers
- Fase 1: begrip terugkoppelen — bevestigd door Christian
- Fase 2a: juridische impact — scenario B+C-pad gefaseerd geaccordeerd, 5 guard-rails geaccordeerd
- Fase 2b: technische impact — Z80 disassembly, MSX-mapper, SCC, doel-platform-opties
- Fase 2c: scope-impact — strict Nemesis-familie + shared-engine-overlap
- Fase 2d: meta-impact — Meta_Master infra + 5-domeinen governance
- Fase 3: beslispunten BP-1 t/m BP-8
- Fase 4: bouwplan + akkoord
- Fase N: skeleton-aanmaak (deze sessie)
- Fase N+1: /sanitycheck (deze sessie)

## Beslispunten

| BP | Keuze | Bron |
|---|---|---|
| BP-1 scope | A — strict Nemesis-familie (4 ROMs) | Christian directe keuze `a` |
| BP-2 Salamander | Vervalt — .zip in Downloads aanwezig | Verificatie |
| BP-3 doel-platform | β native Rust + cheat-engine + level-editor | Christian + extras |
| BP-4 publicatie | 3 — hybride split (public engine, private disasm) | "akkoord alles" → aanbeveling |
| BP-5 publieke naam | OrbitalEcho (werknaam intern: "Gradius Lives!") | "akkoord alles" → voorstel |
| BP-6 Meta-positie | Sub-master Meta_Gaming | "akkoord alles" → aanbeveling |
| BP-7 licentie | AGPL-3.0 public / proprietary private | "akkoord alles" → aanbeveling |
| BP-8 SteamDeckMSX-relatie | Beide in Meta_Gaming, geen runtime-koppeling | "akkoord alles" → aanbeveling |

## Resultaten

- 3 GitHub-repos aangemaakt: Meta_Gaming (public), OrbitalEcho (public), OrbitalEcho_Disasm (private)
- 3 lokale skeleton-repos gevuld
- Meta_Master PROJECTS.json + ECOSYSTEMS.md + STATUS.md geüpdatet
- Memory `project_orbital_echo.md` aangemaakt (Claude + git-tracked spiegel)
- /sanitycheck uitgevoerd, bevindingen verwerkt
