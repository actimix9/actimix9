# Hi, I'm Hafiz

**Interested in Network, Security & ICT Governance**

[LinkedIn](https://www.linkedin.com/in/hafizzaid)

## Projects

<table>
<tr>
<td width="50%" valign="top">
<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/card-network.svg" width="100%" alt="">
<br><b>Campus Network Design</b><br>
A three-storey building network with separate access for staff, students and guests.<br>
<sub>Cisco, FortiGate, OSPF</sub>
</td>
<td width="50%" valign="top">
<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/card-siem.svg" width="100%" alt="">
<br><b>SIEM Dashboard</b><br>
Found 4,005 suspicious events in 5,480 security logs and investigated three alerts.<br>
<sub>Elasticsearch, Kibana</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/card-review.svg" width="100%" alt="">
<br><b>Secure Code Review</b><br>
Found 15 security issues in a PHP app and ranked the fixes.<br>
<sub>PHP, CWE</sub>
</td>
<td width="50%" valign="top">
<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/card-helpdesk.svg" width="100%" alt="">
<br><b>IT Help Desk System</b><br>
Flags repeated tickets and suggests a priority and solution. In development.<br>
<sub>Laravel, MySQL, Gemini API</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/card-paw.svg" width="100%" alt="">
<br><b>Paw Rescue</b><br>
A mobile app for reporting stray and injured animals. In development.<br>
<sub>Flutter</sub>
</td>
<td width="50%" valign="top">
<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/card-timetable.svg" width="100%" alt="">
<br><b>Timetable Manager</b><br>
Manages students, subjects, halls, groups and timetables. <a href="https://github.com/actimix9/group5Abaru">View code</a><br>
<sub>Laravel</sub>
</td>
</tr>
</table>

## Project details

<details>
<summary><b>Campus Network Design</b></summary>
<br>

A network design for a three-storey campus building with five computer labs, 20 offices and a meeting room. The new building has its own OSPF area, so a mistake in a training lab can't affect routing on the main campus.

<p>
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/actimix9/actimix9/main/network-dark-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/actimix9/actimix9/main/network-dark.svg">
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/actimix9/actimix9/main/network-light-small.svg">
  <img src="https://raw.githubusercontent.com/actimix9/actimix9/main/network-light.svg" width="100%" alt="Line drawing of the building network: fibre runs from the campus core to the FortiGate firewalls, then a 9500X core pair, then a 9300X switch on each of the three levels.">
</picture>
</p>

Each group of users gets its own VLAN, with access limited to what it needs:

| Network | Can reach | Blocked from |
| :-- | :-- | :-- |
| Staff | Servers | Training labs |
| Students | Internet, web portal, local printers | Staff network |
| Guests | Internet only, with limited bandwidth | All internal networks |
| Training labs | Their own lab network | Campus core |

**Designed with:** Cisco Catalyst 9500X and 9300X, FortiGate 200G, Wi-Fi 6E, OSPF, VLANs<br>
**Team:** four people, for a class case study. I did the network audit, equipment sizing and costing.

</details>

<details>
<summary><b>SIEM Dashboard</b></summary>
<br>

A Kibana dashboard for finding threats in 5,480 security events. It showed 4,005 suspicious events, with DDoS making up about half of the total. We then investigated three high-severity alerts and wrote an incident escalation report.

<p>
<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/siem-dashboard.png" width="100%" alt="Kibana dashboard: 5,480 total logs, 4,005 suspicious events, a bar chart of event types led by DDoS, a severity breakdown and an hourly timeline.">
</p>

**Built with:** Elasticsearch, Kibana, VirusTotal, CrowdSec, AbuseIPDB<br>
**Team:** three people, using a training dataset

</details>

<details>
<summary><b>Secure Code Review</b></summary>
<br>

A manual review of a PHP car rental application. We found 15 security issues: 5 high risk, 5 medium and 5 low. These are the high-risk ones:

| Issue | What could happen | Weakness |
| :-- | :-- | :-- |
| SQL injection in the admin login | Anyone could log in as admin without a password | CWE-89 |
| SQL injection in the car pages | Database records could be read, changed or deleted | CWE-89 |
| Admin pages with no login check | Anyone with the link could use them | CWE-306 |
| Unrestricted file upload | An attacker could upload and run a script | CWE-434 |
| Hard-coded database credentials | Anyone who reads the file gets full database access | CWE-798 |

**Main fixes:** prepared statements, session checks, file validation and a limited database account<br>
**Team:** three people, on an application supplied for the course

</details>

<details>
<summary><b>IT Help Desk System</b></summary>
<br>

A web-based ticketing system that finds repeated reports and suggests what to fix first.

<p>
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/actimix9/actimix9/main/helpdesk-dark-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/actimix9/actimix9/main/helpdesk-dark.svg">
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/actimix9/actimix9/main/helpdesk-light-small.svg">
  <img src="https://raw.githubusercontent.com/actimix9/actimix9/main/helpdesk-light.svg" width="100%" alt="A new ticket goes through a duplicate check and a Gemini suggestion. An admin reviews both and assigns the ticket to a technician, who fixes it and closes the ticket.">
</picture>
</p>

- **Repeated tickets:** each new ticket is compared with recent ones from the same location, using Gemini embeddings and cosine similarity. Likely repeats are flagged for the admin.
- **Priority and solution:** Gemini suggests both, and the admin confirms or changes them before assigning the ticket.
- **Email updates:** technicians are told when they get a ticket, and users are told when it's done.

**Built with:** Laravel, MySQL, Gemini API, Azure App Service<br>
**Status:** final year project, in development. The code is private for now.

</details>

## Tech Stack

**Development**

<p>
<img src="https://skillicons.dev/icons?i=php,laravel,mysql,js,java,flutter,html,css,git,azure" alt="PHP, Laravel, MySQL, JavaScript, Java, Flutter, HTML, CSS, Git, Azure">
</p>

**Security**

<p>
<img src="https://img.shields.io/badge/Kali%20Linux-242938?style=for-the-badge&logo=kalilinux&logoColor=7FB2D0" alt="Kali Linux">
<img src="https://img.shields.io/badge/Elasticsearch-242938?style=for-the-badge&logo=elasticsearch&logoColor=00BFB3" alt="Elasticsearch">
<img src="https://img.shields.io/badge/Kibana-242938?style=for-the-badge&logo=kibana&logoColor=F04E98" alt="Kibana">
<img src="https://img.shields.io/badge/VirusTotal-242938?style=for-the-badge&logo=virustotal&logoColor=7C8BFF" alt="VirusTotal">
<img src="https://img.shields.io/badge/CrowdSec-242938?style=for-the-badge" alt="CrowdSec">
<img src="https://img.shields.io/badge/AbuseIPDB-242938?style=for-the-badge" alt="AbuseIPDB">
</p>

**Network design**

<p>
<img src="https://img.shields.io/badge/Cisco-242938?style=for-the-badge&logo=cisco&logoColor=1BA0D7" alt="Cisco">
<img src="https://img.shields.io/badge/Fortinet-242938?style=for-the-badge&logo=fortinet&logoColor=EE3124" alt="Fortinet">
<img src="https://img.shields.io/badge/TP--Link%20Omada-242938?style=for-the-badge&logo=tplink&logoColor=4ACBD6" alt="TP-Link Omada">
</p>
