The Downloader accesses the [translationStudio API](https://door43.org/en/dev/api/translationstudio) in a data efficient manner. Caching and incremental downloads allow users to browse available resources with minimal bandwidth consumption.

> [Interface](https://github.com/unfoldingWord-dev/ts-requirements/wiki/Module-Interfaces#tsdownloader)

## Caching
The downloader must cache downloaded resources that include a `date_modified` parameter in their url.
The only exception is the top of the api (the projects catalog) which of course you must always download in order to see if anything has changed.

Example:

    Background:
    We need to download the latest English obs language catalog.
    We have already downloaded a version of the catalog with date_modified=20150618.

    Steps:
    Download the projects catalog.
    Check the date_modified value of the English obs language catalog url.
    If the new date_modified is greater than our cached value then download the file.
    Otherwise use the cached language catalog.

## Optimization
The downloader must not download duplicate content. All content in the api is uniquely identified by it's url (excluding any query parameters).
In order to prevent duplicate downloads the downloader should generate and store an md5 sum of the resource url. The suggested practice is to name the downloaded resource file with the md5 sum. e.g. `[md5 sum].json`.
Before the downloader downloads a resource from the api it should first check for a matching cached md5 sum and satisfy the *caching* requirements for it's related date_modified value.

Example:

    Background:
    We need to download the latest English Genesis key terms.
    We have already downloaded a version of the key terms and stored the md5 sum.
    
    Steps:
    Download the projects catalog.
    Download the languages catalog (according to *caching* and *optimization* requirements).
    Download the resources catalog (according to *caching* and *optimization* requirements).
    Generate an md5 sum of the key terms catalog url (excluding any url parameters).
    Look for a matching cached md5 sum.
    Follow the *caching* requirements for the related date_modified value and the new date_modified value.

## Garbage Collection
The downloader should remove cached resources that are no longer in use. Changes to the api or other events may introduce stale resources within the application. The downloader should be prepared to clean up orphaned resources.

## Indexing
The downloader will interact with the [Indexer](https://github.com/unfoldingWord-dev/ts-requirements/wiki#tsindexer) in some fashion that's not clear at this moment. When new resources are downloader the indexer will need to be notified so that stale indexes can be rebuilt.