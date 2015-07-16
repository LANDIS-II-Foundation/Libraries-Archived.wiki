## Installers Need Assembly Versions

Extension and library developers should assign version numbers to their assemblies (*.dll) to help installers determine whether they're installing a newer version of the assembly or not. The installers built with Inno Setup, by default, will overwrite a *.dll file only if it's installing a newer version of the file.

## Parts of an Assembly Version
An assembly version has 4 non-negative integers separated by periods:

_major version . minor version . build number . revision number_