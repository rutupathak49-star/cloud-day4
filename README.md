# cloud-day4
# Cloud Computing OJT: Day 4 tasks

## Task 1: Places on the AWS map
- Date I checked: 24 December 2026
- Regions = 40  
- Availability Zones = 127  
- CloudFront POPs (edge locations) = 750+
- Local zones=46

| Region in India | Code | Zones | Opt-in needed? |
|---|---|---:|---|
| Mumbai | ap-south-1 | 3 | No |
| Hyderabad | ap-south-2 | 3 | Yes |

## Task 2: Distance from my laptop
- My city and internet (Wi-Fi or mobile): Ahilyanagar wifi

| Region | My guess (1 = nearest) | Smallest time in ms |
|---|---:|---:|
| Mumbai | 2 | 50 |
| Hyderabad | 1 | 89 |
| Singapore | 3 | 108 |
| Frankfurt | 4 | 178 |
| Ohio | 5 | 278 |

- Edge location that answered me: Pune (`PNQ50-P1`)
- What surprised me: Hyderabad and Mumbai had very similar connection times. Hyderabad was slightly faster in the median of my three earlier measurements. Mumbai also had one unusually low measurement.

## Task 3: Keep the shop open
- Plan I would choose for the shop: **Plan C**
- Why: It uses two servers in different Availability Zones in the same Region. If one Availability Zone has a problem, the other can continue serving customers, provided failover and routing are configured.
- My drawing: `day04-drawing.jpg`

## Task 4: Region for Sai Stationery

| Check | Mumbai | Hyderabad | Singapore | Ohio |
|---|---|---|---|---|
| Data stays in India? | Yes | Yes | No | No |
| Time from my laptop (ms) | 106 | 105 | 136 | 286 |
| t3.micro price per hour ($) | 0.0112 | 0.0112 | 0.0132 | 0.0104 |
| t3.micro price per month ($) | 8.18 | 8.18 | 9.64 | 7.59 |
| EC2, RDS and S3 available? | Yes | Yes | Not checked | Not checked |

- **Decision:** I recommend Mumbai (`ap-south-1`).
- **Reason 1 (data):** Mumbai is in India, so customer data can remain in India to meet the shop's data-location requirement.
- **Reason 2 (speed):** My median connection time was about 106 ms for Mumbai and 105 ms for Hyderabad. The difference is very small, so speed does not strongly favor either Region.
- **Reason 3 (cost or services):** Mumbai and Hyderabad both cost $8.18 per month for the t3.micro estimate. I checked that EC2, RDS and S3 are available in both Regions. Mumbai is enabled by default in a new AWS account.
- **What we give up:** Ohio is cheaper by about $0.59 per month, but it does not meet the India data-location requirement. These prices cover only the small server; other services may cost extra.
- **I would change my mind if:** Hyderabad offered a required service or a clear performance advantage that Mumbai did not.
- **Place for the backup copy, and why:** Hyderabad (`ap-south-2`), because it is another Region in India and can provide a separate location for disaster recovery. Backups and recovery must be configured.
