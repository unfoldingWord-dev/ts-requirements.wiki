The Indexer provides a performance boost by breaking downloaded or imported content into manageable pieces and allows for quick retrieval of that content and metadata. This will be used at the App level as well as in conjunction with [[ts.Downloader]] and [[ts.Importer]].

Start by importing the Indexer
```
var Indexer = require('./indexer').Indexer;
```
In order to use the indexer you will need to instantiate it with the correct parameters.

For App
```
var appIndex = new Indexer('app');
```

For [[ts.Downloader]]
```
var downloaderIndex = new Indexer('download');
```

For [[ts.Importer]]
```
var importerIndex = new Indexer('import');
```

Now you can retrieve content and metadata from the respective indexes
```
var p = appIndex.getProject('obs');

// given the example above, p would contain the following information
{
  "slug": "obs",
  "sort": "01",
  "date_modified": "20141207",
  "lang_catalog": "https://api.unfoldingword.org/ts/txt/2/obs/languages.json?date_modified=20141207"
}
```

##Interface
* `indexProjects(String catalogJson)`
* `indexSourceLanguages(String projectId, String catalogJson)`
* `indexResources(String projectId, String sourceLanguageId, String catalogJson)`
* `indexSource(String projectId, String sourceLanguageId, String resourceId, String catalogJson)`
* `indexNotes(String projectId, String sourceLanguageId, String resourceId, String catalogJson)`
* `indexTerms(String projectId, String sourceLanguageId, String resourceId, String catalogJson)`
* `indexQuestions(String projectId, String sourceLanguageId, String resourceId, String catalogJson)`
* `String[] getProjects()` returns an array of project ids
* `String[] getSourceLanguages(String projectId)` returns an array of source language ids
* `String[] getResources(String projectId, String sourceLanguageId)` returns an array of resource ids
* `String[] getChapters(String projectId, String sourceLanguageId, String resourceId)` returns an array of chapter ids
* `String[] getFrames(String projectId, String sourceLanguageId, String resourceId, String chapterId)` returns an array of frame ids
* `String[] getNotes(String projectId, String sourceLanguageId, String resourceId, String chapterId, String frameId)` **NOT FULLY DESIGNED** returns an array of note ids
* `String[] getTerms(String projectId, String sourceLanguageId, String resourceId)` **NOT FULLY DESIGNED** returns an array of term ids
* `String[] getQuestions(String projectId, String sourceLanguageId, String resourceId, String chapterId, String frameId)` **NOT FULLY DESIGNED** returns an array of question ids
* `Json getProject(String projectId)`
* `Json getSourceLanguage(String projectId, String sourceLanguageId)`
* `Json getResource(String projectId, String sourceLanguageid, String resourceId)`
* `Json getChapter(String projectId, String sourceLanguageid, String resourceId, String chapterId)`
* `Json getFrame(String projectId, String sourceLanguageid, String resourceId, String chapterId, String frameId)`

## Generate Indexes
The Indexer must be able to receive Json objects and split them up appropriately to build the index. For example
```
[
  {
    "slug": "obs",
    "sort": "01",
    "date_modified": "20141207",
    "lang_catalog": "https://api.unfoldingword.org/ts/txt/2/obs/languages.json?date_modified=20141207"
  },
  {
    "slug": "luk",
    "sort": "42",
    "meta": ["bible", "nt"],
    "date_modified": "20141207",
    "lang_catalog": "https://api.unfoldingword.org/ts/txt/2/luk/languages.json?date_modified=20141207"
  }
]
```
will be split into two separate files

```
{
  "slug": "obs",
  "sort": "01",
  "date_modified": "20141207",
  "lang_catalog": "https://api.unfoldingword.org/ts/txt/2/obs/languages.json?date_modified=20141207"
}
```
and 
```
{
  "slug": "luk",
  "sort": "42",
  "meta": ["bible", "nt"],
  "date_modified": "20141207",
  "lang_catalog": "https://api.unfoldingword.org/ts/txt/2/luk/languages.json?date_modified=20141207"
}
```
each file will be named appropriately so that the indexer can retrieve the information given just a project id.

Indexing the source will be more complex because there are two levels of separation: chapters and frames.

## Retrieve Indices
The Indexer must be able to retrieve a variety of indexed content based on a set of parameters without having to parse anything. The returned data will always be raw Json or an array of raw Json.

