The Downloader acts as an interface between the [translationStudio API](https://door43.org/en/dev/api/translationstudio) and the rest of the app.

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

**Boolean downloadSource([[ts.SourceTranslation]] sourceTranslation, [[ts.Indexer]], indexer)**

Downloads the source text for a source translation from the server and sends it to the indexer.

-

**String downloadWords([[ts.SourceTranslation]] sourceTranslation, [[ts.Indexer]] indexer)**

Downloads the translationWords for a source translation from the server and sends it to the indexer.

-

**Boolean downloadWordAssignments([[ts.SourceTranslation]] sourceTranslation, [[ts.Indexer]] indexer)**

Downloads the translationWord assignments for a source translation from the server and sends it to the indexer.

-

**Boolean downloadNotes([[ts.SourceTranslation]] sourceTranslation, [[ts.Indexer]] indexer)**

Downloads the translationNotes for a source translation from the server and sends it to the indexer.

-

**Boolean downloadCheckingQuestions([[ts.SourceTranslation]] sourceTranslation, [[ts.Indexer]] indexer)**

Downloads the checkingQuestions for a source translation from the server and sends it to the indexer.

-

**Boolean downloadTargetLanguages([[ts.Indexer]] indexer)**

Downloads the target languages from the server and sends it to the indexer.

-

## Indexing
The downloader will send downloaded content to the [[ts.Indexer]] which will process the data and store it in a form efficient for loading later on.

## Incremental
The downloader must be able to download enough information to determine if there are new or updated projects on the server. e.g. the projects catalog, languages catalog, and resources catalog. This initial set of information will be used when setting up an UI for browsing online content. In this manner users will be able to browse the available content while downloading a minimal amount of data. When the user chooses some content to download from the afore mentioned UI, the downloader must be able to finish downloading the specified content. e.g. the source, notes, checking questions, etc.

## Optimization
The downloader must not download duplicate content. All content in the api is uniquely identified by it's url (excluding any query parameters). The [[ts.Indexer]] is specifically designed to accommodate this by associating indexed content with a unique identifier. 

An identifier is created by generating an md5 sum of the content's api url excluding all query parameters. When sending content to the indexer the downloader should include the appropriate identifier in the arguments. The details of how the identifier is used to prevent duplicate data is described in the [[ts.Indexer]].