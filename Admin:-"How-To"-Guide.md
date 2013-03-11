# Admin Setup Guide

## How do I...

1. [Login as an admin?](#one)
2. [Change things now that I'm logged in as an admin?](#two)
3. [Get Twitter logins working?](#three)
4. [Get Facebook logins working?](#four)
5. [Create New Categories?](#five)
6. [Get File Uploads working?](#six)
7. [Customize my forums with new CSS, logos, etc.](#seven)

<a id="one">
## Login as an Admin

### Working With Seed Data

The default installation of Discourse comes with a pre-built admin account:

username: **eviltrout**  
password: **password**

You can login via the blue "Log in" button in the upper-right hand corner of Discourse.

### Starting From Scratch (Empty Database)

If you choose to setup Discourse with a clean, empty database, you will want to first create an admin user before you attempt to log in. You do this by executing this script at the shell:

```
bundle exec rails c
User
u = User.where(username: 'xyz').first
email_token = u.email_tokens.create(email: u.email)  
EmailToken.confirm(email_token.token)  
u.admin = true
u.save()
```

Simply replace `xyz` with the username you wish to use as the administrative account. Discourse will then ask you to change your password upon initial login.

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

<a id="seven">
## Customize CSS / Header Logos

1. For styles, access the [Administrative console](#two), and select "Customize".
2. You'll see a list of styles down the left-hand column, and two subcategories: "Stylesheet" and "Header".
3. Insert your custom styles as needed into the "Stylesheet" section, adhering to CSS conventions.
4. Insert your custom header as needed into the "Header" section, using HTML.
5. If you wish to have your styles and header take effect on the site, check the "Enable" checkbox, then click "Save". This is also known as "live reloading", which will cause your changes to take effect immediately.
6. If you wish to preview your changes before saving them, click the "preview" link at the bottom of the screen. Your changes will be applied to the site as they are currently saved in the "Customize" panel. If you aren't happy with your changes and wish to revert, simply click the "Undo Preview" link.
7. If you wish to have your styles override the default styles on the site, check the "Override Default" checkbox.

### Header Logo Example

Here is some example HTML that would go into the "Header" section within "Customize":

```
<div class='myheader' style='text-align:center;background-color:#CDCDCD'>
<a href="/"><img src="http://dummyimage.com/1111x90/CDCDCD/000000.jpg&text=Placeholder+Custom+Header" width="1111px" height="90px" border="0" /></a>    
</div>
```