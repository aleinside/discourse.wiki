# Introduction

**Discourse will be applying for the [Google Summer of Code](https://summerofcode.withgoogle.com/) event this year.** We are a 100% open source discussion platform built for the next decade of the Internet. Our software works as a mailing list, a discussion forum, and a long-form chat room.

Discourse is a from-scratch reboot, an attempt to reimagine what a modern, sustainable, fully open-source Internet discussion platform should be today – both from a technology standpoint and a sociology standpoint. Read more about our project at: http://www.discourse.org/

**Important Reading for Prospective Student Applicants:**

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

<img src="https://meta-s3-cdn.global.ssl.fastly.net/original/3X/9/2/921138cde26ef1f7b52d78e56198d67fca13fc76.png" width="600" height="">

#### Further Reading

- https://meta.discourse.org/t/canned-responses-to-help-moderators-encourage-civilized-discourse/16680 (unofficial feature discussion)
- https://github.com/pfaffman/discourse-plugin-template-manager (an earlier first-attempt)

## See who's writing

See who - apart from yourself - is using the "Reply" dialog box to write a reply to a particular topic. Targeted primarily at private group messages.

#### Specs

- When writing a reply, list other users currently writing a reply, if any.
- At more than 2 simultaneous users it should say "several people" instead of listing names.
- Check for continued activity.

**Mockup:**
<img src="https://meta-s3-cdn.global.ssl.fastly.net/original/3X/f/d/fd72affa45a11070c48ce6707ef90ff10a0a86db.PNG" width="600" height="">

#### Further Reading

- https://meta.discourse.org/t/see-who-all-are-writing-replies-to-a-topic/38884/ (unofficial feature discussion)
- https://meta.discourse.org/t/presence-features-for-forums/12 (possible stretch goals)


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

This does make it somewhat ambiguous what happens when 3 different replies "directed" at 3 different users are combined. Not sure exactly how to handle that, but for now I would just remove any explicit replies as part of the combining and come up with some kind of improvement later.

*Mentors:* tba

*Further Reading:*

- https://meta.discourse.org/t/add-a-merge-multiple-responses-admin-post-selection-action/14904


## Shared plugin interface for chatrooms

_WIP_

Ideally we'd have a set of plugins for various chatrooms, like `discourse-hipchat`, `discourse-slack`, etc, that would all expose the same event system.

Then we could do code like `DiscourseEvent.trigger(:notify_chat, "some chatroom text")` and have it work regardless of your chat software.

#### Further Reading

- Interested in this idea? Start a topic about it on Meta to inquire further!