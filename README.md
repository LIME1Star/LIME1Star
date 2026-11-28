<img src="assets/hero.svg" alt="Muhammed Ali. Offensive security. Penetration tester who builds security tools." width="100%">

<p align="center">
<a href="https://lime1star.github.io">Portfolio</a> &nbsp;/&nbsp;
<a href="https://www.linkedin.com/in/muhammed-m-ali-a07b37444/">LinkedIn</a> &nbsp;/&nbsp;
<a href="https://medium.com/@lime27star">Medium</a> &nbsp;/&nbsp;
<a href="mailto:lime27star@gmail.com">Email</a>
</p>

<img src="assets/divider.svg" alt="" width="100%">

## About

I'm a penetration tester based in Egypt. For two years at CySharks I tested web applications, APIs and Active Directory environments for clients, following OWASP WSTG. I worked on about 16 engagements and ran 6 end to end, writing the reports and remediation advice myself.

I care about where an application actually enforces its rules. A hidden button is not access control, and a route in a JavaScript bundle is not a vulnerability. It's a lead until someone proves it. That habit shapes how I test and how I build tools: findings come with evidence, and anything unproven is labelled that way.

I also taught cybersecurity at MCIT, about 140 students across seven cohorts, and I built and then reviewed the security of my own product (Archon), which taught me what the other side of a report feels like.

Open to opportunities in offensive security, penetration testing and application security, not actively looking. Remote or Egypt-based.

<img src="assets/divider.svg" alt="" width="100%">

## What I build

### Malhound
A desktop tool for taking a suspicious Windows (PE) or Linux (ELF) file apart without running it. It draws the control flow as a graph, lifts functions to pseudo-C, extracts IOCs, and writes a report with a claims audit: which checks ran and which didn't.

<img src="assets/malhound-graph.png" alt="Malhound's disassembly view: function list, assembly listing and a control-flow graph of 123 blocks." width="100%">
<sub>Malhound disassembly and graph view. Screenshot from the project repo.</sub>

`C` `Python` `Capstone` `Unicorn` `Tauri` `React` &nbsp;|&nbsp; GPL-2.0 &nbsp;|&nbsp; early version, installer unsigned &nbsp;|&nbsp; [Source](https://github.com/LIME1Star/Malhound)

### JScope
A JavaScript analysis tool for web pentesting. It maps routes, API endpoints, guards and role patterns from client-side code, ranks testing leads with their supporting evidence, and exports SARIF with baseline diffs. Findings are leads to validate, never proof. In beta.

`Python` `AST analysis` &nbsp;|&nbsp; MIT &nbsp;|&nbsp; `pip install jscope` &nbsp;|&nbsp; [Source](https://github.com/LIME1Star/Jscope)

### Vulny
A free pentest lab that simulates one company, Crownwell: several systems, web apps, APIs and business logic that connect to each other, so you practise a full assessment instead of isolated CTF bugs. Docker-based design, runs locally from source today. In development, not released yet.

<img src="assets/vulny-logo.png" alt="Vulny logo: a black V with a blue accent, and the word VULNY." width="420">

<img src="assets/vulny-architecture.svg" alt="Vulny architecture diagram: a Caddy edge routes to app, legacy, halden and admin containers, which use identity, payment rail, partner and screening services and PostgreSQL." width="100%">
<img src="assets/vulny-ui.png" alt="Screenshots of the Crownwell public site and customer portal running locally from the Vulny source." width="100%">

`Node.js` `PostgreSQL` `Caddy` `Docker` &nbsp;|&nbsp; in development

<img src="assets/divider.svg" alt="" width="100%">

## Focus

| Area | What I do |
|---|---|
| **Web and API security** | OWASP Top 10, JWT and OAuth, IDOR and access control, business logic |
| **Active Directory** | Kerberos, ACL/DACL abuse, BloodHound |
| **Security tooling** | Python, Go, C. Recon, JavaScript analysis, static analysis |
| **Reverse engineering** | PE and ELF analysis, disassembly, emulating decode stubs |

Tools I use daily: Burp Suite Pro, Nmap, ffuf, sqlmap, nuclei, httpx, Metasploit, Wireshark.

<img src="assets/divider.svg" alt="" width="100%">

## Evidence

- **Client work:** about 16 engagements at CySharks (Oct 2024 to Oct 2026), 6 run independently, each with a written report.
- **Archon:** I built an AI agent for small businesses, then reviewed its source as an outside researcher. [14 findings](https://lime1star.github.io/Archon_source_review_report.pdf), each with CWE, impact, fix and a validation test. Static review only, no live exploitation, and the public report is redacted.
- **Practice:** Hack The Box level 24 (Skilled), TryHackMe 26 rooms.
- **Training:** Ethical Hacker (ITI), Web Pentesting in Practice (ITI and MCIT), Ethical Hacker (Cisco). MITRE ATT&CK v19 course in progress.

<img src="assets/divider.svg" alt="" width="100%">

## Now

Taking Malhound from an early build to something I'd trust on real samples, building out Vulny's company, and taking JScope out of beta.

## Writing

[Social Engineering Doesn't Need an Exploit](https://medium.com/@lime27star/social-engineering-doesnt-need-an-exploit-54b568f4d5c4) and other posts on [Medium](https://medium.com/@lime27star).

<img src="assets/divider.svg" alt="" width="100%">

<p align="center">
<a href="mailto:lime27star@gmail.com">lime27star@gmail.com</a> &nbsp;/&nbsp;
<a href="https://lime1star.github.io">lime1star.github.io</a> &nbsp;/&nbsp;
<a href="https://www.linkedin.com/in/muhammed-m-ali-a07b37444/">LinkedIn</a>
</p>
