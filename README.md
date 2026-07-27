# Agentic AI Security Risk Assessment

## Overview

This repository documents a sanitized security risk assessment of a locally hosted agentic AI environment built with Claude Code and Python to support sports-analytics operations.

The engagement applied an ISO 27001-aligned, risk-based assessment approach to evaluate the system's security posture, operational resilience, monitoring capabilities, and handling of locally processed data. The project also examined opportunities to reduce repetitive manual work without removing human oversight from higher-risk actions.

Source code, credentials, internal configurations, business data, and identifying information are intentionally excluded.

## Project Objectives

- Identify security and operational risks affecting the agentic AI environment.
- Develop practical threat-detection and monitoring methodologies.
- Validate controls supporting localized data handling and system oversight.
- Review human-approval points for sensitive or higher-impact actions.
- Improve the efficiency of web research, security-application monitoring, and daily brief creation.
- Document evidence in a format suitable for technical and governance stakeholders.

## Environment

The assessed environment included:

- A locally hosted orchestration environment using Claude Code and Python
- Multiple specialized AI agents coordinated through a central dashboard
- Automated and scheduled workflows for research, monitoring, and report creation
- System-health monitoring for processor load, memory, disk usage, temperature, and uptime
- Human approval and rejection controls for selected deployment or integration actions
- Project and task tracking for operational workflows

## Assessment Approach

The assessment followed a structured risk-management process:

1. Defined the system scope, assets, data flows, dependencies, and operational objectives.
2. Identified threat scenarios affecting confidentiality, integrity, availability, and accountability.
3. Evaluated risk based on potential business impact and the likelihood of exploitation or failure.
4. Reviewed existing preventive, detective, and corrective controls.
5. Validated selected controls using configuration review, system observation, and operational evidence.
6. Documented treatment priorities and monitoring recommendations.
7. Measured workflow improvements after automation and control refinement.

## Security and Control Areas Reviewed

| Area | Assessment focus |
|---|---|
| Access and execution control | Agent permissions, privileged actions, approval gates, and least-privilege boundaries |
| Localized data handling | Reduction of unnecessary external data transfer and protection of locally processed operational data |
| Secrets management | Handling of API keys, tokens, credentials, and configuration files |
| Logging and monitoring | Agent activity, system health, scheduled-job status, failures, and actionable alerts |
| Input and output integrity | Untrusted web content, prompt-injection exposure, data quality, and report validation |
| Change control | Review and approval of integrations, configuration changes, and deployment activity |
| Resilience and recovery | Backups, service restarts, resource constraints, failure handling, and operational recovery |
| Vulnerability management | Dependency review, patching, exposed services, and host-configuration risks |
| Human oversight | Approval requirements and escalation paths for higher-risk or irreversible actions |

## Threat-Detection Methodology

The threat-detection methodology emphasized observable indicators that could identify abnormal system or agent behavior, including:

- Unexpected increases in processor, memory, disk, or network utilization
- Missed scheduled jobs, heartbeat failures, or repeated task retries
- Unauthorized or unusual agent actions
- Changes to permissions, integrations, or system configuration
- Failed authentication attempts or abnormal access patterns
- Exposure or misuse of credentials and API tokens
- Suspicious instructions embedded in externally collected content
- Inconsistent, incomplete, or anomalous generated reports
- Failures in backup, recovery, or notification workflows

## Results

The combined automation and monitoring workflow reduced manual web research, security-application monitoring, and daily brief creation from approximately **8 hours to 2 hours per cycle**, representing a **75% efficiency improvement**.

Additional outcomes included:

- Improved visibility into agent status and system-resource consumption
- Centralized project, task, and operational monitoring
- Human approval controls for selected higher-risk actions
- More consistent production of recurring operational briefs
- Risk-based validation of security and resilience controls
- Reduced dependence on externally hosted processing for operational data

## Evidence

### Agent Operations Dashboard

The dashboard provides centralized visibility into configured agents, current activity, pending approvals, role assignments, and operational status.

![Agent operations dashboard](docs/images/mission-control-dashboard.png)

### System Monitoring

The system view tracks host health, including temperature, memory, disk utilization, processor load, uptime, and hardware details.

![System monitoring dashboard](docs/images/system-monitoring.png)

### Project Tracking

The project view provides progress, task completion, ownership, deadlines, and status information for active and completed workflows.

![Project tracking dashboard](docs/images/project-tracking.png)

## Confidentiality and Redaction

All screenshots have been sanitized to remove agent names, project names, business identifiers, and other information that could reveal internal operating details. The repository does not include production code, live credentials, proprietary prompts, customer information, wagering data, or internal system addresses.

## Limitations

This repository is a portfolio case study rather than a complete technical implementation or certification audit. The published material is intentionally limited to sanitized assessment methodology, high-level control areas, measurable outcomes, and redacted evidence.

## Skills Demonstrated

- ISO 27001-aligned risk assessment
- AI and agentic-system security
- Threat modeling and threat-detection design
- Security control validation
- Governance, risk, and compliance documentation
- Localized data-handling review
- Human-in-the-loop control design
- Security monitoring and operational resilience
- Python-enabled workflow automation
- Technical findings communication
