---
title: "vim"
slug: vim
weight: 80
toc: true
tags:
  - linux
draft: false
lastmod: 2026-12-14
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

Je vous partage un exemple de configuration pour vim. Ce fichier est à créer sous `~/.config/vim/vimrc` (norme XDG), ou sous `~/.vim/vimrc` si vous préférez l'emplacement historique : le dossier qui contient le fichier est détecté automatiquement, et sert ensuite de dossier de configuration (historique, fichiers d'échange, dictionnaires, thème). Sur les anciennes versions de Vim qui ne prennent pas en charge `~/.config/vim`, ce dossier est ajouté au `runtimepath`.

Cette configuration n'utilise **aucun plugin externe** : tout repose sur les fonctionnalités natives de Vim (complétion, commentaires, fermeture automatique des paires, barre de statut...).

Le thème Catppuccin est fourni directement avec les versions récentes de Vim. Si votre version ne l'intègre pas, il est **téléchargé automatiquement** au lancement depuis le [dépôt officiel de Vim](https://github.com/vim/vim/tree/master/runtime/colors), puis placé dans le sous-dossier `colors` du dossier de configuration (`~/.config/vim/colors/catppuccin.vim` par exemple). Ce téléchargement n'a lieu qu'une fois, tant que le fichier est absent.

> [!IMPORTANT]
> Le téléchargement automatique du thème nécessite la présence de `curl` sur votre machine. Sans `curl` (ou sans connexion), la configuration fonctionne quand même : Vim conserve simplement ses couleurs et sa barre de statut par défaut. C'est également le cas sur la console Linux (TTY), qui ne gère pas les true colors

