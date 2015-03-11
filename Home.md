# Documentation

* [About the tool](#about-the-tool)
* [The expected approach for localization](#the-expected-approach-for-localization)
* [Synchronizing resource files](#synchronizing-resource-files)
* [Exporting resources for translation](#exporting-resources-for-translation)
* [Translating resources](#translating-resources)
* [Importing translated resources](#importing-translated-resources)

## About the tool

The tool is designed not only for simplifying developers life, but also for people who translate text into different languages and doesn't know much about software development.

The project should be localized the same way as it is [expected](#the-expected-approach-for-localization). Otherwise, the tool will not help much with translation.

The UI contains several tabs corresponding to different project features. Each feature is described in a separate documentation section.

## The expected approach for localization 

The project should be localized by putting different text resources into ResX files. It is expected that the following approach is used:
* resources for the base project language are placed into **SomeResources.resx** file (without culture code suffix);
* resources for every additional language are placed into **SomeResources.XX.resx** file, where **XX** - culture code (e.g. **de** - for German, or **ru** - for Russian).
* the base ResX file and files for additional languages are placed in the same folder.

It is also expected that the text resources which should be translated are marked with tags (e.g. **[translate me]**). 
For example, the base file **SomeResources.resx** has a text resource (key-value):

`MainWindowTitle = Amazing application!`

Then the German file **SomeResources.de.resx** should have the resource:

`MainWindowTitle = [translate me] Amazing application!`

The tag means that this is a resource taken from the base language file, and that it will be translated into German language later. The value after tag shows what the text that should be translated. It is convenient because this way we don't have to look up to the base file during translation.

However, the idea is that developers don't have to translate the project into different languages. They should maintain only the base resource file. The tool has a feature for synchronizing all resource files and tagging every entry that should be translated.

## Synchronizing resource files

The **Synchronize feature** checks resource files for invalid text entries and fixes files by removing old unnecessary entries and adding missing ones.

[[Synchronize_Tab_Screenshot.png]]

In order to synchronize resources in ResX files you should select the **Solution file** (.sln) and click the **Synchronize Solution Resources** button.

The tool searches for all resources in solution folder (including subfolders) which have files for different languages: only base files with at least one additional language file will be processed.

The synchronization is done in 2 steps:

1. Remove text entries from the additional files which are not present in the base file.
1. Add new entries from the base file to the additional files. The values will be marked with tag.

After completion the tool shows a suggestion to open log file that contains information about resource files that were checked and the list of added and removed entries.

## Exporting resources for translation

The **Scan and export feature** searches for all tagged resources and saves them to the XML file that then can be sent to the translator.

[[Scan_and_export_Tab_Screenshot.png]]

In order to scan ResX files you should:

1. Select the **Solution file** (.sln).
1. Fill in the **Resource file mask**. Note, that it is better to write mask only for files with the same language. Otherwise, you will get a list of resources for translation with mixed languages.
1. Fill in the **Resource tag**.
1. Click the **Scan Solution** button.

The tool finds all resource files by the specified mask and collects all entries which have a value with the specified tag. The list of found entries will be shown in the grid. Then you can save it to the file by pressing **Save** button.

## Translating resources

The **Translate feature** provides a possibility for manual translation of resources.

[[Translate_Tab_Screenshot.png]]

Basically, the tab is created for translators and serves as a simple editor. You can open and save the file with resources. The grid allows editing of **Translated Text** column. The original text resource that should be translated and the comment to it are shown in the corresponding columns. Double click on the **Original Text** cell copies the value to the **Translated Text** cell.

## Importing translated resources

The **Import and update feature** allows updating of all resources with the translated values.

[[Import_and_update_Tab_Screenshot.png]]

The following steps should be done:

1. Select the **Solution file** (.sln). The ResX files in the solution folder (and all subfolders) will be updated.
1. **Open** the **Translation file**. The file content will be shown in the grid.
1. Click the **Update Solution**.

The tool during the update goes through all grid entries, opens ResX files where each entry was taken from and updates values with the **Translated Text**.