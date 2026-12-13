# Task 2 – Phishing Email Analysis

## Objective
The objective of this task is to analyse a suspicious email and identify common phishing indicators.

## Sample Email
An email impersonating the Microsoft Account Team with the subject "Unusual sign-in activity on your account" was selected for analysis.

## Tools Used
- **Notepad:** To inspect the original email source and headers.
- **Google Admin Toolbox – Messageheader:** To analyse email headers and authentication results.

## Analysis Performed
1. Sender and domain verification.
2. Email body and social engineering analysis.
3. Suspicious URL inspection.
4. SPF, DKIM and DMARC authentication checks.
5. Attachment inspection.
6. Grammar and spelling analysis.

## Key Findings
- Unofficial Microsoft-like sender domain.
- SPF, DKIM and DMARC authentication failures.
- Suspicious shortened URL.
- Urgency-based and fear-based messaging.
- Microsoft brand impersonation.

## Files Included
- `header_analyzer.png` – Screenshot of email header analysis.
- `Phishing_Email_Analysis.txt` – Complete investigation report.
- `microsoft_phishing_sample.eml` – Original email sample.

## Conclusion
The investigation identified multiple phishing indicators, suggesting that the email is a fraudulent attempt to manipulate recipients into clicking a suspicious link.

**Safety Note:** The suspicious URL was not opened during the investigation.
