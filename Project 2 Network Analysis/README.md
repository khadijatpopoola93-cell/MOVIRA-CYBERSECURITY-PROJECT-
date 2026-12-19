PROJECT 2: NETWORK SCANNING AND ANALYSIS

SECTION A: NMAP AND ZENMAP

1. Aim

To use Nmap and Zenmap to scan a computer and identify active hosts, open ports and their associated services.

2. Tools Used

- Nmap 7.993
- Zenmap
- Windows 10 operating system

3. Procedure

i. Nmap and Zenmap were installed and launched successfully.

ii. The Nmap version was confirmed using the command "nmap --version".

iii. A scan was performed on the local computer using the loopback IP address "127.0.0.1".

iv. An additional scan was performed on "scanme.nmap.org".

v. The results were examined to identify open ports and their associated services.

4. Nmap Version Confirmation

The installation was confirmed using the command "nmap --version". The output displayed Nmap version 7.993, indicating that the software was successfully installed.

Evidence 1: Nmap Version Confirmation 
![Nmap Version](../IMG-20261218-WA0015.jpg)

5. Local Computer Scan

A scan was performed on the local computer using the IP address "127.0.0.1". The scan confirmed that the host was active.

Results:
| Port | State | Service |
|---|---|---|
| 135/tcp | Open | MSRPC |
| 445/tcp | Open | Microsoft-DS |
| 5357/tcp | Open | WSDAPI |

The scan also reported 997 closed TCP ports.

Explanation of Findings:

- Port 135 (MSRPC): Supports Remote Procedure Call communication in Windows.
- Port 445 (Microsoft-DS): Supports Windows file and printer sharing through SMB.
- Port 5357 (WSDAPI): Supports Web Services for Devices.

The results showed that three ports were open, while 997 ports were closed among the 1,000 TCP ports scanned.

Evidence 2: Localhost Scan Results 
![Localhost Scan](../IMG-20261215-WA0021.jpg)

6. External Test Host Scan

An additional scan was performed on "scanme.nmap.org", a test host provided by Nmap.

The scan confirmed that the host was active.

Results:
| Port | State | Service |
|---|---|---|
| 22/tcp | Open | SSH |
| 80/tcp | Open | HTTP |
| 587/tcp | Open | Submission |
| 9929/tcp | Open | Nping-echo |
| 31337/tcp | Open | Elite |

Some other ports were reported as filtered, meaning Nmap could not determine whether they were open or closed because of packet filtering.

Explanation of Findings:

The scan identified five open TCP ports associated with different services. These included SSH for secure remote access, HTTP for web communication and Submission for email submission.

Evidence 3: scanme.nmap.org Scan Results
![scanme.nmap.org](../IMG-20261215-WA0018.jpg)

7. Conclusion

The exercise demonstrated how Nmap and Zenmap can be used to identify active hosts, open ports and network services. It improved my understanding of network scanning and the interpretation of port states.

------
SECTION B: WIRESHARK NETWORK TRAFFIC ANALYSIS

1. Aim

To capture and analyse network traffic using Wireshark and identify source IP addresses, destination IP addresses and communication protocols.

2. Tools Used

- Wireshark 5.0.0
- Google Chrome
- Windows 10 computer with Wi-Fi connection

3. Procedure

i. Wireshark 5.0.0 was installed and opened successfully.

ii. The Wi-Fi network interface was selected.

iii. Live network traffic capture was started.

iv. Google Chrome was opened on the same computer to generate network traffic.

v. The captured packets were examined to identify source addresses, destination addresses and protocols.

vi. The capture was stopped and saved in ".pcapng" format for further analysis.

4. Results and Observations

A. Identification of Source and Destination IP Addresses

The following IP addresses were observed during the capture:

| Source IP Address | Destination IP Address |
|---|---|
| 192.168.11.33 | 142.251.216.34 |
| 192.168.11.33 | 142.251.47.97 |
| 142.251.51.120 | 192.168.11.33 |
| 192.168.11.33 | 142.250.129.100 |
| 172.217.76.188 | 192.168.11.33 |

The address "192.168.11.33" represented the local computer, while the other addresses represented remote network endpoints.

B. Identification of Protocols

The following protocols were observed:

1. TCP (Transmission Control Protocol): Provides reliable communication between devices over a network.
2. QUIC: Supports fast and secure internet communication.
3. IPv6 (Internet Protocol Version 6): Provides an addressing system for network communication.

TCP and QUIC appeared in the main packet list, while IPv6 was observed in the selected packet details.

C. Packet Capture Results

A total of 4,776 packets were captured, with zero dropped packets.

The capture was saved in ".pcapng" format for further analysis.

5. Conclusion

The practical exercise demonstrated how Wireshark can be used to capture and analyse live network traffic. Source and destination IP addresses were identified, and different protocols, including TCP and QUIC, were observed. The exercise improved my understanding of how devices communicate across a network.

Wireshark Capture Evidence.
![Wireshark Network Traffic Analysis](../IMG-20261215-WA0016.jpg)

------------
Section C: Recommendations

From the scans and network traffic analysis carried out, I recommend the following:

1. Unnecessary open ports should be closed to reduce possible security risks.
2. Firewalls should be properly configured to help protect computers and networks.
3. Important services running on a computer should be secured and accessed only by authorised users.
4. Network traffic should be monitored regularly to identify unusual activities.
5. Computers and applications should be updated regularly to improve security.
6. Network scanning should only be carried out on systems where permission has been granted.

Overall Conclusion

This project helped me gain practical knowledge of network scanning and network traffic analysis.

Using Nmap and Zenmap, I was able to scan my local computer and the authorised test host, "scanme.nmap.org", and identify their open ports and services.

With Wireshark, I captured network traffic and examined the source and destination IP addresses as well as the protocols involved in communication.

Overall, the exercises helped me understand how these tools are used in basic network analysis and cybersecurity.
