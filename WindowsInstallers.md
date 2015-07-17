# Extension Installers
LANDIS-II extensions are currently distributed as Window installers (a.k.a. setup prgrams).

## Inno Setup
The installers are built using [Inno Setup](http://www.jrsoftware.org/isinfo.php). Inno Setup is free, open source software. We recommend you download the Inno Setup QuickStart Pack because it includes Inno Script Studio. Inno Script Studio is third-party software that makes Inno Setup easier to use.

## Inno Setup files in SDK
The [LANDIS-II SDK](SoftwareDevelopmentKit) contains several files that are written to be included in Inno Setup scripts. These include files simplify the Inno Setup script for an extension's installer.

In order to reference these files, you need to define the LANDIS_SDK environment variables as described on the [SDK wiki page](SoftwareDevelopmentKit).