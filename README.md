# Wireshark-Based Analysis of Wi-Fi and Cellular Network Performance

## Project overview
This project investigates network performance using Wireshark, iPerf3 and Python-based analysis. It focuses on TCP/UDP throughput, jitter, packet loss, RTT and TCP retransmissions.

The experiments documented so far use an Android device and a Linux laptop connected to the same 2.4 GHz Wi-Fi network. **Cellular testing is planned, not yet completed.**

## Technologies
- Wireshark — packet capture and protocol analysis
- iPerf3 3.21 — TCP and UDP performance testing
- Linux / Ubuntu — experimental environment
- Android Termux — mobile testing client
- Python — planned data analysis and visualisation

## Experimental setup

| Component | Configuration |
|---|---|
| Router | TP-Link TL-WR845N |
| Wi-Fi band | 2.4 GHz |
| Laptop | Dell Inspiron 14 5430 |
| Laptop OS | Linux |
| Mobile device | Android |
| Capture interface | `wlp0s20f3` |
| iPerf3 server | Linux laptop, `192.168.0.104:5201` |
| iPerf3 client | Android, `192.168.0.102` |

These IP addresses describe the original test setup. Review/remove private network details before publishing.

## Recorded experiments

### UDP test
Command:
```bash
iperf3 -c 192.168.0.104 -u -b 5M -t 20
```

| Metric | Result |
|---|---:|
| Configured rate | 5 Mbps |
| Receiver throughput | 4.95 Mbps |
| Receiver jitter | 1.725 ms |
| Receiver packet loss | 64 / 8,632 datagrams (0.74%) |
| Duration | 20 seconds |

### TCP test
Command:
```bash
iperf3 -c 192.168.0.104
```

| Metric | Recorded result |
|---|---:|
| Duration | 10 seconds |
| Sender throughput | Approximately 40.0 Mbps |
| Receiver throughput | Approximately 32.2 Mbps |
| Sender retransmissions | 913 |
| Congestion control | CUBIC |
| Parallel streams | 1 |

The 913 retransmissions are the sender-reported count; they should not be described as 913 unique lost packets.

## Wireshark analysis completed
- Captured iPerf3 TCP traffic in `wifi_iperf3_tcp_analysis.pcapng`.
- Used `tcp.port == 5201`.
- Inspected TCP Conversations to distinguish a small control connection from the main data connection.
- Identified the main data connection as TCP stream 5 in the saved capture.
- Examined the TCP three-way handshake.
- Generated a TCP Time-Sequence (Stevens) graph for Android-to-Linux data transfer.
- Observed retransmission and duplicate-ACK indications in Wireshark.

The sequence graph shows TCP sequence-number progression. Its small irregularities require correlation with stream-specific retransmission and duplicate-ACK analysis before attributing them to packet loss.

## Repository structure
- `docs/` — progress report and methodology
- `results/` — recorded TCP and UDP results
- `screenshots/` — reviewed Wireshark screenshots
- `captures/` — packet captures (review before sharing)
- `scripts/` — Python analysis scripts

## Pending work
- Complete stream-specific TCP retransmission and duplicate-ACK analysis.
- Conduct a separate cellular-data experiment.
- Compare Wi-Fi and cellular measurements.
- Add Python scripts and performance plots.
- Finalise the comparative report.

## Privacy and reproducibility
Inspect packet captures and screenshots for IP/MAC addresses, device identifiers, DNS queries, hostnames, credentials or unrelated traffic before publishing. Do not commit passwords, tokens or personal data. Results are specific to the recorded test setup and may vary under other conditions.
