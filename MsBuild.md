nBuildKit provides the following MsBuild packages: 

* __nBuildKit.Msbuild:__ - This package provides scripts used to run a complete build consisting of:
 * Preparation of the workspace
 * Compilation of the sources to binaries
 * Execution of the unit tests
 * Static analysis of the source code
 * Static analysis of the binaries
 * Generation of the API documentation from the XML comments
 * Creation of NuGet packages and ZIP archives 


## nBuildKit.MsBuild
The `nBuildKit.MsBuild` package makes the following assumptions about the layout of the build environment:

* There is a `package.config` file in the same directory as the `build.msbuild` or `deploy.msbuild` main build scripts. The `package.config` file is used to find the installed version of nBuildKit.
* There is either a `packages` directory, which contains the installed NuGet packages for the project, or a `nuget.config` file in the same directory as the `build.msbuild` or `deploy.msbuild` main build scripts. If the `packages` directory is found then it will be assumed that the installed version of nBuildKit will be in that directory, otherwise the `nuget.config` file will be searched for a `repositorypath` which will be used to determine the location of the packages directory.

In other words `nBuildKit.MsBuild` expects at least either one of the following directory (`[D]`) and file structures:

    [D] workspace
        |
        |- build.msbuild
        |- nuget.config
        |- packages.config
        |- settings.props
        
where the `nuget.config` file points to a `repositorypath`, or the following situation 

    [D] workspace
        |
        |- [D] packages
        |- packages.config
        |- settings.props

Futher the `nBuildKit.MsBuild` package makes the following assumptions: 

* There is an installation of the command line version of NuGet available for use during the build process. This may be either be found via the PATH environment variable or may be found via the path value provided in the `settings.props` file.
* Certain tasks require certain applications / packages to be available. These are:
 * Release notes are gathered via [GitReleaseNotes]()
 * Version numbers are either gathered via a `version.xml` msbuild file, or via [GitHubFlowVersion]()
 * CCM
 * SourceMonitor
 * Binaries --> should be able to build with MsBuild, hence all tasks need to be available
 * Moma
 * FxCop
 * Sandcastle for documentation
* All binaries are dropped in a specific directory (`workspace/build/bin`) at the end of the compilation process.


Expected directory layout. Note that this can be changed but needs to be done via settings.props file

    [D] workspace
        |
        |- [D] build
        |      |
        |      |- [D] bin
        |      |- [D] deploy
        |      |- [D] logs
        |      |- [D] temp
        |- [D] packages 
        |- [D] src
        |- [D] templates
        |- build.msbuild
        |- deploy.msbuild
        |- packages.config
        |- settings.props

The location of each of the directories (other than `workspace` of course) can be specified in the `settings.props` file.


#### Currently not supported

* Build processes that require more than 1 version number for the binaries, e.g. a project which has two or more artifacts which have distinct version numbers
* Build processes that drop the binaries for each project in their own folders, e.g. the standard way visual studio handles multi-project solutions


### Installation
* Import the NuGet package as part of the project. Note that it does not need to be imported by a .NET project file as it does not add anything to the projects. Having a packages.config file at the root directory of the repository with the import line for nBuildKit.MsBuild package will work fine.
* From the releases page download the latest nbuildkit.msbuild.samples.zip archive and extract the `settings.props`, `build.msbuild` and `deploy.msbuild` from the ZIP archive and place them in the root directory of the repository.
* Update the `settings.props` file so that it matches your repository and environment. Some examples of updating this file can be found below.
* Start the build by calling `MsBuild` on the `build.msbuild` file. 

During the build process the `build.msbuild` script will first restore any project level NuGet packages, i.e. NuGet packages that are in the `packages.config` file that exists at the root of the workspace. Once that is done the `build.msbuild` file will call the build scripts provided by `nBuildKit.MsBuild`.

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