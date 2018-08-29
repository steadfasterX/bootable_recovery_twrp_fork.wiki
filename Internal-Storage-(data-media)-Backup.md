# About

Describes the concept and implementation of the Internal Storage backup in TWRP (not noob-friendly).

The Internal Storage will be referenced as data/media in this description.

## Concept 

### Backup

These are the main parts of the backup in TWRP:

* _**IMPLEMENTED:**_ The TWRP maintainer may enable `TW_BACKUP_INCLUDE_DATA_MEDIA := true` in the BoardConfig.mk which sets just a default:
  * if set `true` it will include data/media in backups
  * if _unset_ or set to `false` not.
Again this is just a _default_ because:
* _**IMPLEMENTED:**_ The user can enable/disable the backup inclusion of data/media in `Settings -> General -> Include internal storage in backup`
* When enabled:
  * _**IMPLEMENTED:**_ if the target storage is set to the internal storage it will be reset to external_sd as you can not backup on the same place which you currently backup (technically possible but not implemented that way)
  * _**IMPLEMENTED:**_ if the user selects the Data partition the backup will be done including data/media (when setting is enabled) or as usual without (when setting is disabled)
* _**TODO:**_ create an own datamedia backup file... (damn that requires to revert a lot of stuff...)

### Restore

These are the main parts of the restore in TWRP:

* _**IMPLEMENTED:**_ On restore TWRP will wipe /data without /data/media in any case (if a user wants a complete clean device he/she must FORMAT data or wipe /data/media in the TWRP advanced menu)
* _**IMPLEMENTED:**_ On restore TWRP tries to detect if the Data backup includes also data/media and if yes it offers the _**choice**_ (default = disabled) to restore including data/media. 
* _**TODO:**_ If the user do not select the option it will restore without data/media
* _**TODO:**_ It is possible to restore just the internal storage (data/media):
If the user do not select _Data_ but _Internal Storage_ TWRP will only extract/restore data/media
* _**TODO:**_ If the user selects the option a warning page will be displayed and **all files will be overwritten** (no wipe before though). That means files which are not in the backup stay there and files which are named exactly the same as in the backup gets overwritten.


## Random TODO / FIX list

* adb backup / restore test (may not work yet)
* twrp binary backup / restore test (may not work yet)
* On restore add the possibility to select data/media only (without the rest of /data)
* xml translations?!
* currently the changes only were made in portrait.xml -> need to be adjusted for watch, landscape..
* maybe: set text dynamic for Data in the partition listing: "Data incl. internal storage" and "Data excl. internal storage"
* bug: initial setup is set but not active for include internal storage (settings, TW_BACKUP_INCLUDE_DATA_MEDIA)