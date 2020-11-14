## Future of shell interfaces

I am keen on trying new shells as they are being developed, such as the [Fish shell](https://en.wikipedia.org/wiki/Fish_(Unix_shell)), which is a ground-up implementation that takes a hard left turn away from a stringent POSIX shell definition. It is the default shell I use [since about Nov 2020](https://github.com/avindra/dotfiles/commit/bcba0d0c6ba979f4424ec395fad4346407e41e66).


### randomVideo

[`randomVideo`](https://github.com/avindra/dotfiles/blob/src/bin/randomVideo) is implemented using the fish shell. It takes up to two parameters.

Usage: `randomVideo $width [$height]`

If height is not specified, it defaults to the width (i.e., the aspect ratio is square (that is, `1:1`)).

The idea is to take bits from `/dev/urandom` (`/dev/random` should be an option) and shove it into a video player. Incidentally, what you see when you do that resembles static noise.

### Dir command

An essential for a given shell is to have a pick-list to easily hop between a particular set of directories.

The `dir` command has not yet been ported to Fish, but this will be done soon.

I am only implementing it if the configuration can be shared, which means the format of configured directories is changing (Probably to `Label|dir` split across new lines).

## Bash

I am a Bash user by experience. Bash is robust and mature, but it isn't without its quirks. Generally, if one runs into the edge cases where Bash fails, failing StackOverflow research and a bit of effort, you might ultimately move your logic into the codebase of a formal programming language.

 * [KSH](https://en.wikipedia.org/wiki/KornShell) is older than Bash, and has subtle differences in its implementation of a Bourne shell
 * [C shell](https://en.wikipedia.org/wiki/C_shell) is similar to these both, but with notable differences in the syntax of its control structures
   * In this regard, [Tcsh](https://en.wikipedia.org/wiki/Tcsh) is interesting and it is also the native shell of FreeBSD.

As an interface for the shell, Bash is a good practical choice as it is covers access to a wide variety of systems an individual might care about.