```vim {filename="~/.config/vim/vimrc"}
" ─── vimrc ───────────────────────────────────────────────────────────────

" Lancé en tant que 'vi', le vimrc système force 'compatible'
if &compatible | set nocompatible | endif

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

" Buffers & navigation
silent! set hidden              " Cache les tampons modifiés lorsqu'ils sont abandonnés
silent! set scrolloff=8         " Lignes de contexte visibles autour du curseur
silent! set splitbelow          " Nouveau split horizontal en dessous
silent! set splitright          " Nouveau split vertical à droite

" Divers
silent! set ttimeout            " Délai d'attente sur les codes de touches
silent! set ttimeoutlen=50      " Supprime le délai perceptible sur Échap
silent! set mouse=              " Désactive la souris par défaut
silent! set nobackup            " Désactive les sauvegardes automatiques
silent! set noswapfile          " Pas de fichiers d'échange pour vim.tiny

" ─── Vim complet uniquement (ignoré par vim.tiny) ────────────────────────
if 1

  " Dossier de config : celui qui contient ce vimrc (~/.vim ou ~/.config/vim)
  let s:vimrc = resolve(expand('<sfile>:p'))
  let s:vimdir = fnamemodify(s:vimrc, ':t') ==# 'vimrc'
        \ ? fnamemodify(s:vimrc, ':h') : expand('~/.vim')
  " Les anciennes versions de Vim n'ajoutent pas ~/.config/vim au 'runtimepath'
  if index(map(split(&runtimepath, ','), 'resolve(fnamemodify(expand(v:val), ":p:h"))'), s:vimdir) < 0
    let &runtimepath = s:vimdir . ',' . &runtimepath . ',' . s:vimdir . '/after'
  endif
  " Historique, marques, dictionnaires et fichiers d'échange dans le dossier de config
  silent! call mkdir(s:vimdir . '/spell', 'p')  " Sinon certains Vim se rabattent sur ~/.vim/spell
  silent! call mkdir(s:vimdir . '/swap', 'p', 0700)  " Vim ne crée jamais 'directory'
  silent! let &viminfofile = s:vimdir . '/.viminfo'
  let &directory = s:vimdir . '/swap//'
  set swapfile                  " Récupération après crash (session SSH perdue)

  " Syntaxe & types de fichiers
  if !exists("g:syntax_on") | syntax enable | endif
  filetype plugin indent on

  " Affichage
  silent! set linebreak         " Revient à la ligne sans couper les mots
  silent! set breakindent       " Les lignes coupées conservent leur indentation
  silent! set background=dark   " Optimise l'affichage pour un terminal sombre
  silent! set wildmenu          " Menu de complétion pour la ligne de commande
  silent! set wildoptions=pum   " Menu de complétion en popup vertical (Vim 8.2.4325+)
  silent! set spelllang=en,fr   " Langues de la correction orthographique

  " Complétion
  silent! set autocomplete                        " Menu de complétion pendant la saisie (Vim 9.1+)
  silent! set completeopt=menuone,noselect,popup  " Pas d'insertion auto, aperçu en popup
  silent! set complete=.,w,b,u,t                  " Sources : buffers, fenêtres, tags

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

  " ─── fonctions ─────────────────────────────────────────────────────────

  " Bascule les numéros de ligne et la souris dans toutes les fenêtres
  function! ModeIDE()
    let l:on = empty(&mouse)
    let &mouse = l:on ? 'a' : ''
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
    call winrestview(l:view)
  endfunction

  " ─── mapping ───────────────────────────────────────────────────────────

  " Correcteur orthographique
  nnoremap <F1> <Cmd>set spell!<CR>

  " Mode IDE
  nnoremap <F2> <Cmd>call ModeIDE()<CR>

  " Affichage des caractères invisibles
  nnoremap <F3> <Cmd>set list!<CR>

  " Commentaire
  nmap <F4> gcc
  xmap <F4> gc

  " Indentation automatique
  nnoremap <F5> <Cmd>call ReindentFile()<CR>

  " Passer d'un panneau à l'autre
  nnoremap <S-Tab> <C-w>w

  " Parcourir les propositions quand le menu de complétion est ouvert
  inoremap <expr> <Tab>   pumvisible() ? "\<C-n>" : "\<Tab>"
  inoremap <expr> <S-Tab> pumvisible() ? "\<C-p>" : "\<S-Tab>"

  " Fermeture automatique des accolades, crochets et parenthèses
  inoremap { {}<C-g>U<Left>
  inoremap [ []<C-g>U<Left>
  inoremap ( ()<C-g>U<Left>

  " Saisir le caractère fermant passe par-dessus celui déjà présent
  inoremap <expr> } getline('.')[col('.') - 1] ==# '}' ? "\<C-g>U\<Right>" : '}'
  inoremap <expr> ] getline('.')[col('.') - 1] ==# ']' ? "\<C-g>U\<Right>" : ']'
  inoremap <expr> ) getline('.')[col('.') - 1] ==# ')' ? "\<C-g>U\<Right>" : ')'

  " Retour arrière dans une paire vide supprime les deux caractères
  inoremap <expr> <BS> index(['()', '[]', '{}'], strpart(getline('.'), col('.') - 2, 2)) >= 0
        \ ? "\<BS>\<Del>" : "\<BS>"

  " Entrée entre {} ou [] ouvre un bloc indenté
  inoremap <expr> <CR> !pumvisible() && index(['{}', '[]'], strpart(getline('.'), col('.') - 2, 2)) >= 0
        \ ? "\<CR>\<C-o>O" : "\<CR>"

  " ─── autocmds ──────────────────────────────────────────────────────────

  augroup vimrc
    autocmd!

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

  " Télécharge catppuccin si Vim ne le fournit pas
  if empty(globpath(&runtimepath, 'colors/catppuccin.vim')) && executable('curl')
    let s:theme = s:vimdir . '/colors/catppuccin.vim'
    silent call system('curl -fsSL --connect-timeout 3 --max-time 10 --create-dirs -o '
          \ . shellescape(s:theme)
          \ . ' https://raw.githubusercontent.com/vim/vim/master/runtime/colors/catppuccin.vim')
    if v:shell_error | silent! call delete(s:theme) | endif
  endif

  " Pas de true colors sur la console Linux
  if $TERM !=# 'linux' && !empty(globpath(&runtimepath, 'colors/catppuccin.vim'))

    " Thème
    set cursorline
    set termguicolors
    silent! colorscheme catppuccin
    silent! set laststatus=2

  endif

  " ─── barre de statut ───────────────────────────────────────────────────

  " lettre de mode() -> [libellé, couleur]
  let s:modes = {
        \ 'n': ['NOR', 'blue'],     'i': ['INS', 'green'],
        \ 'v': ['VIS', 'mauve'],    'V': ['V-L', 'mauve'],
        \ "\<C-v>": ['V-B', 'mauve'],
        \ 's': ['SEL', 'mauve'],    'S': ['S-L', 'mauve'],
        \ "\<C-s>": ['S-B', 'mauve'],
        \ 'R': ['REP', 'red'],      'c': ['CMD', 'peach'],
        \ 't': ['TER', 'teal'],
        \ }

  " Couleurs Catppuccin Mocha
  let s:c = {
        \ 'blue': '#89b4fa', 'green': '#a6e3a1', 'teal': '#94e2d5', 'mauve': '#cba6f7', 'red': '#f38ba8',
        \ 'peach': '#fab387', 'text': '#cdd6f4', 'subtext0': '#a6adc8',
        \ 'overlay0': '#6c7086', 'surface2': '#585b70', 'mantle': '#181825',
        \ }

  " Indicateurs du buffer de la fenêtre affichée, chacun précédé d'un séparateur
  function! s:Flags(sep, ...) abort
    let l:buf = winbufnr(g:statusline_winid)
    let l:hl = a:0 ? a:1 : ['', '']
    let l:mod = (getbufvar(l:buf, '&modified') ? '+' : '')
          \ . (getbufvar(l:buf, '&modifiable') ? '' : '-')
    let l:ro = getbufvar(l:buf, '&readonly') ? 'RO' : ''
    let l:out = ''
    for [l:flag, l:group] in [[l:mod, l:hl[0]], [l:ro, l:hl[1]]]
      if !empty(l:flag)
        let l:out .= a:sep . l:group . l:flag
      endif
    endfor
    return l:out
  endfunction

  " Construction de la barre : mode, fichier, indicateurs | type de fichier, position
  function! StatusLine() abort
    if g:statusline_winid != win_getid()
      return '%#StlInactive# %t' . s:Flags(' | ') . '%=%l:%v '
    endif
    let [l:label, l:color] = get(s:modes, mode(), ['', 'blue'])
    return '%#StlMode_' . l:color . '# ' . l:label . ' '
          \ . '%#StlFile# %t'
          \ . s:Flags(' %#StlInfo#| ', ['%#StlFlag#', '%#StlFlagRO#'])
          \ . '%#StlInfo#%='
          \ . '%{&ff} | %{&fenc!=#""?&fenc:&enc}%( | %{&ft}%)  '
          \ . '%#StlPos#%l:%v '
  endfunction

  " Colore un groupe avec les couleurs de la palette
  function! s:Hi(group, fg, bg, ...) abort
    let l:attr = a:0 ? a:1 : 'NONE'
    exe printf('hi %s guifg=%s guibg=%s gui=%s cterm=%s', a:group, s:c[a:fg], s:c[a:bg], l:attr, l:attr)
  endfunction

  " Barre de statut minimaliste sur un fond unique
  function! s:StatusSetup() abort
    if get(g:, 'colors_name', '') !~# '^catppuccin'
      set statusline& showmode
      return
    endif
    set statusline=%!StatusLine()
    set noshowmode
    for l:color in uniq(sort(map(values(s:modes), 'v:val[1]')))
      call s:Hi('StlMode_' . l:color, 'mantle', l:color, 'bold')
    endfor
    call s:Hi('StlFile',     'subtext0', 'mantle')
    call s:Hi('StlFlag',     'peach',    'mantle')
    call s:Hi('StlFlagRO',   'red',      'mantle')
    call s:Hi('StlInfo',     'overlay0', 'mantle')
    call s:Hi('StlPos',      'subtext0', 'mantle')
    call s:Hi('StlInactive', 'surface2', 'mantle')
  endfunction

  call s:StatusSetup()

  augroup statusline
    autocmd!
    " Revérifie après un changement de thème
    autocmd ColorScheme * call s:StatusSetup()
    " Rafraîchit immédiatement le libellé du mode (Vim 8.2.3430+)
    if exists('##ModeChanged')
      autocmd ModeChanged * redrawstatus
    endif
  augroup END

endif
```

