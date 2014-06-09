To build the project invoke MsBuild on the `build.msbuild` script in the repository root directory. This will package the scripts and create the NuGet packages and ZIP archives. Final artifacts will be placed in the `build\deploy` directory.

The build script assumes that:

* The connection to the repository is available so that the version number can be obtained via [GitHubFlowVersion](https://github.com/JakeGinnivan/GitHubFlowVersion).
* The NuGet command line executable is available from the PATH