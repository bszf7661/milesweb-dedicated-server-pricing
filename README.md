# MilesWeb dedicated server pricing: what does $78/mo include, why does 24x7 management cost $3,000/mo, and how fast is delivery? (full price, add-on and OS breakdown)

MilesWeb's dedicated server page displays an entry price of **$78/mo** under a "50% OFF on Best Dedicated Server" banner. The same product family sells 24x7 management as an add-on at **$3,000/mo**, with a proactive tier at **$5,000/mo**. Those figures belong to two different products: a physical server you administer yourself, and a physical server with a staffed operations team attached to it.

What follows is what the site publishes: the price points it shows, what the $78 configuration includes, what the $3,000 tier delivers line by line, how long provisioning actually takes, and which costs sit outside the headline number. Where MilesWeb's pages are silent, I say so instead of filling the gap.

> **Quick read:** most readers should start with the self-managed Linux server at $78/mo and keep root access in their own hands. The $3,000/mo 24x7 tier only makes sense when nobody on your side can patch a kernel, watch a RAID array, or answer a 3 a.m. disk alert. 👉 [check the current $78/mo entry price](https://my.milesweb.com/aff.php?aff=8575)

## The price points MilesWeb displays

MilesWeb does not publish one consolidated spec sheet covering every dedicated line, and the pages we could load show three separate price figures rather than a single clean table. Treat the numbers below as entry points to verify on the order page, not as a complete product list.

| Line shown on the site | Price displayed | Billing period | What to confirm before paying | Order |
| --- | --- | --- | --- | --- |
| Dedicated server entry, "50% OFF" banner | $78/mo | Monthly, as displayed | Which hardware the $78 applies to. No struck-through original price appears on the page, so the discount cannot be verified from the listing alone | [open the order page](https://my.milesweb.com/aff.php?aff=8575) |
| cPanel dedicated server | $79/mo | Monthly, as displayed | Whether the cPanel licence is bundled or billed separately | [open the order page](https://my.milesweb.com/aff.php?aff=8575) |
| Bare metal, DS 3 | $459 | Not stated on the listing | Currency and billing cycle, neither of which is labelled on the listing we saw | [open the order page](https://my.milesweb.com/aff.php?aff=8575) |

The banner also carries a countdown timer that reads 00:11:59:01. It resets, so it is not a real deadline and you should not rush an order because of it.

Management is priced separately, and the structure is unusual enough to be worth its own table. MilesWeb runs three management tables (Linux, cPanel and Windows) and all three carry identical monthly prices.

| Management level | Monthly price | Who it fits |
| --- | --- | --- |
| Self-managed | **$0** | You or someone on your team can run the server |
| 24x7 Managed | **$3,000** | No in-house sysadmin; you want reactive support, patching and monitoring |
| 24x7 Proactive Management | **$5,000** | You want hardening, malware scanning and pre-emptive fixes on top of that |

At $3,000/mo the management line costs **$36,000 a year**, on top of the server itself. That single multiplication is the most useful number in this article, because it reframes the decision from "should I add support" to "is this cheaper than hiring".

## What the $78 server actually includes

The base specification is consistent across MilesWeb's dedicated pages: Intel Xeon and AMD processors, SSD NVMe storage, a network rated up to **25 Gbps**, and a **99.9% uptime SLA**. Every dedicated plan includes a free SSL certificate, and the company states plainly that it does not charge for server setup ("You do not have to pay a single penny as charges for setting up the server").

You get full root or administrator access. MilesWeb's own definition is worth quoting because it sets the expectation correctly: a dedicated server is "a physical server with a single-tenant environment… no virtualization, no noisy neighbours and a fully isolated environment." The contrast with VPS hosting is drawn the same way throughout the site: in VPS, a physical machine is split into virtual servers, whereas a dedicated server gives you the entire machine.

Site count is not capped. MilesWeb's wording is that "you can host as many websites as you want with the allocated resources in your plan", which is the honest version of unlimited: the limit is the hardware, not a licence counter.

One regional inconsistency to know about. The UK page describes unmetered bandwidth, while the main and India pages only commit to the 25 Gbps network figure. If bandwidth volume matters to your workload, confirm the allowance for the specific location you order in.

## Is $3,000/mo for management worth it?

The delivered items are specific, which makes the tier easy to judge. Both paid tiers cover hardware and network SLA, hardware inspection and replacement, network issue tracking, remote and manual bootstrap, two manual OS reloads per month, 24x7 unmetered ticket and chat support, OS security updates and patches, real-time hardware and service monitoring, immediate remediation attempts when hardware or a service fails, **a 10-minute response time on monitoring alerts**, 24x7 phone support, and the MilesWeb Server Security Suite.

The $5,000 proactive tier adds automation and hardening: automated OS updates, CSF firewall configuration, LAMP stack setup with ongoing security auditing, malware scanning through Maldet/LMD, performance tuning by disabling unused services and users, RAID monitoring, proactive fixing of server alerts, and installation of monitoring tools.

The cPanel table carries extra items that do not appear on the Linux table, and one of them matters commercially: **free data migration to a cPanel server**, plus WHM/cPanel setup (third-party application installation excluded), cpHulk brute-force detection, RKhunter and CHKrootkit with email alerts, mod_security with Comodo's basic rules, ConfigServer script installation, cPanel backup recovery assistance, Nginx support and FIFO ticket escalation.

Windows customers get a different set again: automated critical Windows updates, a customised weekly reboot schedule to keep patches landing, monitoring of CPU, RAM and disk utilisation, hardware health monitoring, RAID health checks, disk space tracking, ICMP ping tracking and firewall hardening.

Root access is not removed by any of this. MilesWeb states that even on a managed plan "you will have root access as the user", so management is a service layer, not a lockout.

The decision rule is straightforward. If you have anyone comfortable with SSH, package updates, firewall rules and log reading, pay $0 and keep the $36,000. If you do not, price a part-time sysadmin or a third-party management contract against $3,000/mo before you click the add-on box. For a single-server deployment, $3,000/mo is well above what most small teams spend on a managed-service retainer, and the proactive tier at $5,000/mo is aimed at operations that genuinely need pre-emptive hardening rather than reactive fixes.

👉 [add 24x7 management at checkout](https://my.milesweb.com/aff.php?aff=8575) if you have decided you need a staffed team behind the box.

## Four hours, not minutes

Marketing pages say "get up and running in minutes" and promise to "instantly provision your dedicated server". The FAQ answers are more concrete and should be the number you plan around: "All our available servers are ready to be deployed within 4 hours", and the server "will be hosting your websites or applications within four hours".

The four-hour figure includes work you have to supply input for. MilesWeb's team makes the server hosting-ready and installs your chosen operating system and control panel, which means you need to have picked both before the clock starts usefully. Decide on Linux versus Windows and on cPanel versus another panel at the point of order, not after.

👉 [order a self-managed server](https://my.milesweb.com/aff.php?aff=8575) once you know which OS and panel you want installed.

## The costs that sit outside $78

**Migration.** MilesWeb's general dedicated server FAQ says its team will handle the full migration "at a very nominal additional cost", so migration is not free on a standard dedicated server. The cPanel managed price table, however, lists "Free Data Migration to our cPanel Server" as an included item. Both statements are on the site. If free migration is part of your decision, get it confirmed in writing for the exact plan you are buying.

**Add-ons.** Remote hand support, a load balancer and Google Workspace are all sold separately. A security bundle covering Web Application Firewall, DDoS protection and log analysis is also an add-on, despite the base plans already including firewalls, DDoS protection and free SSL.

**Management.** Covered above, and it is the largest optional line by an order of magnitude.

**Refunds.** MilesWeb's dedicated server pages do not state a refund period, a money-back guarantee or a free trial. A 30-day money-back guarantee and a 30-day risk-free trial do appear on the shared web hosting pricing page, but that is a different product line and nothing on the dedicated pages extends it. Ask support before you pay, and get the answer in writing if the commitment matters.

## Where the servers sit

Location options differ by storefront. The India page places Windows servers in what it describes as Asia's largest, ISO-certified data centre, and states the facility is **TIER IV**. The UK page offers a UK data centre for local latency. The main site talks about global server locations without listing them.

Pick by audience, not by prestige. A TIER IV rating describes the facility's fault tolerance, not the speed your visitors see. What your visitors see is distance between them and the rack.

On the trust side, MilesWeb describes itself as an Indian company operating since 2012 and claims "Trusted by 1M+ websites" on its own pages. The Windows page shows a rating of 4.6/5 based on 7,148 reviews, while the UK page displays both 4.6 and 4.8 stars without explaining the difference between the two figures. The single customer quote published on the Windows page praises the support team's response speed; that is one review, not a pattern.

## Operating systems and control panels

Linux buyers can choose Ubuntu, CentOS, Fedora or Debian. Windows buyers get Windows Server 2016 and 2019, Windows hypervisors and, in MilesWeb's phrasing, other recent Windows Server versions. Windows servers come with RDP access at administrator level plus SFTP for file transfer.

cPanel is the headline control panel, and the site notes that a wider range of panels is available at checkout. If you are migrating a specific stack (Nginx in front of Apache, a particular PHP version, custom firewall rules), the managed tables list configuration changes on request as an item, which is worth confirming for your exact setup rather than assuming.

## Who should not buy this

Skip a dedicated server if you run one low-traffic site. A VPS gives you a slice of a physical machine with its own resources, and MilesWeb sells those too. The dedicated pitch only pays off when you need the whole machine and isolation from other tenants.

Skip it if your total hosting budget is in the tens of dollars per month. $78/mo is the floor here, and the useful configurations sit above it.

Skip it if you need a documented refund window before you commit. Nothing on the dedicated pages provides one, and this article will not invent a number.

Be careful if you have no operations capability and $3,000/mo is out of reach. In that combination, a managed VPS or a mid-range managed dedicated plan from a provider that bundles support into the base price is the more rational purchase.

## FAQ

**Can I get specifications that are not listed?**
Yes. MilesWeb offers custom dedicated servers; you contact live chat or email with your requirements and they respond with the closest matching specification and price. Access control, firewall and encryption rules can be tailored the same way through the sales team.

**Can I migrate from my current host?**
Yes, with the caveat above: the general FAQ prices migration as a nominal additional cost, while the cPanel managed table lists free migration to a cPanel server. Confirm which applies to your plan.

**Are GPU servers available?**
Yes. MilesWeb offers GPU dedicated server plans aimed at AI, machine learning and deep learning workloads, with 100% dedicated resources, 99.9% uptime and an SSL certificate included. These are a separate line from the standard dedicated servers and are not covered by the $78 entry price.

**Can I install Windows instead of Linux?**
Yes. Windows Server 2016 and 2019 are both offered alongside the Linux distributions, with RDP and SFTP access.

**Do I lose root access if I buy a managed plan?**
No. MilesWeb states that managed customers retain root access as the user.

**How many websites can I host?**
As many as your allocated resources support. There is no site-count licence limit.

## How to choose

Match the configuration to who is doing the work, not to the biggest number on the page.

- **You have a sysadmin, one or two heavy sites** → self-managed Linux at $78/mo, root in your hands, $0 management.
- **Small team, cPanel workflows, no command line comfort** → the cPanel line at $79/mo, plus 24x7 managed if nobody can handle patching and alerts. The cPanel managed table bundles WHM/cPanel setup, cpHulk and free migration, which is the strongest package on the site for agencies.
- **AI, ML or deep learning workloads** → the GPU dedicated line, quoted separately.
- **Compliance or unusual hardware requirements** → ask for custom specs before ordering anything standard.

Two things to confirm before you pay. First, the billing cycle and the renewal price for the configuration you selected, because the $78 figure is displayed under a discount banner with no visible original price and the countdown beside it is decorative. Second, whether you are buying management, since that decision changes the monthly cost by a factor of roughly forty.

👉 [see the current dedicated server pricing and pick your configuration](https://my.milesweb.com/aff.php?aff=8575)
