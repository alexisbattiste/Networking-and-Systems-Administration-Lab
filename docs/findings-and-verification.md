# Findings and Final Verification

## Missing PTR for the DHCP client — retest passed

- Client moved from static 192.168.77.20 to DHCP 192.168.77.101.
- Forward lookup already returned .101, but the initial reverse lookup for .101 returned Non-existent domain.
- DHCP dynamic DNS updates were enabled on client request; PTR updates were not disabled.
- Inspected DNS-update credentials: username and domain were blank.
- Created standard account DHCP DNS Updates (`svc_dhcp_dns`) in Clinic/IT. No administrator membership was added.
- Saved its private credentials for DHCP DNS updates and reopened the dialog to confirm the username/domain were retained.
- Ran `ipconfig /renew` in an elevated client Command Prompt; the client kept .101.
- `nslookup 192.168.77.101` then returned CLINIC-PC01.clinic.example.test.

The before/after evidence supports the observed sequence; it does not identify the writer through DNS auditing or packet capture. No manual PTR was created. Event 1056 recurrence was not checked after a service restart or monitoring interval.

## Event 10020 — IPv6 observation remains open

The warning reported a dynamically assigned IPv6 address. A current server `ipconfig /all` showed IPv4 DHCP disabled, static .10/24, and a link-local IPv6 address. IPv6 was left enabled and unchanged. Warning remediation and recurrence remain unverified.

## Event 1046 — historical authorization error

The event reported DHCP was unauthorized at the logged time. Later evidence showed the server in the authorized list and a working client lease. No claim is made that all authorization events were audited or that a recurrence-free period was established.

## Event 1056 — credentials subsequently configured

Stage 05 captured the warning about DHCP on a domain controller lacking credentials for DHCP-initiated DNS updates. Stage 06 configured the dedicated account and verified the PTR after renewal. The earlier report is retained as a historical stage record.

## Operational follow-up

- Maintain the dedicated account password and update the stored DHCP DNS credentials when it changes or expires. Password never expires was left unchecked.
- Review new DHCP events and retest forward/PTR registration after service restarts or future lease changes.
- Review old .20 PTR cleanup; it was not checked after the DHCP migration.
- Investigate other filtered events individually if extending the lab. This was a selected-event review.
- Starting checkpoints were created but not restore-tested. No separate backup, Internet access, long-term monitoring or production deployment is claimed.

## References

- [Microsoft Learn: Dynamic update](https://learn.microsoft.com/en-us/windows-server/networking/dns/dynamic-update) — dedicated standard-user credentials for DHCP DNS registration on a domain controller.
- [Microsoft Learn: DHCP server events](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-server-events)

All users and scenarios are fictional. Passwords are not included.
