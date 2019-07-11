This package is very much provided as-is, and there are bound to be bugs. Furthermore, I offer no pre-compiled binaries, as the current implementation requires that those be set at each compilation. Changing this behaviour would in principle not be difficult, but it has not been attempted.

## Prerequisites
The prerequisites to be able to use the Fortran part of the program are thus:
* A Fortran compiler (I used `gfortran` 9.1.0 from the [Arch Linux 'Core' repository](https://www.archlinux.org/packages/core/x86_64/gcc-fortran/));
* Some form of text editor (I use [neovim](https://github.com/neovim/neovim)) - for a more full-fledged IDE, I recommend [Geany](https://github.com/geany/geany).

As I mentioned on the [home page](https://github.com/simokron/lattice-cell-model/wiki), the `.dat` files are TSV files, such that the visualisation and post-processing of the simulation data may be realised using a multitude of different programs - several of which are non-proprietary. I utilised **Matlab**, so I will refer to the `.m` files in this regard.

## Installation
There isn't much of an 'installation' to be done, as it's all just source code, simply:
* Open a terminal and navigate to a suitable folder (e.g. the home directory `~`);
* Run `git clone https://github.com/simokron/lattice-cell-model.git`;
* This will download all of the files and folders from the [master branch](https://github.com/simokron/lattice-cell-model/tree/master) of this repository.

The master branch is identical to the version I used in my [MSc thesis](http://kau.diva-portal.org/smash/record.jsf?pid=diva2%3A1326115). As I mentioned on the home page, please refer to this thesis, and the [original publication](https://link.springer.com/article/10.1140/epjst/e2019-800140-1), should you utilise this software in scientific publications.

For the brave ones among you, there is also the ability to use the [development branch](https://github.com/simokron/lattice-cell-model/tree/development). Here be dragons though, so please be aware of this going in. To switch branch, please refer to the `checkout` command in the [git manual](https://git-scm.com/docs/git-checkout).