---
name: oracle-net-connectivity
description: Triage Oracle Listener and SQL*Net connection failures from client and listener evidence, including service registration, endpoint identity, and qualified timestamp correlation.
---

# Oracle Net connectivity

1. Identify the client, attempted protocol, resolved destination address and port, and requested service or SID. SCAN, redirects and connection retries can involve different listeners or attempts. Keep each attempt scoped to its endpoint and connection identity.
2. Read the outer error and meaningful nested errors. Distinguish connection establishment, listener-side service resolution and authentication. For a listener-side unknown-service response, compare the requested service with the handlers of the listener that accepted the connection. A service listed on a different listener or in a later capture does not establish registration at the incident time.
3. Match client and listener records using endpoint, service, connection identity when exposed, and compatible event times. Preserve source-local times when offsets or clock alignment are unknown. Matching TNS codes alone are insufficient. If a client cannot reach its endpoint, compare its actual resolved address and protocol with the expected listener endpoint before attributing the fault to registration.
4. Report the observed failure stage, source references and confidence. List the read-only evidence needed to narrow uncertainty. Keep release-specific log layouts and message-field availability explicit.

For an evidence review, give the observations with their source, explain the limits on interpretation, and list the most useful read-only follow-up checks. When an application supplies approved check IDs and an output format, use those exactly and prioritize the supplied evidence.

## Oracle references

These references describe Oracle Database or Grid Infrastructure 19c. Check corresponding documentation for the installed release before applying release-specific commands, fields, or procedures.

- [Configuring and Administering Oracle Net Listener](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/configuring-and-administering-oracle-net-listener.html)
- [Troubleshooting Oracle Net Services](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/troubleshooting-oracle-net-services.html)
