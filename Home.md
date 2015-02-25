# Documentation

Is not finished yet...

## The requirements to resource files

It is expected that you localize your project by putting different text resources into ResX files the next way:
* resources for the base project language are placed into **SomeResources.resx** file (without culture code suffix);
* resources for every additional language are placed into **SomeResources.XX.resx** file, where **XX** - culture code (for example, **de** - for German, or **ru** - for Russian).
* the base ResX file and files for additional languages are placed in the same folder.

Basically, it's a common approach of project localization.