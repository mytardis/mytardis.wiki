# Agenda

[Calendar event](https://calendar.google.com/calendar/event?eid=ZXVuY2IydTg2ZmdpbmNoaGdscnIyMjRrOTAgbW9uYXNoLmVkdV9kaXA4NTExMzh2NTFwMWo5bTRkZ2ZjNGN1Z0Bn&ctz=Australia/Sydney)

Proposed agenda for this meeting

Please add your items and how long they should take

* Updates
  * Monash - 5 mins
* Proposals
  * About page - 5 mins
  * Authentication - 10 mins
  * Schema management - 10 mins
  * Settings categories - 5 mins

# Minutes

## Updates

### Monash

Grischa: Proposals are submitted as GitHub issues with “proposal” labels. Wiki is used for current information and links to current information, such as meeting agendas.

Grischa: Focus is on data mover work, not so much MyTardis. Monash data centre move is also distracting focus.

Jason: OIDC providers available such as Dex and proof-of-concept AAF OIDC enpoint tested with MyTardis

Grischa: PyUpBot automatically submitting PRs for package updates; many PRs but reviewers required.

Ian: Are we using outdated libraries?

Grischa: Mixture of old and new; requires further investigation. PyUpBot analysis useful, including Python 3 compatibility.

Ian: MyTardis code python 3 compatible?

Grischa: Nobody has attempted use with python 3, but at least PyUpBot gives analysis.

### RMIT

Ian: Updates: New student working on Docker deployment of MyTardis with bioformats. Dependency description file format changed - build.sh used?

Grischa: build.sh should not be considered complete; many comments and instructions for various distros. Requirements updated very recently; base requirements with osx, docs and “normal” requirements that reference base.

Nick: Still working on multiple login. Adding tests and ensuring every login method creates the same well-formed user. Update salt install method and added to semaphore, and also runs tests. Test needed to be limited, and tests with the mydata app don’t work with MySQL.

Grischa: James is absent, but we should work on adding tests for MyData and MySQL. Probably a trivial change to make tests pass.

## Proposals

### About page and stats page

Nick: Not a standard website to have separate stats and about page; add information about the site on one page. Ajax could be used to solve performance issues.

Grischa: There should be a bigger page with ingestion graphs. The problem with proposals is that resources are required.

Anitha: About page could link to the central MyTardis.org, and stats would fit into the about page. The about page can also link to help and contact information that would be also be on MyTardis.org.

[Nick offers to spend time on that]

### Refactor authentication

Grischa: Concerned about removal of UserProfile/UserAuthentication distinction

Nick: Can’t see a case for keeping them separate. Currently there is no use of these for separate authentication methods.

Grischa: Based on a very old django user model.

Nick: The idea would be to have a well-formed user, and ensure that the correct fields are completed.

Grischa: Would prefer not to remove distinction; it would remove the possibility for multiple auth methods per user.

Nick: There are more than one get_or_create user methods. Refactor into a single method to consolidate control into one place, rather than merging. Then the more complex model can be retained.

Grischa: After cleaning up, there will be less effort to move ahead.

### Schema management

Nick: Allow facility managers to create schemas rather than having to use the admin interface. Similar to DMP online: a normal user, implementation user/deployment user (admin for particular deployment/faciltiy), and superuser. Move schema management into the realm of the user.

Ian: Django can be configured to present certain admin features to certain users. Downside is that we have to use the standard django admin.

Nick: Danger of deleting schemas that are in use

Grischa: Is this on your to-do list?

Nick: Next year some time; open to collaboration.

Grischa: Soon to label/priorities the proposals 

### Settings categories

Grischa: Default settings are split into groups/topics, but equivalent to old file using init.py

Ian: Currently to use custom settings, just have to replace settings.py

Grischa: Settings.py isn’t managed in git anyway

Ian: That removes changeme stuff?

Grischa: That has been gone for a while

[Everyone agrees that the change is useful]

Grischa: Will organise another meeting in Jan.
