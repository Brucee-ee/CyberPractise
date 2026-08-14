# Silent Breach - CyberDefenders Lab

Writeup of the Silent Breach endpoint forensics lab from CyberDefenders.

## What's in here

- `silent-breach-writeup.md` / `.docx` - full personal writeup of the investigation
- `images/` - screenshots referenced in the writeup

## The scenario

A disk image (`ethanPC.ad1`) of a compromised workstation, investigated using FTK Imager. The task was to work out how the machine got compromised, trace the timeline of what happened, and recover a set of encrypted files.

## Tools used

- FTK Imager (disk image analysis)
- VirusTotal (malware hash lookups)
- PowerShell (string extraction from the malicious binary)
- CyberChef / Python (decoding an obfuscated PowerShell payload)

## Summary of findings

- Found a trojan disguised as a PDF (`IMF-Info.pdf.exe`) downloaded from an internal server
- Traced a timeline across three separate dates showing staging, execution, and encryption
- Investigated and ruled out a red herring (a legitimate AnyDesk component that looked suspicious at first)
- Recovered IPs from Windows Mail artifacts
- Reverse engineered an obfuscated PowerShell script to recover the AES encryption password
- Decrypted the ransomed files and recovered the lab flag

Full writeup with screenshots and reasoning in `silent-breach-writeup.md`.
