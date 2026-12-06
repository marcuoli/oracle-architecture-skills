---
name: oracle-incident-trace-triage
description: Assess Oracle incident trace evidence using source identity, exact error arguments and call context for internal errors, process failures, and deadlocks.
---

# Oracle incident trace triage

1. Bind traces to the database, instance, home, process and incident time when available. Retain full error codes and arguments, signal or exception, process information and the relevant stack or deadlock graph.
2. Distinguish repeated captures from separate events. Correlate identifiers and timestamps with the alert log; same code or a shared stack frame cannot establish identical root cause.
3. For a deadlock, use the captured graph and transaction/statement context to describe the observed cycle when present. For internal errors, record the exact signature and companion evidence before matching release-specific documentation or escalating. Do not infer a particular defect from the signature alone.
4. Identify partial or truncated evidence, sensitive fields and the remaining artifacts to collect through an approved support path.

For an evidence review, give the observations with their source, explain the limits on interpretation, and list the most useful read-only follow-up checks. When an application supplies approved check IDs and an output format, use those exactly and prioritize the supplied evidence.

## Oracle references

These references describe Oracle Database or Grid Infrastructure 19c. Check corresponding documentation for the installed release before applying release-specific commands, fields, or procedures.

- [Diagnosing and Resolving Problems](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/diagnosing-and-resolving-problems.html)
