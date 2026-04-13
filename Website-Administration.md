# Admin Toolbar

All of the ITS websites using Drupal come with the Admin Toolbar installed. This means if you login as an admin, you will see a toolbar over the top of the site which is not visible when you login as other roles. 

## Tabs for Admins and Content Editors

The below tabs are mostly safe to use for admins and content editors:

* **Content:** Contains all of the published and unpublished content
* **People:** Contains the users and user roles each user is assigned to
* **Reports:** Contains status reports and updates
* **Help:** Contains docs for core and custom modules, or links to better documentation

While you can still accidentally break a website by messing in these tabs, there are many actions you can do safely without breaking the site. 

## Tabs for Web Developers

The remaining tabs are primarily for web developers and should not be touched by admins or content editors: 

* **Structure:** Defines content types and views (can break a piece of content) 
* **Appearance:** Changes the website visual theme (requires PHP, Javascript, and CSS coding experience)
* **Extend:** Installs and uninstalls modules (can result in bricking the site)
* **Configuration:** Site title and other configuration, including custom modules (can result in bricking the site)

I briefly included an example of why these sections should be avoided by anyone who isn't a Drupal developer. 

# Drupal Updates

Drupal is a widely used content management system, so it is frequently targeted by bad actors. Every couple of weeks, Drupal releases security updates to address the latest vulnerabilities which were discovered. These vulnerabilities can cause modules to leak private data, or in the worst case, they can result in hackers taking over the site, or leaking confidential data. It is very important to make sure Drupal stays up to date. 

## Check Website Status

One quick way to check if the site is up to date or has any errors is to go to the Status Report page:

1. Click **Reports**
2. Click **Status Report**

This reveals a dashboard that shows things like warnings and errors, what versions of PHP/SQL the server uses (this is managed by the server team), and if there are updates available. 

In general, a couple of warnings isn't a big deal, but if there are errors these should be addressed as soon as possible. 

## Checking for Updates

While the **Status Report** section can display updates, sometimes the automatic update check fails and you need to check updates manually.

To check for updates, you can carry out the below steps:

1. Click **Reports**
2. Click **Available Updates**
3. Click the **Update** button beside List

This will show a list of **Drupal Core** and **Module** updates that are available. 

Drupal Core updates are the most important as this includes all of the security updates. Additionally, whenever Drupal Core is updated, you should also check what module updates are available as these are usually updated any time Drupal core is updated. 

## Installing Updates

Updates should be done by experienced Drupal devs as this process can be complicated. The process involves:

* Backing up Websites (Source code and Database)
* Download updates using terminal commands
* Run database updates
* Flush cache
* Deploy to production

I will not go into detail about this as the process differs between the ITS and CAB websites, and because unexpected issues are pretty common and require research to resolve. You can learn more about this by reading Drupal docs. 

# Content

This section covers content on ITS websites. 

## What is Content? 

From Drupal's perspective, content is data visible in the **content** tab in the Admin Toolbar. This page can be found by going to (website-url/admin/content) or by clicking the **content** tab. This mainly includes things like pages, events, and hero images, but does not people like users. 

## Custom Content Types

Drupal comes with some basic content types like "Page" already defined, but most content types are custom built for the ITS and CAB websites. Content types are designed in the **Content types** page in the admin toolbar. This is reachable at (website-url/admin/structure/types) or by selecting the **Structure** tab, then **Content Types**. 

Custom content types allow admins to define what data a type of content might contain. For example, "News" content might require a title, body, date, and some tags to sort it. It also allows admins to define views which is how a piece of content can be viewed. For example, the news might have a teaser view that summarizes the news piece, and a full view that displays the whole article. 

In general, content types should not be changed except by a Drupal dev who knows what they are doing. 

## Adding Content

Adding content is very easy:

1. Hover your mouse over **content**
2. Hover your mouse over **add content**
3. Click the type of content you want to add
4. Fill out the content fields (mandatory fields will specify they are mandatory)
5. Click Preview to view the content (Note: Preview does not show the style. This will only be visible on published content) 
6. Click Save to publish the content

## Removing Content

In the ITS websites, we do not remove content, we only unpublish it. This way if the content is needed for any reason in the future, it is still visible for admins. 

To remove content: 

1. Click the **Content** tab
2. Use the search fields to find the content you are looking for by title or content type
3. Click **Edit** beside the content type you want to remove
4. Switch the published toggle to off (this can be found near the save button)
5. Click **save** to unpublish the content

## Editing Content

If content only needs to be edited and not removed, the process is very similar:

1. Click the **Content** tab
2. Use the search fields to find the content you are looking for by title or content type
3. Click **Edit** beside the content type you want to remove
4. Edit the fields that need to be altered until you are happy with the changes
5. Click **save**

# People

The People tab in the admin toolbar is used to add, edit or remove user accounts from the websites. It is also used to modify what roles each person is assigned to, and what permission each role has.

## Roles

Each website has a mix of default and custom roles defined. Some roles like **admin** exist on both sites and have the most permissions. These roles can be dangerous in the wrong hands, and clicking the wrong thing can result in the site breaking down. Other roles like **content editor** are similar but more restricted so they can create roles, but they can't change the website configuration. In general, roles should not be changed except by Drupal devs who are familiar with the Drupal role and permission system.

## Add User

Users are added in different ways depending on the website. 

### ITS Website

On the ITS website, you can add a user using the People tab: 

1. Click the **People** tab
2. Click "+ Add user" in the top right hand corner
3. Fill in the fields to create a user, and to assign them to a role

This adds a Drupal user to the website, which means the user uses Drupal credentials to login. We do not have a lot of user roles or users defined on the ITS site because this is mainly an information site that is managed by one or two content editors or admins. 

### CAB Website

On the CAB website, users are added automatically when they login with SAML for the first time (using Humber Single Sign-on. In other words, users do not use standard Drupal accounts with Drupal credentials, they use their Humber credentials to login. 

**Requirements:** In order to login successfully, users must be in the ITS group in Azure. 

**Troubleshooting:** If they are unable to login or get an error, the first thing to check is if they are missing from the Azure group. If they are in the group but still unable to login, ask the user if they are out of country. The servers might flag users outside of Canada or using a personal VPN to sign in. Unlike personal VPNs, users using the Humber VPN should be able to login without issues. 

## Remove User

### ITS Website

Removing an ITS site user can be done through the people tab: 

1. Click the **People** tab
2. Find the user in the list, or search for them by name or email
3. Click the user
4. Scroll to the bottom
5. Click Cancel account

### CAB Website

Removing a CAB site user is not really needed as users are managed Humber wide using Azure. This website is configured to allow existing Humber users to login as long as they have the appropriate azure group and their Humber account is active. Users will no longer be able to login if their Humber credentials become inactive, or if they are removed from the ITS group. 
