> DEPRECATED

This page illustrates how [modules](https://github.com/unfoldingWord-dev/ts-requirements/wiki/Module-Interfaces) interact with each other and the events that occur in [features](https://github.com/unfoldingWord-dev/ts-requirements/tree/master/features).

## Application Begins
* The application requests a list of projects from the [[ts.Translator]]
* The [[ts.Translator]] creates an instance of the [[ts.Indexer]] using the main `app_index`.
* The [[ts.Translator]] requests the relative raw data from the [[ts.Indexer]]
* The UI is updated to reflect the list of projects.

## Import Source Projects
* The user initiates an import from the UI
* The [[ts.Importer]] receives the path to the file that will be imported
* The [[ts.Importer]] opens and validates the file
* The [[ts.Importer]] creates an instance of the [[ts.Indexer]] using the temporary `import_index`.
* The [[ts.Importer]] create another instance of the [[ts.Indexer]] using the main `app_index`.
* The [[ts.Importer]] sends the contents of the file to the [[ts.Indexer]] to be indexed in the `import_index`.
* The user is prompted to select items to be imported. The two indexes are compared to indicate which items are new/updated.
* The user chooses *project + source language* combinations to import
* The [[ts.Importer]] receives an array of *project + source language* combinations to be imported.
* The [[ts.Importer]] uses the [[ts.Indexer]] instances to copy the relative content from the `import_index` into the `app_index`.
* The [[ts.Importer]] deletes the`import_index`


## Download Source Projects
* The user initiates the server library browser from the UI
* An intermediate tool orchestrates *most* of the following events:
 * An instance of [[ts.Indexer]] is created using the `download_index`
 * Another instance of the [[ts.Indexer]] is created using the `app_index`
 * The [[ts.Downloader]] is directed to download the projects catalog
 * The projects catalog is given to the [[ts.Indexer]] to be indexed in the `download_index`
 * A list of available projects is retrieved from the `download_index`
 * For each available project the corresponding project is retrieved from the `app_index`
   * Available projects that either do not exist in the `app_index` or have been modified since will have their language catalogs downloaded
    * The corresponding language catalogs are retrieved from the `download_index`
    * Language catalogs that already exist in the `download_index` and have not been modified since will not be re-downloaded
    * The [[ts.Downloader]] is directed to download the language catalog for available projects as needed
    * The downloaded language catalogs are sent to the [[ts.Indexer]] to be indexed in the `download_index`
    * A list of available source languages is retrieved from the `download_index`
    * For each available source language the corresponding source language is retrieved from the `app_index`
      * Available source languages that either do not exist in the `app_index` or have been modified since will have their resource catalogs downloaded
      * The corresponding resource catalogs are retrieved from the `download_index`
      * Resource catalogs that already exist in the `download_index` and have not been modified since will not be re-downloaded
      * The [[ts.Downloader]] is directed to download the resource catalog for all available source languages as needed
      * The downloaded resource catalogs are sent to the [[ts.Indexer]] to be indexed in the `download_index`
  * The ui is updated to show available projects for download. The `app_index` and `download_index` are compared to indicate updated/new projects.
  * The user chooses *project + source language* combinations to be downloaded
  * The [[ts.Downloader]] receives an array of *project + source language* combinations to be downloaded
  * The [[ts.Downloader]] downloads the relative content from the server
  * The [[ts.Indexer]] receives the downloaded content to be indexed in the `download_index`
  * The [[ts.Indexer]] instances are use to copy the updates chosen by the user from the `download_index` to the `app_index`