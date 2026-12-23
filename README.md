# Suricata-Custom-Rule-Brute-Force-Detection
Analysing SSH and FTP brute force traffic with Suricata, using custom rules to flag login attempts the default rules missed.
# Suricata Custom Rule Brute Force Detection

Detecting SSH and FTP brute force traffic with Suricata custom rules, after the default rules only showed checksum noise.

## About
This project uses **Suricata**, an open-source intrusion detection system, to analyse a Wireshark capture of brute force traffic. The default rule set only produced invalid checksum alerts, so I wrote my own rules to catch login attempts.

## Highlights
- Read a 39,931-packet capture offline with Suricata 8.0.8 on Kali Linux
- Default rules: 19,452 alerts, all invalid checksum, nothing about the attack
- Custom rules: 5,331 alerts showing SSH and FTP login attempts from `10.0.2.15` to `10.0.2.5`
- Filtered logs with `grep`, counted alerts with `wc`

## What's inside
| File or folder | Contents |
|---|---|
| [Suricata-Brute-Force-Detection-Report.md](Suricata-Brute-Force-Detection-Report.md) | Full step-by-step report with commands and screenshots |
| `screenshots/` | Terminal screenshots s1 to s7 used in the report |
|Pdf for the above report is also available. | Please find it in this Repository

## Quick start
```bash
sudo apt update && sudo apt install suricata
sudo suricata-update
mkdir suricata-custom
sudo suricata -k none -S my_rules -r your-capture.pcapng -l suricata-custom
cat suricata-custom/fast.log
```
`-r` reads a capture file, `-S` loads only your rule file, `-k none` skips checksum checks, and `-l` sets the log folder.

## Skills shown
Intrusion detection, custom Suricata rules, log analysis, Linux command line, network traffic analysis

## Tools
Suricata, Wireshark, Kali Linux, VirtualBox

## License
MIT

