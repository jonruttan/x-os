# x-os

The Linux kernel, [x](https://github.com/jonruttan/x-lang) and its languages,
and nothing else, as a container and as a bootable image. It boots into
[x-ash](https://github.com/jonruttan/x-ash) and its commands are
[x-coreutils](https://github.com/jonruttan/x-coreutils): the shell, the
editor, `cc`, `git`, `ssh`, `make` and every other command is a language
hosted on x.

```
$ docker run -it jonruttan/x-os
# uname -m
aarch64
```

The shell opens with a line naming its version, x-lang's and the engine's.

## Getting it

The container, for `linux/amd64` and `linux/arm64`, is on
[Docker Hub](https://hub.docker.com/r/jonruttan/x-os):

```bash
docker run -it jonruttan/x-os
```

The bootable image is an ISO image, one an architecture, on the
[latest release](https://github.com/jonruttan/x-os/releases/tag/latest):

| Machine | Image | Started by |
|---|---|---|
| x86-64 | [x-os-amd64.iso](https://github.com/jonruttan/x-os/releases/download/latest/x-os-amd64.iso) | BIOS or UEFI |
| arm64 | [x-os-arm64.iso](https://github.com/jonruttan/x-os/releases/download/latest/x-os-arm64.iso) | UEFI |

It boots as a disc in a virtual machine. It needs
4 GB of memory. Under QEMU:

```bash
qemu-system-x86_64 -m 4096 -cdrom x-os-amd64.iso
```

The menu's first entry puts the shell on the screen, and its second on the
serial line.

## What is in it

| Path | What |
|---|---|
| `/lib/ld-musl-*.so.1` | musl: the loader and the C library, one file |
| `/usr/libexec/x/x-bin` | the engine |
| `/usr/libexec/x/launch` | the launcher |
| `/usr/share/x` | the library, the langs and their state images |
| `/usr/share/x/launch` | one boot stream a command |
| `/usr/bin`, `/init` | links to the launcher; `/bin` is a link to `/usr/bin` |

The container is that root. The bootable image is the same root as an
initramfs, beside a kernel; the kernel is Alpine's `linux-virt`. The ISO
image holds the two and GRUB, which starts the kernel.

Once the kernel runs there is no shell but x-ash and no C program but the
launcher, which is also the `x` command, and the engine.

## Commands

| Command | What |
|---|---|
| `sh`, `ash` | [x-ash](https://github.com/jonruttan/x-ash) |
| `grep` | [x-grep](https://github.com/jonruttan/x-grep) |
| `sed` | [x-sed](https://github.com/jonruttan/x-sed) |
| `awk` | [x-awk](https://github.com/jonruttan/x-awk) |
| `cc` | [x-cc](https://github.com/jonruttan/x-cc) |
| `python` | [x-python](https://github.com/jonruttan/x-python) |
| `logo` | [x-logo](https://github.com/jonruttan/x-logo) |
| `make` | [x-make](https://github.com/jonruttan/x-make) |
| `infocom` | [x-infocom](https://github.com/jonruttan/x-infocom): a Z-machine; `infocom /usr/share/infocom/zork1.z3` plays Zork I, which Microsoft published under the MIT licence; `LICENSE.zork1` is beside it |
| `sshd`, `ssh`, `ssh-keygen`, `scp`, `sftp`, `sftp-server`, `ssh-agent`, `ssh-add` | [x-ssh](https://github.com/jonruttan/x-ssh): OpenSSH's server, client, key tool, scp, SFTP and agent |
| `git`, `git-upload-pack`, `git-receive-pack` | [x-git](https://github.com/jonruttan/x-git): git, and the services a client of this machine's repositories runs over ssh or a file:// url |
| `tmux` | [x-tmux](https://github.com/jonruttan/x-tmux): numbered windows of panes, each a shell, named after its program; C-b `%` and `"` split, `o`, `;` and the arrows switch, `q` numbers the panes, `z` zooms, C-arrows and M-arrows resize, `{` `}` swap, C-o and M-o rotate, M-1 to M-7 and Space lay out, `x` kills, `c` makes a window, `n` `p` `l` `0`-`9` show one, `&` kills one, `,` renames one, `:` runs tmux's commands, `bind`, `set` and `source-file` read from `~/.tmux.conf` or `-f FILE`, `d` detaches, `[` scrolls back, selects and copies, `]` pastes; `tmux attach`, `ls` and `kill-server` reach the server |
| `browse` | [x-browse](https://github.com/jonruttan/x-browse): a terminal browser for Markdown, local or over http(s), with tabs and history; `browse --dump` writes a page out with its references |
| `doc` | [x-doc](https://github.com/jonruttan/x-doc): documents shown, described and converted: `doc FILE` lays one out as text, `doc -i FILE` says what it is, and `doc FILE OUTPUT` writes it as Markdown, HTML, a PDF or text |
| `chess` | [x-chess](https://github.com/jonruttan/x-chess): a chess engine; on a terminal a game against it, in SAN or long algebraic, with `help` for the commands; fed lines that start with `uci`, the Universal Chess Interface |
| `roguelike` | [x-roguelike](https://github.com/jonruttan/x-roguelike): a dungeon crawl of rooms, creatures, things to work out and one life, its content read from a set of `.xon` files; `?` lists the keys, `S` saves, `roguelike scores` lists the best games |
| `htop` | [x-top](https://github.com/jonruttan/x-top): an interactive process viewer after htop: meters for each CPU, memory and swap, the processes sorted by any column, flat or as a tree; `/` searches, `\` filters, `u` shows one user's, F9 sends a signal, F7 and F8 change the nice value, F1 lists the keys; `htop -D` draws one screen to standard output |
| `cast` | [x-cast](https://github.com/jonruttan/x-cast): terminal recording and playback: `cast rec FILE` records the shell as an asciicast, `cast play FILE` replays it, `cast edit` writes it again with other times, and `cast render` makes a web page (`--page`), an animated SVG (`--svg`) or a GIF (`--gif`) of it |
| `vi` | x-coreutils' editor |
| `x` | x itself: a dialect or any lang, as below |
| `poweroff`, `reboot`, `halt` | `init/power.x` |
| every other | an x-coreutils applet |

`commands.xon` names the commands that are a lang of their own. A row may
name an entry of this repository's in place of the lang's: `make` starts at
`init/make.x`, which builds with no arguments where x-make's own entry
starts a session; the eight commands of x-ssh start at `init/ssh.x`;
x-git's three start at `init/git.x`; `tmux` starts at `init/tmux.x`, which
opens a session with no arguments, as tmux does, where x-tmux's own entry
starts a REPL; `browse` starts at `init/browse.x`, which browses the current
directory with no arguments; `chess` starts at `init/chess.x`, which starts
a game with no arguments; `roguelike` starts at `init/roguelike.x`, which
plays with no arguments; `doc` starts at `init/doc.x`, which prints the
usage with no arguments; `htop` starts at `init/htop.x`, which shows the
processes with no arguments. A
command started at an entry of this repository's finds its own name in
`%command`, which picks x-ssh's program or x-git's service.

## How a command starts

The engine reads its program from descriptor 0 and finds the caller's input on
descriptor 3. `launch` puts a prepared boot stream on 0, the caller's input on
3, and runs the engine. The command's name picks the stream:
`/usr/share/x/launch/NAME` when there is one, and otherwise the coreutils
stream, with the name passed as the applet.

A boot stream is the text the `x` wrapper pipes for a lang booted from its
state image. `tools/stream.sh` writes it when the image is built.

## The x command

```
x                                   a session in helium
x -l xe                             a session in xenon
x -c '(write (+ 1 2))'              evaluate, then exit; -c repeats
x -f prog.x                         evaluate a file, then exit
x -F lib.x                          evaluate a file, then the session
echo '(write 42)' | x               piped stdin is the program
x -l awk -- 'BEGIN { print 6*7 }'   a lang, with its arguments after --
```

`x` writes the stream the wrapper script writes for a boot from a state
image, from the same pieces and by the same rules, and runs the engine on it.
It takes `-l`, `-c`, `-f`, `-F`, `-q`, `--no-color`, `--share-dir`,
`--engine-path` and `-v`, which prints the pieces. The dialects are the ones
imaged into `/usr/share/x/images`: `x` and `xe`. The langs are the installed
ones. Each boots from its state image, and there is no source boot.

## Docker Hub

`docs/docker-hub.md` is the overview the repository on Docker Hub shows.
`tools/hub-describe.sh` sends it, and a push to main runs that after the
image is published. The token must be allowed to read, write and delete.

## Process 1

`init/init.x` mounts `/proc`, `/sys`, `/dev`, `/tmp` and `/run`, loads the
screen, keyboard and sound drivers the bootable image carries under
`/lib/modules/x-os` (the container carries none), starts the
shell in its own session with the terminal as its controlling terminal,
collects every child that ends, and starts the shell again when it ends.

`poweroff`, `reboot` and `halt` are `init/power.x`: they flush and make the
`reboot` system call. Nothing is signalled first.

## Building

```bash
make test
```

`make help` lists the targets. `ARCH` is `amd64` or `arm64` and defaults to
the host's. The build needs Docker, the container test needs `expect`, and
the boot tests need QEMU and, for the ISO image, its UEFI firmware.

The builder is Alpine with a C compiler, a shell and make. None of it reaches
the image. The C compiler builds the engine; the launcher is built by the
image's own `cc`, x-cc.

## Pins

`pins.xon` names each source by commit. `make fetch` acquires them into
`build/src` and refuses a checkout whose commit is not the one named. The
engine has no row: the build takes the one x-lang's own pin names and
builds it from source against musl.

It also says what each source tracks: its highest version tag, or the head of
its main branch. `tools/pins-update.sh` moves the pins to the newest tracked
commits, and the Pins workflow runs it daily and opens a pull request with
what moved. The image is rebuilt and published when that is merged.

## Limits

- A language that boots from source needs about 4 GB. The image boots each
  lang from its state image.
- ctrl-C at the prompt ends the shell; process 1 starts another.
- `logo` does not read a piped program: a program goes in a file,
  `x -l logo -f FILE`.

## Licence

MIT No Attribution (MIT-0). See [LICENSE](LICENSE). The langs the image
is built from are MIT-0 in their own repositories, and Zork I is under
Microsoft's MIT licence.
