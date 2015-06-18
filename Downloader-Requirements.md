The Downloader accesses the [translationStudio API](https://door43.org/en/dev/api/translationstudio) in a data efficient manner. Caching and incremental downloads allow users to browse available resources with minimal bandwidth consumption.

## Caching
The downloader must cache downloaded resources that include a `date_modified` attribute in their url.
The only exception is the top of the api (the projects catalog) which of course you must always download in order to see if anything has changed.

Example:

    Background:
    We need to download the latest English obs language catalog.
    We have already downloaded a version of the catalog with date_modified=20150618.

    Steps:
    Download the projects catalog.
    Check the date_modified value of the English obs language catalog url
    If the new date_modified is greater than our cached value then download the file.
    Otherwise use the cached language catalog.

