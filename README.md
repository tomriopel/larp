# larp — fork de tomriopel

Fork de **[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp)**, tenu à jour avec l'upstream.
Pour le projet lui-même (installation, réglages, dépannage), voir le dépôt original.

Ce dépôt = l'upstream **+ les modifications ci-dessous**, pas encore fusionnées upstream.

## Modifications

### 1. Son qui saccade — PR [#515](https://github.com/gamingwithhomie/larp/pull/515)
`crates/larp-hle/src/modules/audio.rs`

- Le mixeur du jeu n'attend plus le décodage XMA : chaque voix a deux verrous séparés (décodeur / anneau de sortie), le mixeur ne prend que le court.
- Le décodeur publie un bloc par voix et par tour, à tour de rôle, au lieu de remplir une voix entière avant la suivante.
- Version 2 (commit `1f44510`) : les champs du contexte XMA partagés avec le jeu sont lus et écrits sous le verrou court.

Mesuré en jeu (loopback, en conduisant) : ~7 coupures du son par 5 s → ~3.

### 2. Réverbération CPU désactivable — PR [#505](https://github.com/gamingwithhomie/larp/pull/505)
`crates/larp-hle/src/modules/dsp.rs`

- `LARP_DSP_REVERB=0` : saute la réverbération par convolution calculée sur le CPU (son sec, gain conservé).
- Sans la variable : comportement d'origine. Sert de test A/B contre les saccades.

### 3. Ultimate Edition pour les propriétaires — PR [#523](https://github.com/gamingwithhomie/larp/pull/523)
`crates/larp-hle/src/modules/xstore.rs`, `apps/larp/src/run.rs`, `settings/`, `locales/`

- `LARP_OWNED=<id,...>` : licence valide pour les extensions que **vous possédez** sur votre compte console (ex. `9PN4LLBR8RCH` = Ultimate Edition Upgrade).
- Option de menu **Display → Edition → I own the Ultimate Edition** (style de menu « new » seulement).

### 4. Menu F10 « new » par défaut
`crates/larp-hle/src/settings/menu.rs`

- Le nouveau style de menu (onglets, section **Display → Edition**…) est affiché par défaut au lieu du panneau classique.
- Le panneau classique reste disponible : **Picture → Menu style → classic** (enregistré dans `menu_style.ini`).

## Mise à jour

La branche `main` = `upstream/main` fusionné + les PR ci-dessus re-fusionnées (et la modif 4, propre à ce fork) à chaque nouvelle version (un PR est retiré d'ici dès qu'il est fusionné upstream). Pas de réécriture d'historique.

## Compiler

```
cargo build --release -p larp
```
Puis copier `target\release\larp.exe` dans `Larp\bin\`.

## Crédits et licence

Tout le mérite du projet revient à [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp) et à ses sources ([VIctory](https://github.com/Marvisak/VIctory), [Darner](https://github.com/tyr0nsur/Darner), [XCL](https://github.com/ivall/xcl)), ainsi qu'aux auteurs des PR #515, #505 et #523.

Licence **GPL-3.0-or-later**, voir [LICENSE](LICENSE).
