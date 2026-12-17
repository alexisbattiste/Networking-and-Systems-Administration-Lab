# Screenshot Evidence

Captured during Lab 03 on December 17, 2026. Stages are chronological; later results supplement earlier reports.

| Evidence | Stage | Observation |
| --- | --- | --- |
| [01-client-checkpoint](01-client-checkpoint.png) | 01 | Client starting checkpoint. |
| [02-server-checkpoint](02-server-checkpoint.png) | 01 | Server starting checkpoint. |
| [03-client-static-baseline](03-client-static-baseline.png) | 01 | Original client .20 static configuration. |
| [04-server-static-baseline](04-server-static-baseline.png) | 01 | Server .10 static configuration and loopback DNS. |
| [05-server-switch](05-server-switch.png) | 01 | Server attached to Clinic-Lab. |
| [06-client-switch](06-client-switch.png) | 01 | Client attached to Clinic-Lab. |
| [07-internal-switch-type](07-internal-switch-type.png) | 01 | Clinic-Lab is Internal. |
| [08-ping-ip](08-ping-ip.png) | 02 | Server IP ping passes. |
| [09-ping-name](09-ping-name.png) | 02 | FQDN resolves and ping passes. |
| [10-tcp-445](10-tcp-445.png) | 02 | TCP 445 succeeds. |
| [11-tcp-53](11-tcp-53.png) | 02 | TCP 53 succeeds. |
| [12-tcp-389](12-tcp-389.png) | 02 | TCP 389 succeeds. |
| [13-tcp-88](13-tcp-88.png) | 02 | TCP 88 succeeds. |
| [14-server-dns-query](14-server-dns-query.png) | 02 | DNS server lookup passes. |
| [15-share-before-dhcp](15-share-before-dhcp.png) | 02 | Registration share opens. |
| [16-a-record-created](16-a-record-created.png) | 03 | lab-test host record creation confirmed. |
| [17-cname-query-passes](17-cname-query-passes.png) | 03 | lab-alias query returns lab-test and .10. |
| [18-forward-records](18-forward-records.png) | 03 | Forward zone with A and CNAME records. |
| [19-original-ptr-queries](19-original-ptr-queries.png) | 03 | Original .10 and .20 reverse lookups pass. |
| [20-dhcp-installed](20-dhcp-installed.png) | 04 | DHCP installation succeeds. |
| [21-dhcp-authorized](21-dhcp-authorized.png) | 04 | Security groups and authorization complete. |
| [22-scope-range](22-scope-range.png) | 04 | Scope .100–.150 with /24 mask. |
| [23-lease-duration](23-lease-duration.png) | 04 | Eight-day lease duration. |
| [24-scope-active](24-scope-active.png) | 04 | Scope shown Active. |
| [25-scope-options](25-scope-options.png) | 04 | DNS server and suffix options saved. |
| [26-client-dhcp-lease](26-client-dhcp-lease.png) | 04 | Client .101 DHCP configuration. |
| [27-server-lease-list](27-server-lease-list.png) | 04 | Server lists client .101 and host-associated .100. |
| [28-post-dhcp-ping](28-post-dhcp-ping.png) | 04 | Server ping passes after DHCP switch. |
| [29-post-dhcp-dns](29-post-dhcp-dns.png) | 04 | Alias query passes after DHCP switch. |
| [30-post-dhcp-share](30-post-dhcp-share.png) | 04 | Registration share still opens. |
| [31-cpu-snapshot](31-cpu-snapshot.png) | 05 | Server CPU snapshot. |
| [32-memory-snapshot](32-memory-snapshot.png) | 05 | Server memory snapshot. |
| [33-services-running](33-services-running.png) | 05 | DHCP and DNS services Running, Automatic. |
| [34-event-7036](34-event-7036.png) | 05 | Windows Update service entered running state. |
| [35-filtered-events](35-filtered-events.png) | 05 | Nine warning/error entries in captured last-hour view. |
| [36-warning-10020](36-warning-10020.png) | 05 | IPv6 configuration warning retained for follow-up. |
| [37-error-1046](37-error-1046.png) | 05 | Earlier unauthorized-server error. |
| [38-current-authorization](38-current-authorization.png) | 05 | Current authorized-server list includes .10. |
| [39-warning-1056](39-warning-1056.png) | 05 | Missing DHCP DNS-update credentials warning. |
| [40-client-forward-101](40-client-forward-101.png) | 06 | Client forward query returns .101. |
| [41-client-ptr-missing](41-client-ptr-missing.png) | 06 | Initial .101 reverse query returns Non-existent domain. |
| [42-dhcp-dns-settings](42-dhcp-dns-settings.png) | 06 | Dynamic updates enabled on client request; PTR updates not disabled. |
| [43-dedicated-account-created](43-dedicated-account-created.png) | 06 | Dedicated DHCP DNS Updates user created in IT OU. |
| [44-renew-and-ptr-success](44-renew-and-ptr-success.png) | 06 | Renewal retains .101 and reverse query returns CLINIC-PC01. |
