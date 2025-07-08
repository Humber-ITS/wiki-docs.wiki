# MySQL

## Installation

You need to install two tools to use MySQL locally.

**MySQL Workbench**
The [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) is the software used to connect to the MySQL database.

**MySQL Community Server 8.0.xx**
The [MySQL Community Server](https://dev.mysql.com/downloads/mysql/) is the actual MySQL server you need to run locally. The MySQL Workbench can connect to this server. Currently, MySQL Workbench can only connect to MySQL Community Server 5.7.xx or 8.0.xx, so make sure you download an 8.0.xx version.

## Server Setup

The following instructions are for setup on Mac.

### Add Root Connection

The root connection will be used to connect to the local server and write queries. This can be later used to create new users and databases.

1. Install the downloaded MySQL Community Server 8.0.xx. During the installation it will ask you to set a password. Use the default password option and not legacy. Type in your password carefully as the software will not ask you to verify the password.

2. Open System Settings and scroll to the bottom in the left panel. Select MySQL. In the right side of the window, click Initialize database and enter your password. Once this is complete, click "Start MySQL Server".

<img width="952" alt="1-mysql-settings" src="https://github.com/user-attachments/assets/017c5c8b-9ff9-474f-9c17-8e06bb37d0ab" />

3. Open MySQL Workbench and click the + button.

<img width="1136" alt="2-workbench-add" src="https://github.com/user-attachments/assets/2a80247c-3ae5-462f-bdb5-4bb8ecf59061" />

4. Fill in the connection information as per below:

<img width="912" alt="3-connection-info" src="https://github.com/user-attachments/assets/d79094fe-29e5-4099-a708-905b58ba8e23" />

5. Click "Test Connection". This should prompt a popup asking for your password. Fill it in, making sure to checkmark "Save Password" and click OK. 

<img width="524" alt="4-connection-password" src="https://github.com/user-attachments/assets/7254f87c-e2a2-4099-9342-f87e253e8654" />

6. If you see the below window, the connection is successful. In the Setup New Connection screen, you can now click OK and the connection will be saved. 

<img width="372" alt="5-success" src="https://github.com/user-attachments/assets/68c4521a-88e0-4c86-92c7-5cdf81cd9e32" />

## Create New Database

Each local website requires a unique user and schema. In MySQL the schema is synomymous with database. The website is configured to use the created user to access the database.

Learn more about [Creating a New Database](https://git.drupalcode.org/project/drupal/-/blob/10.1.x/core/INSTALL.mysql.txt).

### Create User

1. Connect to the root database which was setup in Add Root Connection.

2. Click Users and Privileges in the left side menu.

<img width="1136" alt="6-users" src="https://github.com/user-attachments/assets/d6618936-accd-4b48-9ae9-46a80c6b9dd4" />

3. Click Create User, and then fill out the username and password.


4. Click Apply to save the new user.

**Note:** Make sure you set the host to localhost in order for the later steps to work.

### Create Schema

1. Connect to the root database which was setup in Add Root Connection.

2. Click the Create New Schema button on the top toolbar.

<img width="1204" alt="8-create-new-schema" src="https://github.com/user-attachments/assets/68ceda65-3ebb-4772-bcb0-93a506997eec" />

3. Name the new database, then select the Character Set utf8mb4 and the Collation utf8mb4_unicode_ci. Click Apply, then Apply once again.

<img width="1204" alt="9-configure-schema" src="https://github.com/user-attachments/assets/f73d1033-3a63-4b95-8383-0bf31d2ed396" />

### Grant User Access to Schema

1. Connect to the root database which was setup in Add Root Connection.

2. In the Query tab, type the following SQL command where its is replaced by the database, and itsuser@localhost is replaced by the username.

```
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, CREATE TEMPORARY TABLES
ON its.*
TO 'itsuser'@'localhost';
```

3. Click CMD+Enter on Mac or Ctrl+Enter on Windows to run the query.

## Exporting & Importing MySQL dump

A database can be backed up by exporting it to a .sql dump file. This can later be used during first deployment or to restore a website that has become corrupt or lost data.

### Exporting data

1. Connect to the database you are exporting.

2. Click Server > Data Export.

3. Checkmark the name of the database, and select "Export to Self-Contained File" in the Export Options.

4. Click Start Export, and the database should export to a file similar to `date.sql`.

**Note:** Ensure that you fix collation before you attempt to import this into the staging environment running an older version of SQL.