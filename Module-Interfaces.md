Here is an overview of modules and their interfaces used in tS. This list is ordered by priority of development. If you would like to see how these modules interact with each other visit the [[Modules Diagrams]] page. Each of these modules should be self contained packages.

There are some cases where modules will need to be used in close conjunction, but we'll need to work on keeping everything decoupled.

> Note: This is pseudo code. The actual implementation may differ slightly depending on the languages and tools available on each platform.

## ts.Configurator
Handles user and system configuration settings. e.g. if you want to retrieve or store a setting in the application you must talk to the configurator.

[[Configurator Requirements]]

*Public Methods*
* `string getString(string key)`
* `int getInt(string key)`
* `bool getBool(string key)`
* `set(string key, string value)`
* `set(string key, int value)`
* `set(string key, bool value)`

## ts.Indexer
Generates and retrieves indexes from project sources. This is particular important in mobile environments where resources are limited. Generating an index of the project sources will allow the application to retrieve only the necessary information thus conserving resources.

[[Indexer Requirements]]

*Public Methods*
* `index(project proj)`
* `index(project proj, language lang)`
* `index(project proj, language lang, resource res)`
* `index(project proj, language lang, resource res, chapter chapt)`
* `index(project proj, language lang, resource res, chapter chapt, frame fr)`

## ts.Downloader
Handles browsing and downloading resources from the server. The application will come pre-packaged with resources, however updates will become available from time to time. The downloader will provide the interface between the server api and the resources available on the app.

[[Downloader Requirements]]

*Public Methods*
* `project[] downloadProjectList()`
* `language[] downloadLanguageList(project proj)`
* `language downloadLanguage(project proj, language lang)`
* `project downloadProject(project proj)`
* `project[] downloadProjects()`

## ts.Renderer
Accepts structured text and outputs formatted user readable text. The text found in resources downloaded from the server or pre-packaged with the application may be structured in a number of different formats. The renderer will the text for viewing in the ui.

[[Renderer Requirements]]

*Public Methods*
* `string renderUSX(string input)`
* `string renderUSFM(string input)`
* `string renderDokuWiki(string input)`

## ts.Navigator
Maintains the navigation state within the program. The application ui will remain loosely coupled so that it can be easily updated/fixed/changed. The navigator will serve as the boilerplate on which the ui functions. In general the ui should *only* communicate directly with the navigator.

[[Navigator Requirements]]

*Public Methods*

> The navigator is a new module and an interface has not been defined for it yet. The interface will evolve as the first version of the module is developed.

## ts.Translator
Manages the life cycle of translation projects

[[Translator Requirements]]

*Public Methods*
* `project getLastProject()` returns the project that was last opened
* `project getProject(string projectId, string sourceLanguageId, string resourceId)` return a project by id
* `project[] getProjects()` returns the list of all projects
* `targetLanguage getTargetLanguage(string targetLanguageId)` returns a target language by id
* `targetLanguage getTargetLanguage(project p)` returns the current target language for the project
* `targetLanguage[] getTargetLanguages()` returns the list of all target languages
* `targetLanguage getLastTargetlanguage()` returns the current target language for the last opened project

## ts.User
Manages the user profile

[[User Requirements]]

## ts.Uploader
Uploads translation projects to the server and performs necessary validation.

[[Uploader Requirements]]

## ts.Reporter
Handles user notifications within the system in addition to error reporting.

[[Reporter Requirements]]

*Public Methods*
* `logNotice(string message)`
* `logWarning(string message)`
* `logError(string message)`
* `reportBug(string message=null)`
* `reportCrash(string message=null)`

## ts.Exporter
Exports a translation project into a specified format

[[Exporter Requirements]]

*Public Methods*
* `string exportProject(project proj, string destpath)`
* `string exportDokuWiki(project proj, string destpath)`
* `string exportUSFM(project proj, string destpath)`
* `string exportUSX(project proj, string destpath)`

## ts.Importer
Imports a translation from a supported file format into a translation project.

[[Importer Requirements]]

*Public Methods*
* `project importProject(string sourcepath)`
* `project importDokuWiki(string sourcepath)`
* `project importUSFM(string sourcepath)`
* `project importUSX(string sourcepath)`

## ts.Networker
Performs networking operations between program instances on the local network.

[[Networker Requirements]]

## ts.Signer
Verifies and generates security signatures

[[Signer Requirements]]

*Public Methods*
* `enum verifySignature(pubkey key, string sig, string data)`
* `pubkey loadPublicKey(string path)`
* `privkey loadPrivateKey(string path)`
* `string sign(privkey key, string data)` returns the signature

## ts.Executor (uncertain)
Executes synchronous operations that maintain state and provide progress updates.

[[Executor Requirements]]

## ts.Migrator (uncertain)
Performs migration operations between program releases.

[[Migrator Requirements]]
