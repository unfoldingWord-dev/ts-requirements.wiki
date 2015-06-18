The Translator manages all the projects and languages in the application.

> [Interface](https://github.com/unfoldingWord-dev/ts-requirements/wiki#tstranslator)

## Access Projects
The Translator serves as the high level interaction between translation projects and their files on the disk. e.g. translation projects are loaded from the disk and made available through the Translator. 

This will require some coordination with the [Downloader](https://github.com/unfoldingWord-dev/ts-requirements/wiki#tsdownloader) and [Indexer](https://github.com/unfoldingWord-dev/ts-requirements/wiki#tsindexer).

## Access Languages
The Translator serves as the high level interaction between languages. e.g. language definitions are loaded from the disk and made available through the Translator.

A language is comprised of the following information

* *code* language code e.g. `en`
* *name* human readable name e.g. `English`
* *direction* `ltr` or `rtl`

## Save Translation Projects
The Translator must be able to persist changes to a translation project to the disk. This includes saving the changes to the files in addition to committing the changes to the translation project repository.

On the ui side, translation changes will be automatically saved every 5 seconds. Because of this delay it is necessary stage the changes so that data is not lost when navigating around the ui. Then the staged changes will be saved at specific times or events within the program.