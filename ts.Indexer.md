The Indexer provides a performance boost by breaking downloaded content into manageable pieces. This will be used in conjunction with the [[ts.Downloader]].

In order to use the indexer you will need to instantiate it with the correct parameters.
```
Indexer index = new Indexer(string path)
// now you can use the index e.g.
var p = index.getProject('obs');

// given the examples below p would contain the following information
{
  "slug": "obs",
  "sort": "01",
  "date_modified": "20141207",
  "lang_catalog": "https://api.unfoldingword.org/ts/txt/2/obs/languages.json?date_modified=20141207"
}
```

##Interface
For each of the `get` methods below only the information found in their catalogs are included. e.g. if you ask for a project it will only contain the `id`, `date_modified`, `sort` and `languages_catalog` not any information about the languages, resources, or the source.

* `indexProjects(String catalogJson)`
* `indexSourceLanguages(String projectId, String catalogJson)`
* `indexResources(String projectId, String sourceLanguageId, String catalogJson)`
* `Json[] getProjects()`
* `Json[] getSourceLanguages(String projectId)`
* `Json[] getResources(String projectId, String sourceLanguageId)`
* `Json getProject(String projectId)`
* `Json getSourceLanguage(String projectId, String sourceLanguageId)`
* `Json getResource(String projectId, String sourceLanguageid, String resourceId)`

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
The Indexer must be able to retrieve a variety of indexed content based on a set of parameters. The returned data will always be raw Json or an array of raw Json.
