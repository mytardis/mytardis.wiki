# MyTardis Community Meeting - 12th April 2017

## Agenda

* Welcome
* Updates
* Proposals - [List of active proposals](https://github.com/mytardis/mytardis/labels/proposal)
* Other topics

# Minutes

Apologies: Andrew Perry had a meeting that clashed.  Nick May is overseas on annual leave.

## Updates

### Monash

Grischa: Development of Data Mover and new Publication Workflow are still in progress.

James: Jason is moving to another project, but we have a new staff member joining in a few weeks.

Ian: What were Jason's responsibilities?

Grischa and James: Recently, Jason has been working on Store.ANSTO.  Jason has made significant contributions to MyTardis including the current Publication Workflow and Facility Overview, and has made significant contributions to the Salt/Heat deployment methods we use for MyTardis.  He also worked on Operations and Help Desk for Store.Monash and Store.Sync.

### RMIT

Ian: Working on integrating XML metadata with MyTardis.

Ian: Nick is overseas on annual leave after attending a conference.

### University of Newcastle

David: As described on Slack (https://mytardis.slack.com/archives/C03MF3GHD/p1491958901837508), trying to deploy MyTardis on a server where MyTardis is in a subdirectory of the main web server directory.

## Proposals

Grischa: No new proposals have been added recently.

Ian: We should wait until Nick returns to discuss Grischa's BDD / Jasmine proposal.

Grischa: Closed the "Docker demo" pull request.  An alternative approach will be proposed soon.

Ian: Suggested that Grischa look at his docker-mytardis repository.


Ian: Will write a proposal for improving representation of detailed XML metadata in MyTardis.

James: We had a similar request recently for more flexible representations of metadata.  Different users from the same facility couldn't agree on how many metadata fields they wanted to see for FCS (Flow Cytometry) files, so we considered adding a CSV file including the full set of metadata for users who want to see more than the default metadata summary.


James: Planning to write a proposal on resolving disagreements in Pull Requests etc.

Grischa: Stalled Pull Requests waste time trying to determine how to resolve disagreements. Should consider time limits on decisions.

James: Proposal will consider ways to resolve disagreements more quickly, e.g. having a democratically elected dispute resolution committee which can vote if the disagreement can't be resolved in other ways.

James: Sometimes it's not easy to prioritise rewriting a Pull Request (PR) in a different way in response to a request for a significant change.  This is not necessarily because the PR author strongly dislikes the suggested change - it could be because rewriting contributions to open source projects is not a priority for the PR author's employer, given specific funding for other projects.

Ian: We can relate to the difficulty of prioritising open source contributions over work on funded projects.
