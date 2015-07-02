The Downloader accesses the [translationStudio API](https://door43.org/en/dev/api/translationstudio) in a data efficient manner. Caching and incremental downloads allow users to browse available content with minimal bandwidth consumption.

##Interface
* `project[] downloadProjectList()`
* `language[] downloadLanguageList(project proj)`
* `language downloadLanguage(project proj, language lang)`
* `project downloadProject(project proj)`
* `project[] downloadProjects()`

## Caching
The downloader must cache downloaded content that include a `date_modified` parameter in their url.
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

## Incremental
The downloader must be able to download enough information to determine if there are new or updated projects on the server. e.g. the projects catalog, languages catalog, and resources catalog. This initial set of information will be used when setting up an UI for browsing online content. In this manner users will be able to browse the available content while downloading a minimal amount of data. When the user chooses, from the afore mentioned UI, some content to download at that point the downloader must be able to finish downloading the specified content. e.g. the source, notes, checking questions, etc.

## Optimization
The downloader must not download duplicate content. All content in the api is uniquely identified by it's url (excluding any query parameters).
In order to prevent duplicate downloads the downloader should generate and store an md5 sum of the content's url. The suggested practice is to name the downloaded content file with the md5 sum. e.g. `[md5 sum].json`.
Before the downloader downloads some content from the api it should first check for a matching cached md5 sum and satisfy the *caching* requirements for it's related date_modified value.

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

###Example Downloads Directory
Here is a contrived example of what the downloaded content will look like on the filesystem.

    /
    |-data/
    |     |-00e695f3344c703eddc07b9b2c7a176e
    |     |-0a7c27d190de21880cfbda683fea6837
    |     |-0a7c27d190de21880cfbda683fea6837
    |     |-0a6755d4992b2d0e7b81464bb2bef29f
    |     |-0af71949049c563295978b846a2e6d1e
    |     |-0b4048ac273900b98e731ac070d5b953
    |     |-0bb69e596195560ab94bbb1bba60a4c6
    |     ...
    |     |-0a9d293d12b3fe501c7d256f90c77dd1
    |
    |-sourceTranslations/
          |-projects_catalog.link (contains "00e695f3344c703eddc07b9b2c7a176e")
          |-obs/
          ...
          |-gen/
               |-languages_catalog.link (contains "0a7c27d190de21880cfbda683fea6837")
               |-ar/
               ...
               |-en/
                   |-resources_catalog.link (contains "0a7c27d190de21880cfbda683fea6837")
                   |-udb/
                   ...
                   |-ulb/
                        |-checking_questions.link (contains "0a6755d4992b2d0e7b81464bb2bef29f")
                        |-notes.link (contains "0af71949049c563295978b846a2e6d1e")
                        |-source.link (contains "0b4048ac273900b98e731ac070d5b953")
                        |-terms.link (contains "0bb69e596195560ab94bbb1bba60a4c6")

You can see that the actual data from the api is all stored in the `data` directory while the relative structure of the available content is organized in a meaningful way.

## Garbage Collection
The downloader should remove cached content that is no longer in use. Changes to the api or other events may introduce stale content within the application. The downloader should be prepared to clean up stale content.

## Indexing
The downloader will interact with the [[ts.Indexer]] in some fashion that's not clear at this moment. When new content is downloaded the indexer will need to be notified so that stale indexes can be rebuilt.