### Modifications

#### Compatibilité vim.tiny

La première partie du fichier ne contient que des options de base, préfixées par `silent!` pour ne pas générer d'erreur si une option n'est pas supportée. Tout le reste est placé dans un bloc `if 1` : les versions minimales de Vim (comme `vim.tiny` sous Debian), compilées sans le support des expressions, ignorent ce bloc. Le même fichier peut ainsi être utilisé par les deux versions. Les fichiers d'échange (swap) sont désactivés dans la première partie, et ne sont réactivés que dans le bloc `if 1` : `vim.tiny` n'en crée donc pas.

#### Fonctionnalités natives

- **Complétion** : le menu s'affiche automatiquement pendant la saisie (option `autocomplete`, Vim 9.1+), en piochant dans les buffers ouverts et les tags. `Tab` / `Shift + Tab` permettent de parcourir les propositions
- **Paires** : les parenthèses, crochets et accolades sont fermés automatiquement. Saisir le caractère fermant passe par-dessus celui déjà présent, `Retour arrière` dans une paire vide supprime les deux caractères, et `Entrée` entre `{}` ou `[]` ouvre un bloc indenté
- **Commentaires** : plugin `comment` livré avec Vim 9.1+
- **Recherche** : plugin `nohlsearch` livré avec Vim 9.1+, qui désactive automatiquement la surbrillance des recherches
- **Historique** : l'historique et les marques (`viminfo`) sont stockés dans le dossier de configuration (`~/.config/vim/.viminfo` ou `~/.vim/.viminfo`) plutôt qu'à la racine du dossier utilisateur
- **Fichiers d'échange** : ils sont activés pour pouvoir récupérer un fichier en cours d'édition après un crash (une session SSH coupée par exemple), mais rangés dans le sous-dossier `swap` du dossier de configuration plutôt qu'à côté des fichiers édités
- **Dictionnaires** : les dictionnaires de la correction orthographique (Vim propose de télécharger celui du français à la première activation via `F1`) sont stockés dans le sous-dossier `spell` du dossier de configuration
- **Formatage** : si `shfmt` est installé, il est utilisé par la commande `=` (et donc par `F5`) pour formater les scripts shell

