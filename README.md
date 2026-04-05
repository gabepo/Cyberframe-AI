# Cyberframe
AI-powered cybersecurity incident simulator that generates attack scenarios and maps them to real frameworks (NIST, ISO/IEC, OWASP, CIS).

## Overview
Cyberframe is a Jupyter Notebook application built for MIST4600 (Computer Programming in Business) at the University of Georgia. You select a type of cyberattack, and the tool uses an API key from OpenRouter to generate a plain-language explanation and a fictional incident scenario, then analyzes which real-world cybersecurity frameworks apply and why.

<img width="1784" height="996" alt="image" src="https://github.com/user-attachments/assets/cc75bd57-0a19-41ce-ac64-a07a62559788" />

## Features
- Choose from 12 common cyberattack types (Phishing, Ransomware, SQL Injection, etc.)
- Generates a layman's terms explanation of the attack and a fictional incident scenario
- Maps the scenario to relevant entries across four major industry frameworks:
  - NIST CSF 2.0 and NIST RMF
  - ISO/IEC 27001:2022 and ISO/IEC 27002
  - CIS Controls v8
  - OWASP Top 10 (2021)
- Two-agent architecture: one agent generates the scenario, the other performs the framework analysis

## How It Works
The CyberAnalyzer class contains two methods that each make a separate call to the OpenRouter API:
1. `generate_scenario(attack_type)` — prompts the model to explain the attack type and generate a fictional incident
2. `analyze_frameworks(scenario)` — passes the scenario and a curated framework reference list to the model, which identifies which controls apply and explains why

## Attack Types
Phishing, Ransomware, Malware, SQL Injection, Cross-Site Scripting, Brute Force, Unauthorized Access, Unpatched Software, Data Exposure, Misconfiguration, Outdated Components, Insider Threat

## Setup
1. Clone the repo and open AI_Cybersecurity_Incident_Simulator.ipynb in Jupyter
2. Install the dependency:

   `pip install requests`

3. Add your OpenRouter API key:

   `API_KEY = "your-key-here"`

4. Run the notebook cell and follow the prompts

## Built With
- Python 3
- Jupyter Notebook
- OpenRouter API

## Notes
Framework reference data (CIS, ISO/IEC, NIST, OWASP entries) was summarized with the use of an LLM
