# Phishing Analysis Tools — TryHackMe SOC Level 1

**Platform:** TryHackMe  
**Learning Path:** SOC Level 1  
**Room:** Phishing Analysis Tools  
**Category:** Blue Team | Email Security | Threat Analysis  
**Status:** Completed

## 1. Overview

As part of the TryHackMe SOC Level 1 learning path, I completed the Phishing Analysis Tools room, which focused on understanding how security analysts investigate suspicious emails and identify potential phishing threats.

The room provided practical exposure to email investigation techniques, URL and IP reputation analysis, threat intelligence platforms, and malware sandbox environments.

The primary objective was to understand how different security tools can be used together to investigate suspicious emails, extract relevant indicators, and determine whether an email or its associated artifacts pose a potential security threat.

## 2. Key Concepts Learned

### Email Analysis

Learned how to investigate suspicious emails by examining their components and identifying potentially malicious indicators.

Areas covered:
- Identifying important email artifacts.
- Examining sender information and email headers.
- Inspecting email body content.
- Identifying suspicious links and attachments.
- Recognising indicators of phishing and social engineering.

### Email Header Analysis

Learned the importance of email headers in understanding message origin and delivery information.

Key areas:
- Sender and recipient information.
- Originating IP addresses.
- Mail server information.
- Email authentication results.
- Identifying inconsistencies in sender information.

### URL and IP Analysis

Developed an understanding of how suspicious URLs, domains, and IP addresses can be investigated using reputation and threat intelligence services.

Learned to:
- Extract URLs and domains from email content.
- Examine suspicious links without directly visiting them.
- Investigate domain and IP reputation.
- Identify potentially malicious infrastructure.
- Collect and document Indicators of Compromise (IOCs).

## 3. Tools Explored

| Tool | Purpose |
|---|---|
| VirusTotal | Checking the reputation of URLs, domains, IP addresses and file hashes. |
| ANY.RUN | Observing suspicious file behaviour in an interactive malware sandbox. |
| PhishTool | Supporting phishing email investigation and analysis. |
| CyberChef | Extracting, transforming and analysing relevant data from email content. |
| Google Messageheader Analyzer | Examining email headers and understanding message delivery paths. |

## 4. Practical Skills Developed

During the hands-on exercises, I gained experience with:

1. Extracting useful artifacts from suspicious emails.
2. Investigating email headers to understand message origins.
3. Identifying suspicious URLs and domains.
4. Performing reputation checks using threat intelligence tools.
5. Understanding how malware sandbox environments help analysts investigate suspicious attachments.
6. Identifying and documenting potential Indicators of Compromise.
7. Correlating information from multiple analysis tools to support an investigation.

## 5. SOC Analyst Perspective

One important takeaway from this room was understanding that no single tool should be treated as the final authority when investigating a suspicious email.

For example, a URL receiving no detections on VirusTotal does not automatically make it safe. Similarly, a suspicious file should be investigated using multiple sources of evidence.

A structured investigation involves collecting artifacts, analysing their characteristics, checking available threat intelligence, examining suspicious behaviour, and documenting findings.

This approach helps SOC analysts make better-informed decisions during phishing investigations.

## 6. Key Takeaways

- Improved my understanding of phishing email investigations.
- Learned how email headers can provide valuable information about message origins.
- Gained exposure to URL, domain and IP reputation analysis.
- Explored threat intelligence and malware sandbox tools.
- Understood the importance of collecting and documenting IOCs.
- Developed a more structured approach to investigating suspicious emails.

## 7. Conclusion

Completing this room strengthened my foundational understanding of phishing analysis and introduced me to tools commonly associated with email threat investigations.

It also helped me understand how different analysis techniques work together in a SOC environment to support threat identification and investigation.

**Next Step:** Continue developing practical blue-team skills through additional SOC Level 1 rooms, threat intelligence exercises and security investigations.

---

**Learning Platform:** [TryHackMe](https://tryhackme.com/)  
**Learning Path:** SOC Level 1  
**Room:** [Phishing Analysis Tools](https://tryhackme.com/room/phishingemails3tryoe)
