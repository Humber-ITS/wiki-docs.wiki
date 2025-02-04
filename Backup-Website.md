# What is a Drupal Backup

A complete Drupal Website backup consists of a zip file containing the website source code, and a dump of the SQL database. Drupal Websites are strongly coupled with their databases, so it is important to back up both of these at the same time and to only restore the website from matching source code & database backups. 

**Note:** If the database backup does not match the source code backup, this can result in database corruption, and a potential for many hard to diagnose errors. 

# Backup Source Code

The sourcecode is essentially Drupal Core, and custom module and theme files which make up the website.

## Zip

1. Go to the parent directory containing the Drupal project

2. Run the below command: 

```
tar -czvf yyyy-mm-dd-sitename.tar.gz foldername
```

Use the naming convention to maintain consistency. 

## Unzip

This can later be unzipped with: 

```
tar -xzvf yyyy-mm-dd-sitename.tar.gz
```

# Backup Database

The database contains content, entity data, and a large number of tables required for many modules to function. 

## Exporting Database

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

## Importing Database

Make sure the correct SQL dump is imported to the correct database. 

1. Open MySQLWorkbench.

2. Under Schemas open the database and the Tables dropdown. Select all tables and right click them, then click `Drop all # tables` and confirm. 

3. Click `Server` > `Data Import`.

4. Under **Import Options** click `Import from Self-Contained File`.

5. Beside the file path click the 3 dots and browse for the database backup.

6. Under `Default Schema to be Imported To` and select the database from the dropdown.