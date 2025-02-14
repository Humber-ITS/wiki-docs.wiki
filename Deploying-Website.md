# Local vs Staging vs Production

ITS is made up of three websites. The **Local** website is constantly being built and improved, and a **Staging** website to test the changes on a server. Finally, a **Production** website is what the clients see. All three of the websites have their own databases which are strongly coupled to the source code. When the wrong version of the source code is deployed with the wrong database, the website may temporarily break at best, or could become corrupted at worst. 

The issue arises when the production database changes so drastically that the local source code is no longer compatible with it. This happens when the production version sees content added or removed while the local website is also updated or upgraded. To avert this, we decided to make the majority of the large changes on the local version of the site and re-deploy it, and to only make small changes on the production site itself.

# Deploying ITS

Deploying the ITS website consists of: 

1. Pushing the changes from Local to origin
2. Pulling them to staging and production
3. Exporting the local database and converting the collation
4. Importing the database to staging and production
5. Manually importing the files directory

**Note:** The `/files` directory contains all the photos and videos uploaded to the website and sensitive files like `settings.php`. Because of this, the `/files` should be ignored by git and imported manually.

## Preparing for Deployment

Before preparing for deployment, backup the local website.

In order to prepare for deployment, both the develop and main branch needs to be pushed to origin. 

## Importing Database

Make sure the correct SQL dump is imported to the correct database. For example, for staging & production use the `57` version of the SQL dump. 

1. Open MySQLWorkbench.

2. Under Schemas open the database and the Tables dropdown. Select all tables and right click them, then click `Drop all # tables` and confirm. 

3. Click `Server` > `Data Import`.

4. Under **Import Options** click `Import from Self-Contained File`.

5. Beside the file path click the 3 dots and browse for the database backup.

6. Under `Default Schema to be Imported To` and select the database from the dropdown.