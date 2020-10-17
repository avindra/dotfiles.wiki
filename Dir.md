`dir` is a custom shell command for Bash that changes to a target directory.

## Configuration

The data structure is an associative array (i.e., hash/map) [requires Bash 4](https://stackoverflow.com/a/3467959/270302), and therefore MacOS users are advised to install the latest Bash from homebrew.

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

`folders` is sourced in, and is referenced in order to generate a directory picker, powered by [fzf](https://github.com/junegunn/fzf), which has good pipelining support.