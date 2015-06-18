Welcome to the ts-requirements wiki!

Here is an overview of components and their interfaces used in tS. If you would like to see how these components interact with each other visit the [[Components Diagrams]] page.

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

## ts.Translator

## ts.Downloader

## ts.Indexer

## ts.User

## ts.Uploader

## ts.Reporter

## ts.Navigator

## ts.Networker

## ts.Executor

## ts.Migrator

