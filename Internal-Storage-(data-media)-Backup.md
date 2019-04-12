# Table of Contents
1. [About](#About)
1. [GUI Backup](#gui-backup)
1. [GUI Restore](#gui-restore)
1. [ADB Backup](#adb-backup)
1. [ADB Restore](#adb-restore)
1. [Random TODO/Fix list](#random-todo--fix-list)
1. [Tests](#tests)
1. [Known issues](#known-issues)

***

# About

Describes the concept and implementation of the Internal Storage backup in TWRP (not noob-friendly).

The Internal Storage will be referenced as data/media in this description.

Related github issues:
* https://github.com/TeamWin/Team-Win-Recovery-Project/issues/276
* https://github.com/TeamWin/Team-Win-Recovery-Project/issues/176

## Concept 

### GUI Backup

These are the main parts of the backup in TWRP:

* _**IMPLEMENTED:**_ The TWRP maintainer may enable `TW_BACKUP_ALLOW_DATA_MEDIA := true` in the BoardConfig.mk which sets just a default:
  * if set `true` it will include data/media in backups
  * if _unset_ or set to `false` not.
Again this is just a _default_ because:
* _**IMPLEMENTED:**_ The user can enable/disable the backup inclusion of data/media in 
  * `Settings -> General -> Include internal storage in backup/restore`
  * Example pic: [Settings screen](https://raw.githubusercontent.com/steadfasterX/jenkins_scripts/patching/tempdocs/Screenshots/twrp_settings.png)
* When enabled:
  * _**IMPLEMENTED:**_ if the target storage is set to the internal storage it will be reset to external_sd as you can not backup on the same place which you currently backup (technically possible but not implemented that way)
  * Example pic: [Backup Storage](https://github.com/steadfasterX/jenkins_scripts/raw/patching/tempdocs/Screenshots/twrp_backup_2_select_storage.png)
  * _**IMPLEMENTED:**_ the special data/media "partition" will be displayed and can be chosen for the backup like usual ones can but by default will be deselected
  * Example pic: [Backup List](https://raw.githubusercontent.com/steadfasterX/jenkins_scripts/patching/tempdocs/Screenshots/twrp_backup_1_default.png)
  * Example pic: [Select Internal Storage](https://raw.githubusercontent.com/steadfasterX/jenkins_scripts/patching/tempdocs/Screenshots/twrp_backup_3_select_datamedia.png)
  * Example pic: [Backup Run](https://raw.githubusercontent.com/steadfasterX/jenkins_scripts/patching/tempdocs/Screenshots/twrp_backup_4_finished.png)
* _**IMPLEMENTED:**_ create an own datamedia backup file!!
* _**IMPLEMENTED:**_ ensure the format of datamedia backup file gets set correctly (autodetected)


### GUI Restore

These are the main parts of the restore in TWRP:

* _**IMPLEMENTED:**_ When selecting Data partition TWRP will wipe /data without /data/media as usual
* _**IMPLEMENTED:**_ When user-setting for data/media is enabled the restore list will show the Internal Storage backup - if the user-setting is disabled the Internal Storage will not be listed for restoring!
  * Example pic: [Restore Select](https://raw.githubusercontent.com/steadfasterX/jenkins_scripts/patching/tempdocs/Screenshots/twrp_restore_1_select.png)
* _**IMPLEMENTED:**_ Selecting the Internal Storage (data/media) TWRP will skip wiping of /data and /data/media - so in fact will wipe **nothing** (if a user wants a complete clean device he/she must FORMAT data or wipe /data/media in the TWRP advanced menu! Thats known and WANTED behavior)
* _**IMPLEMENTED:**_ It is possible to restore just the Internal Storage (data/media)
If the user do not select _Data_ but _Internal Storage_ TWRP will only extract/restore data/media
* _**IMPLEMENTED:**_ If the user selected the "Include internal Storage" option in settings a warning page will be displayed and **all files will be overwritten** ( no(!) wipe before though ). That means files which are not in the backup stay there and files which are named exactly the same as in the backup gets overwritten. Thats known and WANTED behavior. If a full clean data/media is needed the Wipe menu has to be used.
  * Example pic: [Restore Warning](https://raw.githubusercontent.com/steadfasterX/jenkins_scripts/patching/tempdocs/Screenshots/twrp_restore_2_warning.png)
  * Example pic: [Restore Progress](https://raw.githubusercontent.com/steadfasterX/jenkins_scripts/patching/tempdocs/Screenshots/twrp_restore_3_progress.png)


### ADB Backup

* _**IMPLEMENTED:**_ `adb backup --twrp data/media` for example will just backup the Internal Storage 
* _**TO-DO:**_ optimize `data/media` to e.g. `internalstorage` or `internal` instead
* _**TO-DO:**_ backup-size calculation is wrong (missing corrected datamedia handling)


### ADB Restore

* _**FIXED:**_ fix crashing on restoring datamedia
* _**TO-DO:**_ fully working restore (atm WIP)
* _**TO-DO:**_ check if we can force the warning page like in the regular backup when datamedia gets restored..

----

## Random TODO / FIX list

* remove all sfxdebug log infos
* when datamedia backup is enabled and no external sdcard is available the target backup storage will be set to external sdcard regardless. This results in non-working backups (as all goes to the ramdisk..)
--> that parts must be fixed:
  * https://github.com/steadfasterX/bootable_recovery_twrp_fork/blob/android-8.1_datamedia-WIP/data.cpp#L631
  * https://github.com/steadfasterX/bootable_recovery_twrp_fork/blob/android-8.1_datamedia-WIP/partitionmanager.cpp#L2187-L2188
  * possible alternative: popup telling to use ADB backup instead?!
* currently the changes only were made in portrait.xml -> need to be adjusted for watch, landscape..
* upload code for review to TWRP gerrit :1st_place_medal: 
* _**WIP:**_ merge patch to android-9.0 ([code](https://github.com/steadfasterX/bootable_recovery_twrp_fork/commits/android-9.0_datamedia-WIP))

----

* _**IMPLEMENTED:**_  On restore add the possibility to select data/media only (without the rest of /data)
* xml translations:
  *  _**IMPLEMENTED:**_ ALL (based on en.xml)
  *  _**TRANSLATED:**_ de
* _**IMPLEMENTED:**_ maybe: set text dynamic for Data in the partition listing: "Data incl. internal storage" and "Data excl. internal storage"
* _**FIXED:**_ bug: initial setup is set but not active for include internal storage (settings, TW_BACKUP_ALLOW_DATA_MEDIA)

## Tests

The following is a non-exhaustive list of tests to complete (striked are DONE):

* GUI
  * ~backup~
  * ~restore~
* ADB
  * ~backup~
  * ~restore~
* OTG (I can't test that..)
  * backup
  * restore
* twrp CLI
  * backup
  * restore
* adopted storage enabled
  * GUI backup
  * ADB backup
  * OTG backup (I cant test that)
  * GUI restore
  * ADB restore
  * OTG restore (I cant test that)
* device encrypted
  * GUI backup
  * ADB backup
  * OTG backup (I cant test that)
  * GUI restore
  * ADB restore
  * OTG restore (I cant test that)

## Known issues

https://github.com/steadfasterX/bootable_recovery_twrp_fork/issues