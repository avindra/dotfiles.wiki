`dir` is a custom shell command for Bash that changes to a target directory.

Some systems choose to map `dir` to `ls` as a convenience for DOS users; in these cases, the DOS alias is removed for the sake of the new function.

## Configuration
The config is at `~/.config/dir/list`.

A sample with the intended usage/spec is available below:

```sh
#Downloads|/mnt/tr200/Downloads  <-- note commented folders are still supported (SHOULD be 1st char in line)
PXE Server|mnt/tr200/ISOS
Videos|/mnt/space/Videos

Games|/mnt/space/Games
shared memory (/dev/shm)|/dev/shm
```



## :warning: Legacy Configuration

:skull: Note this is not supported anymore. Use the new format, which will work with both Fish and Bash.

The data structure was an associative array (i.e., hash/map) [requires Bash 4](https://stackoverflow.com/a/3467959/270302), and therefore MacOS users are advised to install the latest Bash from homebrew.

The config is at `~/.config/dir/list`.

A sample with intended usage is available below:

```sh
#!/bin/bash

declare -A folders
folders=( \
  #["Downloads"]="/mnt/tr200/Downloads" \
  ["PXE Server"]="/mnt/tr200/ISOS" \
  ["Videos"]="/mnt/space/Videos" \
  ["Games"]="/mnt/space/Games" \
  ["shared memory (/dev/shm)"]="/dev/shm" \
)

```

## Implementation

`folders` is sourced in, and is referenced by the shell function `dir` in order to generate a directory picker, powered by [fzf](https://github.com/junegunn/fzf), which has good pipelining support. Changing the current directory is generally a concern of the shell, and thus `dir` is implemented as a shell function.