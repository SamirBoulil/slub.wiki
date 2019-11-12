# How does Slub work ?

_Goal : Improve the feedback loop between Github pull requests statuses and teams using Slack._

## A bridge between Github & Slack

Slub listens to any PR sent to review in slack in a squad channel where it is in (and where slub is configured to listen to). Once Slub hears a PR to review, it will start keeping track of some information like
- the number of comments (GTMS, Refused and simple comments), the 
- the CI status (Green, Red, or Pending)
- Whether it is merged

## Notifications

Whenever a new change happens to a PR, Slub will notify the author and/or the squad of the change using Slack.

### Notifying the Author

Author notifications such as "Your PR has been commented" will be sent to Slack in the thread where the PR link was sent (hence, only the author is notified that a new message was sent in a thread).
- The author is notified whenever a review is added to the PR
- The CI status changes

### Notifying the squad

The squad is not notified per say, but it can follow the PR statuses by looking at the emojis added to the PR link.
The squad can directly see:
- The number of GTMS, and not GTM the PR currently has
- The CI status (pending, red or green)
- Whether it is merged

Note: If the PR has been put to review multiple times, the emojis (or status bar) will be updated on all messages sent to Slack.

The team can then quickly see at a glance the PR that needs review from those being already merged.
