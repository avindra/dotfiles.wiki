`dir` is a custom shell command for the Fish shell that changes to a target directory from a configured pick list.

It was originally written for, and still has interfaces for Bash. In Bash, some systems choose to map `dir` to `ls` as a convenience for DOS users; in these cases, the DOS alias is removed for the sake of our `dir` function.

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

## Usage

```
$ dir
```

Just run `dir`. You will be asked to select one of the bookmarked directories. 

After picking a directory, you get to `cd` to it immediately thereafter.

Internally, `dir` uses [pushd](https://en.wikipedia.org/wiki/Pushd_and_popd), which means you can use `cd -` or `popd` to get back to the folder you were in before.

Hooks are implemented for both **Bash** and **Fish**.

On development: the coding interface is designed to support transitioning to other shells sharing common semantics, as well as a dead simple integration with some core code that handles most of the functionality.

## Implementation

`bin/lib/dir` is referenced by a shell function named `dir` in the Fish and Bash profiles. The core `bin/lib/dir` generates a directory picker, powered by [fzf](https://github.com/junegunn/fzf). Changing the current directory is generally a concern of the shell, and thus `dir` **MUST** be implemented as a shell function.

Previously, the core code was implemented in `Bash`, later Bash with `cut` with the new config format requirement, and finally now it is using 100% Fish shell code. The design remains intact, as the Bash script is able to leverage the innards of `bin/lib/dir` all the same. 

## :warning: Legacy Configuration

:skull: Note this is not supported anymore after [moving to the new config file format](https://github.com/avindra/dotfiles/commit/6725fdd8612b077479608ad43db0cf664b2accf1). Use the new format, which enables usage of `dir` in Fish and Bash.

The data structure was an associative array (i.e., hash/map) [requires Bash 4](https://stackoverflow.com/a/3467959/270302), and therefore MacOS users were advised to install the latest Bash from homebrew. This is a convenient way to get a HashMap/Dictionary DS in the shell as the array was lazily `source`ed in.

The config is at `~/.config/dir/list`.

A sample with intended usage can be found below:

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