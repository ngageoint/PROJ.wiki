<h2>PROJ</h2>

* [Download](https://github.com/OSGeo/PROJ/releases) and build the PROJ release
* [Compile](https://proj.org/en/9.2/install.html#compilation-and-installation-from-source-code) PROJ (install not required)
* Grab the following generated files from the build for setting up the CocoaPods release branch
  * `data/proj.db`
  * `src/proj_config.h`

<h2>Setup</h2>

* Sync the fork with [OSGeo/PROJ](https://github.com/OSGeo/PROJ)
* Go to the desired [release](https://github.com/OSGeo/PROJ/releases) tag
* Create a new branch on the fork from the release tag commit
  * `branch_name` potentially as `x.x.x_release` to be used for `x.x.x` release/tag and `x.x.x.x` patch releases/tags as needed
  * `git branch branch_name <commit-hash>`
  * `git push origin branch_name`
* Update the branch with additional [files and changes](#files-and-changes)
* Test using `lint` locally (starting with PROJ-include)
* Create a [release](https://github.com/ngageoint/PROJ/releases) to match the PROJ release (`x.x.x` or `x.x.x.x` for patch releases)
* Test using `lint spec`
* Deploy to trunk

<h3>Files and Changes</h3>

[Changes For CocoaPods](https://github.com/ngageoint/PROJ/compare/a05a9e2...9.4.0) on the new branch

* [src/proj_config.h](https://github.com/ngageoint/PROJ/blob/9.4.0/src/proj_config.h) - [PROJ](#proj) generated file
* [proj.db](https://github.com/ngageoint/PROJ/blob/9.4.0/proj.db) - [PROJ](#proj) generated database
* [PROJ-include.podspec](https://github.com/ngageoint/PROJ/blob/9.4.0/PROJ-include.podspec) - Custom Podspec to release the PROJ-include Pod
  * update version
* [PROJ.podspec](https://github.com/ngageoint/PROJ/blob/9.4.0/PROJ.podspec) - Custom Podspec to release the PROJ Pod
  * update version and PROJ-include dependency version
* Currently have to flatten the source by removing all sub directories from include statements
  * e.g. `#include "proj/util.hpp"` -> `#include "util.hpp"`
* Remove `/src/proj_config.h` from `.gitignore` so it can be committed

<h2>Build & Deploy</h2>

<h3>PROJ-include</h3>

[CocoaPod Specs](https://github.com/CocoaPods/Specs/tree/master/Specs/6/9/7/PROJ-include)

lint locally:

`pod lib lint PROJ-include.podspec`

lint release:

`pod spec lint PROJ-include.podspec`

deploy to trunk:

`pod trunk push PROJ-include.podspec`

<h3>PROJ</h3>

[CocoaPod Specs](https://github.com/CocoaPods/Specs/tree/master/Specs/d/d/7/PROJ)

lint locally:

`pod lib lint PROJ.podspec --use-libraries --allow-warnings`

lint release:

`pod spec lint PROJ.podspec --use-libraries --allow-warnings`

deploy to trunk:

`pod trunk push PROJ.podspec --use-libraries --allow-warnings`

<h2>PROJ-LibTIFF</h2>

CocoaPods version of PROJ built with LibTiff by [Alex Bejan](https://github.com/alexbejann)

[PROJ](https://github.com/alexbejann/PROJ)
* [Releases](https://github.com/alexbejann/PROJ/releases)
* [Wiki](https://github.com/alexbejann/PROJ/wiki/CocoaPods)
* [CocoaPod Specs](https://github.com/CocoaPods/Specs/tree/master/Specs/d/2/0/PROJ-LibTIFF)

[LibTIFF](https://github.com/alexbejann/libtiff)
* [Releases](https://github.com/alexbejann/libtiff/releases)
* [Wiki](https://github.com/alexbejann/libtiff/wiki/CocoaPods)
* [CocoaPod Specs](https://github.com/CocoaPods/Specs/tree/master/Specs/1/9/2/libtiff)