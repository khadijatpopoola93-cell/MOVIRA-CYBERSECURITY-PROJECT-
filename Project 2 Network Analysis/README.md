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

Port| State| Service
135/tcp| Open| MSRPC
445/tcp| Open| Microsoft-DS
5357/tcp| Open| WSDAPI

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

Port| State| Service
22/tcp| Open| SSH
80/tcp| Open| HTTP
587/tcp| Open| Submission
9929/tcp| Open| Nping-echo
31337/tcp| Open| Elite

Some other ports were reported as filtered, meaning Nmap could not determine whether they were open or closed because of packet filtering.

Explanation of Findings:

The scan identified five open TCP ports associated with different services. These included SSH for secure remote access, HTTP for web communication and Submission for email submission.

Evidence 3: scanme.nmap.org Scan Results
![scanme.nmap.org](../IMG-20261215-WA0018.jpg)

7. Conclusion

The exercise demonstrated how Nmap and Zenmap can be used to identify active hosts, open ports and network services. It improved my understanding of network scanning and the interpretation of port states.
