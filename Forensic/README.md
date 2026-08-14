# Digital Forensics

Writeups from CyberDefenders blue team labs, done as hands on practice for digital forensics work (aiming toward DFIR/police cyber roles).

## What's in here

- **`insider-threat/`** - Insider lab writeup. Endpoint forensics on a disk image, investigating an employee suspected of insider threat activity. Focused on FTK Imager basics: browsing a disk image, finding evidence of what a user did on their machine, and building a case around it.
- **`silent-breach/`** - Silent Breach lab writeup. A compromised workstation investigation, tracing a fake PDF trojan through to a ransomware style encryption event, recovering the encryption key from an obfuscated PowerShell script, and decrypting the files to get the flag.

Each folder has its own writeup with screenshots and a full walkthrough of the reasoning, not just the answers.

## Why these two

Went with FTK Imager focused labs specifically because that's the core tool used in real digital forensics casework, imaging and analysing devices, rather than the more SOC/malware-analyst style labs (memory forensics with Volatility, etc). Wanted practice that actually looks like what a digital forensics investigator role would involve day to day: building a timeline from a disk image, tracing user activity, and writing findings up clearly.

## Tools used across both

- FTK Imager (Exterro)
- VirusTotal
- PowerShell / basic string extraction
- CyberChef / Python for decoding

## Progress

- [x] Insider (easy, endpoint forensics)
- [x] Silent Breach (endpoint forensics, malware + encryption)
- [ ] More labs to come
