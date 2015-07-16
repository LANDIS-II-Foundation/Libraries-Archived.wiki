## Installers Need Assembly Versions

Extension and library developers should assign version numbers to their assemblies (*.dll) to help installers determine whether they're installing a newer version of the assembly or not. The installers built with Inno Setup, by default, will overwrite a *.dll file only if it's installing a newer version of the file.

## Parts of an Assembly Version
An assembly version has 4 non-negative integers separated by periods:

_major version . minor version . build number . revision number_

## How to Set the Assembly Version
If you use an IDE like Visual Studio or MonoDevelop, you can set the assembly's version via the project's properties.

For Visual Studio: Check if your project has a folder contains a file AssemblyInfo.cs (usually in a subfolder called properties). Open it if it does.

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
    Outcomment or remove AssemblyFileVersion //[assembly: AssemblyFileVersion("1.0.0.0")]

## Default Build and Revision
The "*" for the build number instructs the compiler to compute the build number from the current date and the revision number from the current time. For the details on how it computes these values, see the Remarks section in the documentation for the [AssemblyVersionAttribute constructor](https://msdn.microsoft.com/en-us/library/system.reflection.assemblyversionattribute.assemblyversionattribute(v=vs.90).aspx).

The advantage of using these date and time based values for build and revision, is that they always increase every time you build your project. For example, if you've set the assembly version to "2.3.*", then each time you build the project, the compiled assembly is assigned a new version "2.3._B.R_", where _B.R_, as a pair, is larger than their counterparts in the version number of the previous build.

Therefore, you can distribute multiple releases of version 2.3 of your extension, and each release has a higher assembly version:

    |Extension Version (Release) | Assembly Version | Notes                                                         |
    |2.3 (alpha 1)               | 2.3.4000.12345   |                                                               |	
    |2.3 (alpha 2)	             |2.3.4000.15000    |                                                               |	
    |2.3 (beta 1)	             |2.3.4002.0	    |                                                               |
    |2.3 (beta 2)	             |2.3.4007.1965     |                                                               |	
    |2.3 (beta 3)	             |2.3.4010.567      |                                                               |	
    |2.3 (rel candidate 1)	     |2.3.4100.15000	|Switch from Debug configuration to Release configuration       |
    |2.3 (official)	             |2.3.4100.15000	|Rel candidate 1 passed final testing, so no need to recompile it |
    |2.3.1 (hot fix 1)	         |2.3.4100.15000	|Oops, forgot to update the example file in the installer       |
    |2.3.2 (hot fix 2)	         |2.3.4122.6600	    |Fixed a security vulnerability                                 |