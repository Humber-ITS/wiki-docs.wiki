# Local vs Staging vs Production

ITS is made up of three websites. The **Local** website is constantly being built and improved, and a **Staging** website to test the changes on a server. Finally, a **Production** website is what the clients see. All three of the websites have their own databases which are strongly coupled to the source code. When the wrong version of the source code is deployed with the wrong database, the website may temporarily break at best, or could become corrupted at worst. 

The issue arises when the production database changes so drastically that the local source code is no longer compatible with it. This happens when the production version sees content added or removed while the local website is also updated or upgraded. To avert this, we decided to make the majority of the large changes on the local version of the site and re-deploy it, and to only make small changes on the production site itself.

# Deploying ITS

Deploying the ITS website consists of: 

1. Pushing the local changes to origin
2. Pulling them to staging and production
3. Exporting the local database and converting the collation
4. Importing the database to staging and production
5. Manually importing the files directory

**Note:** The `/files` directory contains all the photos and videos uploaded to the website and sensitive files like `settings.php`. Because of this, the `/files` should be ignored by git and imported manually.

## Preparing for Deployment

Before preparing for deployment, [backup the local website](https://github.com/Humber-ITS/wiki-docs/wiki/Backup-Website). 

In order to prepare for deployment, both the develop and main branch needs to be pushed to origin. 

### Optional: Export Config

In some cases where the website has active users that submit new content, it cannot be solely maintained locally and then deployed by overwriting the production version. For this reason, it is recommended to export the config with the below command before committing the changes and pushing them to develop/main with Git.

```
drush cex
```

This allows the config to be imported with `drush deploy`. This is explained further in Updating a Live Site below.

## Importing Database

Make sure the correct SQL dump is imported to the correct database. For example, for staging & production use the `57` version of the SQL dump. 

**Note:** When deploying an existing site, you must go into SQL workbench and drop the database tables first, or importing may yield unexpected results.

1. Open MySQLWorkbench.

2. Under Schemas open the database and the Tables dropdown. Select all tables and right click them, then click `Drop all # tables` and confirm. 

3. Click `Server` > `Data Import`.

4. Under **Import Options** click `Import from Self-Contained File`.

5. Beside the file path click the 3 dots and browse for the database backup.

6. Under `Default Schema to be Imported To` and select the database from the dropdown.

## Importing the Source-code

1. Connect to the staging or production servers using SSH. 
2. Set the website to maintenance mode and `git reset --hard` in preparation for `git pull`. 

```
drush state:set system.maintenance_mode 1
drush cache:rebuild
git reset --hard
```

3. Git pull the develop branch into the staging server, or the main branch into the production server. 

```
git pull
```

4. If the `/files` directory contains anything, delete the contents of the directory, and drag in the files from the local website using an app like Cyberduck.
5. Disable maintenance mode and rebuild the cache.

```
drush state:set system.maintenance_mode 0
drush cache:rebuild
```

6. Fix permissions. This ensures that the source code and files directory have the correct permissions to ensure security and functionality. 

```
chmod 775 -R *
chmod 777 -R web/sites/default/files
```

# Updating a Live Site

In the event that significant changes were made on the production website, it might make sense to import the source-code changes to the production website. The difference here is that rather than importing the source code and the database, we are just importing the source code and using drush processes to update the existing database with new records. 

## Importing the Source-code

1. Connect to the staging or production servers using SSH. 
2. Set the website to maintenance mode and `git reset --hard` in preparation for `git pull`. 

```
drush state:set system.maintenance_mode 1
drush cache:rebuild
git reset --hard
```

3. Git pull the develop branch into the staging server, or the main branch into the production server. 

```
git pull
```

4. If the `/files` directory contains anything, delete the contents of the directory, and drag in the files from the local website using an app like Cyberduck.
5. Install new packages with composer and deploy with drush.

```
composer install --no-dev
drush deploy
```

6. Disable maintenance mode and rebuild the cache.

```
drush state:set system.maintenance_mode 0
drush cache:rebuild
```

7. Fix permissions. This ensures that the source code and files directory have the correct permissions to ensure security and functionality. 

```
chmod 775 -R *
chmod 777 -R web/sites/default/files
```
