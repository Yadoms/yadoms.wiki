# Maintenance

This page helps to backup the database.

*Backing up database is not available for all database engines.*
 * *SQLite : supported*
 * *PostgreSQL : not supported (not managed by yadoms)*

 
## SQLite database backup



### Setup the backup location

Open the configuration file "yadoms.ini" then set this rule:

````ini

;Define the database backup path
;If database backup exist, it will be overwritten
;Default value : yadoms_backup.db3
sqlite.databaseBackupPath = yadoms_backup.db3

````

**The backup file path MUST NOT be different from database path**

Then restart yadoms.


### Make backup

Open the dashboard and activate the **maintenance** page

Click on the "Start a database backup" button

![](images/maintenance/start.png)

The backup operation could take a while depending on the database size.

![](images/maintenance/running.png)

When the backup ends, some information about last backup are displayed
 * size of backup
 * date of backup
 * the location on the server

 This section will be available until backup file is not deleted.

![](images/maintenance/finished.png)


### Download it to client

As the backup file could be located on the yadoms server (which can be another computer/target), you can download it to the client by clicking the download button

![](images/maintenance/download.png)

### Delete backup 

To delete the backup from the server location, click the "delete" button

![](images/maintenance/delete.png)