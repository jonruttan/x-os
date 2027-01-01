# x-os

The Linux kernel, [x](https://github.com/jonruttan/x-lang) and its languages,
and nothing else. The shell is [x-ash](https://github.com/jonruttan/x-ash) and
the commands are [x-coreutils](https://github.com/jonruttan/x-coreutils).

    docker run -it jonruttan/x-os

For `linux/amd64` and `linux/arm64`.

## Commands

| Command | What |
|---|---|
| `sh`, `ash` | [x-ash](https://github.com/jonruttan/x-ash) |
| `grep` | [x-grep](https://github.com/jonruttan/x-grep) |
| `sed` | [x-sed](https://github.com/jonruttan/x-sed) |
| `awk` | [x-awk](https://github.com/jonruttan/x-awk) |
| `make` | [x-make](https://github.com/jonruttan/x-make) |
| `cc` | [x-cc](https://github.com/jonruttan/x-cc) |
| `python` | [x-python](https://github.com/jonruttan/x-python) |
| `logo` | [x-logo](https://github.com/jonruttan/x-logo) |
| `infocom` | [x-infocom](https://github.com/jonruttan/x-infocom): a Z-machine; `infocom /usr/share/infocom/zork1.z3` plays Zork I |
| `sshd`, `ssh`, `ssh-keygen`, `scp`, `sftp`, `sftp-server`, `ssh-agent`, `ssh-add` | [x-ssh](https://github.com/jonruttan/x-ssh): OpenSSH's server, client, key tool, scp, SFTP and agent |
| `git`, `git-upload-pack`, `git-receive-pack` | [x-git](https://github.com/jonruttan/x-git): git, and the services a client of this machine's repositories runs over ssh or a file:// url |
| `tmux` | [x-tmux](https://github.com/jonruttan/x-tmux): a window of panes, each a shell; C-b `%` and `"` split, `o` switches, `x` kills, `d` detaches, `[` scrolls back; `tmux attach`, `ls` and `kill-server` reach the server |
| `browse` | [x-browse](https://github.com/jonruttan/x-browse): a terminal browser for Markdown, local or over http(s), with tabs and history; `browse --dump` writes a page out with its references |
| `doc` | [x-doc](https://github.com/jonruttan/x-doc): documents shown, described and converted: `doc FILE` lays one out as text, `doc -i FILE` says what it is, and `doc FILE OUTPUT` writes it as Markdown, HTML, a PDF or text |
| `chess` | [x-chess](https://github.com/jonruttan/x-chess): a chess engine; on a terminal a game against it, in SAN or long algebraic, with `help` for the commands; fed lines that start with `uci`, the Universal Chess Interface |
| `roguelike` | [x-roguelike](https://github.com/jonruttan/x-roguelike): a dungeon crawl of rooms, creatures, things to work out and one life, its content read from a set of `.xon` files; `?` lists the keys, `S` saves, `roguelike scores` lists the best games |
| `htop` | [x-top](https://github.com/jonruttan/x-top): an interactive process viewer after htop: meters for each CPU, memory and swap, the processes sorted by any column, flat or as a tree; `/` searches, `\` filters, `u` shows one user's, F9 sends a signal, F7 and F8 change the nice value, F1 lists the keys; `htop -D` draws one screen to standard output |
| `cast` | [x-cast](https://github.com/jonruttan/x-cast): terminal recording and playback: `cast rec FILE` records the shell as an asciicast, `cast play FILE` replays it, `cast edit` writes it again with other times, and `cast render` makes a web page (`--page`), an animated SVG (`--svg`) or a GIF (`--gif`) of it |
| `vi` | the editor, an x-coreutils applet |
| `x` | x itself: `x`, `x -l xe`, `x -l LANG` |
| `poweroff`, `reboot`, `halt` | flush and make the `reboot` system call |
| every other | an x-coreutils applet |

## Bootable image

The same system as an ISO image, for x86-64 and arm64, is on the
[latest release](https://github.com/jonruttan/x-os/releases/tag/latest).

## Source

[github.com/jonruttan/x-os](https://github.com/jonruttan/x-os)
