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


------------

SECTION 1: URL INVESTIGATION

URL 2: https://facebook.com/account/login/verify

1. Introduction

The URL was investigated using cybersecurity tools to check its reputation, domain information and possible security concerns.

2. Tools Used and Findings

A. URLScan.io

Findings:

- Hostname age: Over 13 years.
- Hostname scans: More than 10,000.
- No malicious verdicts reported.
- The specific URL had never been scanned before.

Explanation: The hostname has a long history and no malicious verdict was reported. However, this does not guarantee that the specific page is safe.

B. Cisco Talos Intelligence

Findings:

- Network owner: Meta Platforms Ireland Limited.
- Web reputation: Trusted.
- Category: Social Networking.
- Block-list status: Unavailable.

Explanation: Cisco Talos recognised the domain as Facebook and gave it a Trusted reputation. However, its block-list status could not be confirmed.

C. Pentest-Tools.com – Website Scanner (Light)

Findings:

- 43 tests performed.
- 0 critical, 0 high and 0 medium findings.
- 1 low-risk finding: robots.txt found.
- 2 informational findings: security.txt missing and server technology detected (HSTS, DigiCert and HTTP/3).

Explanation: The scan found no critical, high or medium issues. The robots.txt file provides instructions for web crawlers, while security.txt helps security researchers find vulnerability-reporting information. The scan was limited and did not perform deeper active vulnerability tests.

3. Suspicious URL Characteristics

The path "/account/login/verify" suggests an account verification process. Such paths can be imitated in phishing attacks to steal login details. However, this alone does not prove that the URL is malicious.

4. Conclusion

The investigation identified the URL as part of the genuine facebook.com domain. URLScan.io reported no malicious verdicts, Cisco Talos rated the domain Trusted, and Pentest-Tools reported no critical, high or medium findings in its light scan.

Based on the available results, the URL was not confirmed to be malicious. However, these findings do not guarantee that the specific page is safe.

5. Screenshot Evidence

I. URLScan.io – hostname and URL information.

ii. Cisco Talos – domain ownership and reputation.

iii. Pentest-Tools – scan summary and findings.

---
1. Cisco Talos
![Cisco Talos](../IMG-20261219-WA0013(1).jpg)

2. URLScan.io
![URLScan.io](../IMG-20261219-WA0014(2).jpg)

3. Pentest-Tools
![Pentest-Tools](../Screenshot_20261219-140636_1.png)



---------------------------

URL 3: https://www.irobot.com/

1. Introduction

The website was investigated using cybersecurity tools to examine its domain information, reputation and possible security weaknesses.

2. Tools Used and Findings

A. URLScan.io

Findings:

- Domain age: 11 years.
- Main IP address: 104.18.125.237.
- Network provider: Cloudflare Inc.
- URLScan verdict: No classification.
- Google Safe Browsing: No classification.
- 275 HTTP transactions.
- 39 IP addresses across 5 countries.
- 97% HTTPS traffic.

Explanation:

The website uses HTTPS for most of its traffic and communicates with several external servers. However, URLScan.io did not classify the website as safe or malicious.

B. Cisco Talos Intelligence

Findings:

- Web reputation: Favourable.
- Website category: Business and Industry.

Explanation:

Cisco Talos reported a favourable reputation for the website. This indicates that the website has a positive reputation according to Talos, but it does not guarantee that the website is completely secure.

C. Pentest-Tools.com – Website Scanner (Light)

Findings:

- 44 tests performed.
- 1 High-risk finding.
- 2 Medium-risk findings.
- 5 Low-risk findings.
- 3 Informational findings.

Important findings included:

- Lodash 4.17.21 (High): Two potential vulnerabilities reported. Scanner confidence was uncertain.
- jQuery UI 1.12.1 (Medium): Several potential vulnerabilities reported. Scanner confidence was uncertain.
- Missing HttpOnly flag (Medium): Some cookies were set without the HttpOnly protection.
- Other findings included missing Referrer-Policy, weaknesses in Content-Security-Policy directives and outdated Bootstrap 4.6.2 software.

Explanation:

The scan identified possible weaknesses in some website components and security settings. The Lodash and jQuery UI findings require manual verification because their confidence was marked uncertain. The missing HttpOnly flag was marked as a certain finding.

These results indicate areas that may require security improvements, but they do not prove that the website has been compromised.

3. Suspicious URL Characteristics

The investigation identified outdated software components and some weaknesses in the website's security settings. These may increase security risks if not properly addressed. However, the findings do not establish that the website is malicious.

4. Conclusion

URLScan.io reported no malicious classification for the website, while Cisco Talos gave it a favourable reputation. However, Pentest-Tools identified potential security weaknesses, including outdated software and cookie security issues.

Overall, the website was not confirmed to be malicious, but the identified weaknesses may require further investigation and improvement.

5. Screenshot Evidence

I. URLScan.io – Website scan results.
ii. Cisco Talos – Website reputation results.
iii. Pentest-Tools – Scan summary and vulnerability findings.

### 5. Screenshot Evidence

**1. URLScan.io – Website Scan Results**

![URLScan.io](../Screenshot_20261219-180149_1.png)

**2. Pentest-Tools – Website Scanner Results**

![Pentest-Tools](../Screenshot_20261219-182351_1.png)

**3. Cisco Talos – Website Reputation Results**

![Cisco Talos](../Screenshot_20261219-182946_1.png)

