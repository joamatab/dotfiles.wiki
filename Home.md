# Tools I use

Here is a list of tools I use on a daily basis. It is not exhaustive, but it is a good starting point for anyone looking to get started with the command line.

## CLI

| Tool                                      | Task                            
| ----------------------------------------- | ------------------------------- 
| fish shell with oh my fish                | shell                           
| [neovim](vim)                             | text editor                          
| fd                                        | find files                      
| [ripgrep](ripgrep)                        | search in files                 
| [fastmod](fastmod)                        | search and replace text in files                
| [lf](https://github.com/gokcehan/lf)      | terminal file browser           
| zoxyde                                    | faster cd command, z jumps to frequently used dirs 
| bat                                       | show file contents  (better less)
| fzf                                       | fuzzy finder
| tmux                                      | terminal multiplexer            
| atuin                                     | history manager (like mcfly)
| [dust](https://github.com/bootandy/dust)  | check file sizes and disk usage 
| bottom btm                           | system monitor (better htop)
| aichat                                    | CLI for chatgpt
| gh                                        | GitHub CLI   
| eza                                       | list files (better ls)          
| delta                                     | git diff viewer

## Less frequently used CLI tools

| Tool                                      | Task                            
| ----------------------------------------- | ------------------------------- 
| [httpie](httpie)                          | making HTTP requests            
| [hyperfine](hyperfine)                    | CLI benchmarking / time tools       
| [jq](https://github.com/stedolan/jq)      | command line JSON processor
| yq                                       | command line YAML processor
| gitui                                     | CLI for git                     
| lazygit                                   | CLI for git                     
| mdp                                       | command line markdown presentation
| tokei                                     | count lines of code             
| [mcfly](https://github.com/cantino/mcfly) | fly through your shell history (Control R) . Move to atuin.
| tldr | cheat sheets for command line tools
| glow                                    | markdown viewer in terminal


## Other CLI tools that I have used but replaced

| Tool                                      | Task                            
| ----------------------------------------- | ------------------------------- 
| [sd](sd)                                  | replace files, I use fastmod instead
| ag (the-silver-searcher) | search in files, I use ripgrep instead
| grep                                     | search in files, I use ripgrep instead
| exa                                       | list files (better ls)          


## Vim plugins

| Plugin                         | Task
| -------------------------------| --------------------------------
  vimwiki                        | wiki
  lf.vim                         | lf file browser
  copilot                        | copilot
  fzf                            | fuzzy finder
  vim-gitgutter                  | git diff, git status, commit ...

## Non CLI

| Tool   | Task                    |
| ------ | ----------------------- |
| flameshot | screenshot tool          |
| baobab | disk usage analyzer     |
| kdiff3 | merge conflict resolver |
| tmux   | terminal multiplexer     |
| zellij | terminal multiplexer     |

Listed in order of preference.

- [Tiling_window_manager](https://wiki.archlinux.org/index.php/Comparison_of_tiling_window_managers):
  - Linux
    - i3wm
    - **[dwm](dwm)**
    - awseome
    - bspwm
    - sway
  - MacOs
    - Yabai
- Terminal:
  - alacritty: GPU accelerated
  - Ghostty
  - kitty: GPU accelerated
  - [st](st)
  - tmux: terminal multiplexer
- editor:
  - [neovim](vim)
- documents
  - sc-im: CSV reader/writer
- Shell:
  - fish: friendly interactive shell
  - zsh: z-shell terminal
  - [xonshrc](xonshrc): python-based terminal
  - [starship](https://starship.rs/config/#prompt): command prompt for bash
- launcher
  - **dmenu**
  - **rofi**
  - synapse
- Reader
  - zathura: pdf reader
  - newsboat: rss feed reader
  - [fx](fx): json
- browse the web
  - googler
  - s-search
  - howdoi
  - tldr
  - cheat
- documentation
  - zeal:
- Terminal file manager
  - [lf: vim-inspired terminal-based file-browser. Written in go (faster)](https://github.com/gokcehan/lf)
  - [ranger-fm: vim-inspired terminal-based file-browser. Written in python](https://ranger.github.io/)
  - vifm: vim-inspired terminal-based file-browser
- ucollage: images browser on terminal [repo](https://github.com/ckardaris/ucollage)
- move around
  - z.lua: fast [repo](https://github.com/skywind3000/z.lua.git)
  - autojump: [repo](https://github.com/wting/autojump.git)
- Search files
  - fd
  - [fzf](fzf): fuzzy finder
- video
  - mpv: player
  - kdenlive: editor
  - losslesscut: cutter
- music
  - **cmus**
  - moc
  - ncmpcpp
- Browser
  - **firefox**
  - qutebrowser
  - chromium
  - brave
- System overview
  - glances
  - htop
  - neofetch
  - top
- Monitor display management:
  - [mons](mons): manage monitors config from the terminal
  - arandr: manange monitors with GUI
  - [xrandr](xrandr): traditional command line tool
- open files
  - mimeopen
  - [xdg open](xdg-open)
- System preferences
  - network manager for LAN and wifi
    - nmtui: text GUI
    - nmcli: command line
  - audio
    - pavucontrol
- OS
  - Manjaro arch `sudo pacman -Syu PackageName`
  - fedora `rpm PackageName`
  - linux mint/ubuntu/debian. `sudo dpkg -i PackageDebian.deb`

# MacOs only

- documentation
  - dash:
  - Cheatsheet: hold on command to see which key bindings you can use for each application
- keyboard
  - [karabiner-elements](https://github.com/tekezo/Karabiner-Elements): remap keys in MacOs. I map caps lock to control/escape
- tiling window manager
  - [yabai](yabai) MacOS window manager
  - spectacle
  - amethist

# VPS

- aws services
  - lifecycle manager: snap machines
  - ec2: virtual private
  - eks: kubernetes
  - paralell-cluster: sun grid engine to queue and run bash jobs. can be ellastic.
  - s3: block storage
- serving your website with [github pages](github-pages)
- netlify also has a nice free tier

# Python tools

- [pyenv](pyenv): install and run different python versions
- [pipx](pipx): install packages that are available from different virtual environments
- [packaging](packaging):
- [jupyerlab](jupyerlab)
- Linter: checks for syntax errors
  - _flake8_
  - pylint
- Autoformatter
  - [black](black): python
  - [prettier autoformatter](https://prettier.io/playground/)
  - [isort](isort)
  - pre-commit hooks
- Testing
  - [pytest](pytest)
- [pre commit](pre-commit)
- guides
  - [hithhikers-guide-python](https://docs.python-guide.org/)

# Youtube

- [luke smith](https://www.youtube.com/c/LukeSmithxyz/)
- [brodie robertson](https://www.youtube.com/channel/UCld68syR8Wi-GY_n4CaoJGA)
- [pycon2020](https://www.youtube.com/channel/UCMjMBMGt0WJQLeluw6qNJuA)
  - [effective visualizations](effective-visualizations)
  - [modern-python-developer-toolkit](https://pycon.switowski.com)
- [Kris Occhipinti](https://www.youtube.com/channel/UCf93fPKwotph47H3_KDcRyg)
- [mental otlaw](https://www.youtube.com/channel/UC7YOGHUfC1Tb6E4pudI9STA)
- msjche
  - [youtube](https://www.youtube.com/channel/UCMZxtiWIdrXUUbWMAe6D-Iw)
  - [github](https://github.com/msjche)
- [gotbletu](https://www.youtube.com/channel/UCkf4VIqu3Acnfzuk3kRIFwA)
- [command line](https://youtube.com/playlist?list=PLGRqvinbmf5BgSidCE7l-fYsK0We-btna)

# Guides

Awesome:

- [python](https://github.com/vinta/awesome-python)
- [photonics](https://github.com/joamatab/awesome_photonics)
- [public speaking](https://github.com/vmbrasseur/Public_Speaking)
- [rust](https://github.com/zzw922cn/awesome-rust)
- [xdg base directory specification](xdg-base-directory-specification)
- [dotfiles](https://dotfiles.github.io/)
  - https://github.com/Yukaii/dotfiles
  - https://github.com/atomantic/dotfiles
  - https://github.com/gotbletu/dotfiles
  - https://github.com/LukeSmithxyz/voidrice

# My shortcuts

## tmux (prefix = Ctrl-a)

| key                | action                          |
| ------------------ | ------------------------------- |
| prefix + h/j/k/l  | navigate panes (left/down/up/right) |
| prefix + H/J/K/L  | resize pane                     |
| prefix + >/<       | swap pane with next/previous    |
| prefix + +         | maximize current pane           |
| prefix + _         | split vertically                |
| prefix + -         | split horizontally              |
| prefix + Enter     | enter copy mode                 |
| prefix + Tab       | last active window              |
| prefix + BTab      | last session                    |
| Alt + Left/Right   | navigate panes (no prefix)      |
| Shift + Left/Right | previous/next window            |
| Alt + H/L          | previous/next window            |

## fish shell

| key        | action                          |
| ---------- | ------------------------------- |
| Ctrl + f   | accept autosuggestion           |
| Ctrl + w   | forward word                    |
| Ctrl + p   | history token search backward   |
| Ctrl + n   | history token search forward    |
| Ctrl + c   | kill whole line                 |
| Ctrl + b   | edit command in editor          |

## fish abbreviations

| abbr | command                          |
| ---- | -------------------------------- |
| v/n  | nvim                             |
| e    | eza (ls with git ignore)         |
| et   | eza --tree                       |
| l    | lfcd (lf and cd to dir)          |
| o    | open                             |
| t    | trash                            |
| q    | exit                             |
| gs   | git status                       |
| ga   | git add                          |
| gc   | git commit -v                    |
| gd   | git diff                         |
| gl   | git pull                         |
| gp   | git push                         |
| glo  | git log --oneline                |
| gco  | git checkout                     |
| gcb  | git checkout -b                  |
| sf   | source fish config               |
| cc   | claude                           |
| ww   | open vimwiki                     |
| se   | source .venv/bin/activate.fish   |

## AeroSpace window manager (macOS)

| key                    | action                                |
| ---------------------- | ------------------------------------- |
| alt + enter            | new terminal                          |
| alt + h/j/k/l         | focus left/down/up/right              |
| alt + shift + h/j/k/l | move window left/down/up/right        |
| alt + f                | toggle fullscreen                     |
| alt + shift + space    | toggle floating/tiling                |
| alt + 1..9/0           | go to workspace 1..9/10               |
| alt + shift + 1..9/0   | move window to workspace 1..9/10      |
| alt + q                | close window                          |
| alt + tab              | workspace back and forth              |
| alt + e                | toggle tiles horizontal/vertical      |
| alt + s                | layout stacking (v_accordion)         |
| alt + w                | layout tabbed (h_accordion)           |
| alt + r                | enter resize mode (then h/j/k/l)     |
| alt + m                | move workspace to prev monitor        |
| alt + ,/.              | focus prev/next monitor               |
| alt + shift + ,/.      | move window to prev/next monitor      |
| alt + shift + c        | reload config                         |

## sxhkd (Linux)

| key       | action                   |
| --------- | ------------------------ |
| super + c         | clipmenu                 |
| super + grave      | dmenu unicode            |
| super + -/+       | decrease/increase volume |
| super + shift + m | mute toggle              |
| Print             | flameshot screenshot     |
| shift + Print     | maim full screenshot     |


