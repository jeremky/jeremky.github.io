---
title: "zsh"
slug: zsh
weight: 120
toc: true
tags:
  - apps
draft: false
aliases:
  - /docs/macos/personnalisation-de-zsh/
lastmod: 2026-12-23
---

_[Le Z shell](https://fr.wikipedia.org/wiki/Z_Shell) ou zsh est un shell Unix
qui peut être utilisé de façon interactive, à l'ouverture de la session ou en
tant que puissant interpréteur de commande. zsh peut être vu comme un « Bourne
shell » étendu avec beaucoup d'améliorations. Il reprend en plus la plupart des
fonctions les plus pratiques de bash, ksh et tcsh. Zsh remplace bash dans macOS
à partir de macOS Catalina 10.15._

> Il existe des solutions clé en main, comme [Oh My ZSH](https://ohmyz.sh/),
> mais l'idée est d'avoir une configuration la plus légère et optimisée possible

## Explication

Au démarrage d'une session shell, différents fichiers se chargent
automatiquement. Cela permet de charger les configurations nécessaires au
fonctionnement du prompt, comme son apparence, les variables d'environnement...

## Fichier .zprofile

Le fichier `.zprofile` est lu une seule fois, à l'ouverture de la session. C'est
ici que sont chargées les variables de [Homebrew](/docs/applications/terminal/homebrew)
(dont `HOMEBREW_PREFIX`, utilisée ensuite par le `.zshrc`) et que le dossier
`~/.local/bin` est ajouté au `PATH` :

```bash {filename="~/.zprofile"}
# brew loading
eval "$(/opt/homebrew/bin/brew shellenv)"

# user binaries
typeset -U path
path=("$HOME/.local/bin" $path)
```

## Fichier .zshrc

Le fichier `.zshrc` n'existe pas par défaut. Zsh est chargé sans aucune
personnalisation. Il va donc falloir le construire de 0. Comme base de départ,
je vous partage le mien :

```bash {filename="~/.zshrc"}
# ─── .zshrc ──────────────────────────────────────────────────────────────

# shellcheck disable=all

# shells non interactifs
[[ -o interactive ]] || return

# options
setopt HIST_IGNORE_DUPS   # Ignore les doublons dans l'historique
setopt HIST_FIND_NO_DUPS  # Ignore les doublons lors de la recherche
setopt HIST_IGNORE_SPACE  # Ignore les commandes précédées d'un espace
setopt HIST_REDUCE_BLANKS # Supprime les espaces superflus
setopt SHARE_HISTORY      # Partage l'historique entre les sessions

# historique
HISTSIZE=10000
SAVEHIST=10000
HISTFILE="$HOME/.local/share/zsh/history"

# dossier zsh
[[ -d ${HISTFILE:h} ]] || mkdir -p "${HISTFILE:h}"

# prompt
sky='#89dceb' red='#f38ba8' blue='#89b4fa' maroon='#eba0ac'
sapphire='#74c7ec' grey='#7f849c' mauve='#cba6f7'
if [[ "$OSTYPE" == darwin* ]]; then
  PROMPT="%B%(?.%F{$sky}.%F{$red})❱ %F{$blue}%~ $ %f%b"
else
  if [[ "$EUID" -eq 0 ]]; then 
    PROMPT="%F{$maroon}%n%F{$grey}@%F{$mauve}%m %F{$grey}%~ %F{$maroon}%(!.#.$) %f"
  else
    PROMPT="%F{$sapphire}%n%F{$grey}@%F{$mauve}%m %F{$grey}%~ %F{$sapphire}%(!.#.$) %f"
  fi
fi
unset maroon sky red blue sapphire grey mauve

# titre du terminal
[[ -n $SSH_CONNECTION ]] && _title_host='%n@%m: '
preexec() { print -n "\e]0;${(%)_title_host}${1%% *}\a" }
precmd()  { print -Pn "\e]0;${_title_host}%~\a" }

# autosuggestions
f=${HOMEBREW_PREFIX:-/usr}/share/zsh-autosuggestions/zsh-autosuggestions.zsh
[[ -f $f ]] && source $f; unset f

# completion
autoload -Uz compinit && compinit -d "$HOME/.local/share/zsh/zcompdump"
zstyle ':completion:*' use-cache on
zstyle ':completion:*' cache-path "$HOME/.local/share/zsh/zcompcache"
zstyle ':completion:*' matcher-list 'm:{a-zA-Z}={A-Za-z}'
zstyle ':completion:*' menu select

# ls colors
export CLICOLOR=1
export LSCOLORS=ExfxbxdxCxegedabagacad
unset LS_COLORS
command -v dircolors &>/dev/null && eval "$(dircolors -b)"

# completion colors
export LS_COLORS="${LS_COLORS:+$LS_COLORS:}di=1;38;2;137;180;250:ln=38;2;203;166;247:ex=1;38;2;166;227;161"
zstyle ':completion:*' list-colors "${(s.:.)LS_COLORS}" 'ma=1;38;2;205;214;244;48;2;69;71;90'

# couleurs fzf
export FZF_DEFAULT_OPTS=" \
  --color=bg+:#313244,bg:#1E1E2E,spinner:#F5E0DC,hl:#F38BA8 \
  --color=fg:#CDD6F4,header:#F38BA8,info:#CBA6F7,pointer:#F5E0DC \
  --color=marker:#B4BEFE,fg+:#CDD6F4,prompt:#CBA6F7,hl+:#F38BA8 \
  --color=selected-bg:#45475A \
  --color=border:#6C7086,label:#CDD6F4"

# envman
[[ -s "$HOME/.config/envman/load.sh" ]] && source "$HOME/.config/envman/load.sh"
typeset -U path

# cache des scripts d'initialisation de fzf et zoxide
_cache_init() {
  local bin=${commands[$1]} out="$HOME/.local/share/zsh/init-$1.zsh"
  [[ -n $bin ]] || return
  [[ $out -nt $bin ]] || "$@" >| "$out" 2>/dev/null
  source "$out"
}

# aliases
[[ -f $HOME/.zsh_aliases ]] && source "$HOME/.zsh_aliases"

# ─── raccourcis clavier ──────────────────────────────────────────────────

# conserve l'espace après une complétion
ZLE_SPACE_SUFFIX_CHARS=$'&|'

# mode emacs
bindkey -e

# déplacement
bindkey "\e[H"    beginning-of-line                 # Home
bindkey "\e[F"    end-of-line                       # End
bindkey '^[[1;5D' backward-word                     # Ctrl+Left
bindkey '^[[1;5C' forward-word                      # Ctrl+Right

# suppression
bindkey "\e[3~"   delete-char                       # Del
bindkey '^H'      backward-kill-word                # Ctrl+Backspace
bindkey '^[[3;5~' kill-word                         # Ctrl+Del

# historique
bindkey "\e[5~"   history-beginning-search-backward # PgUp
bindkey "\e[6~"   history-beginning-search-forward  # PgDn

# completion
bindkey '^[[Z'    reverse-menu-complete             # Shift+Tab
```

Pour profiter pleinement des fonctionnalités de ce fichier, je vous suggère
d'installer via [homebrew](/docs/applications/terminal/homebrew) les éléments
suivants :

```bash
brew install zsh-autosuggestions
```

## Fichier .zsh_aliases

Afin de garder une cohérence avec le système Linux, nous allons créer un fichier
`.zsh_aliases`. Ce fichier contiendra nos personnalisations, notamment les
aliases, qui permettent de se créer des "raccourcis" de commande, ou des
fonctions. Le fichier est lu comme un script, il est donc possible d'y placer
des conditions, ou des boucles.

Mon fichier `.zsh_aliases` se divise en plusieurs parties :

- La définition de certaines variables d'environnement (langue, éditeur par
  défaut)
- La liste des aliases de base que j'utilise
- Des aliases supplémentaires pour des applications spécifiques (dont brew),
  chargés uniquement si les applications sont installées
- Quelques fonctions, dans le cas où un simple alias est trop limitant
- Une transformation automatique des scripts présents dans
  `~/.local/scripts` en aliases

Le contenu du fichier :

```bash {filename="~/.zsh_aliases"}
# ─── .zsh_aliases ────────────────────────────────────────────────────────

# shellcheck disable=all

# variables
export LANG=fr_FR.UTF-8
export LC_ALL=fr_FR.UTF-8
export EDITOR=vim
export VISUAL=vim
export LESSHISTFILE=-

# ls color
[[ $OSTYPE == linux* ]] && alias ls='ls --color=auto'

# aliases
alias l='ls -lh'                                         # Liste détaillée
alias la='ls -lhA'                                       # Liste avec les fichiers cachés
alias lr='ls -lLhR'                                      # Liste en récursif
alias lra='ls -lhRA'                                     # Liste en récursif avec les fichiers cachés
alias lrt='ls -lLhrt'                                    # Liste par date
alias lrta='ls -lLhrtA'                                  # Liste par date avec les fichiers cachés
alias dus='du -sh * | sort -hr'                          # Tri par taille
alias grep='grep -i --color=auto'                        # Grep sans sensibilité à la casse
alias zgrep='zgrep -i --color=auto'                      # Grep dans les fichiers compressés
alias psp='ps -eaf | grep -v grep | grep'                # Chercher un process (psp <nom>)
alias pst='ps -o pid,etime,cmd -C'                       # Durée d'exécution d'un process (pst <nom>)
alias genkey='ssh-keygen -t ed25519 -a 100'              # Générer une clé ed25519
alias pubip='curl -s -4 https://ipecho.net/plain ; echo' # IP publique
alias df='df -PlH'                                       # df sans montages inutiles
alias vi='vim -O'                                        # vim avec ouverture multiple
alias halt='sudo shutdown -h now'                        # Arrêt système
alias reboot='sudo reboot'                               # Redémarrage

# sudo
[[ "$EUID" -ne 0 ]] && alias root='sudo -s'

# ─── applications facultatives ───────────────────────────────────────────

# btop : top amélioré
command -v btop &>/dev/null && alias top='btop'

# chflags : masquer des dossiers sous macOS
if command -v chflags &>/dev/null; then
  alias hide='chflags hidden'
  alias unhide='chflags nohidden'
fi

# colordiff : diff avec couleur
command -v colordiff &>/dev/null && alias diff='colordiff'

# duf : affiche les filesystems
command -v duf &>/dev/null && alias df='duf -hide special -hide-mp /boot'

# dust : du amélioré
command -v dust &>/dev/null && alias dus='dust -rb'

# eopkg : gestionnaire de paquets Solus
if command -v eopkg &>/dev/null; then
  alias eo='sudo eopkg'
  alias upgrade='sudo eopkg up && sudo eopkg rmo'
fi

# fd : find amélioré
if command -v fd &>/dev/null; then
  alias fd='fd -HI'
  export FZF_DEFAULT_COMMAND='fd -HI -E .git'
fi

# fzf : recherche avancée
if command -v fzf &>/dev/null; then
  _cache_init fzf --zsh
fi

# homebrew : gestionnaire de paquets
if command -v brew &>/dev/null; then
  export HOMEBREW_NO_ENV_HINTS=1
  export HOMEBREW_NO_ANALYTICS=1
  export HOMEBREW_NO_ASK=1
  alias upgrade='brew update && brew upgrade && brew cleanup'
fi

# ip : remplaçant d'ifconfig
command -v ip &>/dev/null && alias ifc='ip -br -c addr | grep -v lo'

# rg : plus performant que grep
command -v rg &>/dev/null && alias rg='rg -i'

# ssp : chercher un port (ssp <port>)
command -v ss &>/dev/null && alias ssp='ss -tunlH | grep'

# zed : éditeur de code
command -v zedit &>/dev/null && alias zed='zedit'

# zoxide : cd amélioré
command -v zoxide &>/dev/null && _cache_init zoxide init zsh

# ─── fonctions ───────────────────────────────────────────────────────────

# convweb : convertir des fichiers png en webp
if command -v cwebp &>/dev/null; then
  convweb() { for file in "$@"; do cwebp -q 100 "$file" -o "${file%.*}.webp" && rm -- "$file"; done; }
fi

# cpsave : copier un fichier ou dossier avec un suffixe .old
cpsave() { cp -Rp "$1" "${1%/}.old"; }

jback() {
  if [[ -z "$1" ]] || [[ -z "$2" ]]; then
    echo "No folder specified"
    return 1
  fi
  rsync -ah --no-perms --stats --info=progress2 --exclude "._*" --exclude ".DS_Store" $1/ $2/
}

# rmds : supprimer récursivement les fichiers .DS_Store et ._
rmds() { find . \( -name '.DS_Store' -o -name '._*' \) -type f -delete; }

# tarc/tarx : créer/extraire des archives tar.gz
tarc() { for file in "$@"; do tar czvf "${file%/}.tar.gz" "$file"; done; }
tarx() { for file in "$@"; do tar xzvf "$file"; done; }

# zipd : créer une archive zip par fichier
zipd() { for file in "$@"; do /usr/bin/zip -r "${file%/}.zip" "$file"; done; }

# ─── scripts ─────────────────────────────────────────────────────────────

# Transforme les scripts en alias
scripts=~/.local/scripts
if [[ -d $scripts ]]; then
  for i in "$scripts"/*; do
    scr=${i##*/}
    [[ -f "$scripts/$scr/$scr.sh" ]] && alias $scr="$scripts/$scr/$scr.sh"
  done
  unset scr i scripts
fi
```

> [!NOTE]
> Le dernier bloc, `scripts`, parcourt le dossier `~/.local/scripts` et
> crée automatiquement un alias pour chacun d'eux, du moment qu'il respecte la
> convention `<nom>/<nom>.sh`

Les aliases de base :

| Commande | Description                                                       |
| -------- | ----------------------------------------------------------------- |
| l        | Liste les fichiers et les répertoires                             |
| la       | Même chose que l, dont les cachés                                 |
| lr       | Liste les fichiers et les répertoires en récursif                 |
| lra      | Même chose que lr, dont les cachés                                |
| lrt      | Liste les fichiers et les répertoires dans l'ordre chronologique  |
| lrta     | Même chose que lrt, dont les cachés                               |
| dus      | Liste les fichiers et dossiers triés par taille                   |
| grep     | Ajoute la gestion de la couleur à grep                            |
| zgrep    | Même chose pour zgrep (grep dans les fichiers compressés)         |
| psp      | Suivi d'une chaîne, permet de rechercher rapidement un process    |
| pst      | Affiche le PID et la durée d'exécution d'un process (`pst <nom>`) |
| genkey   | Génère une clé au format ed25519 (plus sécurisé que rsa)          |
| pubip    | Affiche rapidement l'IP publique de la machine                    |
| df       | Commande df, mais sans les volumes temporaires                    |
| vi       | vim : vi amélioré avec ouverture multiple                         |
| halt     | Arrête la machine (`sudo shutdown -h now`)                        |
| reboot   | Ajoute sudo devant la commande reboot                             |
| root     | Ouvre un shell root (`sudo -s`), absent si on est déjà root       |

Les aliases actifs uniquement dans le cas où les applications sont installées :

| Commande | Description                                                             |
| -------- | ----------------------------------------------------------------------- |
| top      | Remplace la commande par btop                                           |
| hide     | Masque un fichier ou dossier dans le Finder (macOS)                     |
| unhide   | Rend de nouveau visible un fichier ou dossier dans le Finder (macOS)    |
| diff     | Remplace la commande par colordiff                                      |
| df       | Remplace la commande par duf (sans `/boot`), plus agréable visuellement |
| dus      | Utilise dust avec un affichage inversé et sans barres (`-rb`)           |
| eo       | Ajoute sudo devant eopkg, et la commande `upgrade` (Solus)              |
| fd       | Outil équivalent à find, affichant aussi les fichiers cachés et ignorés |
| fzf      | Outil de recherche avancé (s'appuie sur fd si présent)                  |
| upgrade  | Met à jour les paquets Homebrew puis nettoie le cache                   |
| ifc      | Affiche les adresses IP via le programme ip (Linux)                     |
| rg       | Un grep récursif, bien plus lisible que le grep de base                 |
| ssp      | Suivi d'une chaîne, permet de rechercher rapidement un port d'écoute    |
| zed      | Ouvre Zed via la commande zedit (Linux)                                 |
| z        | Utilise zoxide, un cd avancé                                            |

Et enfin, les fonctions :

| Commande | Description                                                                     |
| -------- | ------------------------------------------------------------------------------- |
| convweb  | Transforme une image passée en paramètre au format webp                         |
| cpsave   | Créer une copie en .old d'un fichier ou d'un dossier spécifié                   |
| jback    | Synchronise un dossier vers un autre via rsync (`jback <source> <destination>`) |
| rmds     | Suppression récursive des fichiers `.DS_Store` et `._`                          |
| tarc     | Créer un tar.gz d'un ou plusieurs fichiers ou dossiers                          |
| tarx     | Extraire un ou plusieurs tar.gz passés en paramètre                             |
| zipd     | Facilite l'utilisation de la commande zip (`zip <fichier>`)                     |
