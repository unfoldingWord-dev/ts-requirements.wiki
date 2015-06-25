The Indexer provides a performance boost by breaking downloaded resources into manageable pieces. This will be used in conjunction with the [Downloader](https://github.com/unfoldingWord-dev/ts-requirements/wiki/Module-Interfaces#tsdownloader).

##Interface
* `index(project proj)`
* `index(project proj, language lang)`
* `index(project proj, language lang, resource res)`
* `index(project proj, language lang, resource res, chapter chapt)`
* `index(project proj, language lang, resource res, chapter chapt, frame fr)`

## Generate Indexes
The Indexer must be able to index a project with all of it's related resources.

## Retrieve Indices
The Indexer must be able to retrieve a variety of indexed content based on the required source language and resource including

* Project
* Chapter
* Frame
