# Meta_Gaming — Principes

Acht principes die alle Gaming-members volgen. Per principe een ID (`P-GM-NN`) voor cross-reference vanuit member-repos.

## P-GM-01 — IP-discipline strict

Geen propriëtaire bytes (ROMs, BIOS, audio-samples, sprites van derden) in publieke repos. Niet in `assets/`, niet in test-fixtures, niet in CI. ROMs uitsluitend lokaal, in `.gitignore`-de paden.

## P-GM-02 — Eigen assets in remake-targets

Remake-projecten gebruiken eigen graphics, audio en level-design. Originele assets dienen alleen als specificatie via disassembly-docs, nooit als runtime-asset.

## P-GM-03 — Open-source-frontend, gewogen-licentie-backend

Player-facing code is AGPL-3.0 (consistent met SteamDeckMSX). Research/disassembly mag in private repo's wonen wanneer juridisch grijs.

## P-GM-04 — Deterministische RE-output

Disassembly van originele ROMs moet reproduceerbaar zijn vanaf ROM-SHA-256 + vastgelegde toolchain-versie. Annotatie-laag is human-added en expliciet gemarkeerd.

## P-GM-05 — Member-onafhankelijkheid

Members hebben geen runtime-dependency op elkaar. Een cross-member content-relatie (zoals "OrbitalEcho speelt op Steam Deck naast SteamDeckMSX") is acceptabel, maar geen `cargo`/`pip`/`npm`-dependency.

## P-GM-06 — Steam Deck als eerste-klas target

Linux-x86_64 + Steam Input passthrough is de minimum-baseline voor alle player-facing builds, ook als andere platforms (web, Mac, Windows) ook ondersteund worden.

## P-GM-07 — Geen Konami-trademark-naam in publieke artefacten

Project-namen, repo-namen, README-titels, marketing-copy en commit-messages vermijden "Gradius", "Nemesis", "Salamander", "Vic Viper", "Castlevania", "Metal Gear" en andere Konami-merken in publieke artefacten. Werknamen intern zijn ok in privé-context.

## P-GM-08 — Documentatie als eerste deliverable

Voor elk member: ARCHITECTURE.md, PRINCIPLES.md (eigen of via Meta_Gaming), ROADMAP.md (indien meer dan één milestone), STATUS.md, CHANGELOG.md vanaf v0.0.1. Code zonder docs is geen deliverable.
