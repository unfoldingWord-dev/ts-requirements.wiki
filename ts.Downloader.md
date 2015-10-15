The Downloader accesses the [translationStudio API](https://door43.org/en/dev/api/translationstudio) in a data efficient manner. Caching and incremental downloads allow users to browse available content with minimal bandwidth consumption.

##Interface
**Boolean downloadCheckingQuestions(SourceTranslation sourceTranslation, Indexer targetIndex)**

Downloads the checkingQuestions for a source translation from the server. The downloaded content will be placed in the `targetIndex`.

-

**Boolean downloadNotes(SourceTranslation sourceTranslation, Indexer targetIndex)**

Downloads the translationNotes for a source translation from the server. The downloaded content will be placed in the `targetIndex`.

-

**Boolean downloadProjectList()**

Downloads the project catalog from the server

-

**Boolean downloadResourceList(String projectId, String sourceLanguageId)**

Downloads the resources catalog for a source language from the server

-

**Boolean downloadSource(SourceTranslation sourceTranslation, Indexer, targetIndex)**

Downloads the source for a source translation from the server. The downloaded content is placed in the `targetIndex`.

**Boolean downloadSourceLanguageList(String projectId)**

Downloads the source languages for a project from the server

-

**Boolean downloadTermAssignments(SourceTranslation sourceTranslation, Indexer targetIndex)**

Downloads the translationWord assignments for a source translation from the server. The downloaded content is placed in the `targetIndex`.

-

**String downloadTerms(SourceTranslation sourceTranslation, Indexer targetIndex)**

Downloads the translationWords for a source translation from the server. The downloaded content is placed in the `targetIndex`.

**Indexer getIndex**

Returns the downloader's index.

-

## Indexing
The downloader will send downloaded content to the [[ts.Indexer]] which will process the data and store it in a form efficient for loading later on.

## Incremental
The downloader must be able to download enough information to determine if there are new or updated projects on the server. e.g. the projects catalog, languages catalog, and resources catalog. This initial set of information will be used when setting up an UI for browsing online content. In this manner users will be able to browse the available content while downloading a minimal amount of data. When the user chooses some content to download from the afore mentioned UI, the downloader must be able to finish downloading the specified content. e.g. the source, notes, checking questions, etc.

## Optimization
The downloader must not download duplicate content. All content in the api is uniquely identified by it's url (excluding any query parameters). The [[ts.Indexer]] is specifically designed to accommodate this by associating indexed content with a unique identifier. 

An identifier is created by generating an md5 sum of the content's api url excluding all query parameters. When sending content to the indexer the downloader should include the appropriate identifier in the arguments. The details of how the identifier is used to prevent duplicate data is described in the [[ts.Indexer]].
