---
title: "Herdr App"
slug: herdr-app
weight: 70
toc: true
tags:
  - apps
draft: false
lastmod: 2026-11-30
---

[Herdr App](https://herdr.dev/) est la version graphique de [Herdr](/docs/applications/terminal/herdr). Il s'agit d'une application native (macOS, Linux et Windows), elle aussi pensée pour faire tourner des agents IA en ligne de commande (Claude Code, Codex...), mais dans sa propre fenêtre plutôt qu'à l'intérieur de votre terminal.

On y retrouve les mêmes principes que la version terminal : une barre latérale listant vos espaces de travail, des onglets, des panneaux, et surtout **l'état de chaque agent affiché en temps réel** (en cours de travail, en attente d'une réponse, ou terminé).

> [!NOTE]
> Herdr App est un programme distinct de la version terminal (désormais appelée Herdr TUI). Les deux ne partagent ni leurs agents ni leur configuration : ce qui tourne dans l'un n'apparaît pas dans l'autre

## Fonctionnement

L'application repose sur 2 programmes :

- **herdr-app** : la fenêtre en elle-même (espaces, onglets, panneaux...)
- **herdr-core** : un petit serveur tournant en arrière-plan, qui exécute réellement les terminaux et les agents. Il se pilote également en ligne de commande avec `hc`

Comme pour Herdr TUI, fermer la fenêtre n'arrête donc pas vos agents : ils continuent de travailler, et vous les retrouvez dans le même état à la prochaine ouverture de l'application.

## Installation

### macOS

Herdr App est disponible pour les Mac équipés d'une puce Apple Silicon. Vous pouvez télécharger [l'image disque](https://releases.herdr.dev/app/Herdr.dmg) et glisser l'application dans le dossier **Applications**, ou passer par le script d'installation ci-dessous.

### Linux

Un script d'installation est proposé (il fonctionne également sur macOS) :

```bash
curl -fsSL https://releases.herdr.dev/app/install.sh | sh
```

Le script installe herdr-core s'il n'est pas déjà présent, puis ajoute Herdr à votre lanceur d'applications. L'application se met ensuite à jour toute seule.

> [!NOTE]
> Une version Windows ainsi que des applications mobiles (iOS et Android, qui se connectent à herdr-core via SSH) sont également disponibles. Plus d'informations sur la [page de téléchargement](https://herdr.dev/download/)

## Les raccourcis de base

Contrairement à la version terminal, il n'y a pas de touche préfixe : les raccourcis s'utilisent directement. Voici les plus utiles :

| Raccourci                               | Action                                                      |
| --------------------------------------- | ----------------------------------------------------------- |
| `Ctrl + Shift + n`                      | Créer un nouvel espace                                      |
| `Ctrl + Shift + t`                      | Créer un nouvel onglet                                      |
| `Ctrl + Shift + w`                      | Fermer l'onglet courant                                     |
| `Ctrl + Shift + o` / `Ctrl + Shift + e` | Diviser le panneau vers la droite / vers le bas             |
| `Ctrl + Shift + x`                      | Fermer le panneau courant                                   |
| `Ctrl + Shift + z`                      | Agrandir / réduire le panneau courant (zoom)                |
| `Alt + h` / `j` / `k` / `l`             | Se déplacer vers le panneau de gauche / bas / haut / droite |
| `Alt + Shift + h` / `j` / `k` / `l`     | Échanger le panneau avec son voisin                         |
| `Ctrl + 1` à `9`                        | Aller directement à l'onglet correspondant                  |
| `Alt + 1` à `9`                         | Aller directement à l'espace correspondant                  |
| `Alt + ↑` / `Alt + ↓`                   | Agent précédent / suivant                                   |
| `Ctrl + Shift + b`                      | Afficher / masquer la barre latérale                        |
| `Ctrl + Shift + p`                      | Ouvrir la palette de commandes                              |
| `Ctrl + ,`                              | Ouvrir les paramètres                                       |

> [!NOTE]
> Le raccourci `Ctrl + ?` affiche la liste complète des raccourcis disponibles

## Configuration

L'ensemble de l'interface de Herdr App est décrite par des fichiers situés dans le dossier `~/.config/herdr-app` :

```text
~/.config/herdr-app/
├── AGENTS.md        # documentation à destination de votre agent IA
├── settings.json    # polices, thème, sons...
├── keys.json        # raccourcis clavier
├── layouts/         # disposition de la fenêtre
├── mods/            # composants de l'interface (barre latérale, onglets...)
└── themes/          # thèmes de couleurs
```

Les modifications sont appliquées immédiatement, sans avoir à relancer l'application. Si un fichier contient une erreur, Herdr conserve la dernière version valide et indique le problème dans un fichier `.error` (par exemple `settings.error`).

> [!TIP]
> La particularité de Herdr App est que **votre agent IA peut modifier l'application elle-même**. Le fichier `AGENTS.md` lui explique le fonctionnement de chaque fichier : il suffit alors de lui demander, par exemple, de déplacer la liste des agents à droite ou de changer un raccourci

### Exemple de configuration

Voici un fichier `settings.json` d'exemple :

```json {filename="~/.config/herdr-app/settings.json"}
{
  "zoom": 1,
  "sounds": {
    "enabled": true
  },
  "font_ligatures": false,
  "terminal_line_height": 1.2,
  "terminal_cell_width": 1,
  "terminal_scroll_speed": 1,
  "minimum_contrast": 1,
  "theme": "catppuccin",
  "telemetry": false,
  "font_size": 13
}
```

Ce fichier permet notamment :

- d'utiliser le thème [Catppuccin](/docs/linux/theme-catppuccin) (embarqué nativement dans Herdr App)
- de désactiver les ligatures de la police et d'augmenter légèrement l'interligne du terminal
- de jouer un son lorsqu'un agent change d'état
- de désactiver la télémétrie