###Index Structure
Here is a contrived example of what the index looks like on the filesystem.

    /
    |-data/
    |     |-links.json
    |     |-00e695f3344c703eddc07b9b2c7a176e/
    |     |     |-obs.json
    |     |     |-gen.json
    |     |
    |     |-0a7c27d190de21880cfbda683fea6837/
    |     |     |-ar.json
    |     |     |-en.json
    |     |
    |     |-0a7c27d190de21880cfbda683fea6835/
    |     |     |-udb.json
    |     |     |-ulb.json
    |     |
    |     |-0a6755d4992b2d0e7b81464bb2bef29f/
    |     |     |-[chapter]/
    |     |     |    |-[frame].json
    |     |     |    ...
    |     |     ...
    |     |
    |     |-0af71949049c563295978b846a2e6d1e/
    |     |     |-[chapter]/
    |     |     |    |-[frame].json
    |     |     |    ...
    |     |     ...
    |     |
    |     |-0b4048ac273900b98e731ac070d5b953/
    |     |     |-[chapter]/
    |     |     |    |-chapter.json
    |     |     |    |-[frame].json
    |     |     |    ...
    |     |     ...
    |     |
    |     |-0bb69e596195560ab94bbb1bba60a4c6/
    |     |     |-term.json
    |     ...
    |
    |-source/
          |-projects_catalog.link (contains "00e695f3344c703eddc07b9b2c7a176e")
          |-obs/
          ...
          |-gen/
               |-languages_catalog.link (contains "0a7c27d190de21880cfbda683fea6837")
               |-ar/
               ...
               |-en/
                   |-resources_catalog.link (contains "0a7c27d190de21880cfbda683fea6835")
                   |-udb/
                   ...
                   |-ulb/
                        |-checking_questions.link (contains "0a6755d4992b2d0e7b81464bb2bef29f")
                        |-notes.link (contains "0af71949049c563295978b846a2e6d1e")
                        |-source.link (contains "0b4048ac273900b98e731ac070d5b953")
                        |-terms.link (contains "0bb69e596195560ab94bbb1bba60a4c6")

The indexer stores all of the data in the `data` directory while the logical structure of the content is organized in the `source` directory. The contents of a file added to the index are organized by an identifier such as `00e695f3344c703eddc07b9b2c7a176e`. This identifier uniquely identifies a version of some content placed into the index. This allows modules using the indexer to utilize the indexer without unnecessarily replicating content.

For example the [[ts.Downloader]] generates an identifier from the content's api url in order to ensure duplicate content is never downloaded (e.g. terms.link). This works because the first time the downloader retrieves a file from the server and gives it to the indexer, any existing content under the related identifier is replaced. The next time the application attempts to download this same content (with the same identifier) it will first check if the content has already been downloaded (it has) and if the `date_modified` in the indexed content indicates it is out of date (it is not). This is particularly critical for the `terms.json` because all Bible translations use the same `terms.json` content.

> NOTE: if no identifier is provided then the indexer should manually generate an identifier by generating an md5 sum of the content being indexed.

## Garbage Collection
The indexer should remove stale content as needed. Changes to the index either by way of new content or removed content may introduce stale content within the index. For example if a url in the api is changed then the identifier that is generated by the [[ts.Downloader]] will change thus introducing a stale folder in the `data` directory. When the identifier in a link file is updated the old identifier should be removed **if not used by any other link file**.


## Link Management
In order to efficiently implement Garbage Collection in the indexer a catalog of identifiers and their usages must be maintained. Using the same logic as links in a unix environment, once the number of links to an identifier reaches 0 the identifier is stale and should be removed. Each time a link file uses an identifier the count for that identifier should be incremented to correctly reflect the number of links to that identifier.

This identifier+link information is stored in the `data/links.json` file. Below is an example links file reflecting the example index structure above

```
{
  "00e695f3344c703eddc07b9b2c7a176e":1,
  "0a7c27d190de21880cfbda683fea6837":1,
  "0a7c27d190de21880cfbda683fea6835":1,
  "0a6755d4992b2d0e7b81464bb2bef29f":1,
  "0af71949049c563295978b846a2e6d1e":1,
  "0b4048ac273900b98e731ac070d5b953":1,
  "0bb69e596195560ab94bbb1bba60a4c6":1
}
```
In the link structure previously discussed we don't have any duplicate links so each identifier has a count of 1. However, if we had another project in the `source` directory who's `terms.link` file linked to the identifier `0bb69e596195560ab94bbb1bba60a4c6` then that identifier would have a count of `2` in the example above.