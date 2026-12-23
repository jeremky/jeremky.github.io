---
title: "vim"
slug: vim
weight: 80
toc: true
tags:
  - apps
draft: false
aliases:
  - /docs/linux/applications/vim/
lastmod: 2026-12-23
---

*[Vim](https://fr.wikipedia.org/wiki/Vim) est un éditeur de texte extrêmement personnalisable, que ce soit par l'ajout d'extensions, ou par la modification de son fichier de configuration, écrits dans son propre langage d'extension, le Vim script.*

*Bien qu'il ait de nombreuses fonctionnalités, il conserve un temps de démarrage court (même agrémenté d'extensions) et reste ainsi adapté pour des modifications simples et ponctuelles (de fichiers de configuration par exemple).*

*Vim se différencie de la plupart des autres éditeurs par son fonctionnement modal, hérité de vi. En effet, il possède trois modes de base : le mode normal ou mode commande (dans lequel vous êtes lorsque Vim démarre), le mode insertion, et le mode ligne de commande.*

## Installation de la version Improved

Selon les distributions, la version Improved n'est pas forcément installée. Sur une distribution basée sur Debian :

```sh
sudo apt install vim
```

Une fois Vim installé, la commande vi devient un alias qui pointe vers ce dernier.

## Les commandes de base

Voici un tableau contenant les commandes principales de Vi :

| Commande | Description                                                                       |
| -------- | --------------------------------------------------------------------------------- |
| Esc      | Quitter le mode édition et repasser en mode commande                              |
| i        | Entrer en mode insertion                                                          |
| a        | Entrer en mode insertion après le curseur                                         |
| A        | Entrer en mode insertion à la fin de la ligne                                     |
| D        | Effacer le reste de la ligne à partir du curseur                                  |
| C        | Effacer le reste de la ligne et entrer en mode édition                            |
| cw       | Effacer le mot et entrer en mode édition                                          |
| u        | Annuler la dernière action                                                        |
| :w       | Enregistrer le fichier                                                            |
| :wq      | Enregistrer le fichier et quitter                                                 |
| :q!      | Quitter sans enregistrer les modifications                                        |
| dd       | Supprimer/couper la ligne courante                                                |
| yy       | Copier la ligne courante                                                          |
| p        | Coller sous la ligne courante                                                     |
| P        | Coller avant la ligne courante                                                    |
| w        | Aller au mot suivant                                                              |
| b        | Aller au mot précédent                                                            |
| $        | Aller à la fin de la ligne                                                        |
| 0        | Aller au début de la ligne                                                        |
| gg       | Aller au début du fichier                                                         |
| G        | Aller à la fin du fichier                                                         |
| /        | Suivi d'une saisie d'une chaîne à rechercher                                      |
| n        | Rechercher l'occurrence suivante                                                  |
| N        | Rechercher l'occurrence précédente                                                |
| \*       | Rechercher les occurrences d'une chaîne à la position du curseur. \* pour suivant |

La liste est loin d'être exhaustive, mais vous avez déjà une bonne base pour éditer efficacement.

## Fichier .vimrc

Je vous partage un exemple de configuration pour vim. Ce fichier est à créer sous `~/.config/vim/vimrc` (norme XDG, prise en charge depuis Vim 9.1), ou sous `~/.vim/vimrc` pour les versions plus anciennes.

Cette configuration n'utilise **aucun plugin externe** : tout repose sur les fonctionnalités natives de Vim (complétion, commentaires, fermeture automatique des paires, barre de statut...).

Le thème Catppuccin est fourni directement avec les versions récentes de Vim. Si votre version ne l'intègre pas, il est **téléchargé automatiquement** au lancement depuis le [dépôt officiel de Vim](https://github.com/vim/vim/tree/master/runtime/colors), puis placé dans le sous-dossier `colors` du premier dossier du `runtimepath` (`~/.config/vim/colors` ou `~/.vim/colors` selon votre version). Ce téléchargement n'a lieu qu'une fois, tant que le fichier est absent.

> [!IMPORTANT]
> Le téléchargement automatique du thème nécessite la présence de `curl` sur votre machine. Sans `curl` (ou sans connexion), la configuration fonctionne quand même : Vim conserve simplement ses couleurs et sa barre de statut par défaut. C'est également le cas sur un terminal qui ne gère pas au moins 256 couleurs, comme la console Linux (TTY)

