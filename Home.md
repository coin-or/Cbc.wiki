
## Introduction

Cbc (*C*oin-or *b*ranch and *c*ut) is an open-source mixed integer programming solver written in C++. It can be used as a callable library or using a stand-alone executable. It can be called through AMPL (natively), GAMS (using the links provided by the [Optimization Services](http://projects.coin-or.org/OS/wiki) and [GAMSlinks](http://projects.coin-or.org/GAMSlinks/wiki) projects), MPL (through the [CoinMP](http://projects.coin-or.org/CoinMP/wiki) project), AIMMS (through the [AIMMSlinks](http://projects.coin-or.org/AIMMSlinks/wiki) project), [PuLP](https://projects.coin-or.org/PuLP), [CMPL](https://projects.coin-or.org/Cmpl),  [OpenSolver for Excel](http://opensolver.org), [JuMP](https://github.com/JuliaOpt/JuMP.jl), or [MiniZinc](http://www.minizinc.org/).

Cbc links to a number of other COIN projects for additional functionality, including:
 * [Clp](http://projects.coin-or.org/Clp/wiki) (the default solver for LP relaxations)
 * [Cgl](http://projects.coin-or.org/Cgl/wiki) (for cut generation) 
 * [CoinUtils](http://projects.coin-or.org/CoinUtils/wiki) (for reading input files and various utilities)
For more information on supported platforms, links to dependent projects, current version, and more, click [here](http://www.coin-or.org/projects/Cbc.xml)

Cbc is developed by [John Forrest](http://www.fastercoin.com), now retired from IBM Research. The project is currently managed by John Forrest, [Ted Ralphs](http://coral.ie.lehigh.edu/~ted/), and the rest of the [CbcTeam Cbc team].


## Latest Releases

 * The latest stable version of Cbc is ![](htdocs:Cbc-latest-stable.png).
 * The latest release version of Cbc is ![](htdocs:Cbc-latest-release.png).
 * Click [here](https://projects.coin-or.org/Cbc/log/) to see the current change log.


## Supported Platforms

 * GNU/Linux (gcc, 32- and 64-bit)
 * Microsoft Windows
    * CYGWIN (w/ gcc and cl compilers, 32- and 64-bit)
    * MinGW (w/ gcc and cl compilers, 32- and 64-bit)
    * Visual C++
 * Mac OSX (gcc and clang)


## Testing Status

Travis-CI (OS X and Linux) 


![https://travis-ci.org/coin-or/Cbc](https://travis-ci.org/coin-or/Cbc.svg?branch=master) 


Appveyor (Windows) 
 

![https://ci.appveyor.com/project/tkralphs/cbc](https://ci.appveyor.com/api/projects/status/l2hwifsxwhswng8y/branch/master?svg=true)




## Cite

![https://zenodo.org/badge/latestdoi/30382416](https://zenodo.org/badge/30382416.svg)


## Download and Install

Binaries available from [Bintray](https://bintray.com/coin-or/download/Cbc/): 
![https://bintray.com/coin-or/download/Cbc/2.9/link](https://api.bintray.com/packages/coin-or/download/Cbc/images/download.svg?version=2.9)


 * *Linux*: On !Debian/Ubuntu, Cbc is available in the package `coinor-cbc` and can be installed with apt. On Fedora, Cbc is available in the package `coin-or-Cbc`. Pre-compiled binaries are also available as part of the [COIN-OR Optimization Suite](http://www.coin-or.org/download/binary/CoinAll).
 * *Windows*: The easiest way to get Cbc on Windows is to download the Windows installer for the [COIN Optimization Suite](http://www.coin-or.org/download/binary/CoinAll), which provides Visual Studio compatible libraries and binaries. Binary archives are also available from [Bintray](https://bintray.com/coin-or/download/Cbc/).
 * *OS X*: The easiest way to get Cbc on OSX is through Homebrew 
   * `brew tap coin-or-tools/coinor`
   * `brew install cbc`
 * AMPL also provides stand-alone provides [Cbc executables](http://ampl.com/products/solvers/open-source/#cbc) that can be used with (or without) AMPL.
 * The [GAMS](http://www.gams.com) distribution includes Cbc.
Due to license incompatibilities, pre-compiled binaries lack some functionality. If binaries are not available for your platform for the latest version and you would like to request them to be built and posted, feel free to let us know on the mailing list.

*Source code* can be obtained either by

 * Downloading a snapshot of the source code for the latest release version of Cbc from the [Cbc source code download page](http://www.coin-or.org/download/source/Cbc), or
 * Checking out the latest stable source using a subversion client.
 * Checking out the code from [Github](https://github.com/coin-or/Cbc)

The recommended method is to use subversion because it makes it easier to obtain updates. Below are some quick start guides for building on common platforms. *More detailed build instructions are [BuildAndInstall here].*

*Quick Start Guide for Unix-like Environments*

In a Unix-like environment (such as Linux or CYGWIN), the following commands may be used to obtain and build Cbc from source using either SVN or git in most cases. For SVN, do
```
svn checkout https://projects.coin-or.org/svn/Cbc/releases/2.9.8 Cbc-2.9.8
cd Cbc-2.9.8
```
For git do 
```
git clone --branch=stable/2.9 https://github.com/coin-or/Cbc Cbc-2.9
cd Cbc-2.9
git clone --branch=stable/0.8 https://github.com/coin-or-tools/BuildTools/
BuildTools/get.dependencies fetch
```
Finally, do
```
./configure
make
make install
```
Optionally, once could also execute `make test` to run Cbc's unit test. 

*Quick Start Guide for Microsoft Visual C++ Users*

For Microsoft Visual C++ users, there are project files for version 10 available in the MSVisualStudio directory. First, obtain the source code using either a Windows subversion client (see the [COIN-OR FAQ](http://www.coin-or.org/faqs.html#q4)) or download a snapshot. In MSVC++ Version 10, open the solution file (this should be converted to whatever version of MSVC+ you are using) and build the Cbc project. The code should build out of the box with default settings. 

It is also possible to build Cbc with the Visual Studio compiler from the command line using the procedure for Unix-like environments, using the Msys2 shell or CYGWIN. This is the recommended and best-supported way of building Cbc in Windows from source.

If you want to build a *parallel version* of CBC using Visual Studio you can following instructions: (thanks to Tobias Stengel and Alexis Guigue).

Assumptions:

- A VS solution with all necessary projects (libCbc, libClp, libCbcSolver, libCgl, libCoinUtils, libOsi, libOsiCbc, libOsiClp). The project files can be found inside the "MSVisualStudio" folders.

Steps (based on VS 2013):

1. for each of the lib* projects do:

   add "CBC_THREAD" under Properties -> Configuration Properties -> C/C++ -> Preprocessor -> Preprocessor Definitions (a subset of the lib* projects may be sufficient, but it doesn't hurt to do it for all)

2. Link against a pthreads library. [PThreadsWin32](https://www.sourceware.org/pthreads-win32/)  works (even in 64 bits systems) and is distributed under the LGPL. If you decide to use the precompiled binaries: both pthreadVC2.^[#noteVS note]^ and pthreadVS2.^[#noteVS note]^ seem to work. Otherwise: third party VS project files for pthreads4win can be found on github.

[=#noteVS Note:]  if you use C++/Cli, make sure that no callback (eventHandlers, custom cut generators, custom heuristics, ...) contains managed code. Otherwise your code will crash at runtime with AssembyNotFoundExceptions inside the native threads created by Cbc. Even if not, problems with the GC are likely.

3. If you link statically against pthreads4win, you have to define PTW32_STATIC_LIB when building your program/Cbc (e.g. via Properties -> C/C++/Preprocessor ->  Preprocessor Definitions) AND - only if you build pthreads yourself - when building pthreads. Linking pthreads dynamically works without additional preprocessor definitions.

4. pass "-threads" "yourNumber" to CbcMain1


## Documentation

 * See the current [README](https://projects.coin-or.org/Cbc/browser/trunk/Cbc/README) and [INSTALL](https://projects.coin-or.org/Cbc/browser/trunk/Cbc/INSTALL) files to get started quickly.
 * [User's Guide](http://www.coin-or.org/Cbc/index.html) ([single page format](http://www.coin-or.org/Cbc/cbcuserguide.html))
 * [Cbc command-line guide](https://projects.coin-or.org/CoinBinary/export/1059/OptimizationSuite/trunk/Installer/files/doc/cbcCommandLine.pdf)
 * [Cbc html documentation](http://www.coin-or.org/Doxygen/Cbc/hierarchy.html)
 * [FAQ (Frequently Asked Questions)](./FAQ)
 * [ Lessons from the trenches](./FYI)
 * Source code [examples](../tree/master/trunk/Cbc/examples)
 * [Success Stories](./SuccessStories)
 * [Cbc Papers](./CbcPapers)
 * [Cbc undocumented features](./cbc_undocumented).
 * [Setting up a Visual Studio project to use CBC](./VSSetup)


## `Doxygen` Documentation

If you have `Doxygen` available, you can build the html documentation by typing

 `make doxydoc` 

in the source directory after building with the autotools in any *nix environment.
After making the documentation, open the file `doxydoc/html/index.html` with a browser.
Note that this creates the documentation for the entire `Cbc` 
package (including dependencies). If you prefer to generate the documentation only for a subset 
of these projects, you can edit the file `doxydoc/doxygen.conf` to exclude directories 
(using the `EXCLUDE` variable, for example).

If `Doxygen` is not available, you can use the link to the `Cbc` html documentation listed above.


## News

February 27, 2019
 * Cbc [2.10.0](https://projects.coin-or.org/Cbc/browser/releases/2.10.0) has been released.
   * Improved handling of SOS, starting point, and symmetries
   * Improved performance of primal heuristics regarding the handling of
     implicit integer variables
   * Mini-B&B is now disabled when solving with multiple threads
   * Changed default value for zero half cuts parameter from off to ifmove
   * Added CbcModel::postProcessedSolver() to obtained LP after presolve
   * New option "PrepNames" to indicate whether column names should be
     kept in the pre-processed model
   * New option "sosPrioritize" to determine how to prioritize SOS
   * Added new event "generatedCuts"
   * CbcSolver can now read compressed .lp files (GZIP, BZIP2)
   * New functions in the C interface: Cbc_readLp, Cbc_writeLp,
     Cbc_addCol, Cbc_addRow, Cbc_getNumIntegers, Cbc_bestSolution,
     Cbc_getObjValue, Cbc_getRowNz, Cbc_getRowIndices, Cbc_getRowCoeffs,
     Cbc_getRowRHS, Cbc_getRowSense, Cbc_getColNz, Cbc_getColIndices,
     Cbc_getColCoeffs, Cbc_getReducedCost, Cbc_numberSavedSolutions,
     Cbc_savedSolution, Cbc_savedSolutionObj, Cbc_setMIPStart,
     Cbc_setMIPStartI, Cbc_addCutCallback, Osi_getNumCols, Osi_getColName,
     Osi_getColLower, Osi_getColUpper, Osi_isInteger, Osi_getNumRows,
     Osi_getRowNz, Osi_getRowIndices, Osi_getRowCoeffs, Osi_getRowRHS,
     Osi_getRowSense, Osi_getColSolution, OsiCuts_addRowCut,
     Cbc_getAllowableGap, Cbc_setAllowableGap, Cbc_getAllowableFractionGap,
     Cbc_setAllowableFractionGap, Cbc_getAllowablePercentageGap,
     Cbc_setAllowablePercentageGap, Cbc_getCutoff, Cbc_setCutoff,
     Cbc_getMaximumNodes, Cbc_setMaximumNodes, Cbc_getMaximumSolutions,
     Cbc_setMaximumSolutions, Cbc_getLogLevel, Cbc_setLogLevel,
     Cbc_getMaximumSeconds, Cbc_setMaximumSeconds
   * New action "guess" checks properties of the model to decide the best
     parameters for solving the LP relaxation.
   * New example inc.cpp to illustrate solution callback
   * New example driver5.cpp to illustrate user-defined branching rule
   * New example clpdriver.cpp to illustrate use of ClpEventHandler
   * Added support for using OsiHiGHS with CbcGeneric
   * Added MSVC 14 project files
   * Bugfixes

June 12, 2017
 * Cbc [2.9.9](https://projects.coin-or.org/Cbc/browser/releases/2.9.9) has been released.
   * Fixes for SOS2
   * Updates to mipstart
   * Switching to new build system
   * Updates for CI

February 26, 2016
 * Cbc [2.9.8](https://projects.coin-or.org/Cbc/browser/releases/2.9.8) has been released.
   * Update to most current releases of dependencies
   * Small bug fixes
   * Add support for automatic build and test with Travis and Appveyor
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.9.8&new_path=%2Freleases%2F2.9.7) to see changes from release [2.9.7](https://projects.coin-or.org/Cbc/browser/releases/2.9.7)

October 9, 2015
 * Cbc [2.9.7](https://projects.coin-or.org/Cbc/browser/releases/2.9.7) has been released.
   * Small bug fixes
   * Added option to line buffer output
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.9.7&new_path=%2Freleases%2F2.9.6) to see changes from release [2.9.6](https://projects.coin-or.org/Cbc/browser/releases/2.9.6)

September 22, 2015
 * Cbc [2.9.6](https://projects.coin-or.org/Cbc/browser/releases/2.9.6) has been released.
   * Small bug fixes
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.9.6&new_path=%2Freleases%2F2.9.5) to see changes from release [2.9.5](https://projects.coin-or.org/Cbc/browser/releases/2.9.5)

June 2, 2015
 * Cbc [2.9.5](https://projects.coin-or.org/Cbc/browser/releases/2.9.5) has been released.
   * Small bug fixes
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.9.5&new_path=%2Freleases%2F2.9.4) to see changes from release [2.9.4](https://projects.coin-or.org/Cbc/browser/releases/2.9.4)

March 30, 2015
 * Cbc [2.9.4](https://projects.coin-or.org/Cbc/browser/releases/2.9.4) has been released.
   * Small fixes for stability
   * Fixes to Doxygen documentation generation
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.9.4&new_path=%2Freleases%2F2.9.3) to see changes from release [2.9.3](https://projects.coin-or.org/Cbc/browser/releases/2.9.3)

March 7, 2015
 * Cbc [2.9.3](https://projects.coin-or.org/Cbc/browser/releases/2.9.3) has been released.
   * Small fixes for stability
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.9.3&new_path=%2Freleases%2F2.9.2) to see changes from release [2.9.2](https://projects.coin-or.org/Cbc/browser/releases/2.9.2)

February 9, 2015

 * Cbc [2.9.2](https://projects.coin-or.org/Cbc/browser/releases/2.9.2) has been released.
   * Fix for proper installation with `DESTDIR`
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.9.2&new_path=%2Freleases%2F2.9.1) to see changes from release [2.9.1](https://projects.coin-or.org/Cbc/browser/releases/2.9.1)

February 7, 2015

 * Cbc [2.9.1](https://projects.coin-or.org/Cbc/browser/releases/2.9.1) has been released.
   * Fix for dependency linking
   * Minor bug fixes
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.9.0&new_path=%2Freleases%2F2.9.1) to see changes from release [2.9.0](https://projects.coin-or.org/Cbc/browser/releases/2.9.0)

January 18, 2015

 * Cbc [2.9.0](https://projects.coin-or.org/Cbc/browser/releases/2.9.0) has been released.
   * Introduced specialized branching methods for dealing with "big Ms".
   * Introduced new methods for dealing with symmetry (requires installation of [nauty](http://pallini.di.uniroma1.it/))
   * Introduction of conflict cuts (off by default, turn on with `-constraint conflict`)
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.13&new_path=%2Freleases%2F2.9.0) to see changes from release [2.8.13](https://projects.coin-or.org/Cbc/browser/releases/2.8.13)

January 18, 2015

 * Cbc [2.8.13](https://projects.coin-or.org/Cbc/browser/releases/2.8.13) has been released.
   * Improved message handling
   * Miscellaneous bug fixes.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.12&new_path=%2Freleases%2F2.8.13) to see changes from release [2.8.13](https://projects.coin-or.org/Cbc/browser/releases/2.8.13)

August 27, 2014

 * Cbc [2.8.12](https://projects.coin-or.org/Cbc/browser/releases/2.8.12) has been released.
   * Update for dependencies.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.11&new_path=%2Freleases%2F2.8.12) to see changes from release [2.8.12](https://projects.coin-or.org/Cbc/browser/releases/2.8.12)

August 24, 2014

 * Cbc [2.8.11](https://projects.coin-or.org/Cbc/browser/releases/2.8.11) has been released.
   * Major overhaul of C interface
   * Fixes to SOS
   * Miscellaneous bug fixes
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.10&new_path=%2Freleases%2F2.8.11) to see changes from release [2.8.11](https://projects.coin-or.org/Cbc/browser/releases/2.8.11)

July 4, 2014

 * Cbc [2.8.10](https://projects.coin-or.org/Cbc/browser/releases/2.8.10) has been released.
   * More changes related to thread safety.
   * Fix bug in build system with Visual Studio compiler.
   * Miscellaneous bug fixes.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.9&new_path=%2Freleases%2F2.8.10) to see changes from release [2.8.10](https://projects.coin-or.org/Cbc/browser/releases/2.8.10)

April 14, 2014

 * Cbc [2.8.9](https://projects.coin-or.org/Cbc/browser/releases/2.8.9) has been released.
   * Attempt to make Cbc thread safe.
   * Add parallel examples.
   * Add CbcSolverUsefulInfo.
   * Bug fixes.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.8&new_path=%2Freleases%2F2.8.9) to see changes from release [2.8.8](https://projects.coin-or.org/Cbc/browser/releases/2.8.8)

December 26, 2013

 * Cbc [2.8.8](https://projects.coin-or.org/Cbc/browser/releases/2.8.8) has been released.
   * Added example to show how to use Cbc with installed libraries in MSVC++
   * Fixed inconsistency in addition of libCbcSolver to dependencies in `cbc_addlibs.txt`.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.7&new_path=%2Freleases%2F2.8.8) to see changes from release [2.8.7](https://projects.coin-or.org/Cbc/browser/releases/2.8.7)

November 23, 2013

 * Cbc [2.8.7](https://projects.coin-or.org/Cbc/browser/releases/2.8.7) has been released.
   * Changed so that Doxygen builds LaTex
   * Fixes for build system
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.6&new_path=%2Freleases%2F2.8.7) to see changes from release [2.8.6](https://projects.coin-or.org/Cbc/browser/releases/2.8.6)

November 14, 2013

 * Cbc [2.8.6](https://projects.coin-or.org/Cbc/browser/releases/2.8.6) has been released.
   * Added option to explicitly link dependencies to comply with packaging  requirements on Fedora and Debian, as well as allow building of MinGW DLLs.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.5&new_path=%2Freleases%2F2.8.6) to see changes from release [2.8.5](https://projects.coin-or.org/Cbc/browser/releases/2.8.5)

October 15, 2013

 * Cbc [2.8.5](https://projects.coin-or.org/Cbc/browser/releases/2.8.5) has been released.
  * Minor fixes to build system
  * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.5&new_path=%2Freleases%2F2.8.4) to see changes from release [2.8.4](https://projects.coin-or.org/Cbc/browser/releases/2.8.4)

September 13, 2013

 * Cbc [2.8.4](https://projects.coin-or.org/Cbc/browser/releases/2.8.4) has been released.
   * Small bug fixes
   * Upgrades to build system
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.3&new_path=%2Freleases%2F2.8.4) to see changes from release [2.8.3](https://projects.coin-or.org/Cbc/browser/releases/2.8.3)

July 16, 2013

 * Cbc [2.8.3](https://projects.coin-or.org/Cbc/browser/releases/2.8.3) has been released.
   * Fix for handling SOS.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.2&new_path=%2Freleases%2F2.8.3) to see changes from release [2.8.2](https://projects.coin-or.org/Cbc/browser/releases/2.8.2)


June 14, 2013

 * Cbc [2.8.2](https://projects.coin-or.org/Cbc/browser/releases/2.8.2) has been released.
   * Fixed recognition of Glpk source in main configure.
   * Minor bug fixes in CoinUtils, Clp, and Cbc.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.1&new_path=%2Freleases%2F2.8.2) to see changes from release [2.8.1](https://projects.coin-or.org/Cbc/browser/releases/2.8.1)

April 26, 2013

 * Cbc [2.8.1](https://projects.coin-or.org/Cbc/browser/releases/2.8.1) has been released.
   * Minor bug fixes
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.8.0&new_path=%2Freleases%2F2.8.1) to see changes from release [2.8.0](https://projects.coin-or.org/Cbc/browser/releases/2.8.0)

April 10, 2013

 * Cbc [2.8.0](https://projects.coin-or.org/Cbc/browser/releases/2.8.0) has been released.
   * Introduced **new secondaryStatus** 8 to indicate that solving stopped due to an iteration limit.
   * **Solution pool** is now accessible via the command line and the CbcMain* interface.
   * New **mipstart option** to read an initial feasible solution from a file.
     Only values for discrete variables need to be provided.
   * Added **Proximity Search heuristic** by Fischetti and Monaci (off by default):

     The simplest way to switch it on using stand-alone version is "-proximity on".

     Proximity Search is the new "No-Neighborhood Search" 0-1 MIP refinement heuristic recently proposed by 
     Fischetti and Monaci (2012). The idea is to define a sub-MIP without additional constraints but with a 
     modified objective function intended to attract the search in the proximity of the incumbent. The approach 
     works well for 0-1 MIPs whose solution landscape is not too irregular (meaning the there is reasonable 
     probability of finding an improved solution by flipping a small number of binary variables), in particular 
     when it is applied to the first heuristic solutions found at the root node.
   * An implementation of **Zero-Half-Cuts** by Alberto Caprara is now available.

     By default, these cuts are off.  To use add to your command line -zerohalfCuts root (or other options) or just -zero.
     So far, they may help only on a small subset of problems and may need some tuning.

     The implementation of these cuts is described in

     G.`` Andreello, A. Caprara, and M. Fischetti

     "Embedding Cuts in a Branch and Cut Framework: a Computational Study with {0,1/2}-Cuts"

     INFORMS Journal on Computing 19(2), 229-238, 2007

     http://dx.doi.org/10.1287/ijoc.1050.0162
   * An alternative implementation of a **reduce and split cut generator** by Giacomo Nannicini is now available.
     By default, these cuts are off.  To use add to your command line -reduce2AndSplitCuts root (or other options).

     The implementation of these cuts is described in

     G.`` Cornuejols and G. Nannicini

     "Practical strategies for generating rank-1 split cuts in mixed-integer linear programming"

     Mathematical Programming Computation 3(4), 281-318, 2011

     http://dx.doi.org/10.1007/s12532-011-0028-6
   * An alternative robust implementation of a **Gomory cut generator** by Giacomo Nannicini is now available.

     By default, these cuts are off.  To use add to your command line -GMI root (or other options).

     The implementation of these cuts is described in

     G.`` Cornuejols, F. Margot, and G. Nannicini

     "On the safety of Gomory cut generators"

     http://faculty.sutd.edu.sg/~nannicini/index.php?page=publications
   * To encourage the use of some of the more exotic/expensive cut generators a **parameter -slowcutpasses** has been added.

     The idea is that the code does these cuts just a few times - less than the more usual cuts.  The default is 10.
     The cut generators identified by "may be slow" at present are just Lift and project and !ReduceAndSplit (both versions).
   * Allow **initialization of random seed** by user.  Pseudo-random numbers are used in Cbc and Clp.  In Clp they
     are used to break ties in degenerate problems, while in Cbc heuristics such as the Feasibility Pump use them   
     to decide whether to round up or down.  So if a different pseudo-random seed is given to Clp then you may get
     a different continuous optimum and so different cuts and heuristic solutions. This can be switched on by 
     setting randomSeed for Clp and/or randomCbcSeed for Cbc.  The special value of 0 tells code to use time of day
     for initial seed.
   * Building on this idea, Andrea Lodi, Matteo Fischetti, Michele Monaci, Domenico Salvagnin, Yuji Shinano, and Andrea Tramontani
     suggest that this idea be improved by **running at the root node with multiple copies** of solver, each
     with its own different seed and then passing in the solutions and cuts so that the main solver has a richer
     set of solutions and possibly stronger cuts.  This is switched on by setting -multipleRootPasses.  These can also
     be done in parallel.
   * Few **changes to presolve** for special variables and badly scaled problems (in CoinUtils).
   * New option -extraVariables <number> which switches on a trivial re-formulation that introduces extra integer variables
     to **group together variables with same cost**.
   * For some problems, cut generators and general branching work better if the problem would be infeasible if the cost is too high.
     If the new option -constraintFromCutoff is set, the **objective function is added as a constraint** which rhs is set to the current
     cutoff value (objective value of best known solution).
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.7.8&new_path=%2Freleases%2F2.8.0) to see changes from release [2.7.8](https://projects.coin-or.org/Cbc/browser/releases/2.7.8)

[ArchivedNews Archived News]


## Project Links

 * [COIN-OR Initiative](http://www.coin-or.org/)
 * [Cbc mailing list](http://list.coin-or.org/mailman/listinfo/cbc)
 * [Half-baked ideas](./FutureProjects)
 * [Report a bug](http://projects.coin-or.org/Cbc/newticket)
 
