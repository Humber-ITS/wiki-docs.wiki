# What is a Drupal Backup

A complete Drupal Website backup consists of a zip file containing the website source code, and a dump of the SQL database. Drupal Websites are strongly coupled with their databases, so it is important to back up both of these at the same time and to only restore the website from matching source code & database backups. 

**Note:** If the database backup does not match the source code backup, this can result in database corruption, and a potential for many hard to diagnose errors. 

# Before Backing Up

It is recommended (but not required) to turn off CRON and clear the cache before making a backup. This is mostly so the processes don't overlap and result in corruption. 

# Backup Source Code

The sourcecode is essentially Drupal Core, and custom module and theme files which make up the website.

## Zip

1. Go to the parent directory containing the Drupal project

2. Run one of the below commands: 

### From Parent Folder on Local

```
tar -czvf yyyy-mm-dd-sitename.tar.gz foldername
```

### From Site Root on Staging or Production

```
tar -czvf /home/ciesinsg/backups/yyyy-mm-dd-sitename.tar.gz .
```

**Note:** The `/home/ciesinsg/backups` should be changed to your username, or adjusted in the future if the server architecture changes.

## Unzip

This can later be unzipped by dragging it into the desired parent folder and running the below command: 

```
tar -xzvf yyyy-mm-dd-sitename.tar.gz
```

# Backup Database

The database contains content, entity data, and a large number of tables required for many modules to function. 

## Exporting Database using MySQL Workbench (Local)

1. Open MySQLWorkbench.

2. Click `Server` > `Data Export`.

3. Checkmark which database to export. 

4. Under **Export Options** click `Export to Self-Contained File`. 

5. In the file path, change the name of the file to `yyyy-mm-dd-sitename.sql`.

6. Click `Start Export`. 

### Converting to old SQL Versions

The export from the latest SQL version (8.0.34) needs to be converted before importing into an older SQL version due to differences in character set and collation. 

**Note:** Make a copy of the database dump, and only change the collation on one of the copies. This will ensure that you have a backup that can be imported into both database versions, and will provide redundancy against corruption. 

This can be done with the below commands: 

1. Convert Collation.

```
sed -i '' s/utf8mb4_0900_ai_ci/utf8_general_ci/g dump-name.sql
```

2. Convert Character Set.

```
sed -i '' s/utf8mb4/utf8/g dump-name.sql
```

## Exporting Database using mysqldump (Staging & Production)

You can export the database from the website root folder on the staging or production sites by running the below code:

```
mysqldump -h (connection string) -u (user) -p --no-tablespaces --column-statistics=0 --set-gtid-purged=OFF cab > /home/ciesinsg/backups/yyyy-mm-dd-site-name.sql
```

Enter the connection string, sql uername and site name. Once you run this, it will prompt you for the SQL user pass before creating a database dump. 

**Note:** This will dump the staging/production version of the database which should be on an older version than local. This means it is backwards compatible and does not need to be converted to an older SQL version or collation - it is simply ready to go out of the box.