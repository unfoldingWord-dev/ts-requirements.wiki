Below is an overview of modules and their interfaces used in tS. The specifications defined on this and subsequent pages are designed to be agnostic to platform. If you would like to see how these modules interact with each other visit the [[Module Hierarchy]] page.

Each module should be self contained as much as possible. There will be cases where modules will need to be used in close conjunction, but limiting this coupling will greatly reduce the possibility of bugs.

## [[ts.App]]
Handles the application context. This will be globally accessible and provide utilities such as generators for use in all areas of the application.

## [[ts.Configurator]]
Handles user and system configuration settings. e.g. if you want to retrieve or store a setting in the application you must talk to the configurator.

## [[ts.Indexer]]
Generates and retrieves indexes from project sources. This is particular important in mobile environments where resources are limited. Generating an index of the project sources will allow the application to retrieve only the necessary information thus conserving resources.

## [[ts.Downloader]]
Handles browsing and downloading resources from the server. The application will come pre-packaged with resources, however updates will become available from time to time. The downloader will provide the interface between the server api and the resources available on the app.

## [[ts.Renderer]]
Accepts structured text and outputs formatted user readable text. The text found in resources downloaded from the server or pre-packaged with the application may be structured in a number of different formats. The renderer will the text for viewing in the ui.

## [[ts.Navigator]]
Maintains the navigation state within the program. The application ui will remain loosely coupled so that it can be easily updated/fixed/changed. The navigator will serve as the boilerplate on which the ui functions. In general the ui should *only* communicate directly with the navigator.

> The navigator is a new module and an interface has not been defined for it yet. The interface will evolve as the first version of the module is developed.

## [[ts.Translator]]
Manages the life cycle of translation projects

## [[ts.User]]
Manages the user profile

## [[ts.Uploader]]
Uploads translation projects to the server and performs necessary validation.

## [[ts.Reporter]]
Handles user notifications within the system in addition to error reporting.

## [[ts.Exporter]]
Exports a translation project into a specified format

## [[ts.Importer]]
Imports a translation from a supported file format into a translation project.

## [[ts.Networker]]
Performs networking operations between program instances on the local network.

## [[ts.Signer]]
Verifies and generates security signatures

## [[ts.Executor]] (uncertain)
Executes synchronous operations that maintain state and provide progress updates.

## [[ts.Migrator]] (uncertain)
Performs migration operations between program releases.