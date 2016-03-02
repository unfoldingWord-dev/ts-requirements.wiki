Backups should run regularly across all [Target Translations](https://github.com/unfoldingWord-dev/ts-requirements/wiki/ts.Translator.TargetTranslation) no matter where the user is at in the app in order to ensure user data is safe.

* **Backup Interval**: 10 minutes
* **Backup format**: [tstudio](https://github.com/unfoldingWord-dev/ts-requirements/wiki/tStudio-Archive)
* **Backup name**: `<target translation id>.backup.tstudio`
* **Backup location**: `~/translationStudio/automatic_backups` (configurable)

##Backup Constraints
* Auto backup must operate over **all** target translations
* A backup should only occur if the target translation has changed since the last backup
* New backups must replace the previous backup if the commits share a common ancestor
* A prior backup that does not share a common ancestor with the new backup should be renamed to `<target translation id>.yyyy-mm-dd-HH-mm.tstudio`
* Backups must remain even if the target translation is deleted.

> Optionally display a non-intrusive notice to users when a backup is occurring.

##Tips
The [tstudio](https://github.com/unfoldingWord-dev/ts-requirements/wiki/tStudio-Archive) format includes the commit hash in the manifest. The backup process could peek at this when determining if a backup is needed.