# Windows Memory Forensics

> **Portfolio consolidation:** The maintained technical analysis is now available in the [Blue Team Portfolio](https://github.com/sudoroot-ux/blue-team-portfolio/tree/main/dfir/windows-memory-forensics). This repository preserves the original illustrated report and its history.

**Independent LetsDefend learning portfolio · Kadir Oruç**

Volatile evidence analysis. This repository documents an authorised training exercise, not a production incident or professional engagement.

[Read the original technical report (PDF)](./LetsDefend_Windows_Memory_Forensics_Writeup.pdf)

## Executive summary

The report identifies mysqld.exe listening on port 13306, nmap.exe command-line evidence, ncat.exe associated with a remote endpoint, and credential-access artefacts. Authentication secrets remain redacted.

## Scope and evidence

- Evidence source: fr01.mem screenshots; Volatility 3 Framework 2.5.2.
- Original report: linked above; preserved unchanged.

## Investigation approach

Identify image and OS; enumerate network sockets and processes; correlate PID and command line; examine authentication artefacts and YARA matches.

## Defensive interpretation

Process presence or command-line text alone does not establish successful execution or external communication; corroborate with endpoint and network logs.

## Limitations and confidence

Original memory image unavailable; no independent acquisition or integrity hash; final score unavailable.

The PDF is the primary record for screenshot references and detailed reasoning. This overview does not introduce new lab results or assert independent reproduction.

## Further reading

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — incident response context.
- [MITRE ATT&CK](https://attack.mitre.org/) — behaviour-based mapping when supported by evidence.

## Responsible publication

Training material only. Do not use lab indicators as production blocklists or interpret suggested actions as completed remediation. Consult the platform's disclosure rules before redistributing lab solutions.
