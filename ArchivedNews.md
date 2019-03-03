
 November 21, 2012

 * Cbc [2.7.8](https://projects.coin-or.org/Cbc/browser/releases/2.7.8) has been released.
   * Change message when LP simplex iteration limit is hit from "Exiting on maximum nodes" to "Exiting on maximum number of iterations".
   * Fix for using overlapping SOS.
   * Fixes in buildsystem.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.7.7&new_path=%2Freleases%2F2.7.8) to see changes from release [2.7.7](https://projects.coin-or.org/Cbc/browser/releases/2.7.7)

June 7, 2012

 * Cbc [2.7.7](https://projects.coin-or.org/Cbc/browser/releases/2.7.7) has been released.
   * Fix to report interruption on user event if SIGINT is received by CbcSolver.

     `model->status()` should now be 5 if this event happened.

     Added method CbcModel::sayEventHappened() to make cbc stop due to an 'user event'.
   * Other minor fixes.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.7.6&old=1788&new_path=%2Freleases%2F2.7.7&new=1788) to see changes from release [2.7.6](https://projects.coin-or.org/Cbc/browser/releases/2.7.6)

February 10, 2012

 * Cbc [2.7.6](https://projects.coin-or.org/Cbc/browser/releases/2.7.6) has been released.
   * Fixes to build system.
   * Other minor fixes.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.7.5&old=1768&new_path=%2Freleases%2F2.7.6&new=1768) to see changes from release [2.7.5](https://projects.coin-or.org/Cbc/browser/releases/2.7.5)

November 3, 2011

 * Cbc [2.7.5](https://projects.coin-or.org/Cbc/browser/releases/2.7.5) has been released.
   * Fixes to get AMPL interface working again.
   * More fixes to MSVC++ files.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.7.4&old=1768&new_path=%2Freleases%2F2.7.5&new=1768) to see changes from release [2.7.4](https://projects.coin-or.org/Cbc/browser/releases/2.7.4)

October 22, 2011

 * Cbc [2.7.4](https://projects.coin-or.org/Cbc/browser/releases/2.7.4) has been released.
   * Minor bug fixes
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.7.3&old=1759&new_path=%2Freleases%2F2.7.4&new=1759) to see changes from release [2.7.3](https://projects.coin-or.org/Cbc/browser/releases/2.7.3)

October 16, 2011

 * Cbc [2.7.3](https://projects.coin-or.org/Cbc/browser/releases/2.7.3) has been released.
   * Minor bug fixes
   * Fixes to MSVC++ files
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.7.2&old=1759&new_path=%2Freleases%2F2.7.3&new=1759) to see changes from release [2.7.2](https://projects.coin-or.org/Cbc/browser/releases/2.7.2)

September 20, 2011

 * Cbc [2.7.2](https://projects.coin-or.org/Cbc/browser/releases/2.7.2) has been released.
   * Allow row/column names for GMPL models
   * Added `CbcModel::haveMultiThreadSupport()` to indicate whether Cbc library has been compiled with multithread support
   * Added `CbcModel::waitingForMiniBranchAndBound()` to indicate whether sub-MIP heuristic is currently running
   * Cbc shell should work with readline if configured with `--enable-gnu-packages`
   * Support for compressed input files (.gz, .bz2) is now enabled by default
   * Fix problems with relative gap tolerance > 100% and further bugs
   * Fixes for MSVC++ Version 9 files
   * Minor fixes in buildsystem; update to BuildTools 0.7.1
   * Click [here](https://projects.coin-or.org/Cbc/changeset?reponame=&new=1728%40stable&old=1701%40stable) to see changes from release [2.7.1](https://projects.coin-or.org/Cbc/browser/releases/2.7.1)

July 22, 2011

 * Cbc [2.7.1](https://projects.coin-or.org/Cbc/browser/releases/2.7.1) has been released.
   * Fixes for MSVC++ Version 10 files
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Freleases%2F2.7.0&old=1704&new_path=%2Freleases%2F2.7.1&new=1704) to see changes from release [2.7.0](https://projects.coin-or.org/Cbc/browser/releases/2.7.0)

July 18, 2011

 * Cbc [2.7.0](https://projects.coin-or.org/Cbc/browser/releases/2.7.0) has been released.
   * License has been changed to the EPL.
   * Support for MSVC++ version 10 added.
   * Support for [BuildTools](https://projects.coin-or.org/BuildTools/) version [0.7](https://projects.coin-or.org/BuildTools/browser/stable/0.7) to incorporate recent enhancements, including proper library versioning in Linux, prohibiting installation of private headers, etc.
   * Updating externals to new stable versions of dependent projects.
   * Improvements to heuristics.
   * New options for cut generation.
   * Improved reporting of results.
   * Improvements to documentation.
   * Minor bug fixes.

January 4, 2011

 * Cbc stable version [2.7](https://projects.coin-or.org/Cbc/browser/stable/2.7) was created.
   * Click [here](https://projects.coin-or.org/Cbc/changeset?old_path=%2Fstable%2F2.6&old=1689&new_path=%2Fstable%2F2.7&new=1689) to see the differences from version 2.6.

