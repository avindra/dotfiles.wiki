## :fish: sh

I use the [Fish shell](https://en.wikipedia.org/wiki/Fish_(Unix_shell)), which is a ground-up implementation that smooths out the rough edges of the ancient POSIX shell. It is the default shell I use [since about Nov 2020](https://github.com/avindra/dotfiles/commit/bcba0d0c6ba979f4424ec395fad4346407e41e66).

Fish is required to use this repo, but you are welcome to stick with Bash because the Bash code is still around.

### randomVideo

[`randomVideo`](https://github.com/avindra/dotfiles/blob/src/bin/randomVideo) is implemented using the fish shell. It takes up to two parameters.

Usage: `randomVideo $width [$height]`

If height is not specified, it defaults to the width (i.e., the aspect ratio is square (that is, `1:1`)).

The idea is to take bits from `/dev/urandom` (`/dev/random` should be an option) and shove it into a video player. Incidentally, what you see when you do that resembles static noise.

### Dir command

An essential for a given shell is to have a pick-list to easily hop between a particular set of directories.

The `dir` command has now been ported to Fish. See [`dir`](https://github.com/avindra/dotfiles/wiki/Shell:-%22Dir%22-configuration-and-details) page for more info.

## :warning:  Bash

I know how to use [Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) and some facts about making shell scripts POSIX compliant and portable. Bash is robust and mature shell, but it certainly has quirks. Generally, if one runs into the edge cases where Bash fails, failing StackOverflow research and a bit of effort, you might ultimately move your logic into the codebase of a formal programming language.

 * [KSH](https://en.wikipedia.org/wiki/KornShell) is older than Bash, and has subtle differences in its implementation of a Bourne shell
 * [C shell](https://en.wikipedia.org/wiki/C_shell) is similar to these both, but with notable differences in the syntax of its control structures
   * In this regard, [Tcsh](https://en.wikipedia.org/wiki/Tcsh) is interesting and it is also the native shell of FreeBSD.

As an interface for the shell, Bash is a good practical choice as it is covers access to a wide variety of systems an individual might care about.

Formally, I stop using Bash after 2020 because software easy to port and containerize and thus knowing specific legacy shells bears less relevance than it did before Docker and virtualization came along.

The Fish shell is a robust and friendly shell, and shares the good parts. And it's error reporter tells you how to convert your legacy shell semantics to the "fish"-native approach, which does end up looking cleaner when all is said and done.