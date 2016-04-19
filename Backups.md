#Version 3

##Automatic Backups
Backups should run regularly across all [[Target Translation]]s no matter where the user is at in the app in order to ensure user data is safe.

* **Backup Interval**: 10 minutes
* **Backup format**: [[tStudio Archive]]
* **Backup name**: `<target translation id>.tstudio`
* **Backup location**: `~/translationStudio/automatic_backups` (configurable)

###Backup Constraints
* Auto backup must operate over **all** [[Target translation]]s
* A backup should only occur if the target translation has changed since the last backup
* New backups must replace the previous backup if the commits share a common ancestor
* A prior backup that does not share a common ancestor with the new backup is now orphaned. See Orphaned Backups.
* Backups must remain even if the target translation is deleted.
* Optionally display a non-intrusive notice to users when auto backup is running.

> **TIP**

> The [[tStudio Archive]] format includes the commit hash in the manifest. The backup process could peek at this when determining if a backup is needed.

##Manual Backups
Users may also manually perform backups on one or more [[Target Translation]]s.

* **Backup format**: [[tStudio Archive]]
* **Backup name**: `<target translation id>.tstudio`
* **Backup location**: `~/translationStudio/backups` (configurable)

###Backup Constraints
* Backups may include a single or multiple [[Target Translation]](s).
* Users should be prompted for the backup location (starting at the default backup location)
* A warning should be displayed to the user if a new backup would overwrite an existing backup
* Backups must remain even if the target translation is deleted.

##Orphaned Backups
In certain situations a backup may become orphaned. When this happens it should be renamed to avoid losing valuable translation information.

To properly orphan a backup simply place a timestamp on the end of the file name just before the extension:

```
<target translation id>.yyyy-MM-dd_HH.mm.ss.tstudio
```

##Conflicting Backups
In certain situations the application may need to generate a backup that would conflict with either existing or future backups. In such cases a "conflicting backup" should be created.

To properly create a conflicting backup insert a timestamp and  `conflict` between the file name and the file extension:

```
<target translation id>.yyyy-MM-dd_HH.mm.ss.conflict.tstudio
```

##Online Backups
Online backups operate almost exactly as in [[Publishing]]. The only difference is the lack of tagging and the user does not go through a stepped workflow before backing up.
