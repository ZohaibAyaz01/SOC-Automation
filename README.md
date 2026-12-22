# SOC Automation

A hands-on project where I attack a small Windows lab with common techniques, write detection rules for them, test whether the rules work, and rebuild the timeline of each attack using forensic analysis.

I am a final-year Digital Forensics and Cyber Security student, and this project is where I practise blue team and DFIR work on real attack activity instead of only reading about it.

## Current Status

Just started. The repository is created and I am setting up the lab. Nothing is detected or tested yet, and I will update this section as each stage is finished.

## What I Plan to Build

1. A small lab with one Windows machine running Sysmon, kept light so it runs on limited disk space.
2. Attack simulation of one technique at a time, starting with scheduled task persistence (MITRE ATT&CK T1053.005).
3. Detection rules written in Sigma format and tested against the logs the attack produces.
4. Analysis of what my rules caught and what they missed, with the reason for each miss.
5. Improved rules, then a repeat run to show the before and after.
6. A forensic timeline of each attack built with my Forensic Timeline Builder tool.

## Tools

Windows virtual machine, Sysmon, Hayabusa or Chainsaw, Sigma rules, Python, and my Forensic Timeline Builder.

## Folder Structure

Each technique gets its own folder with the same layout:

- the attack steps I ran
- the detection rule
- screenshots of the alert
- the timeline output
- a short write up of what I missed first and what I changed

## Limits

This is a small lab built for learning. Results show what my rules catch in my own setup, not how they would perform in a real company network.
