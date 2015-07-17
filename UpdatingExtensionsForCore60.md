# LANDIS-II 6.0 Release Candidate 3 (RC3)

RC3 is binary compatible with RC2, so extensions do **NOT** need to be recompiled. Extensions compiled with 6.0rc2 will install and run with 6.0rc3 without any changes.

But there have been some source-level changes in RC3 that will appear if you compile your extension with RC3. These changes are described in the following sections.

## Updating References for Revised Directory Structure

In 6.0rc3, the [LANDIS-II installation directory](https://github.com/LANDIS-II-Foundation/Core-Model/wiki/InstallationStructure) was revised to enable multiple minor versions in the LANDIS-II version 6 series (6.0, 6.1, ...) to share extensions. For example, when LANDIS-II 6.1 is released, users will not have to re-install extensions.

Assemblies that your extension references are now located in two folders:

* LANDIS-II/v6/bin/6.0/ -- _model core and its libraries_
* LANDIS-II/v6/bin/extensions -- _extensions and their libraries_

You will need to update the references in the extension's project.