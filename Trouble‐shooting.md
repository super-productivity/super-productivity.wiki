## Restoring data from backup

### Standard method
The backup path should be shown under settings and then "Automatic Backups". You can then import the backup under "Import / Export".

### Clearing application data first
In case the app does not properly start (e.g. [inconsistent task state](https://github.com/johannesjo/super-productivity/issues/3052)), the data must be cleared first:

1. locate the backup and possibly make another copy of it (not strictly necessary, but can't hurt :))
1. start the app
1. hit strg+shift+i to open the dev tools
1. go to application/storage
1. hit clear site data
1. hit strg+r to reload the app
1. within SP you go to settings and import the previously located backup
