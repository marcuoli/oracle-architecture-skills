---
name: oracle-clusterware-event-triage
description: Triage Oracle Clusterware heartbeat, eviction, and resource events using verified cluster membership, node-local timelines, and resource history.
---

# Oracle Clusterware event triage

1. Establish cluster membership, node identity, Grid Infrastructure release and clock basis for each source. Preserve separate capture windows and treat apparent peers as candidates until membership is established.
2. Build a node-local sequence from heartbeat warnings, eviction or reconfiguration records, and resource state transitions. Compare peer records only after qualifying clocks. A started or stopped resource is an observed state transition. Look for earlier related messages and compare expected maintenance or dependencies before attributing cause.
3. For an eviction claim, require explicit membership or eviction evidence and identify the affected node. Correlate node-local OS, storage or interconnect observations before attributing the eviction to any of them.
4. Report the resource, nodes, observed sequence, and the smallest additional evidence needed to establish impact or cause.

For an evidence review, give the observations with their source, explain the limits on interpretation, and list the most useful read-only follow-up checks. When an application supplies approved check IDs and an output format, use those exactly and prioritize the supplied evidence.

## Oracle references

These references describe Oracle Database or Grid Infrastructure 19c. Check corresponding documentation for the installed release before applying release-specific commands, fields, or procedures.

- [Oracle Clusterware Administration and Deployment Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwadd/index.html)
- [Oracle Clusterware Control (CRSCTL) Utility Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwadd/oracle-clusterware-control-crsctl-utility-reference.html)
