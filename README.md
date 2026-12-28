# Anton Bortnyk

**Physical security systems engineer · Infrastructure · AI automation**

I’ve worked in IT since 2001 and in physical security since 2011. I integrate video surveillance and access control systems with the networks, servers and storage they depend on.

A camera can be online and still leave a gap in the recording. A workflow can report success and still fail to deliver its output. I build small labs that show how to catch failures like these and what to test next.

The [n8n automation repository](https://github.com/wsrtoha/governed-ai-automation-platform-release) contains 24 sanitized workflows from the personal system I designed and operate. The demos run on mocked services and show how human approvals work and how the audit trail is verified.

The other 23 projects are offline labs with synthetic data. I set the direction and scope. AI assistants helped write the specifications, code and tests, and a second AI provider reviewed the work. Each repository states who did what.

## Six projects to start with

| Project | What the demo shows |
| --- | --- |
| [Edge video analytics](https://github.com/wsrtoha/edge-video-analytics-evaluation-lab) | Raising the score threshold from 50 to 70 removes the only false alarm in the four demo clips but misses one of the three events. |
| [Security system commissioning](https://github.com/wsrtoha/security-system-commissioning-toolkit) | A help point passes its retest, then fails two days later. The issue reopens. |
| [Video recording integrity](https://github.com/wsrtoha/video-recording-integrity-auditor) | One segment is missing and another is kept past its retention limit. The audit flags both. |
| [Access control formats](https://github.com/wsrtoha/access-control-format-validator) | Two invented formats use the same number of bits but put the field boundary in different places. |
| [AI tool security review](https://github.com/wsrtoha/ai-tool-security-evaluation-framework) | A help desk proposal stays on hold because no one has shown where its data goes or that a person controls release of the draft. |
| [Model Context Protocol (MCP) integration](https://github.com/wsrtoha/governed-mcp-integration-lab) | A local server checks each tool call against a fixed profile and logs both allowed and denied calls. |

## Physical security and infrastructure

- [Security system design](https://github.com/wsrtoha/physical-security-design-validator) checks whether a fictional design has enough storage, recorder capacity, power, backup runtime and licenses.
- [Security device health](https://github.com/wsrtoha/security-fleet-health-analytics) flags recording and clock issues and shows how much telemetry supports each score.
- [Windows Server provisioning](https://github.com/wsrtoha/enterprise-windows-server-provisioning) simulates a configuration change, restart and rollback in PowerShell.
- [Storage lifecycle planning](https://github.com/wsrtoha/enterprise-storage-lifecycle-auditor) estimates drive replacement costs and reports how much RAID redundancy remains.
- [Network fault isolation](https://github.com/wsrtoha/enterprise-network-fault-isolation-lab) separates likely DNS and MTU problems from downstream service failures.
- [Infrastructure observability](https://github.com/wsrtoha/infrastructure-observability-lab) distinguishes missing samples from idle time and flags CPU pressure and container throttling.

## AI systems and data handling

- [AI message bus](https://github.com/wsrtoha/cross-platform-ai-message-bus) simulates assistants exchanging requests and replies as JSON files and flags overdue messages.
- [Session recovery](https://github.com/wsrtoha/cross-platform-ai-continuity-protocol) models how a new AI session rebuilds decisions and open tasks from verified checkpoints.
- [Service recovery](https://github.com/wsrtoha/self-healing-ai-infrastructure) tests when automated recovery should proceed, when a dependency blocks it, or when it needs approval.
- [Local AI privacy](https://github.com/wsrtoha/privacy-first-local-ai-infrastructure) models a workflow that keeps raw text local and checks which result fields may leave.
- [Document verification](https://github.com/wsrtoha/evidence-grounded-document-pipeline) checks each factual sentence against a synthetic fact catalog before allowing export.
- [Message archive recovery](https://github.com/wsrtoha/ai-message-bus-archive-manager) verifies file hashes and restores completed conversations byte for byte.

## Integration, security and support

- [API reliability](https://github.com/wsrtoha/enterprise-api-integration-reliability-lab) tests how a client handles a lost reply after the server has already saved a change.
- [Workflow monitoring](https://github.com/wsrtoha/workflow-liveness-auditor) compares schedules, execution logs and delivery records to find missing results.
- [Agent credential exposure](https://github.com/wsrtoha/agent-credential-exposure-auditor) checks credential labels and active grants against a policy without reading secret values.
- [Vulnerability remediation](https://github.com/wsrtoha/vulnerability-remediation-pipeline) reopens a finding when a later check fails after an earlier check passed.
- [Support triage](https://github.com/wsrtoha/enterprise-technical-support-automation) ranks troubleshooting guides against a ticket timeline and lists the evidence still needed.
