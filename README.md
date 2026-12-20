<p align="center">
  <img src="assets/banner.svg" alt="Avalon Network — Systems. Code. Exploration." width="100%">
</p>

<div align="center">

# Adrien Cros · Avalon Network

**J’administre des systèmes Linux et je construis les outils qui me manquent.**

Applications de bureau en Rust, automatisation avec Ansible, infrastructure auto-hébergée,
et des outils système dont la justesse est prouvée formellement.
Et, pour explorer d’autres pistes : agents IA et développement d’un FPS sous Unreal Engine.

[Français](README.md) · [English](README.en.md) · [Projets](#cinq-projets-pour-commencer) · [Ma démarche](#du-terrain-au-code) · [Contact](https://avalon-network.com)

</div>

## Cinq projets pour commencer

| Projet | À découvrir |
|---|---|
| [**Avash**](https://github.com/AdrienAvalon/avash) | Une application de bureau pour réunir SSH, RDP, VNC, SFTP et port série.<br>[Télécharger une version](https://github.com/AdrienAvalon/avash/releases/latest) |
| [**verifconf**](https://github.com/AVALON-NETWORK/verifconf) | Un audit de `sshd_config` et de `sudoers` dont l’analyse est prouvée exacte, puis confrontée au vrai sshd et au vrai sudo.<br>[Voir ce qui est prouvé](https://github.com/AVALON-NETWORK/verifconf#ce-qui-est-prouvé-et-ce-qui-ne-lest-pas) |
| [**SysAdmin-Tools**](https://github.com/AdrienAvalon/SysAdmin-Tools) | Un diagnostic Linux en lecture seule, avec un parcours dédié à SLES 12 SP5.<br>[Lire le guide](https://github.com/AdrienAvalon/SysAdmin-Tools#premier-diagnostic) |
| [**Destructible FPS**](https://github.com/AdrienAvalon/destructible-fps) | Le développement d’un environnement industriel sous Unreal, montré en captures et en vidéo.<br>[Voir la visite](https://github.com/AdrienAvalon/destructible-fps#vidéo) |
| [**Avalon Research**](https://github.com/AdrienAvalon/avalon-research) | Des publications indépendantes sur la mémoire et les architectures des agents IA.<br>[Parcourir les publications](https://github.com/AdrienAvalon/avalon-research#publications) |

## Avash · se connecter, travailler, transférer

[![Version publiée](https://img.shields.io/github/v/release/AdrienAvalon/avash?style=flat-square&label=version&color=8b7cf6)](https://github.com/AdrienAvalon/avash/releases/latest)
[![CI Avash](https://img.shields.io/github/actions/workflow/status/AdrienAvalon/avash/ci.yml?branch=main&event=push&style=flat-square&label=CI&logo=github)](https://github.com/AdrienAvalon/avash/actions/workflows/ci.yml)
[![Téléchargements des versions](https://img.shields.io/github/downloads/AdrienAvalon/avash/total?style=flat-square&label=t%C3%A9l%C3%A9chargements&color=45c7a7)](https://github.com/AdrienAvalon/avash/releases)
[![Licence Avash](https://img.shields.io/github/license/AdrienAvalon/avash?style=flat-square&label=licence)](https://github.com/AdrienAvalon/avash/blob/main/LICENSE)

Terminaux **SSH**, bureaux **RDP / VNC**, transferts **SFTP**, **port série** et tunnels dans une
application **Rust + Tauri**, qui reprend votre configuration OpenSSH.

Disponible en paquets .deb, .rpm, AppImage, installeur Windows et macOS. Chaque binaire
publié porte une **attestation de provenance** vérifiable (Sigstore). Les [tests](https://github.com/AdrienAvalon/avash/blob/main/docs/qualite.md)
tournent à chaque commit sous Linux, Windows et macOS, avec du fuzzing et des audits de
sécurité réguliers.

<a href="https://github.com/AdrienAvalon/avash#avash">
  <img src="https://raw.githubusercontent.com/AdrienAvalon/avash/main/docs/captures/terminal-ssh.png" alt="Capture réelle d’Avash : un terminal SSH, les hôtes enregistrés et les outils de connexion." width="100%">
</a>

[**Découvrir l’application**](https://adrienavalon.github.io/avash/) · [**Installer**](https://github.com/AdrienAvalon/avash#installation) · [Démonstration](https://github.com/AdrienAvalon/avash#avash) · [Tests et qualité](https://github.com/AdrienAvalon/avash/blob/main/docs/qualite.md)

## Avalon Network · des outils prouvés

Sous l’organisation [**AVALON-NETWORK**](https://github.com/AVALON-NETWORK), je publie de petits
outils Linux qui lisent sans risque des données venues d’ailleurs. Leurs parties critiques sont
écrites en [Rattle](https://github.com/anthropics/rattle) et vérifiées formellement : chaque
dépôt dit ce qui est prouvé, ce qui ne l’est pas, et la CI revérifie les preuves à chaque commit.

| Projet | Rôle |
|---|---|
| [**verifconf**](https://github.com/AVALON-NETWORK/verifconf) | Audit de `sshd_config` et de `sudoers`. L’analyse est prouvée conforme à sa spécification, et la CI confronte cette spécification au vrai sshd et au vrai sudo. Binaire statique attesté. |
| [**terminal**](https://github.com/AVALON-NETWORK/terminal) | Un terminal complet pour Debian, Ubuntu, Arch Linux et CachyOS (zsh, tmux, Neovim, fzf…), installé en une commande, en ligne ou sans réseau. |

Prochaine étape prévue : un extracteur d’archives tar prouvé sans écriture hors du dossier cible.

## Du terrain au code

Mon fil conducteur : rendre l’administration plus lisible, reproductible et vérifiable.

| Domaine | Ma façon de travailler |
|---|---|
| **Systèmes et automatisation** | Décrire l’état attendu dans Git, converger avec Ansible et vérifier l’état observé |
| **Outils logiciels** | Partir d’un besoin concret, documenter l’usage et tester les comportements importants |
| **Exploitation** | Relier supervision, journaux et sauvegardes à des procédures de reprise |
| **Expérimentation** | Montrer un résultat reproductible et distinguer ce qui fonctionne des prochaines étapes |

Un exemple public : [**ansible-role-xrdp**](https://github.com/AdrienAvalon/ansible-role-xrdp), un rôle Ansible
qui monte un serveur xrdp multi-session (TLS seul, XFCE, audio PipeWire), testé à chaque commit
par une vraie installation en conteneur et un second passage sans aucun changement.

<p>
  <img src="https://img.shields.io/badge/Linux-0D1117?style=flat-square&amp;logo=linux&amp;logoColor=FCC624" alt="Linux">
  <img src="https://img.shields.io/badge/Ansible-0D1117?style=flat-square&amp;logo=ansible&amp;logoColor=EE0000" alt="Ansible">
  <img src="https://img.shields.io/badge/Rust-0D1117?style=flat-square&amp;logo=rust&amp;logoColor=DEA584" alt="Rust">
  <img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&amp;logo=python&amp;logoColor=58A6FF" alt="Python">
  <img src="https://img.shields.io/badge/Bash-0D1117?style=flat-square&amp;logo=gnubash&amp;logoColor=4EAA25" alt="Bash">
  <img src="https://img.shields.io/badge/Docker-0D1117?style=flat-square&amp;logo=docker&amp;logoColor=2496ED" alt="Docker">
</p>

## Destructible FPS · un chantier visible

Un projet de jeu sous **Unreal Engine 5.8.2**, avec une usine en ruine à parcourir.
Dernier jalon public, **Marble Walk** (septembre 2026) : une visite en première
personne dans l’éditeur Linux. La destruction et le multijoueur restent à porter
dans Unreal ; le prototype Rust est conservé comme référence.

<a href="https://github.com/AdrienAvalon/destructible-fps#vidéo"><img src="https://raw.githubusercontent.com/AdrienAvalon/destructible-fps/main/docs/screenshots/2026-09-08-unreal-marble-overview.png" alt="Capture native Unreal : l’usine Marble et sa cour en ruine. Cliquer pour découvrir la vidéo de la visite." width="480"></a>

[**Voir la vidéo · 32 s**](https://github.com/AdrienAvalon/destructible-fps/blob/main/docs/videos/2026-09-10-marble-walk.mp4) · [Galerie Unreal](https://github.com/AdrienAvalon/destructible-fps#captures-unreal) · [État et prochaines étapes](https://github.com/AdrienAvalon/destructible-fps#état-du-projet)

## Contributions

- **Paquet winget d’Avash** : [`AdrienAvalon.Avash`](https://github.com/microsoft/winget-pkgs/pull/499886), proposé à `microsoft/winget-pkgs` et en cours d’intégration.
- **IronRDP et vnc-rs** : des correctifs aux bibliothèques RDP et VNC qu’utilise Avash (affichage décalé sous xrdp, entrées hostiles, débordements), chacun avec ses tests et [documenté ici](https://github.com/AdrienAvalon/avash/blob/main/rdp-sidecar/vendor/README.md).

## IA · construire et questionner

**Ava** est l’assistante personnelle francophone que je développe : des modèles ouverts
exécutés sur ma machine, une mémoire persistante et des outils ciblés, soumis à approbation.
Son code reste privé.

**[Avalon Research](https://github.com/AdrienAvalon/avalon-research)** rassemble les
publications exploratoires, en français et en anglais, avec leurs références Zenodo.
Ce sont des travaux indépendants ; leur publication ne constitue pas une validation scientifique indépendante.

<details>
<summary><strong>Autres outils et premiers projets</strong></summary>

| Projet | Périmètre |
|---|---|
| [AVALON-terminal](https://github.com/AdrienAvalon/AVALON-terminal) | Première configuration Zsh/tmux pour Debian/Ubuntu, remplacée par [terminal](https://github.com/AVALON-NETWORK/terminal) |
| [Shell-Linux-update](https://github.com/AdrienAvalon/Shell-Linux-update) | Petit script APT historique avec confirmation (archivé) |
| [secu](https://github.com/AdrienAvalon/secu) | Exercice Bash sur les permissions Unix et le traitement de texte (archivé) |
| [server-status-checker](https://github.com/AdrienAvalon/server-status-checker) | Tableau de bord Vue/Node.js de joignabilité réseau, destiné aux essais isolés |
| [VSCode-chatgpt](https://github.com/AdrienAvalon/VSCode-chatgpt) | Expérimentation historique d’intégration d’une API, non distribuée comme extension aboutie (archivé) |

Le README de chaque dépôt précise ses conditions d’utilisation et son état.
Les forks de dépendances et d’outils amont servent aussi aux contributions et aux essais.

</details>

---

**Une idée, un retour d’usage ou une contribution ?** Les issues de chaque projet
permettent d’en discuter avec le contexte technique. Pour me contacter :
[**Avalon Network**](https://avalon-network.com).

*Chaque projet conserve sa licence. [Droits de cette présentation](RIGHTS.md).*
