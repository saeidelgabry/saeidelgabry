<h1 align="center">Saeid EL Gabry</h1>
<p align="center">
  <strong>Digital Forensics &amp; Incident Response</strong><br>
  🇪🇬 Egyptian Computer Science student specializing in Information Security &amp; Digital Forensics
</p>
<p align="center">
  <a href="#practical-work">Practical work</a> &nbsp;·&nbsp;
  <a href="#technical-focus">Technical focus</a> &nbsp;·&nbsp;
  <a href="https://github.com/saeidelgabry?tab=repositories">Repositories</a>
</p>

I study how investigators reconstruct incidents from Windows artifacts and network traffic. I’m especially interested in critical infrastructure, where responders have to preserve evidence while keeping essential services available.

## Practical work

### Windows triage · Did a remote client connect?

I used `netstat -ano` to examine a TCP listener and its process ID. After I stopped a Windows service, I repeated the check. The listener had disappeared.

**What I could establish** — The timing suggested a link between the service and the listener. I’d confirm ownership by matching the process ID to the service while it was running.

**What remained open** — A `LISTENING` entry alone couldn’t tell me whether a client had connected. I’d look for a matching session in network logs and verify that the logs covered the time in question.

### Network segmentation · VLANs and trunking

I configured switch access ports and trunk links in Packet Tracer. I completed the *Implement VLANs and Trunking* lab with a **100% assessment score**.

<details>
<summary><strong>Lab design · Reconstructing a Windows sign-in timeline</strong></summary>

My next forensic lab will test how much a sequence of failed and successful sign-ins can reveal about who used an account.

1. Record a known sequence of sign-in attempts in an isolated virtual machine.
2. Export the event logs, record their SHA-256 hashes, and analyze copies.
3. Use Python to build a UTC timeline from timestamps, account names, logon types, and available source addresses.
4. Compare the timeline with the test record. Identify gaps and distinguish evidence of account activity from evidence of a person’s identity.

</details>

## Technical focus

| Area | What I’m learning |
| --- | --- |
| **Digital forensics** | Preserve evidence, document chain of custody, and correlate disk, memory, and network artifacts. |
| **Incident response** | Determine the scope of an incident, weigh containment options, and verify recovery. |
| **Threat hunting and detection** | Test hypotheses against host and network activity and check for false positives. |
| **Malware analysis and reverse engineering** | Connect program behavior to the traces it leaves on a system. |
| **Cyber threat intelligence** | Assess source reliability and explain the confidence behind a finding. |

**Programming and scripting** &nbsp; `Python` `C` `PowerShell` `Bash`  
**Systems and networking** &nbsp; `Windows` `Linux` `TCP/IP` `Packet Tracer`

## Web security and bug bounty

I’m interested in authorized web security research, especially understanding the root cause of a vulnerability and verifying the fix. I’ll publish findings only when the program permits disclosure.
