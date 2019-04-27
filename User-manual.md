# How does slub work ?

## A bridge between Github & Slack

Slub listens to any PR sent to review in slack in a squad channel where it is in (and where slub is configured to listen to). Once Slub hears a PR to review, it will start keeping track of some information like
- the number of comments (GTMS, Refused and simple comments), the 
- the CI status (Green, Red, or Pending)
- Whether is merged

