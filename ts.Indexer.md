The Indexer provides a performance boost by breaking downloaded resources into manageable pieces. This will be used in conjunction with the [[ts.Downloader]].

##Interface
* `index(project proj)`
* `index(project proj, language lang)`
* `index(project proj, language lang, resource res)`
* `index(project proj, language lang, resource res, chapter chapt)`
* `index(project proj, language lang, resource res, chapter chapt, frame fr)`

> Note: the spec for the indexer is in flux. We may move to a jit indexer rather than manually calling an index command.

## Generate Indexes
The Indexer must be able to index a project with all of it's related resources.

## Retrieve Indices
The Indexer must be able to retrieve a variety of indexed content based on the required source language and resource including

* Project
* Chapter
* Frame
