# 🚨 Phishing Email Investigation Lab

This project demonstrates a structured SOC investigation of a phishing email.

## 🧠 Skills Demonstrated
- Phishing detection & analysis  
- IOC extraction  
- OSINT investigation (WHOIS, VirusTotal)  
- Threat correlation  
- Security-focused reasoning

## 📌 Scenario
An email claiming to be from Microsoft Security Team requested urgent account verification.

## 🔍 Key Findings
- Sender domain (`libreriacies.es`) is not related to Microsoft
- Domain belongs to a bookstore business (identity mismatch)
- URL was shortened using TinyURL (obfuscation)
- TinyURL link was terminated due to abuse
- VirusTotal flagged the link as malicious
- Email used urgency and social engineering tactics

## ⚠️ Verdict
This is a phishing email.

## 🛠 Tools Used
- Kali Linux
- WHOIS
- VirusTotal
- URL Unshortener

## 📊 Investigation Workflow

![IOC Workflow](diagrams/ioc_workflow.png)
