Welcome to the ts-requirements wiki!

Here is an overview of modules and their interfaces used in tS. If you would like to see how these modules interact with each other visit the [[Modules Diagrams]] page. Each of these modules should be self contained packages.

There are some cases where modules will need to be used in close conjunction, but we'll need to work on keeping everything decoupled.

> Note: This is pseudo code. The actual implementation may differ slightly depending on the languages and tools available on each platform.

## ts.Renderer
Accepts structured text and outputs formatted user readable text.

[[Renderer Requirements]]

*Public Methods*
* `string renderUSX(string input)`
* `string renderUSFM(string input)`
* `string renderDokuWiki(string input)`

## ts.Signer
Verifies and generates security signatures

[[Signer Requirements]]

*Public Methods*
* `enum verifySignature(pubkey key, string sig, string data)`
* `pubkey loadPublicKey(string path)`
* `privkey loadPrivateKey(string path)`
* `string sign(privkey key, string data)` returns the signature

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

## ts.Configurator
Handles user and system configuration settings

[[Configurator Requirements]]

*Public Methods*
* `string getString(string key)`
* `int getInt(string key)`
* `bool getBool(string key)`
* `set(string key, string value)`
* `set(string key, int value)`
* `set(string key, bool value)`

## ts.Translator
Manages the life cycle of translation projects

[[Translator Requirements]]

*Public Methods*
* `project getProject(string id)`
* `project[] getProjects()`
* `language getLanguage(string id)`
* `language[] getLanguages()`
* `stageTranslation(frame fr, string text)` stages the changes to be saved
* `saveTranslation()` performs the actual save

## ts.Downloader
Handles browsing and downloading resources from the server

[[Downloader Requirements]]

*Public Methods*
* `project[] downloadProjectList()`
* `language[] downloadLanguageList(project proj)`
* `language downloadLanguage(project proj, language lang)`
* `project downloadProject(project proj)`
* `project[] downloadProjects()`

## ts.Indexer
Generates and retrieves indexes from project sources. Also maintains the raw source files.

[[Indexer Requirements]]

*Public Methods*
* `index(project proj)`
* `index(project proj, language lang)`
* `index(project proj, language lang, resource res)`
* `index(project proj, language lang, resource res, chapter chapt)`
* `index(project proj, language lang, resource res, chapter chapt, frame fr)`

## ts.User
Manages the user profile

[[User Requirements]]

## ts.Uploader
Uploads translation projects to the server and performs necessary validation.

[[Uploader Requirements]]

## ts.Reporter
Handles user notifications within the system in addition to error reporting.

[[Reporter Requirements]]

## ts.Navigator
Maintains the navigation state within the program

[[Navigator Requirements]]

## ts.Networker
Performs networking operations between program instances on the local network.

[[Networker Requirements]]

## ts.Executor
Executes synchronous operations that maintain state and provide progress updates.

[[Executor Requirements]]

## ts.Migrator
Performs migration operations between program releases.

[[Migrator Requirements]]
