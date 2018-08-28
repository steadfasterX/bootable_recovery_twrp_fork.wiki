# About

Describes the concept and implementation of the Internal Storage backup in TWRP.
The Internal Storage will be referenced as data/media in this description.

## Concept

These are the main parts of the backup/restore in TWRP:

* The TWRP maintainer may enable `TW_BACKUP_INCLUDE_DATA_MEDIA := true` which sets just a default:
  * if set `true` it will include data/media in backups
  * if unset or false not.
Again this is just a _default_ because:
* The user can enable/disable the backup inclusion of data/media in `Settings -> General -> Include internal storage in backup`
* 