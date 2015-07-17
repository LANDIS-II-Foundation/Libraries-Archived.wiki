# Extension Installers
LANDIS-II extensions are currently distributed as Window installers (a.k.a. setup prgrams).

## Inno Setup
The installers are built using [Inno Setup](http://www.jrsoftware.org/isinfo.php). Inno Setup is free, open source software. We recommend you download the Inno Setup QuickStart Pack because it includes Inno Script Studio. Inno Script Studio is third-party software that makes Inno Setup easier to use.

## Inno Setup files in SDK
The [LANDIS-II SDK](SoftwareDevelopmentKit) contains several files that are written to be included in Inno Setup scripts. These include files simplify the Inno Setup script for an extension's installer.

In order to reference these files, you need to define the LANDIS_SDK environment variables as described on the [SDK wiki page](SoftwareDevelopmentKit).

## Example Script
Here's an example of an Inno Setup script for the "Hello World" extension:

    #include GetEnv("LANDIS_SDK") + '\packaging\initialize.iss'

    #define ExtInfoFile "Hello World.txt"

    #include LandisSDK + '\packaging\read-ext-info.iss'
    #include LandisSDK + '\packaging\Landis-vars.iss'

    [Setup]
    #include LandisSDK + '\packaging\Setup-directives.iss'
    LicenseFile={#LandisSDK}\licenses\LANDIS-II_Binary_license.rtf

    [Files]
    Source: {#LandisExtDir}\{#ExtensionAssembly}.dll; DestDir: {app}\bin\extensions

    #define UserGuideSrc ExtensionName + " vX.Y User Guide.pdf"
    #define UserGuide    StringChange(UserGuideSrc, "X.Y", MajorMinor)
    Source: docs\{#UserGuideSrc}; DestDir: {app}\docs; DestName: {#UserGuide}

    Source: examples\*; DestDir: {app}\examples\{#Extension Name}; Flags: recursesubdirs

    #define ExtensionInfo  ExtensionName + " " + MajorMinor + ".txt"
    Source: {#ExtInfoFile}; DestDir: {#LandisExtInfoDir}; DestName: {#ExtensionInfo}


    [Run]
    Filename: {#ExtAdminTool}; Parameters: "remove ""{#ExtensionName}"" "; WorkingDir: {#LandisExtInfoDir}
    Filename: {#ExtAdminTool}; Parameters: "add ""{#ExtensionInfo}"" "; WorkingDir: {#LandisExtInfoDir}

    [UninstallRun]
    Filename: {#ExtAdminTool}; Parameters: "remove ""{#ExtensionName}"" "; WorkingDir: {#LandisExtInfoDir}

    [Code]
    #include LandisSDK + '\packaging\Pascal-code.iss'

    //-----------------------------------------------------------------------------

    function InitializeSetup_FirstPhase(): Boolean;
    begin
      Result := True
    end;

The only place in this example script that you need to change for your extension is line 3 -- the name of the file with the extension's information. Inno Setup reads the info file and uses the parameter values in it to create the extension's installer. This ensures that the version and release information are consistent between the extension's info file and its installer.

If you use a different software license for your extension, then you'll need to modify the `LicenseFile` directive in the `[Setup]` section to point to the appropriate license file.

The script assumes that the extension's user guide is named "_Extension Name_ vX.Y User Guide.pdf". When the user guide is installed, the "X.Y" is replaced with the extension's version number (X = major version, Y = minor version). The version number is specified in the extension's info file. Keeping version numbers out of the names of source files allows the changes to the files to be tracked by version control software (e.g., Git).

## Custom Preprocessor Directives

The `initialize.iss` script looks for an optional file where a developer can specify custom Inno Setup pre-processor directives. This path of this file is:

    %USERPROFILE%\config\LANDIS-II\ISPP-directives.iss

So, for example, if the user is Sally, then the path to this custom file would be:

    C:\Users\Sally\config\LANDIS-II\ISPP-directives.iss

In this custom file, a developer can specify their organization; for example:

    `#define Organization "Center for Research Computing, University of Notre Dame"`

If the Organization variable is defined, then it will be used for the AppPublisher directive in the Setup section of the installer.

***

## Older Scripts
If you have an existing Inno Setup script that uses the LANDIS_DEPLOY environment variable, you have two options:

### (A) SDK 6.0, Release 01
That SDK release has the minimal set of files necessary to compile these older Inno Setup scripts.

**NOTE**: If you compiled the extension with release candidate 3 (rc3) or a newer release of LANDIS-II 6.0, then you need to modify the Inno Setup script so it can find the extension's assembly. The line in the `[Files]` section that looks like this:

    `Source: C:\Program Files\6.0\bin\Landis.Extension.HelloWorld.dll; DestDir: {app}\bin`

will need to have the path in the Source parameter updated for the revised [directory structure](https://github.com/LANDIS-II-Foundation/Core-Model/wiki/InstallationStructure):

    `Source: C:\Program Files\v6\bin\extensions\Landis.Extension.HelloWorld.dll; DestDir: {app}\bin`

That should be sufficient to rebuild the extension's installer. **This is an interim solution; eventually do option (B)**.

### (B) Update the script
It's highly recommended that you update the Inno Setup script to follow the example above. It'll greatly simplify the release process going forward, reducing the likelihood of problems.