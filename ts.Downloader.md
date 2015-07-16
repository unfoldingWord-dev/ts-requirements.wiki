The Downloader accesses the [translationStudio API](https://door43.org/en/dev/api/translationstudio) in a data efficient manner. Caching and incremental downloads allow users to browse available content with minimal bandwidth consumption.

##Interface
* `String downloadProjectList()`
* `String downloadSourceLanguageList(String projectId)`
* `String downloadResourceList(String projectId, String sourceLanguageId)`
* `String downloadSource(String projectId, String sourceLanguageId, String resourceId)`
* `String downloadTerms(String projectId, String sourceLanguageId, String resourceId)`
* `String downloadNotes(String projectId, String sourceLanguageId, String resourceId)`
* `String downloadCheckingQuestions(String projectId, String sourceLanguageId, String resourceId)`

>Note: the methods above that receive id's will look into the downloader index to retrieve the correct url for downloading.

## Indexing
The downloader will send downloaded content to the [[ts.Indexer]] which will process the data and store it in a form efficient for loading later on.

## Incremental
The downloader must be able to download enough information to determine if there are new or updated projects on the server. e.g. the projects catalog, languages catalog, and resources catalog. This initial set of information will be used when setting up an UI for browsing online content. In this manner users will be able to browse the available content while downloading a minimal amount of data. When the user chooses some content to download from the afore mentioned UI, the downloader must be able to finish downloading the specified content. e.g. the source, notes, checking questions, etc.

## Optimization
The downloader must not download duplicate content. All content in the api is uniquely identified by it's url (excluding any query parameters). The [[ts.Indexer]] is specifically designed to accommodate this by associating indexed content with a unique identifier. 

An identifier is created by generating an md5 sum of the content's api url excluding all query parameters. When sending content to the indexer the downloader should include the appropriate identifier in the arguments. The details of how the identifier is used to prevent duplicate data is described in the [[ts.Indexer]].
