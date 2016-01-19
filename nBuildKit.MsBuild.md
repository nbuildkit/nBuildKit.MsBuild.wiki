nBuildKit.MsBuild can be used by importing the NuGet package in the global `packages.config`, adding a `settings.props` and a `nbuildkit.msbuild`. In order to get these files you can either:
* Grab the files from the [samples directory](https://github.com/pvandervelde/nBuildKit/tree/master/src/msbuild/samples) in the nBuildKit repository
* Grab the `nBuildKit.msbuild` script, place it in the project directory, rename it suitably, and execute the following command line `msbuild myproject.msbuild /t:init /p:ProductName=MyProduct /p:CompanyName=MyName`. This will download the required files and configure an initial version of the `settings.props` file.

Update the settings file and you should be able to build your solution and get a complete build out of it.

Some example projects can be found in the [example](https://github.com/pvandervelde/nBuildKit/tree/master/examples/msbuild) directory of the nBuildKit repository.

## Requirements

The `nBuildKit` package makes the following assumptions:

* There is an installation of the command line version of NuGet available for use during the build process. This may be either be found via the PATH environment variable or may be found via the path value provided in the `settings.props` file.
* Certain tasks cannot be skipped
 * Workspace preparation - Cleans out the `build` directory
 * Gather version information - Collects information about the current version and stores it in a temporary file to be used by the rest of the build. Current options are to use a MsBuild version file or to use the GitHubFlowVersion application.
* Certain tasks require certain applications / packages to be available. These are:
 * Release notes are gathered via [GitReleaseNotes](https://github.com/GitTools/GitReleaseNotes)
 * Version numbers are either gathered via a `version.xml` msbuild file, via [GitVersion](https://github.com/ParticularLabs/GitVersion), or via [GitHubFlowVersion](https://github.com/JakeGinnivan/GitHubFlowVersion)
 * [CCM](http://www.blunck.se/ccm.html)
 * [SourceMonitor](http://www.campwoodsw.com/sourcemonitor.html)
 * Binaries --> should be able to build with MsBuild, hence all tasks need to be available
 * [Moma](http://www.mono-project.com/docs/tools+libraries/tools/moma/)
 * FxCop
 * [Sandcastle](https://github.com/EWSoftware/SHFB) for documentation
* All binaries are dropped in a specific directory (`workspace/build/bin`) at the end of the compilation process.


#### Currently not supported

* Build processes that require more than 1 version number for the binaries, e.g. a project which has two or more artifacts which have distinct version numbers
* Build processes that drop the binaries for each project in their own folders, e.g. the standard way visual studio handles multi-project solutions


### Installation
* Import the NuGet package as part of the project. Note that it does not need to be imported by a .NET project file as it does not add anything to the projects. Having a packages.config file at the root directory of the repository with the import line for nBuildKit.MsBuild package will work fine.
* From the releases page download the latest nbuildkit.msbuild.samples.zip archive and extract the `settings.props` and `nbuildkit.msbuild` from the ZIP archive and place them in the root directory of the repository.
* Update the `settings.props` file so that it matches your repository and environment. Some examples of updating this file can be found below.
* Start the build by calling

    msbuild nbuildkit.msbuild /t:build

During the build process the `nbuildkit.msbuild` script will first restore any project level NuGet packages, i.e. NuGet packages that are in the `packages.config` file that exists at the root of the workspace. Once that is done the `build.msbuild` file will call the build scripts provided by `nBuildKit`.

### Configuration

* settings.props
* environment variables


### Samples

* Adding to the project
* Setting up settings.props for easy case
* Changing directory structure via settings.props
* Adding additional build scripts to be executed


### Example projects
The following projects use `nBuildKit.MsBuild`

* [nBuildKit](https://github.com/pvandervelde/nBuildKit)