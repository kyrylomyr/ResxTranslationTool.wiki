# Documentation

Is not finished yet...

## The expected approach for localization 

The project should be localized by putting different text resources into ResX files. The following approach should be used:
* resources for the base project language are placed into **SomeResources.resx** file (without culture code suffix);
* resources for every additional language are placed into **SomeResources.XX.resx** file, where **XX** - culture code (e.g. **de** - for German, or **ru** - for Russian).
* the base ResX file and files for additional languages are placed in the same folder.

You can insert and delete resources only in the base ResX file. The tool has a feature for [synchronizing resources](#synchronizing-resource-files) in different languages.

It is also expected that text resources which should be translated are marked with tags (e.g. **[translate me]**)

## Synchronizing resource files

## Exporting resources which should be translated

##