# SOC Automation Lab

This repository documents the design, detection logic, automation workflows, and lessons learned from building an automated SOC demo using open-source tools.

The project focuses on **how alerts move from detection to investigation and notification**, and what breaks along the way.



---

## Architecture Overview

**Flow:**

1. MITRE Caldera simulates attacker activity
2. Wazuh detects the behavior on a Linux endpoint
3. N8N enriches alerts and automates notification and ticketing
4. Velociraptor validates the activity for forensic confidence

Detection → Enrichment → Notification → Validation

---

## Tools Used

- Wazuh (SIEM / detection)
- N8N (automation / SOAR-style workflows)
- MITRE Caldera (attack simulation)
- Velociraptor (forensic validation)

---

## What This Repository Contains

- Detection logic and thresholds
- Automation decision flow
- Attack simulation context
- Forensic validation queries
- Operational lessons and pitfalls
- False positives and noise considerations

---

## Medium Articles

This repository accompanies the following write-ups:

- [A Senior Challenged Me to Build an Automated SOC Demo. Here’s What I Built.](https://medium.com/system-weakness/a-senior-challenged-me-to-build-an-automated-soc-demo-heres-what-i-built-32c9995857e2)
- [*Wazuh + N8N Integration Almost Beat Me — But Giving Up Wasn’t an Option*](https://medium.com/system-weakness/wazuh-n8n-integration-almost-beat-me-but-giving-up-wasnt-an-option-1af20f4340a0)

---
## About the Author


Hi, I'm **Manish Rawat**, a Security Analyst passionate about Detection Engineering, Threat Intelligence, and Security Automation.

I enjoy building practical tools that help defenders automate repetitive workflows, improve detection coverage, and accelerate incident response.

**I'm currently open to opportunities** in Detection Engineering, Threat Intelligence, Security Operations (SOC), and Security Automation. If you'd like to collaborate or discuss potential roles, I'd be happy to connect.
 
## Repo contents

```
/architecture
/attack-simulation
/automation
/detections
/lessons-learned
/validation   
README.md
Demo.md
```


### Connect
- **LinkedIn:** [linkedin.com/in/manishrawat21](https://linkedin.com/in/manishrawat21)
- **GitHub:** [github.com/manishrawat21](https://github.com/manishrawat21)
- **Medium:** [medium.com/@manishrawat21](https://medium.com/@manishrawat21)
- **Email:** [rawatmanish21@outlook.com](mailto:rawatmanish21@outlook.com)


## Disclaimer

All configurations are simplified and sanitized.
No secrets, API keys, or production-ready files are included.
