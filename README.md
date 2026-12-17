# Networking and Systems Administration Lab

I used a fictional clinic environment in Hyper-V to practice network documentation, connectivity testing, DNS administration, DHCP deployment, system monitoring and event-log review.

This is Lab 03 in my portfolio, building on my [Healthcare IT Infrastructure Lab](https://github.com/alexisbattiste/Healthcare-IT-Infrastructure-Lab) and [IT Help Desk and Troubleshooting Lab](https://github.com/alexisbattiste/IT-Help-Desk-Troubleshooting-Lab).

## Final network

![Final clinic network](docs/network-diagram.png)

| Component | Final configuration |
| --- | --- |
| CLINIC-SRV01 | Static 192.168.77.10/24; Active Directory, DNS, DHCP and departmental shares. |
| CLINIC-PC01 | DHCP 192.168.77.101/24; clinic DNS and DHCP server 192.168.77.10. |
| Domain | clinic.example.test |
| Virtual switch | Clinic-Lab, Internal; no VM default gateway configured. |
| DHCP scope | .100–.150; eight-day leases; DNS server and domain-suffix options configured. |

The host-associated .100 lease was also observed. Host adapter settings and Internet access were not separately tested.

## Stages and outcomes

| Stage | Work completed |
| --- | --- |
| 01 — Baseline | Starting checkpoints, IP inventory and virtual-switch inspection. |
| 02 — Connectivity | Ping by IP/name, TCP 445/53/389/88, DNS lookup and Registration share access. |
| 03 — DNS | Created lab-test A and lab-alias CNAME records; tested forward, alias and existing reverse records. |
| 04 — DHCP | Installed/authorized DHCP, activated scope, obtained client .101 lease, and retested access. |
| 05 — Monitoring | Captured CPU/memory, inspected services and reviewed selected System events. |
| 06 — Final review | Investigated a missing client PTR, configured dedicated DHCP DNS-update credentials, renewed the lease and verified reverse resolution. |

## Troubleshooting highlight: missing reverse record

The client’s forward record returned its new DHCP address, .101, but the reverse query initially failed. DHCP DNS-update credentials had no username or domain configured.

I created a dedicated standard account, saved its credentials for DHCP DNS updates, and renewed the client lease. The client retained .101 and the next reverse query returned CLINIC-PC01.clinic.example.test.

![Renewal and successful reverse lookup](screenshots/44-renew-and-ptr-success.png)

This records the observed before/after sequence. It does not establish the record writer through a DNS audit or packet capture, and warning recurrence was not tested.

## Monitoring findings

- DHCP and DNS services were Running with Automatic startup when inspected.
- Server memory was 2.2 of 4.0 GB used, with 1.8 GB available; CPU was 0% at the captured instant with a recent spike.
- An earlier DHCP authorization error was compared with current authorization and a successful lease.
- DNS-update credentials were configured during final review after warning 1056 was identified.
- **Open finding:** warning 10020 about dynamic IPv6 remains documented; IPv4 was verified static and IPv6 was left unchanged.

[Read the findings and verification log](docs/findings-and-verification.md). Resource readings are snapshots, not a long-term health assessment.

## Reports and evidence

Stage reports show what was verified at each stage. The final summary contains the later PTR follow-up, which supplements the earlier monitoring report.

- [Lab 03 Stage 01 Network Baseline Report 2026-12-17](reports/Lab_03_Stage_01_Network_Baseline_Report_2026-12-17.docx)
- [Lab 03 Stage 02 Connectivity and Port Testing Report 2026-12-17](reports/Lab_03_Stage_02_Connectivity_and_Port_Testing_Report_2026-12-17.docx)
- [Lab 03 Stage 03 DNS Administration Report 2026-12-17](reports/Lab_03_Stage_03_DNS_Administration_Report_2026-12-17.docx)
- [Lab 03 Stage 04 DHCP Configuration and Testing Report 2026-12-17](reports/Lab_03_Stage_04_DHCP_Configuration_and_Testing_Report_2026-12-17.docx)
- [Lab 03 Stage 05 System Monitoring and Event Logs Report 2026-12-17](reports/Lab_03_Stage_05_System_Monitoring_and_Event_Logs_Report_2026-12-17.docx)
- [Lab 03 Stage 06 Final Summary 2026-12-17](reports/Lab_03_Stage_06_Final_Summary_2026-12-17.docx)

- [Screenshot evidence index](screenshots/README.md)
- [Final network diagram](docs/network-diagram.png)
- [Findings and verification](docs/findings-and-verification.md)

## Skills practiced

- Network baseline documentation and subnet interpretation
- ICMP and TCP port testing
- A, CNAME and PTR lookup verification
- DHCP roles, authorization, scope options and leases
- Resource snapshots and service status inspection
- Event filtering, historical/current-state comparison and follow-up documentation
- Dedicated DHCP DNS-update credentials and a verified PTR retest

All users and scenarios are fictional. No real patient records or production systems were used. Completed December 17, 2026, with remaining findings documented.
