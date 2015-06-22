The Configurator provides a unified system for managing application settings.

> [Interface](https://github.com/unfoldingWord-dev/ts-requirements/wiki/Module-Interfaces#tsconfigurator)

##Defaults
The Configurator must be able to read default settings from a configuration file.

##Read-only values
The Configurator must provide support for read only values that may not be changed in runtime. These read only values will be defined in a configuration file.

##Write-able values
The Configurator must provide support for reading and writing values at runtime.

##Persistent
The Configurator must save configuration changes to the disk so that subsequent instances of the application will be able to retrieve the saved changes.
