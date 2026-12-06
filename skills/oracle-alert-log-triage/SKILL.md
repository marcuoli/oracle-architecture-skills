---
name: oracle-alert-log-triage
description: Triage Oracle Database alert log events using database and instance identity, incident evidence, and startup or recovery timelines.
---

# Oracle alert log triage

1. Identify the database, instance, database home, capture window and timezone provenance. In RAC, preserve evidence per instance. Retain exact error text, arguments, timestamps, and the first or last surrounding relevant records.
2. Distinguish an incident record from companion errors and from routine startup, shutdown, recovery or log-switch activity. Correlate referenced trace/incident evidence by the observed identifier and matching home, instance and time.
3. For restart and recovery messages, establish the observed sequence and last available state. Finite capture coverage leaves later health unknown. Where recovery failed or did not complete in the capture, request the missing surrounding records.
4. For internal errors, preserve diagnostic artifacts and scope, then identify appropriate read-only checks or escalation. A code alone cannot establish a specific bug or fix. Use the installed release's diagnostic repository procedures.

For an evidence review, give the observations with their source, explain the limits on interpretation, and list the most useful read-only follow-up checks. When an application supplies approved check IDs and an output format, use those exactly and prioritize the supplied evidence.

## Oracle references

These references describe Oracle Database or Grid Infrastructure 19c. Check corresponding documentation for the installed release before applying release-specific commands, fields, or procedures.

- [Diagnosing and Resolving Problems](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/diagnosing-and-resolving-problems.html)
