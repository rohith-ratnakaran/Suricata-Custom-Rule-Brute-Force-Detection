# Suricata Custom Rule Brute Force Detection

## Objective
Analyse a Wireshark capture of brute force traffic with Suricata. First check what the default rules detect, then write custom rules to flag login attempts.

## Environment
- Kali Linux in VirtualBox
- Suricata 8.0.8, run from the command line
- Capture file: `wireshark-bruteforce-capture.pcapng` (39,931 packets, 2,992,221 bytes)
- Source and target: `10.0.2.15` and `10.0.2.5`

## Step 1: Update the rules
```bash
sudo suricata-update
```
The rule set loaded 69,794 rules, with 53,807 enabled.

![Rule update](screenshots/s1.png)

## Step 2: Run Suricata with the default rules
```bash
sudo suricata -r wireshark-bruteforce-capture.pcapng -l suricata-log
wc -l suricata-log/fast.log
ls suricata-log
```
Suricata read the whole capture and created `eve.json`, `fast.log`, `stats.log` and `suricata.log`. The `fast.log` file had 19,452 lines.

![Default rules run](screenshots/s2.png)

## Step 3: Check the default alerts
```bash
cat suricata-log/fast.log
```
The alerts are `SURICATA TCPv4 invalid checksum` (Generic Protocol Command Decode, priority 3). This is common when traffic is captured on the sending machine, because the network card fills in checksums later.

![Invalid checksum alerts](screenshots/s3.png)

## Step 4: Filter out the checksum noise
```bash
grep -v "invalid checksum" suricata-log/fast.log
```
The command printed nothing, so the default run did not flag the brute force traffic.

![Filtered result](screenshots/s4.png)

## Step 5: Write custom rules and rerun
I created `my_rules` with six rules, covering SSH (22), FTP (21), Telnet (23), RDP (3389), SMB (445) and HTTP/HTTPS (80, 443). Then I ran only these rules, with checksum checking turned off.
```bash
nano my_rules
cat my_rules
sudo suricata -k none -S my_rules -r wireshark-bruteforce-capture.pcapng -l suricata-custom
```
Suricata warned that the FTP rule (sid 1000002) uses an unknown classtype, `successful-user-auth`, so it applied the default priority 3.

![Custom rules and run](screenshots/s5.png)

## Step 6: Count the alerts
```bash
wc -l suricata-custom/fast.log
```
The custom rules produced 5,331 alert lines.

![Alert count](screenshots/s6.png)

## Step 7: Review the custom alerts
```bash
cat suricata-custom/fast.log
```
The log shows SSH scan or login attempt alerts (priority 2) to `10.0.2.5:22`, and many FTP login attempt alerts to `10.0.2.5:21`.

![Custom alerts](screenshots/s7.png)

## Results
| Run | Rules | Alert lines | What it showed |
|---|---|---|---|
| Default | Emerging Threats Open and Suricata rules | 19,452 | Only invalid checksum alerts |
| Custom | `my_rules` | 5,331 | SSH and FTP login attempts |

## Limitations
- The SSH and FTP rules flag individual events. They do not count attempts, so brute force is judged from the volume of alerts. A `threshold` condition would let Suricata flag it directly.
- Only SSH and FTP alerts appear in the screenshots. The Telnet, RDP, SMB and HTTP rules are not confirmed.
- The FTP rule's classtype should be a valid one, such as `attempted-user`.

## What I learned
- Suricata works on its own, without Wazuh or Splunk.
- It writes alerts to `fast.log` (short) and `eve.json` (detailed), with no pop-ups.
- `cat` shows a snapshot of a log, while `tail -f` follows new alerts live.
- On a live network, Suricata reads an interface with `-i` instead of a pcap file.
- Default rules can miss activity that custom rules catch.

## Tools used
Suricata, Wireshark, Kali Linux, VirtualBox, grep, wc, nano
