> DEPRECATED - see [[ts.Library]] and [[ts.Translator]].

The importer will be able to import translations in a number of different file formats into the application. These translations can be either source translations e.g. from a gateway language or a translation into one of the target languages.

##Interface
* `project importProject(string sourcepath)`
* `project importDokuWiki(string sourcepath)`
* `project importUSFM(string sourcepath)`
* `project importUSX(string sourcepath)`

When a target translation is imported the `generator` field in it's manifest needs to be updated to match the current app. The same needs to occur when the app is updated.