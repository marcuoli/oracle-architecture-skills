---
name: oracle-asm-storage-diagnostics
description: Interpret Oracle ASM disk and disk-group evidence, rebalance progress, and redundancy or failure-group coverage using the owning Grid Infrastructure context.
---

# Oracle ASM storage diagnostics

1. Bind the ASM instance, node, disk group and time range to the evidence. Identify the owning Grid Infrastructure release. A database home's release and another node's disk inventory may be different.
2. Compare mount and disk states, reported I/O errors, rebalance progress and available capacity in the same time window. A rebalance after a planned configuration change can be expected activity. An offline or missing member needs corroboration from relevant ASM and storage observations.
3. Interpret protection from the observed disk group redundancy, file policy where relevant, and actual failure groups. For external redundancy, establish the backing storage protection separately. Verify whether named failure groups share controllers, storage or another failure domain before drawing a resilience conclusion.
4. Report operation status, scope and unresolved storage dependencies. Keep the original error and affected disk path with the source.

For an evidence review, give the observations with their source, explain the limits on interpretation, and list the most useful read-only follow-up checks. When an application supplies approved check IDs and an output format, use those exactly and prioritize the supplied evidence.

## Oracle references

These references describe Oracle Database or Grid Infrastructure 19c. Check corresponding documentation for the installed release before applying release-specific commands, fields, or procedures.

- [Oracle Automatic Storage Management Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/index.html)