> [!NOTE]
> Les plugins `comment` et `nohlsearch` sont chargés via un `try`, ils sont donc simplement ignorés sur une version de Vim antérieure à la 9.1 (`F4` sera alors inopérant)

#### Thème et barre de statut

Lorsque le thème Catppuccin est disponible (fourni par Vim ou téléchargé), il est appliqué et une barre de statut minimaliste est construite, sans plugin, aux couleurs de Catppuccin Mocha :

- à gauche, le mode courant sur 3 lettres (`NOR`, `INS`, `VIS`, `CMD`...) avec une couleur par mode, suivi du nom du fichier et de ses indicateurs (`+` si modifié, `RO` si en lecture seule)
- à droite, le format de fin de ligne, l'encodage, le type de fichier, et la position du curseur
- les fenêtres inactives n'affichent que le nom du fichier, ses indicateurs et la position, en couleur atténuée

#### Mapping

- F1 : active/désactive la correction orthographique (anglais/français)
- F2 : bascule en mode **IDE** : prise en charge de la souris et affichage des numéros de ligne
- F3 : affiche les caractères invisibles (espaces et fins de ligne)
- F4 : commente/décommente la ligne ou la sélection (s'adapte au type de fichier)
- F5 : effectue une indentation automatique sur l'intégralité du fichier
- Shift + Tab : passe d'un panneau (split) à l'autre

![vim](vim.webp)
