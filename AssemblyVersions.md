## Installers Need Assembly Versions

Extension and library developers should assign version numbers to their assemblies (*.dll) to help installers determine whether they're installing a newer version of the assembly or not. The installers built with Inno Setup, by default, will overwrite a *.dll file only if it's installing a newer version of the file.

## Parts of an Assembly Version
An assembly version has 4 non-negative integers separated by periods:
_major version . minor version . build number . revision number_

## How to Set the Assembly Version
If you use an IDE like Visual Studio or MonoDevelop, you can set the assembly's version via the project's properties.

For Visual Studio: Check if your project has a folder contains a file AssemblyInfo?.cs (usually in a subfolder called properties). Open it if it does.

If it does not, then go to project properties -> Application -> Assembly information, a popup screen will appear

Add title (for example): Landis.Library.Succession

Description: can be empty

Company: can be empty

Product: can be empty

Copyright: can be empty

Trademark : can be empty

Assemblyversion: See below

Fileversion: all zeros

GUID leave empty

The IDE stores the version as an AssemblyVersion attribute in AssemblyInfo.cs. It uses separate text fields for each version part; for example:

    |2|3|*| |

## Set Major and Minor

It's recommend that you set the major and minor versions, and use the default values for build and revision numbers. For example:

    // In AssemblyInfo.cs
    [assembly: AssemblyVersion("2.3.*")]
    Outcomment or remove AssemblyFileVersion //[assembly: AssemblyFileVersion?("1.0.0.0")]