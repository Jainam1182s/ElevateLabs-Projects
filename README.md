# Elevate Labs - Cybersecurity Internship Projects

This repository contains two cybersecurity projects developed for the Elevate Labs internship program. These projects demonstrate practical skills in both offensive security (web application scanning) and defensive security (log analysis and intrusion detection).

---

## Projects Overview

### 1. [CyberScan Pro - Web Vulnerability Scanner](./vulnerability-scanner/)

A dynamic, Python-based tool designed to scan web applications for common security vulnerabilities. It features a professional web interface with real-time progress updates and uses Selenium to effectively scan modern, JavaScript-heavy websites.

* **Key Features:**
    * Detects common vulnerabilities like XSS (Cross-Site Scripting) and SQL Injection.
    * An advanced crawler handles dynamically loaded content to discover hidden forms.
    * An interactive web UI provides live scan status and animated feedback.
    * Saves all findings to a local SQLite database for persistence and review.


### 2. [Log File Analyzer for Intrusion Detection](./log-analyzer/)

A command-line tool that parses and analyzes server logs to identify suspicious activity and potential threats. It processes both Apache (web server) and SSH (authentication) logs to flag security events and generate a comprehensive report.

* **Key Features:**
    * Identifies potential SSH brute-force attacks by tracking repeated failed logins.
    * Detects web scanners and malicious bots by analyzing for multiple 404 errors.
    * Flags attempts to access sensitive files or directories (e.g., `.env`, `wp-admin`).
    * Generates a text-based summary report and a visual chart of the top attacking IP addresses.

---