`dir` is a custom shell command for the Fish shell that changes to a target directory from a configured pick list.

It was originally written for, and still has interfaces for Bash. In Bash, some systems choose to map `dir` to `ls` as a convenience for DOS users; in these cases, the DOS alias is removed for the sake of our `dir` function.

## Configuration

The config is at `~/.config/dir/list`.

A sample with the intended usage/spec is available below:

```sh
# Downloads (disk)|/mnt/hdd300/Downloads  <-- note commented folders are still supported (SHOULD be 1st char in line)

PXE Server|/mnt/tr200/ISOS
Videos|/mnt/space/Videos

Games|/mnt/space/Games
shared memory (/dev/shm)|/dev/shm
```

## Usage

```
$ dir
```

Just run `dir`. You will be asked to select one of the bookmarked directories. 

After picking a directory, your shell is `cd` to it thereafter.

It's a fast way one might change their working directory to another of the common directories they might use.

Internally, `dir` uses [pushd](https://en.wikipedia.org/wiki/Pushd_and_popd), which means you can use `cd -` or `popd` to get back to the folder you were in before.

Hooks are implemented for both **Bash** and **Fish**.

On development: the code was designed to enable transitioning to other shells, as the core code (`bin/lib/dir`) handles the bulk of the functionality.

## Driller

`dir` now has a driller feature. Use it by passing a directory as the first argument to `dir`. For example, to get a dir picker using your current working directory, run `dir .` The switcher will locate all the shallow subdirectories in the specified folder and present it to you. 

## Implementation

`bin/lib/dir` is referenced by a shell function named `dir` in the Fish and Bash profiles. The core `bin/lib/dir` generates a directory picker, powered by [fzf](https://github.com/junegunn/fzf). Changing the current directory is generally a concern of the shell, and thus `dir` **MUST** be implemented as a shell function.

Previously, the core code was implemented in `Bash`. Soon, it became apparent that a new data format would be of great convenience for porting to a new shell. Bash ended up having two `cut`s after this change, so it has since been transitioned 100% to the Fish shell language. Also, the design remains intact, so: 

 * Porting to new shells should be easy
 * The majority of the code is defined in one coherent middleware

## :warning: Legacy Configuration

:skull: Note this is not supported anymore after [moving to the new config file format](https://github.com/avindra/dotfiles/commit/6725fdd8612b077479608ad43db0cf664b2accf1). Use the new format, which enables usage of `dir` in Fish and Bash.

The global data structure called `folders` in (`~/.config/dir/list`) was an associative array (i.e., hash/map) [requires Bash 4](https://stackoverflow.com/a/3467959/270302), and therefore MacOS users were advised to install the latest Bash from homebrew. This is a convenient way to get a HashMap/Dictionary entity inside of a shell script, as the array was simply defined as-is via the `source` command.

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