<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/actimix9/actimix9/main/banner-night-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/actimix9/actimix9/main/banner-night.svg">
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/actimix9/actimix9/main/banner-day-small.svg">
  <img src="https://raw.githubusercontent.com/actimix9/actimix9/main/banner-day.svg" width="100%" alt="Cutaway drawing of a three-storey campus building with my name as a rooftop sign. An orange cat in a cape patrols the roof. Inside, FortiGate firewalls and a pair of Catalyst 9500X core switches feed a 9300X switch on each floor.">
</picture>

# Hi, I'm Hafiz

I study Netcentric Computing at UiTM. This is where I keep the things I've built, mapped and broken on purpose.

<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/terminal.gif" width="100%" alt="A Linux terminal session. fastfetch shows what I make, a script runs through my five projects, cat brings in an actual cat, and the cat uses sudo to remove a bug.">

## `~/projects`

<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/voyage.svg" width="100%" alt="A sea chart of my projects. A small ship with an orange cat as captain has visited SIEM dashboard, Campus network and Code review. Paw Rescue and IT help desk are still being built.">

### IT help desk system

One printer breaks, five people report it, and now there are five tickets. This system spots the repeats.

It compares each new ticket with recent ones from the same location and flags the ones that look alike. Gemini suggests a priority and a fix too, but a human admin always decides.

<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/tickets.svg" width="100%" alt="Support tickets ride a conveyor belt through a scanner while a cat with a headset keeps watch. Printer broken in Lab 1 is marked New. Printer not working in Lab 1 is marked Repeat. No Wi-Fi in the lobby is marked New.">

`Laravel` `MySQL` `Gemini API` `Azure`

*My final year project. I'm still building it, so the code is private for now.*

### SIEM dashboard

<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/match.svg" width="100%" alt="A football match. A bug runs in with the ball, a big screen reviews the logs, and turns red with Suspicious. A cat referee shows a red card. The scoreboard reads Normal 1,475, Suspicious 4,005.">

We loaded 5,480 security events into Elasticsearch and built a Kibana dashboard to find the bad ones. It showed 4,005 suspicious events, and DDoS made up about half of everything.

Then we picked three alerts, looked up their IP addresses, and wrote the report you'd send to an incident team.

<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/siem-dashboard.png" width="100%" alt="Our Kibana dashboard: 5,480 total logs, 4,005 suspicious events, a bar chart of event types led by DDoS, a severity breakdown and an hourly timeline.">

`Elasticsearch` `Kibana` `VirusTotal` `CrowdSec` `AbuseIPDB`

*Made with two classmates, using a training dataset.*

### Campus network

The building at the top of this page is our network design for a class case study. It has five computer labs, 20 offices and a meeting room, linked to the main campus by fibre.

The new building gets its own OSPF area, so a mistake in a training lab can't take the rest of the campus down with it. We also found that the whole campus depends on a single internet link.

<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/tactical.svg" width="100%" alt="A top-down tactical map of the campus network. A guest tries to reach the servers and is blocked at the access gate, guarded by a cat with a headset. A staff member is allowed through.">

Guests and students stay out of the server zone. Staff get through.

`OSPF` `VLANs` `Cisco Catalyst` `FortiGate` `Wi-Fi 6E`

*Designed on paper with three classmates. I did the network audit, the equipment and the costs.*

### Secure code review

We read a PHP car rental app line by line and found 15 security holes. The worst one would let anyone log in as admin without a password.

<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/bug-hunt.svg" width="100%" alt="A three-panel comic. A bug on an unsafe SQL query says: Free login! A caped orange cat swats it. The query becomes a prepared statement, and the cat says: Always use prepared statements.">

`PHP` `SQL injection` `CWE`

*Done with two classmates, on an app supplied for the course.*

### Paw Rescue

A phone app for reporting stray animals that need help. You take a photo, the app adds your location and the time, and the case shows up on a map. Admins move each case from New to In progress to Rescued.

<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/rescue.svg" width="100%" alt="The Paw Rescue app. A phone lists nearby animal cases next to a map with pins for a dog, a cat and a bird. A caped cat walks to the dog, and its case changes from New to In progress to Rescued.">

`Flutter` `Maps` `GPS`

*A group project for my mobile class. We're still building it.*

<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/cat-chase.svg" width="100%" alt="An orange cat chasing a data packet along a network cable">

## `~/projects/small`

- **[Baggage fee estimator](https://github.com/actimix9/baggage_fee_estimator):** a Flutter app that works out what your overweight suitcase will cost you
- **[Timetable manager](https://github.com/actimix9/group5Abaru):** a Laravel app for students, subjects, halls, groups and timetables

<img src="https://raw.githubusercontent.com/actimix9/actimix9/main/cat-nap.svg" width="100%" alt="An orange cat asleep on top of a network switch">

```console
hafiz@uitm:~$ exit
Connection closed. The cat is still on shift.
```

[LinkedIn](https://www.linkedin.com/in/hafizzaid)
