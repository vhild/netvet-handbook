# Posts

netvet writes a draft post for each confirmed incident and for each confirmed post-quantum change.
**A person reviews each draft.** netvet never publishes a draft on its own.

## States of a post

```mermaid
stateDiagram-v2
    [*] --> Draft: confirmed incident or change
    Draft --> Draft: the incident changes, the text gets updated
    Draft --> Approved: a person approves it
    Draft --> Rejected: a person rejects it
    Approved --> Published: sent to the feed and the platforms
    Published --> Withdrawn: the report was wrong
    Approved --> Withdrawn
    Rejected --> [*]
```

## Rules

- The text uses only facts from the event store. It fits into one post on X: at most 280 characters.
- The text says what netvet observed, not why it happened. netvet cannot see the cause. Example: "Suspicious BGP route: AS8342 (JSC RTComm.RU) announced 104.244.42.0/24 of Twitter. AS8342 did not announce it in the 14 days before. …"
- After the review, netvet does not change the text.
- The review checks the facts, earlier posts about the same network and prefix, and known false alarms.
- netvet publishes in the [RSS feed](https://netvet.sh/feed.xml) first. X and Threads follow later.
- A platform gets at most one post every 10 minutes. netvet does not send a post that is older than 3 days.

## Withdrawal

A wrong report gets withdrawn. The page of the incident then shows a note with the reason, and the feed item says "Withdrawn report".
Write to contact@netvet.sh if you think a report is wrong.
