# Connected Learning Environment — Network Infrastructure & Systems Analysis

**Author:** Serat Choudhury  
**Module:** CPU4100-20C — Computer Systems and Internet Technologies (Level 4)  
**Role:** Group Lead, Network Systems Analyst and Network Designer  
**Status:** Completed academic assessment, July 2026  
**Module mark:** 68% (self-reported)

## Project overview

This academic group project examined a proposed connected learning environment for an educational institution. The design connected student, staff and core services networks in a simulated infrastructure. It was not a commissioned or deployed production network.

As group lead, I was responsible for designing the Core Services Network (Task A3) and analysing system behaviour and architectural stress (Part C). My individual work was documented in a technical logbook; the integrated design and presentation were collaborative.

## My individual contribution

- Designed a core services topology comprising a gateway router, switch and primary server in Cisco Packet Tracer.
- Applied IPv4 subnetting, static addressing and default gateway configuration.
- Used `ipconfig`, `show ip interface brief` and `ping` to inspect network configuration and connectivity.
- Analysed CPU, memory and storage pressure under hypothetical peak-demand scenarios.
- Identified a primary server dependency as a single point of failure and assessed the implications for users.
- Proposed costed improvements to hardware capacity and service resilience.

## Simplified architecture

The following diagram is a newly drawn, sanitised logical representation of my academic design. It is not a map of an actual institution's network.

```mermaid
flowchart TD
    A[Student network] --> D[Integrated network]
    B[Academic and administrative network] --> D
    D --> G[Core gateway router]
    G --> S[Core switch]
    S --> P[Primary server]
    I[Internet dependency] -.-> G
    P -. Proposed redundancy .-> R[Secondary server]
```

The original core-services simulation used a /27 subnet with 30 usable IPv4 addresses. The student and staff networks were designed with /25 and /26 subnets respectively.

## Verification and analytical scenarios

| Evidence | Result or finding |
| --- | --- |
| Server-to-gateway ping in Packet Tracer | Four packets sent, four received, zero lost in the documented test |
| 700 login attempts in five minutes | Hypothetical CPU and RAM pressure, authentication queues and delays |
| 900 coursework uploads in ten minutes | Hypothetical storage I/O and memory pressure, slow saves and upload timeouts |
| Loss of the primary server | Identified risk of losing central services despite local connectivity |

The ping result is documented in my individual logbook. The peak-demand scenarios are analytical exercises, not measured load-test results. The operating-system analysis considered CPU scheduling, queueing, caching, buffering and paging.

## Proposed infrastructure improvements

| Recommendation | Indicative cost |
| --- | ---: |
| Additional RAM | £3,000 |
| CPU upgrade | £4,000 |
| SSD/NVMe storage | £6,000 |
| Secondary server | £20,000 |
| Configuration, migration, testing and contingency | £7,000 |
| **Total** | **£40,000** |

The academic redesign budget was £45,000, leaving £5,000 unallocated. Costs are estimates from the original assessment, not current supplier quotations. These recommendations were not implemented or benchmarked.

## Limitations and next steps

- The /25 and /26 networks offer 126 and 62 usable addresses respectively, below the scenario's stated population of approximately 1,200 students and 255 staff. A full-scale deployment would need revised address planning, additional segments and capacity analysis.
- The successful ping confirms basic reachability only, not end-to-end application performance or security.
- A secondary server alone does not guarantee failover; replication, service configuration, recovery testing and elimination of other single points of failure would be required.
- The original Packet Tracer file is not currently included. This case study summarises documented evidence and does not provide a runnable simulation.

## Skills demonstrated

Network topology design · IPv4 subnetting · Cisco Packet Tracer · connectivity diagnostics · systems architecture · performance analysis · infrastructure resilience · technical documentation · team leadership

## Evidence and attribution

Based on the July 2026 completed group presentation (particularly slides 7–11) and my individual logbook (pages 3–9). The group design is credited as collaborative work; the Task A3 design and Part C analysis are my individual contributions. Original academic documents, student identifiers and other participants' personal details are not reproduced here.

[Return to my portfolio](https://the-sc-projects.github.io/web-portfolio/)
