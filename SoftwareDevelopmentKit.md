# LANDIS-II SDK

The purpose of the LANDIS-II Software Development Kit (SDK) is to provide a convenient collection of resources useful to developers who are writing and distributing L-II extensions.

Currently, it contains tools, scripts and files for:

* Staging (copying) assemblies into the protected Windows folder where LANDIS-II is installed (C:\Program Files\);
* Building [Windows installers](WindowsInstallers) (setup programs) for L-II extensions; and
* Creating [NuGet](NuGet) packages for L-II libraries.

## Version Numbering
The SDK version corresponds to a particular major version series of LANDIS-II. For example, SDK v6 contains resources for developers targeting the version 6.X series of LANDIS-II.

## Installation
* Create a folder for the SDK; for example:
          
    `C:\Users\You\projects\LANDIS-II\SDK`
* Get the zip file for the desired release listed below.
* Unpack the zip file into its own subfolder of the SDK folder. For example, if you've downloaded release 02 of SDK v6, then unpack its contents into this subfolder:
           
    `C:\Users\You\projects\LANDIS-II\SDK\v6-r02`
* Set the LANDIS_SDK environment to the particular release you want to use; for example,
           
    `LANDIS_SDK=%USERPROFILE%\projects\LANDIS-II\SDK\v6-r02`