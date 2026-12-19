SECTION 1: URL INVESTIGATION

URL 1: https://www.itsecgames.com/

1. Introduction

The website was investigated using cybersecurity tools to examine its reputation, IP information and security characteristics.

2. Tools Used and Findings

A. URLScan.io

Findings:

- Page title: bWAPP, a buggy web application!
- Main IP address: 81.82.245.81.
- IP location: Belgium.
- Network provider: Telenet BV.
- HTTP transactions: 18.
- TLS certificate validity: 3 months.
- URLScan verdict: No classification.

Explanation: The scan showed that the website communicates with multiple IP addresses and uses HTTPS. URLScan.io did not classify it as safe or malicious.

Screenshot 1: URLScan.io scan results.
**Screenshot 1: URLScan.io scan results**

![URLScan results](../Screenshot_20261216-182329.png)

**Screenshot 2: Additional scan details**

![URLScan details](../Screenshot_20261216-182318.png)

B. Cisco Talos Intelligence

Findings:

- Category: Computers and Internet.
- Web reputation: Neutral.
- Block list: Not listed.

Explanation: Talos gave the website a neutral reputation. This does not guarantee that it is completely safe.

Screenshot 2: Cisco Talos results.
![Cisco Talos results](../Screenshot_20261219-131209_1.png)

C. Other Tools Attempted

- Pentest-Tools.com: Scan timed out.
- SecurityHeaders: Connection timed out.
- Test.Tools.com: DNS error (ERR_NAME_NOT_RESOLVED).

The scans could not be completed, so no findings were obtained from these platforms.

Screenshots 3–4: **Pentest-Tools.com**

![Pentest-Tools result](../Screenshot_20261216-184022_1.png)

**SecurityHeaders**

![SecurityHeaders result](../Screenshot_20261216-194905_1.png)

3. Suspicious Characteristics

The website identifies itself as bWAPP, a deliberately vulnerable web application used for cybersecurity training. Its intentionally vulnerable nature makes it unsuitable for ordinary production use without proper security controls.

The neutral Talos reputation and unclassified URLScan result do not establish that the website is safe.

4. Conclusion

The investigation identified itsecgames.com as a website hosting bWAPP, a deliberately vulnerable application for cybersecurity training. URLScan.io returned no classification, while Cisco Talos gave it a neutral reputation.

The results did not confirm that the website was malicious. However, its intentionally vulnerable design makes caution necessary.
