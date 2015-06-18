The Translator manages all the projects and languages in the application.

> [Interface](https://github.com/unfoldingWord-dev/ts-requirements/wiki#tstranslator)

## Access Projects
The Translator serves as the high level interaction between translation projects and their files on the disk. e.g. translation projects are loaded from the disk and made available through the Translator.

## Access Languages
The Translator serves as the high level interaction between languages. e.g. language definitions are loaded from the disk and made available through the Translator.

## Save Translation Projects
The Translator must be able to persist changes to a translation project to the disk. This includes saving the changes to the files in addition to committing the changes to the translation project repository.

> Note: The responsibility of persisting changes may be moved to a different module in the future.