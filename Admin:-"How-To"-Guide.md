# Admin Setup Guide

## How do I...

1. [Login as an admin?](#one)
2. [Change things now that I'm logged in as an admin?](#two)
3. [Get Twitter logins working?](#three)
4. [Get Facebook logins working?](#four)
5. [Create New Categories?](#five)
6. [Get File Uploads working?](#six)
7. Customize my forums with new CSS, logos, etc.

<a id="one">
## Login as an Admin

The default installation of Discourse comes with a pre-built admin account:

username: **eviltrout**  
password: **password**

You can login via the blue "Log in" button in the upper-right hand corner of Discourse.

<a id="two">
## Access the Administrative Console / Change Things

The Discourse administrative console is accessed by adding **/admin** to your base URL. If you are using the default setup guide, the full URL to this will be:

**http://localhost:4000/admin**

From here, you'll be able to access the six subsections of the Admin:

* Site Settings
* Users
* Email Logs
* Flags
* Customize

<a id="three">
## Enable Twitter Logins

1. From the [Administrative console](#two) above, enter **Site Settings**.
2. Scroll down to the two text fields named:

  **twitter_consumer_key**  
  **twitter_consumer_secret**

3. Enter in your respective **key** and **secret** that is issued to you via dev.twitter.com. If you are unsure of what your key/secret is, or you have yet to obtain one, visit the Twitter Dev API FAQ on [how to obtain these keys](https://dev.twitter.com/docs/faq#7447).

<a id="four">
## Enable Facebook Logins

1. From the [Administrative console](#two) above, enter **Site Settings**.
2. Scroll down to the two text fields named:

  **facebook_app_id**  
  **facebook_app_secret**

3. Enter in your respective **id** and **secret** that is issued to you via developers.facebook.com. If you are unsure of what your id/secret is, or you have yet to obtain one, visit the [Facebook Developers :: Access Tokens and Types](https://developers.facebook.com/docs/concepts/login/access-tokens-and-types/) page for more information.

<a id="five">
## Creating New Categories / Tags

Categories are the colored labels used to define topics of a shared interest in Discourse. You also may think of them like you do tags, and they are completely creatable / customizable:

1. Log in to Discourse via an account that has [Administrative access](#one).
2. Click the "Categories" button in the navigation along the top of the site.
3. You should now see a "Create Category" button.
4. Type the name of the Category and choose a [hexadecimal color](http://www.colorschemer.com/online.html) for it in the dialog that pops up.

<a id="six">
## File Uploads

Discourse currently does not support file uploads, but this functionality is being built as we speak and should be available soon. We'll update this guide when it is ([Reference](http://meta.discourse.org/t/file-upload-support/2879/7)).