```vim {filename="~/.config/vim/vimrc"}
" ─── vimrc ───────────────────────────────────────────────────────────────

" Lancé en tant que 'vi', le vimrc système force 'compatible'
set nocompatible

" Indentation & tabulations
silent! set autoindent          " Conserve l'indentation sur une nouvelle ligne
silent! set tabstop=2           " Largeur d'une tabulation
silent! set shiftwidth=2        " Largeur des retraits
silent! set softtabstop=2       " Nombre de colonnes pour une tabulation
silent! set expandtab           " Remplace les tab par des espaces

" Recherche
silent! set hlsearch            " Affiche en surbrillance les recherches
silent! set incsearch           " Recherche incrémentielle
silent! set ignorecase          " Ignore la casse...
silent! set smartcase           " ...sauf si une majuscule est saisie

" Interface
silent! set ruler               " Affiche la position du curseur
silent! set showcmd             " Affiche la commande en cours
silent! set showmatch           " Affiche les parenthèses correspondantes
silent! set wildmenu            " Menu de complétion pour la ligne de commande
silent! set laststatus=2        " Affiche la barre de statut

" Buffers & navigation
silent! set hidden              " Cache les tampons modifiés lorsqu'ils sont abandonnés
silent! set scrolloff=8         " Lignes de contexte visibles autour du curseur
silent! set splitbelow          " Nouveau split horizontal en dessous
silent! set splitright          " Nouveau split vertical à droite

" Divers
silent! set nomodeline          " Désactive les modelines
silent! set spelllang=en,fr     " Langues de la correction orthographique
silent! set ttimeoutlen=50      " Supprime le délai perceptible sur Échap
silent! set ttimeout            " Délai d'attente sur les codes de touches
silent! set nobackup            " Désactive les sauvegardes automatiques
silent! set noswapfile          " Désactive les fichiers d'échange

" ─── Vim complet uniquement (ignoré par vim.tiny) ────────────────────────
if 1

  " Syntaxe & types de fichiers
  if !exists("g:syntax_on") | syntax enable | endif
  filetype plugin indent on

  " Affichage
  silent! set linebreak         " Revient à la ligne sans couper les mots
  silent! set breakindent       " Les lignes coupées conservent leur indentation
  silent! set wildoptions=pum   " Menu de complétion en popup vertical
  silent! set background=dark   " Optimise l'affichage pour un terminal sombre

  " Complétion
  silent! set completeopt=menuone,noselect,popup  " Pas d'insertion auto, aperçu en popup
  silent! set complete=.,w,b,u,t,o,kspell         " buffers, fenêtres, tags, omnifunc, orthographe

  " Caractères invisibles (affichés avec F3)
  let &listchars = "eol:$,space:\u00B7,tab:\u25B8\ ,trail:\u00B7"

  " Forme du curseur selon le mode (insertion, normal, remplacement)
  let &t_SI = "\e[6 q"
  let &t_EI = "\e[2 q"
  let &t_SR = "\e[4 q"

  " Curseur bloc au démarrage, réinitialisé en quittant
  if stridx(&t_ti, "\e[2 q") < 0 | let &t_ti .= "\e[2 q" | endif
  if stridx(&t_te, "\e[0 q") < 0 | let &t_te .= "\e[0 q" | endif

  " Désactivation automatique de la surbrillance des recherches
  try | packadd! nohlsearch | catch | endtry

  " Plugin de commentaire natif (Vim 9.1+)
  try | packadd! comment | catch | endtry

  " Surligne brièvement le texte copié
  try | packadd! hlyank | catch | endtry

  " ─── fonctions ─────────────────────────────────────────────────────────

  " Bascule les numéros de ligne, la souris et l'auto-complétion
  function! ModeIDE()
    let l:on = empty(&mouse)
    let &mouse = l:on ? 'a' : ''
    silent! let &autocomplete = l:on
    let &g:number = l:on
    for l:w in getwininfo()
      call setwinvar(l:w.winid, '&number', l:on)
    endfor
    echo 'Mode IDE ' . (l:on ? 'activé' : 'désactivé')
  endfunction

  " Réindentation du fichier sans déplacement du curseur
  function! ReindentFile()
    let l:view = winsaveview()
    keepjumps normal! gg=G
    if !empty(&equalprg) && v:shell_error
      let l:err = getline(1)
      silent undo
      echohl ErrorMsg | echomsg l:err | echohl None
    endif
    call winrestview(l:view)
  endfunction

  " ─── mapping ───────────────────────────────────────────────────────────

  " Mode IDE
  nnoremap <F2> <Cmd>call ModeIDE()<CR>

  " Affichage des caractères invisibles
  nnoremap <F3> <Cmd>set list!<CR>

  " Commentaire
  nmap <F4> gcc
  xmap <F4> gc

  " Indentation automatique
  nnoremap <F5> <Cmd>call ReindentFile()<CR>

  " Correcteur orthographique
  nnoremap <F6> <Cmd>set spell!<CR>

  " Passer d'un panneau à l'autre
  nnoremap <S-Tab> <C-w>w

  " Parcourir les propositions quand le menu de complétion est ouvert
  inoremap <expr> <Tab>   pumvisible() ? "\<C-n>" : "\<Tab>"
  inoremap <expr> <S-Tab> pumvisible() ? "\<C-p>" : "\<S-Tab>"

  " ─── fermeture automatique des paires ──────────────────────────────────

  " Le caractère ouvrant ajoute sa paire, le caractère fermant passe par-dessus celui déjà présent
  for [s:open, s:close] in [['{', '}'], ['[', ']'], ['(', ')']]
    exe printf('inoremap %s %s%s<C-g>U<Left>', s:open, s:open, s:close)
    exe printf('inoremap <expr> %s getline(".")[col(".") - 1] ==# "%s" ? "\<C-g>U\<Right>" : "%s"', s:close, s:close, s:close)
  endfor

  " Retour arrière dans une paire vide supprime les deux caractères
  inoremap <expr> <BS> index(['()', '[]', '{}'], strpart(getline('.'), col('.') - 2, 2)) >= 0
        \ ? "\<BS>\<Del>" : "\<BS>"

  " Entrée entre {} ou [] ouvre un bloc indenté
  inoremap <expr> <CR> !pumvisible() && index(['{}', '[]'], strpart(getline('.'), col('.') - 2, 2)) >= 0
        \ ? "\<CR>\<C-o>O" : "\<CR>"

  " ─── autocmds ──────────────────────────────────────────────────────────

  augroup vimrc
    autocmd!

    " Force la désactivation de la souris
    autocmd VimEnter * set mouse=

    " Mémoriser la dernière position du curseur
    autocmd BufReadPost *
          \ if &ft !~# 'commit' && (line("'\"") > 1) && (line("'\"") <= line("$"))
          \ |   exe "silent! normal! g'\"zO"
          \ | endif

    " Pas de prolongation des commentaires (r, o) ni de retour à la ligne auto (c)
    autocmd FileType * setlocal formatoptions-=c formatoptions-=r formatoptions-=o

    " Coloration syntaxique des fichiers .lpl
    autocmd BufRead,BufNewFile *.lpl setfiletype json

    " Utilise shfmt pour la commande = sur les scripts shell
    if executable('shfmt')
      autocmd FileType sh setlocal equalprg=shfmt\ -i\ 2\ -ci\ -
    endif

  augroup END

  " ─── thème ─────────────────────────────────────────────────────────────

  " Télécharge catppuccin dans le runtimepath si Vim ne le fournit pas
  if empty(globpath(&runtimepath, 'colors/catppuccin.vim')) && executable('curl')
    let s:theme = expand(split(&runtimepath, ',')[0]) . '/colors/catppuccin.vim'
    silent call system('curl -fsSL --connect-timeout 3 --max-time 10 --create-dirs -o '
          \ . shellescape(s:theme)
          \ . ' https://raw.githubusercontent.com/vim/vim/master/runtime/colors/catppuccin.vim')
    if v:shell_error | silent! call delete(s:theme) | endif
  endif

  " Applique catppuccin sur les terminaux 256 couleurs
  if &t_Co >= 256 && !empty(globpath(&runtimepath, 'colors/catppuccin.vim'))
    set cursorline
    set termguicolors
    colorscheme catppuccin
  endif

  " ─── barre de statut ───────────────────────────────────────────────────

  " lettre de mode() -> [libellé, couleur]
  let s:modes = {
        \ 'n': ['NOR', 'blue'], 'i': ['INS', 'teal'],
        \ 'v': ['VIS', 'mauve'], 'V': ['V-L', 'mauve'],
        \ "\<C-v>": ['V-B', 'mauve'],
        \ 's': ['SEL', 'mauve'], 'S': ['S-L', 'mauve'],
        \ "\<C-s>": ['S-B', 'mauve'],
        \ 'R': ['REP', 'red'], 'c': ['CMD', 'peach'],
        \ 't': ['TER', 'green'],
        \ }

  " Couleurs Catppuccin Mocha (uniquement celles utilisées)
  let s:c = {
        \ 'blue': '#89b4fa', 'green': '#a6e3a1', 'teal': '#94e2d5', 'mauve': '#cba6f7',
        \ 'red': '#f38ba8', 'peach': '#fab387', 'subtext0': '#a6adc8',
        \ 'overlay0': '#6c7086', 'surface2': '#585b70', 'mantle': '#181825',
        \ }

  " Groupes de la barre : nom -> couleur du texte (tous sur le fond mantle)
  let s:groups = {
        \ 'StlFile': 'subtext0', 'StlFlag': 'peach', 'StlRO': 'red',
        \ 'StlInfo': 'overlay0', 'StlInactive': 'surface2',
        \ }

  " Construction de la barre : mode, fichier, modifié | type de fichier, position
  function! StatusLine() abort
    if g:statusline_winid != win_getid()
      return '%#StlInactive# %t%( %m%r%)%=%l:%v '
    endif
    let [l:label, l:color] = get(s:modes, mode(), ['', 'blue'])
    return '%#StlMode_' . l:color . '# ' . l:label . ' '
          \ . '%#StlFile# %t%( %#StlFlag#%m%#StlRO#%r%)'
          \ . '%#StlInfo#%='
          \ . '%{&ff} | %{&fenc!=#""?&fenc:&enc}%( | %{&ft}%) '
          \ . '%#StlFile#%l:%v '
  endfunction

  " Barre de statut minimaliste sur un fond unique
  function! s:StatusSetup() abort
    if get(g:, 'colors_name', '') !~# '^catppuccin'
      set statusline& showmode
      return
    endif
    set statusline=%!StatusLine() noshowmode
    for [l:group, l:fg] in items(s:groups)
      exe printf('hi %s guifg=%s guibg=%s gui=NONE cterm=NONE', l:group, s:c[l:fg], s:c.mantle)
    endfor
    for l:color in uniq(sort(map(values(s:modes), 'v:val[1]')))
      exe printf('hi StlMode_%s guifg=%s guibg=%s gui=bold cterm=bold', l:color, s:c.mantle, s:c[l:color])
    endfor
  endfunction

  call s:StatusSetup()

  " Configure la barre de statut au démarrage et à chaque changement de thème
  augroup statusline
    autocmd!
    autocmd ColorScheme * call s:StatusSetup()
    if exists('##ModeChanged')
      autocmd ModeChanged * redrawstatus
    endif
  augroup END

endif
```

