Welcome to the ts-requirements wiki!

Here is an overview of components and their interfaces used in tS. If you would like to see how these components interact with each other visit the [[Components Diagrams]] page.

> Note: This is pseudo code. The actual implementation may differ slightly depending on the languages and tools available on each platform.

## ts.Renderer
Accepts structured text and outputs formatted user readable text.

* `string renderUSX(string input)`
* `string renderUSFM(string input)`
* `string renderDokuWiki(string input)`

## ts.Signer
Verifies and generates security signatures

* `enum verifySignature(pubkey key, string sig, string data)`
* `pubkey loadPublicKey(string path)`
* `privkey loadPrivateKey(string path)`
* `string sign(privkey key, string data)` returns the signature

## ts.Exporter
Exports a translation project into a specified format

* `string exportProject(project proj, string destpath)`
* `string exportDokuWiki(project proj, string destpath)`
* `string exportUSFM(project proj, string destpath)`
* `string exportUSX(project proj, string destpath)`

## ts.Importer
Imports a translation from a supported file format into a translation project.

* `project importProject(string sourcepath)`
* `project importDokuWiki(string sourcepath)`
* `project importUSFM(string sourcepath)`
* `project importUSX(string sourcepath)`

## ts.Configurator
Handles user and system configuration settings

* `string getString(string key)`
* `int getInt(string key)`
* `bool getBool(string key)`
* `set(string key, string value)`
* `set(string key, int value)`
* `set(string key, bool value)`

## ts.Translator
Manages the life cycle of translation projects

* `project getProject(string id)`
* `project[] getProjects()`
* `language getLanguage(string id)`
* `language[] getLanguages()`

## ts.Downloader
Handles browsing and downloading resources from the server

* `project[] downloadProjectList()`
* `language[] downloadLanguageList(project proj)`
* `language downloadLanguage(project proj, language lang)`
* `project downloadProject(project proj)`
* `project[] downloadProjects()`

## ts.Indexer
Generates and retrieves indexes from project sources. Also maintains the raw source files.

* `index(project proj)`
* `index(project proj, language lang)`
* `index(project proj, language lang, resource res)`
* `index(project proj, language lang, resource res, chapter chapt)`
* `index(project proj, language lang, resource res, chapter chapt, frame fr)`

## ts.User
Manages the user profile

## ts.Uploader
Uploads translation projects to the server and performs necessary validation.

## ts.Reporter
Handles user notifications within the system in addition to error reporting.

## ts.Navigator
Maintains the navigation state within the program

## ts.Networker
Performs networking operations between program instances on the local network.

## ts.Executor
Executes synchronous operations that maintain state and provide progress updates.

## ts.Migrator
Performs migration operations between program releases.