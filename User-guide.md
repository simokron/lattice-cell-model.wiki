* [Using the program](https://github.com/simokron/lattice-cell-model/wiki/_new#using-the-program)
* [The `main.f90` file](https://github.com/simokron/lattice-cell-model/wiki/_new#the-mainf90-file)
* [The `animation.m` file](https://github.com/simokron/lattice-cell-model/wiki/User-guide/_edit#the-animationm-file)

## Using the program
The main (uncompiled) program is the Fortran `main.f90` file, which is responsible for all of the simulations. The other `.f90` file - `interfacialEnergy.f90` - was used to calculate the "interfacial energy" between the cells (fig. 21 in my [MSc thesis](http://kau.diva-portal.org/smash/record.jsf?pid=diva2%3A1326115)). The remaining files are various MATLAB scripts, and they are all covered to some extent below. Again we reiterate that there are many other programs one could use, I simply chose MATLAB because it's quite familiar to me.

## The `main.f90` file
Unfortunately it is not as straight-forward as simply executing a binary and give some initial parameters. Instead, one has to work with the source-code and modify it to fit your needs. The good news is that the Fortran program (`main.f90`) is divided into [modules](http://www.mathcs.emory.edu/~cheung/Courses/561/Syllabus/6-Fortran/modules.html) for your convenience, so in principle one should only ever need to modify the `constants` module to run the simulations.

In some more detail:
* The source file is divided into [modules](http://www.mathcs.emory.edu/~cheung/Courses/561/Syllabus/6-Fortran/modules.html);
* The most relevant module to modify is the `constants` module;
* The relevant quantities are defined in the code (e.g. `L` for the linear lattice dimensions, `lambda` for the cell dimensions, etc.);
* The more obscure settings include the `topView` boolean, which, if set to `.true.` with `noEvap` set to `.false.` means that the solvent evaporates from the whole lattice (this was used on p. 33 in my [MSc thesis](http://kau.diva-portal.org/smash/record.jsf?pid=diva2%3A1326115));
* The `FBC` boolean utilises free boundaries both for spin-moves (this is always true), and for the energetic calculations (only true if `FBC .eqv. .true.`);
* Some debugging code exists, like the `constSeed` boolean, which, if set to `.true.` utilises a constant seed. This is beneficial for debugging, for obvious reasons.

As this is by far the most important program, let us briefly discuss some issues and quirks with the program:
* Using non-integer values in the `J_str` matrix is a bit of a hassle, due to the way Fortran handles the `transpose` and `reshape` routines (I think..). The workaround is simple: use only integers within the brackets [] and add a pre-factor in front, like this: `real,dimension(3, 3) :: J_str = transpose(reshape(0.5*[0, 1, 2, 1, 0, 1, 2, 1, 0], shape(J_str)))`;
* The `numIters` quantity (the number of iterations between each exported frame) is just a regular integer, which sometimes results in an integer overflow problem (if the exponent > 30 - i.e. `numIters = 2^30`). This is checked in the code, and it will simply say: "Integer overflow - using maximum numIters exponent of 30..." in the terminal;
* On the subject of `numIters`, I have used a regression scheme to find suitable values for this quantity ("suitable" being ~ 100 exported frames, in this context). If you do not want this behaviour, please comment out/change the first section after the definitions in the `program main` section.

## The `animation.m` file
The other very important file is the `animation.m` one. This script does a lot more than simply showing/exporting the animation of the evolution (unfortunately, in hindsight I would have separated the other functions more).