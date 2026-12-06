---
name: oracle-data-guard-transport-apply
description: Triage Data Guard transport and apply issues using observed roles, lag metric freshness, redo progress, and Broker event timelines.
---

# Oracle Data Guard transport and apply

1. Establish member identities, their observed roles and the observation window. Identify the standby that reported each metric. Separate capture time from the time at which the primary data used to compute lag was received.
2. Compare transport lag, apply lag and their freshness with redo received and applied over the same interval. Compare progress by thread where appropriate. Fresh transport lag with stalled reception suggests a transport line of inquiry. Fresh, low transport lag with advancing reception and stalled apply narrows the next checks to recovery/apply. A stale or unchanged metric timestamp across samples leaves current lag uncertain.
3. Correlate Broker warnings and role transitions with role history, expected maintenance, transport status and standby progress. Treat planned transitions and automatic failover differently only when the evidence establishes which occurred.
4. Report observed behavior and identify the missing signal. Match guidance to the Broker, database release and protection/transport context where known.

For an evidence review, give the observations with their source, explain the limits on interpretation, and list the most useful read-only follow-up checks. When an application supplies approved check IDs and an output format, use those exactly and prioritize the supplied evidence.

## Oracle references

These references describe Oracle Database or Grid Infrastructure 19c. Check corresponding documentation for the installed release before applying release-specific commands, fields, or procedures.

- [Oracle Data Guard Concepts and Administration](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/index.html)
- [Monitoring an Oracle Data Guard Configuration](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/managing-oracle-data-guard-physical-standby-databases.html)
- [Oracle Data Guard Broker](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/index.html)
