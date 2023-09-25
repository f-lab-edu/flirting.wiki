
## Flirting Recommend System
```mermaid
---
title: Flirting Recommend System
---

flowchart TD;

service-api([Service API]) -- User Creation or Use points --> recommend-queue[Recommend Queue]

batch([Batch]) -- Regular Recommend --> recommend-queue[Recommend Queue]

recommend-queue[Recommend Queue] -- Polling --> match-worker[Match Worker]

database[(Database)] -- User Infomation --> match-worker[Match Worker]

match-worker[Match Worker] -- Match History --> database[(Database)]

match-worker[Match Worker] -- Notify --> device([device])
```