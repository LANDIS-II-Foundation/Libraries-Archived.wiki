# Library Release Process
Some [extension libraries](ExtensionLibraries) follow this process for packaging and and distributing their releases. It is currently not a community standard or convention.

## Before Packaging the Library

1. Determine version number and release status.
    * Determine the version number based on the status of the library's API and the [semantic versioning](http://semver.org/) specification.
    *If the API of the initial development version (v 0.x) of the library has stabilized, then set its version to 1.0.
    *If the library is in production use (i.e., version 1.0 has been released), and its API has changed in a non-backward-compatible way, then advance to the next major version.
    *Adding a property to a class is not "usually" backward-incompatible but adding a property to a C# interface IS.
1. Update assembly name.
    * The library's major version is in its assembly file name to allow multiple major versions to be installed alongside each other. If the next release has a new major version, then update the library's assembly name in its C# project.
        * For example, if the initial version of the FooBar? library’s API has stabilized enough during development so the next release is version 1.0, then change the assembly name from Landis.Library.FooBar-v0 to Landis.Library.FooBar-v1.
1. Update AssemblyVersion attribute.
    * If the library's major or minor version number has changed since the previous release, then update the [AssemblyVersion attribute](AssemblyVersions) in the AssemblyInfo.cs source file.
1. If the project uses the LANDIS-II SDK and has a staging-list.txt file, update this file with the new version number(s).
1. Set build configuration.
    * If the release status is alpha or beta, then build the Debug configuration. If the release status is candidate for official release or the official release (what semantic versioning calls a "normal version", i.e., no pre-release identifier), then build the Release configuration.
1. Resolve all issues.
    * Confirm that all the issues (new features, bug fixes, maintanence tasks) assigned to the release have been completed.
    * Update the status of all these issues in the issues list.
1. If the library is dependent upon other libraries that use [NuGet](NuGet), use the [NuGet](NuGet) Package Manager to verify that you are using the most current version(s).
1. Run tests.
    * Confirm all the library's unit tests pass.
1. Commit code changes.
    * Make sure that all the changes to the library's source code have been committed to the Subversion repository. The working copy on your computer should have no local modifications.