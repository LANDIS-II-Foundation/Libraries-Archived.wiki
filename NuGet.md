## Introduction

Per its [web site](http://www.nuget.org/), "NuGet is the package manager for the Microsoft development platform including .NET." NuGet is included in Visual Studio 2012 and later versions; it's available as an extension for VS 2010 (but only for Professional, Premium, and Ultimate editions; see the NuGet documentation about [installing NuGet](http://www.nuget.org/)).

Xamarin Studio 5 / MonoDevelop 5 also have [built-in NuGet support](http://lastexitcode.com/blog/2014/06/01/NuGetSupportInXamarinStudio5-0/). For earlier version of MonoDevelop and Xamarin Studio (version 3.0 and 4.x), there is a [NuGet addin](https://github.com/mrward/monodevelop-nuget-addin).

## Using a project that uses NuGet for the first time

* Visual studio tracks NuGet packages and their versions in the src/packages.config file. This file is checked into SVN and will be downloaded when you check out the project.
* NuGet packages are downloaded to the src/Packages folder. This folder and its contents should NOT be checked into SVN. Each developer downloads the NuGet packages independently.
* If you have never downloaded LANDIS-II NuGet packages before, you will need to configure the LANDIS-II package feed in your Visual Studio installation before downloading the packages (libraries). This only needs to be done once.
    1. In the TOOLS menu of Visual Studio, select "NuGet Package Manager" > "Package Manager Settings".
    1. In the Options dialog box, under the **NuGet Package Manager** node, select the **Package Sources** node.
    1. Add a new source by clicking the "+" button in the upper right. This will add a new entry in the list of "Available package sources" with this initial information:
        * Name: Package source
        * Source: http://packagesource
    1. Change the fields for this new package source to:
        * Name: Landis feed
        * Source: [https://www.myget.org/feed/Packages/landis-ii](https://www.myget.org/feed/Packages/landis-ii)
* When you open a NuGet project you may see that some of the references are invalid. Right-click on the project name in the Solution Explorer and "Manage NuGet Packages..." At the top of the dialog box you will see a warning: "Some NuGet packages are missing from this solution." Click the Restore button to restore from your online package sources.
* NuGet should download the packages to your src/Packages folder and fix the invalid references.
* You will only need to do this the first time you open the solution/project. If the libraries are updated, and the packages.config folder is updated, follow the same process.

## Packages for Extension Libraries
At the moment, some [extension libraries](ExtensionLibraries) are [released](LibraryReleaseProcess) as NuGet packages. Library developers are not required to use this distribution method; there is currently no community standard or convention about how developers must distribute their libraries.

## Creating NuGet Packages
See Packaging the Library section on the [Library Release Process page](LibraryReleaseProcess).

## Distributing NuGet Packages
Currently, we are using the [MyGet](MyGet) on-line service to distribute library packages.