# Introduction

**Discourse will be applying for the [Google Summer of Code](https://summerofcode.withgoogle.com/) event this year.** We are a 100% open source discussion platform built for the next decade of the Internet. Our software works as a mailing list, a discussion forum, and a long-form chat room.

Discourse is a from-scratch reboot, an attempt to reimagine what a modern, sustainable, fully open-source Internet discussion platform should be today – both from a technology standpoint and a sociology standpoint. Read more about our project at: http://www.discourse.org/

### Important Reading for Prospective Student Applicants

- Keep reading this page to learn about our project ideas for this year.
- Learn how to start coding for Discourse by reading our comprehensive [contributors guide](https://meta.discourse.org/t/discourse-development-contribution-guidelines/3823).
- **Read the [Discourse Application Guide for GSoC](https://github.com/discourse/discourse/wiki/GSoC-Application-Guide) today, and be ready when it's time to apply.**
- Read [Discourse as your first Rails app](http://blog.discourse.org/2013/04/discourse-as-your-first-rails-app/).
- Try to complete the [Beginner's Guide to Creating Discourse Plugins](https://meta.discourse.org/t/beginners-guide-to-creating-discourse-plugins/30515).
- Ask questions about developing for Discourse on [meta.discourse.org](https://meta.discourse.org/), our project discussion site. Spend time browsing the content there, [especially the "dev" category](https://meta.discourse.org/c/dev).

# GSoC Project Ideas

## Webhook for Discourse events

A publish/subscribe mechanism, where Discourse publishes events like `topic/post create, close, archive` etc. Pluggable hooks can subscribe to these events.

#### Specs

And a horde of pluggable hooks can subscribe to these events and abide by the condition zero of WTFPL.

1. A single page at "/admin/webhook" for admins to manage their webhooks
2. Admins will need to provide a Payload URL which the webhook service will POST the event payload to.
3. Webhook will POST all events to the Payload URL by default. We should allow admins to select individual events which they require.
4. A Webhook can be activated and deactivated.
5. Logs of the POST request as well as the response should be kept and made visible for admins.

**Events:**

`user_{registered,activated}`
`topic_created`
`reply_posted`
`post_liked`
`flag_raised`
`message_sent`
`topic_{pinned`
`unpinned`
`archived`
`closed`
`invisible-d}`
`auto_close_set`
`trust_level_changed`

#### Further Reading

- https://meta.discourse.org/t/webhook-for-discourse-events/39808 (spec discussion)
- https://meta.discourse.org/t/event-hooks-for-discourse/8296 (unofficial feature discussion)
- https://github.com/loomio/loomio_webhooks (reference implementation)

## Canned Replies

A simple way for moderators to insert pre-written responses to common inquiries. Reduces repetitive actions, especially in support-centric communities.

#### Specs

- Add a button & UX for message insertion (see [Poll UI Plugin](https://meta.discourse.org/t/poll-ui-adding-polls-through-a-ui-in-the-composer-window/35133))
- Backend interface for canned messages. (see /admin/customize/email_templates)
- Activated per-category.
- Must work on mobile.

**Reference pic from GitHub canned responses:**

![https://meta-s3-cdn.global.ssl.fastly.net/original/3X/9/2/921138cde26ef1f7b52d78e56198d67fca13fc76.png](https://meta-s3-cdn.global.ssl.fastly.net/original/3X/9/2/921138cde26ef1f7b52d78e56198d67fca13fc76.png)

#### Further Reading

- https://meta.discourse.org/t/canned-responses-to-help-moderators-encourage-civilized-discourse/16680 (unofficial feature discussion)
- https://github.com/pfaffman/discourse-plugin-template-manager (an earlier first-attempt)

## Birthday Flair

One feature that might be fun as a plugin (can't see this as core) -- **when it is your birthday, show a cake Emoji next to your name**.

<img src="https://meta.discourse.org/uploads/default/38347/6f4d00be1bf212d2.png" width="343" height="96"> 

Reddit does something like this ["cakeday"](http://www.reddit.com/r/help/wiki/faq#wiki_when_is_my_cake_day.3F_.28reddit_birthday.29) and it's fun. But we could use two possible dates:

1. the day you joined that Discourse (default)

2. your *actual* birthday, as entered in a custom birthday field in user profile, since we don't -- and have no plans to -- have this field by default

*Mentors:* tba

*Further Reading:*

- https://meta.discourse.org/t/you-say-its-your-birthday/24594

## Improve post selection moderator tool

It happens a lot that when splitting topics, you more-or-less need to select *all* posts downstream of a certain post to get a proper split. 

This is a pain in the ass in the current admin interface:

- you have to manually walk down all the posts and click them, though "select+replies" helps a bit.
- the selection UI is *crazy* slow for reasons I don't fully understand. Like absurdly slow, 1 second wait after each click.

So I suggest we add an "above" and "below" button after "select" to make it easier to select all the posts above or below a certain point in the topic stream:

<img src="https://meta.discourse.org/uploads/default/4489/9f2af213545faff0.png" width="690" height="89"> 

Warning: @eviltrout said this feature might be hard since the posts you're selecting may not be loaded in the stream.

*Mentors:* tba

*Further Reading:*

- https://meta.discourse.org/t/add-select-below-and-select-above-admin-post-selection-action/14905

## Add a “merge multiple responses” admin post selection action

For users that insist on posting multiple sequential replies, especially short ones, it would be nice to have a "merge posts" option appear when you use the admin wrench to begin selecting posts in a topic, and then **select a few posts by the same user in sequence:**

<img src="https://meta.discourse.org/uploads/default/4486/e3d0c0623aa26c93.png" width="690" height="330"> 

This does make it somewhat ambiguous what happens when 3 different replies "directed" at 3 different users are combined. Not sure exactly how to handle that, but for now I would just remove any explicit replies as part of the combining and come up with some kind of improvement later.

*Mentors:* tba

*Further Reading:*

- https://meta.discourse.org/t/add-a-merge-multiple-responses-admin-post-selection-action/14904


## Improved group members management

Following up on the [bug that our Admin UI only shows up to 201 members for groups](https://meta.discourse.org/t/group-seems-to-have-a-limit-of-201-members/11366), I'd like to propose the following changes to Group-Admin interface.

#### allow group editing on user

First, allow direct editing of Groups on User-Admin-Interface (seriously, how is that still missing?):

<img src="https://meta.discourse.org/uploads/default/32092/6632fcbc84c7f74b.png" width="690" height="343"> 

Replacing the "primary group" feature with the select2-autosuggest for existing groups. I am still unsure about whether or not show the trust groups here, too (as they are not actually editable). And move the primary selection as a two-click select over the pre-selected groups in the into the controls area:  

<img src="https://meta.discourse.org/uploads/default/32091/3631f4bf5800b097.png" width="690" height="311">

#### 2. Change of User-Management-Layout within Group

The idea is to separate the save-button from the user-management. I'd suggest splitting the screen into half, making the top part about the group settings and the second half the list of the users – working as an endless-scrolling list similar to the admin-user-list. Like this:

<img src="https://meta.discourse.org/uploads/default/32187/b00914637ce410e3.png" width="690" height="419"> 

*Mentors:* tba

*Further Reading:*

- https://meta.discourse.org/t/improved-group-members-management/16768