### Modifications

#### Compatibilité vim.tiny

La première partie du fichier ne contient que des options de base, préfixées par `silent!` pour ne pas générer d'erreur si une option n'est pas supportée. Tout le reste est placé dans un bloc `if 1` : les versions minimales de Vim (comme `vim.tiny` sous Debian), compilées sans le support des expressions, ignorent ce bloc. Le même fichier peut ainsi être utilisé par les deux versions.

#### Fonctionnalités natives

- **Complétion** : le menu de complétion pioche dans les buffers ouverts, les tags, la complétion propre au langage (omnifunc) et, quand la correction orthographique est active, le dictionnaire. Il s'ouvre avec `Ctrl + n`, ou automatiquement pendant la saisie une fois le mode IDE activé (`F2`, Vim 9.1+). `Tab` / `Shift + Tab` permettent de parcourir les propositions
- **Paires** : les parenthèses, crochets et accolades sont fermés automatiquement. Saisir le caractère fermant passe par-dessus celui déjà présent, `Retour arrière` dans une paire vide supprime les deux caractères, et `Entrée` entre `{}` ou `[]` ouvre un bloc indenté
- **Commentaires** : plugin `comment` livré avec Vim 9.1+
- **Recherche** : plugin `nohlsearch` livré avec Vim 9.1+, qui désactive automatiquement la surbrillance des recherches
- **Copie** : plugin `hlyank` livré avec Vim 9.1+, qui surligne brièvement le texte copié
- **Formatage** : si `shfmt` est installé, il est utilisé par la commande `=` (et donc par `F5`) pour formater les scripts shell. En cas d'erreur de syntaxe, `F5` annule la modification et affiche le message d'erreur de `shfmt` au lieu de remplacer le contenu du fichier

