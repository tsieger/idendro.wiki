# `idendro` Wiki

## Installation

### Installation under Ubuntu

(Tested under Ubuntu 14.04 32-bit and 64-bit)

There are binary images of built for R 3.1.0

**1) install latex (if not installed already)**

latex is needed to build vignettes for R packages. 
Note, however, that building vignettes can be disabled by using the argument `build_vignettes=FALSE` to `install_github`.

```
 sudo apt-get install texinfo
 sudo apt-get install texlive-latex-extra
 sudo apt-get install texlive-fonts-recommended
```
Note: the second line resolves the "/usr/bin/texi2dvi missing" problem. The third line resolves the "Font T1/cmr/m/n/10=ecrm1000 at 10.0pt not loadable: Metric (TFM) file not found" problem.

**2) install Qt, R, and utils**
(taken from https://github.com/ggobi/cranvas/wiki/Installation-under-ubuntu)

(Optional but recommended) Add the CRAN Ubuntu repository to your `/etc/apt/sources.list` file as per the instructions on CRAN.

Then run
```
 sudo apt-get update
 sudo apt-get install libqt4-dev qt4-qmake cmake r-base-dev libcurl4-gnutls-dev
```
which will install all required packages, including current R versions.

Note: the code above installs Qt4. Alternatively, you may want to install 
Qt5 (e.g. from here: http://download.qt-project.org/archive/qt/)

**3) install `qtbase`**

In case you have Qt4 installed:

```
 ## use devtools to install other dependencies from GitHub
 if (!require('devtools')) install.packages('devtools')  # needs Curl for RCurl
 library(devtools)
 ## On Ubuntu or Mac, it takes a few minutes to install qtbase, but you do not need to reinstall it every time
 ## WINDOWS users, please do NOT run the next line!
 install_github('qtbase', 'ggobi', ref='qt4')
```
 
In case you have Qt5 installed:

* download `qtbase` from github (https://github.com/ggobi/qtbase/archive/master.zip) 
* unzip the `master.zip` archive (`qtbase-master` directory gets created)
* rename the directory `qtbase-master` to `qtbase`: `mv qtbase-master qtbase`
* build `qtbase` (on 32-bit system):
```
 LD_LIBRARY_PATH=<path to Qt5>/5.x/gcc/lib CMAKE_PREFIX_PATH=<path to Qt5>/5.x/gcc R CMD INSTALL qtbase
```
* build `qtbase` (on 64-bit system):
```
 LD_LIBRARY_PATH=<path to Qt5>/5.x/gcc_64/lib CMAKE_PREFIX_PATH=<path to Qt5>/5.x/gcc_64 R CMD INSTALL qtbase
```

Note: if you have more versions of Qt5 installed, you may want to temporarily remove the version(s) you are not building against, such that `qtbase` does not accidentally link against these.

**4) install `qtpaint`**

In case you have Qt4 installed:
```
 install_github('qtpaint', 'ggobi', ref='5a2a5829499526ca629d95ab13090d609695ad91')
```

In case you have Qt5 installed:
```
 install_github('qtpaint', 'ggobi')
```

**5) install `cranvas` (and its dependencies)**

```
 install.packages(c('scales', 'tourr', 'objectSignals', 'objectProperties', 'plumbr','SearchTrees')) # install scales from CRAN
 pkgs <- list(hadley = c('productplots', 'densityvis'))
 for (repo in names(pkgs)) {
   for (pkg in pkgs[[repo]]) install_github(pkg, repo)
 }
 ## and finally cranvas:
 install_github('cranvas', 'ggobi', args="--no-multiarch")
```

**6) install `idendro`**

```
 install_github('idendro', 'tsieger', args="--no-multiarch")
```

### Installation under Fedora
### Installation under Mac OS X


![Alt attribute text Here](wiki/images/Rplot.png)





