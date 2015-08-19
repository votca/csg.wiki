# Introduction #
The build system of the manual is bit complicated, feel free to improve it.

# Building the manual #
Install LaTeX and the [TikZ](http://sourceforge.net/projects/pgf/) package, first. Then you can do:
```
./build.sh csg-manual
```
or manually
```
git clone https://github.com/votca/csg-manual.git csg-manual
cd csg-manual
source /path/to/votca/bin/VOTCARC.bash
make
```

# Contributing a change #
If you have not done it already, checkout the manual and go there:
```
git clone https://github.com/votca/csg-manual.git csg-manual
cd csg-manual
```
Change the important tex files and have a look at your changes with `git diff`.

Commit your change and create a patch out of it:
```
git commit
git format-patch HEAD^
```
Send the patch to devs@votca.org