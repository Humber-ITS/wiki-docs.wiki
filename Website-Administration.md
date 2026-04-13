# Adding and Removing Content

This section covers adding/removing content from the website.

## What is Content? 

From Drupal's perspective, content is data visible in the **content** tab in the Admin Toolbar (website-url/admin/content). This mainly includes things like pages, events, and hero images, but does not people like users. 

## Custom Content Types

Drupal comes with some basic content types like "Page" already defined, but most content types are custom built for the ITS and CAB websites. Content types are designed in the **Content types** page in the admin toolbar. This is reachable at (website-url/admin/structure/types) or by selecting the **Structure** tab, then **Content Types**. 

Custom content types allow admins to define what data a type of content might contain. For example, "News" content might require a title, body, date, and some tags to sort it. It also allows admins to define views which is how a piece of content can be viewed. For example, the news might have a teaser view that summarizes the news piece, and a full view that displays the whole article. 

In general, content types should not be changed except by a Drupal dev who knows what they are doing. 