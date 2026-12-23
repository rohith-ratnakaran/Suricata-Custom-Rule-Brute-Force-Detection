# Suricata Custom Rule Brute Force Detection

Suricata's default rules only showed checksum noise on my SSH and FTP brute force capture. I wrote custom rules to catch the login attempts.

## Results
- Default rules: 19,452 alerts, all invalid checksum
- Custom rules: 5,331 alerts showing SSH and FTP login attempts

## Repo contents
- `custom-suricata-rules/my_rules`: the custom rules
- `wireshark-capture/`: the packet capture I analysed
- `screenshots/`: terminal screenshots s1 to s7
- `Suricata-Brute-Force-Detection-Report.md`: full report
- `Suricata-Brute-Force-Detection-Report.docx` and `.pdf`: the same report as downloadable documents

## Run it yourself
```bash
mkdir suricata-custom
sudo suricata -k none -S custom-suricata-rules/my_rules -r wireshark-capture/wireshark-bruteforce-capture.pcapng -l suricata-custom
cat suricata-custom/fast.log
```

## Tools
Suricata 8.0.8, Wireshark, Kali Linux, VirtualBox

## License
MIT
