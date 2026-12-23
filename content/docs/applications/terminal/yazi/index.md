---
title: "Yazi"
slug: yazi
weight: 100
toc: true
tags:
  - apps
draft: false
aliases:
  - /docs/applications/yazi/
lastmod: 2026-12-05
---

[Yazi](https://yazi-rs.github.io/) est un gestionnaire de fichiers fonctionnant dans le terminal, écrit en Rust. Entièrement asynchrone, il reste fluide même dans des dossiers contenant des milliers de fichiers : les opérations lourdes (copies, calcul de tailles, génération d'aperçus...) s'exécutent en arrière-plan sans jamais bloquer l'interface.

Son interface se compose de 3 colonnes : le dossier parent, le dossier courant, et un **aperçu** de l'élément sélectionné. Et c'est là sa grande force : Yazi est capable d'afficher le contenu des fichiers texte (avec coloration syntaxique), des images, des vidéos, des PDF ou encore des archives, directement dans le terminal. Les déplacements reprennent quant à eux les touches de [Vim](/docs/applications/terminal/vim) (`h` `j` `k` `l`).

## Installation

### Homebrew

La méthode la plus simple reste d'utiliser brew, disponible aussi bien sur macOS que sur Linux. Un article [disponible ici](/docs/macos/utilisation-de-homebrew) a été rédigé à son sujet.

Une fois brew installé, lancez la commande suivante :

```bash
brew install yazi
```

### Dépôts des distributions Linux

Yazi est également disponible dans les dépôts de certaines distributions :

```bash
# Arch Linux
sudo pacman -S yazi

# Solus
sudo eopkg install yazi
```

> [!IMPORTANT]
> D'autres méthodes d'installation (binaires précompilés, Snap, Cargo...) sont détaillées dans la [documentation officielle](https://yazi-rs.github.io/docs/installation)

### Dépendances optionnelles

Pour profiter de l'ensemble des fonctionnalités (aperçus, recherche...), Yazi s'appuie sur plusieurs outils externes :

| Outil                                                                                 | Utilité                                     |
| ------------------------------------------------------------------------------------- | ------------------------------------------- |
| `ffmpeg`                                                                              | Aperçu des vidéos                           |
| `poppler`                                                                             | Aperçu des PDF                              |
| `7zip`                                                                                | Aperçu et extraction des archives           |
| `jq`                                                                                  | Aperçu des fichiers JSON                    |
| `imagemagick`                                                                         | Aperçu des polices, images HEIC, JPEG XL... |
| [fd](/docs/applications/terminal/fd) / [ripgrep](/docs/applications/terminal/ripgrep) | Recherche de fichiers par nom / par contenu |
| [fzf](/docs/applications/terminal/fzf) / [zoxide](/docs/applications/terminal/zoxide) | Navigation rapide entre les dossiers        |

> [!NOTE]
> L'affichage des icônes nécessite une [Nerd Font](https://www.nerdfonts.com/). Pour l'aperçu des images, privilégiez un terminal compatible avec un protocole graphique, comme [Ghostty](/docs/applications/ghostty)

## Les commandes de base

Voici les raccourcis les plus utiles pour bien démarrer :

| Raccourci         | Action                                                       |
| ----------------- | ------------------------------------------------------------ |
| `h` / `l`         | Revenir au dossier parent / entrer dans le dossier           |
| `j` / `k`         | Descendre / monter dans la liste                             |
| `gg` / `G`        | Aller au début / à la fin de la liste                        |
| `Entrée`          | Ouvrir le fichier avec l'application par défaut              |
| `O`               | Choisir l'application avec laquelle ouvrir le fichier        |
| `Espace`          | Sélectionner / désélectionner un élément                     |
| `v`               | Entrer en mode visuel (sélection de plusieurs éléments)      |
| `y` / `x`         | Copier / couper la sélection                                 |
| `p`               | Coller                                                       |
| `d` / `D`         | Envoyer à la corbeille / supprimer définitivement            |
| `a`               | Créer un fichier (terminer par `/` pour créer un dossier)    |
| `r`               | Renommer                                                     |
| `.`               | Afficher / masquer les fichiers cachés                       |
| `f`               | Filtrer les éléments du dossier courant                      |
| `/`               | Rechercher dans le dossier courant (`n` / `N` pour naviguer) |
| `s` / `S`         | Rechercher des fichiers par nom (fd) / par contenu (ripgrep) |
| `z` / `Z`         | Se déplacer vers un dossier avec zoxide / fzf                |
| `t`               | Ouvrir un nouvel onglet                                      |
| `1` à `9`         | Aller directement à l'onglet correspondant                   |
| `q`               | Quitter                                                      |

> [!NOTE]
> La touche `F1` (ou `~`) affiche la liste complète des raccourcis disponibles. Il est possible d'y effectuer une recherche avec `/`

## Configuration

La configuration de Yazi s'effectue via des fichiers `toml` à créer dans le dossier `~/.config/yazi` :

- `yazi.toml` : le comportement général (affichage, applications d'ouverture...)
- `keymap.toml` : les raccourcis clavier
- `theme.toml` : les couleurs de l'interface

```bash
mkdir -p ~/.config/yazi
touch ~/.config/yazi/yazi.toml
```

> [!NOTE]
> Les fichiers de configuration que je vous partage sont spécifiques à mon usage. Je vous suggère de construire votre propre configuration en vous aidant de la [documentation officielle](https://yazi-rs.github.io/docs/configuration/overview)

### Paramètres généraux

```toml {filename="~/.config/yazi/yazi.toml"}
[mgr]
ratio          = [1, 2, 4]
sort_by        = "natural"
sort_dir_first = true
show_hidden    = true
linemode       = "size"
scrolloff      = 5
```

Ce fichier permet notamment :

- d'élargir la colonne d'aperçu (les 3 colonnes occupent respectivement 1/7, 2/7 et 4/7 de la largeur)
- de trier les fichiers de manière naturelle (`fichier2` avant `fichier10`) en affichant les dossiers en premier
- d'afficher les fichiers cachés par défaut
- d'afficher la taille de chaque élément à droite de son nom
- de conserver 5 lignes de marge lors du défilement de la liste

### Thème

Yazi dispose d'un port officiel du thème [Catppuccin](/docs/linux/theme-catppuccin), disponible sur [cette page](https://github.com/catppuccin/yazi). Il se compose de 2 fichiers à déposer dans le dossier `~/.config/yazi` :

- `theme.toml` : les couleurs de l'interface (j'utilise la variante **Mocha**, avec l'accent **Lavender**)
- `preview.theme` : le thème utilisé pour la coloration syntaxique des aperçus

Le fichier `theme.toml` fait référence au second via la ligne suivante, présente dans la section `[mgr]` :

```toml {filename="~/.config/yazi/theme.toml"}
syntect_theme = "~/.config/yazi/preview.theme"
```
