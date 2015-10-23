The Downloader acts as an interface between the [translationStudio Server API](https://door43.org/en/dev/api/translationstudio) and the [[ts.Library]].

##Interface
**Boolean downloadProjectList([[ts.Indexer]] indexer)**

Downloads the project catalog from the server and sends it to the indexer.

-

**Boolean downloadSourceLanguageList(String projectSlug, [[ts.Indexer]] indexer)**

Downloads the source languages for a project from the server and sends it to the indexer.

-

**Boolean downloadResourceList(String projectSlug, String sourceLanguageSlug, [[ts.Indexer]] indexer)**

Downloads the resources catalog for a source language from the server and sends it to the indexer.

-

**Boolean downloadSource([[ts.Library.SourceTranslation]] sourceTranslation, [[ts.Indexer]], indexer)**

Downloads the source text for a source translation from the server and sends it to the indexer.

-

**Boolean downloadWords([[ts.Library.SourceTranslation]] sourceTranslation, [[ts.Indexer]] indexer)**

Downloads the translationWords for a source translation from the server and sends it to the indexer.

-

**Boolean downloadWordAssignments([[ts.Library.SourceTranslation]] sourceTranslation, [[ts.Indexer]] indexer)**

Downloads the translationWord assignments for a source translation from the server and sends it to the indexer.

-

**Boolean downloadNotes([[ts.Library.SourceTranslation]] sourceTranslation, [[ts.Indexer]] indexer)**

Downloads the translationNotes for a source translation from the server and sends it to the indexer.

-

**Boolean downloadCheckingQuestions([[ts.Library.SourceTranslation]] sourceTranslation, [[ts.Indexer]] indexer)**

Downloads the checkingQuestions for a source translation from the server and sends it to the indexer.

-

**Boolean downloadTargetLanguages([[ts.Indexer]] indexer)**

Downloads the target languages from the server and sends it to the indexer.
