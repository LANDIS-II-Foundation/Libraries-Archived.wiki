# LANDIS-II 6.0 Release Candidate 3 (RC3)

RC3 is binary compatible with RC2, so extensions do **NOT** need to be recompiled. Extensions compiled with 6.0rc2 will install and run with 6.0rc3 without any changes.

But there have been some source-level changes in RC3 that will appear if you compile your extension with RC3. These changes are described in the following sections.

## Updating References for Revised Directory Structure

In 6.0rc3, the [LANDIS-II installation directory](https://github.com/LANDIS-II-Foundation/Core-Model/wiki/InstallationStructure) was revised to enable multiple minor versions in the LANDIS-II version 6 series (6.0, 6.1, ...) to share extensions. For example, when LANDIS-II 6.1 is released, users will not have to re-install extensions.

Assemblies that your extension references are now located in two folders:

* LANDIS-II/v6/bin/6.0/ -- _model core and its libraries_
* LANDIS-II/v6/bin/extensions -- _extensions and their libraries_

You will need to update the references in the extension's project.

## Updating "References Path" Property
One way to do that is to add these folders to the project's references path. In Visual Studio/C# Express, open the project's properties page:

    "Project" menu > extension name properties

Select the "References Path" tab. Add these two folders:

* C:\Program Files\LANDIS-II\v6\bin\6.0
* C:\Program Files\LANDIS-II\v6\bin\extensions

NOTE: This property is stored in a user-specific file, which should not be under version control. So if you set the property on your computer, it will not affect other developers. Each of those developers will have to change the "References Path" property on their computers. So this technique is a temporary fix that works on a single computer; the next section describes permanent fixes.

## Updating References in .csproj file
In order to update the project's references permanently for version control, you need to update the C# project itself (the .csproj file). There are two ways to do this:

* Remove each reference from the project, and then re-add it by navigating to the proper folder where the assembly is now located in RC3.
* Edit the HintPath elements in the .csproj file.
  1. To do this in VS/VC#, close the solution.
  1. In the File menu, select "Open File...".
  1. In the file selection dialog, select the project's .csproj file.
  1. In the XML editor, change the <HintPath> elements to use one of the two folders listed above. For example:

    ...xml
    <Reference Include="Edu.Wisc.Forest.Flel.Util">
      <HintPath>C:\Program Files\LANDIS-II\v6\bin\6.0\Edu.Wisc.Forest.Flel.Util.dll</HintPath>
    </Reference>
    <Reference Include="Landis.Core">
      <HintPath>C:\Program Files\LANDIS-II\v6\bin\6.0\Landis.Core.dll</HintPath>
    </Reference>
    <Reference Include="Landis.Library.AgeOnlyCohorts">
      <HintPath>C:\Program Files\LANDIS-II\v6\bin\extensions\Landis.Library.AgeOnlyCohorts.dll</HintPath>
    </Reference>
    <Reference Include="Landis.Library.Cohorts">
      <HintPath>C:\Program Files\LANDIS-II\v6\bin\extensions\Landis.Library.Cohorts.dll</HintPath>
    </Reference>
    <Reference Include="Landis.SpatialModeling">
      <HintPath>C:\Program Files\LANDIS-II\v6\bin\6.0\Landis.SpatialModeling.dll</HintPath>
    </Reference>
    ...