# Introduction

Discourse will be applying for the [Google Summer of Code](https://www.google-melange.com/gsoc/homepage/google/gsoc2015) event this year.

### Important Reading for Prospective Student Applicants

- [Discourse Application Guide for GSoC 2015](https://github.com/discourse/discourse/wiki/GSoC-Application-Guide)
- [Discourse as your first Rails app](http://blog.discourse.org/2013/04/discourse-as-your-first-rails-app/)
- [Plugin Examples](https://meta.discourse.org/t/brand-new-plugin-interface/8793)

# Ideas

## Discourse Chat Application

Basic requirements:

- a clearly visible online status for users
- answers should appear on others' view as soon as they are posted
- If possible we should see whenever a user is typing an answer
- Chatrooms?

Implementation:

1. Have a special attribute on categories that denotes it to be a "chat" category (advantage, you get all the security stuff totally for free)
2. On chat categories only the system can create topics, system creates a new "chat log" topic once a day/week/on N messages.
3. You build a new UI for these chat topics, and reuse the existing post creator etc for posting into it.
4. If you need XMPP you build a bridge on the server and federate with it, creating posts on Discourse side and mapping users as needed. (people that do not need this can easily opt out)
5. You add presence channels into message bus.

This design reuses Discourse's existing infrastructure nicely, you get security, long polling, search and so on without needing to reinvent or create complicated hooks into the system.

*Mentors:* tba

*Further Reading*

- https://meta.discourse.org/t/using-discourse-as-a-chat-application/3436
- https://meta.discourse.org/t/chat-plugin-features/24437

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