> [!NOTE]
> Les plugins `comment`, `nohlsearch` et `hlyank` sont chargés via un `try`, ils sont donc simplement ignorés sur une version de Vim antérieure à la 9.1 (`F4` sera alors inopérant)

#### Thème et barre de statut

Lorsque le thème Catppuccin est disponible (fourni par Vim ou téléchargé) et que le terminal gère au moins 256 couleurs, il est appliqué et une barre de statut minimaliste est construite, sans plugin, aux couleurs de Catppuccin Mocha :

- à gauche, le mode courant sur 3 lettres (`NOR`, `INS`, `VIS`, `CMD`...) avec une couleur par mode, suivi du nom du fichier et de ses indicateurs (`[+]` si modifié, `[RO]` si en lecture seule)
- à droite, le format de fin de ligne, l'encodage, le type de fichier, et la position du curseur
- les fenêtres inactives n'affichent que le nom du fichier, ses indicateurs et la position, en couleur atténuée

#### Mapping

- F2 : bascule en mode **IDE** : prise en charge de la souris, affichage des numéros de ligne et complétion automatique pendant la saisie
- F3 : affiche les caractères invisibles (espaces et fins de ligne)
- F4 : commente/décommente la ligne ou la sélection (s'adapte au type de fichier)
- F5 : effectue une indentation automatique sur l'intégralité du fichier
- F6 : active/désactive la correction orthographique (anglais/français)
- Shift + Tab : passe d'un panneau (split) à l'autre

![vim](vim.webp)
