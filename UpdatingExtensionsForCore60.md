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

![](images/UpdatingExtensionsForCore60_1.png)

## Updating Output Path for Release Configuration

The output path for the Release configuration needs to be updated for the new extensions folder in the revised directory structure. In VS/VC#:

1. Open the project's property pages:
  * "Project" menu > extension name properties
1. Select the tab for the "Output" page.
1. At the top of that page, select "Active (Release)" or "Active" in the Configuration control.
1. At the bottom of the page, make sure the "Output path:" field has this path:
  * C:\Program Files\LANDIS-II\v6\bin\extensions

## Obsolete Warnings for ICore Members

3 members were mistakenly added to the ICore interface in earlier releases of version 6.0:

* ICore.CreateTextFile(string)
  * Unnecessarily relocated from the static Landis.Data class.
* ICore.Load<T>(string, ITextParser<T>)
  * Unnecessarily relocated from the static Landis.Data class.
* ICore.Log
  * Writing to this property bypasses the console. Writing to the ICore.UI property ensures output is written to both the console and the LANDIS-II log file.

However, these members cannot be removed without breaking binary compatibility for extensions. Maintaining binary compatibility allows extensions compiled with these earlier releases to be installed and run with 6.0rc3. Therefore, instead of removing these erroneous members, they have been marked as obsolete. These markings cause the compiler to display warnings:

* 'Landis.Core.ICore.CreateTextFile(string)' is obsolete: 'Use Landis.Data.CreateTextFile(...) instead'
* 'Landis.Core.ICore.Load<T>(string, type name)' is obsolete: 'Use Landis.Data.Load<T>(...) instead'
* 'Landis.Core.ICore.Log' is obsolete: 'Use the UI property instead.'

**The obsolete warnings can be ignored if you don't have time to fix them right away; the extension will still work.**

## Disabling Obsolete Warnings Temporarily
If you need to temporarily disable these obsolete warnings, do these steps in VS/VC#:

1. Open the project's property pages:
  * "Project" menu > extension name properties
1. Select the tab for the "Build" page.
1. In the "Suppress warnings:" field, enter "0618" (no quotes).
  * CS0618 is the number of the compiler's obsolete warning.

## Fixing Obsolete Warnings Permanently
To fix the obsolete warnings, simply replace the members with the ones listed in the warnings. A replacement can be done across all the files in the solution. In VS/VC#:

1. In the Edit menu, select Find and Replace >> Replace in Files
1. In the Find and Replace dialog box, enter the obsolete member and its replacement.
   * The table below shows examples where the extension uses the ModelClass idiom.
1. In the "Look in:" field, select "Entire Solution".
1. Click "Replace All" button.


      `| Find what:	| Model.Core.Log  | Model.Core.Load   | Model.Core.CreateTextFile  |

       | Replace with:	| Model.Core.UI	  | Landis.Data.Load  | Landis.Data.CreateTextFile |`