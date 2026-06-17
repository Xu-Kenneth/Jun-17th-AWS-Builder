# GenAI Agents on AWS — Builder Session (June 17, 2025)

> Implementing GenAI Agents powered by **AWS Marketplace** products and open-source solutions using **Strands Agents SDK** and **Amazon Bedrock AgentCore**.

---

## The Problem

Modern IT and cloud operations teams face compounding operational challenges:

| Challenge | Impact |
|---|---|
| Manual tasks consume administrator time | Slower response times, burnout, human error |
| Multiple monitoring tools burden IT Support | Fragmented visibility, alert fatigue |
| Security gaps create risk exposure | Unpatched vulnerabilities, compliance drift |
| Inefficient software procurement cycle | Delays in tooling, missed productivity gains |

---

## The Solution

This project demonstrates how to address those pain points by building **GenAI Agents** that automate operational workflows. The stack combines three key components:

| Component | Role |
|---|---|
| **AWS Marketplace** | Source for pre-built AI agent solutions and software |
| **Strands Agents SDK** | Open-source framework for building and orchestrating agents |
| **Amazon Bedrock AgentCore** | Managed runtime for deploying and scaling agents securely |

---

## Use Cases

- **Autonomously remediate AWS Infrastructure** — detect and fix misconfigurations, unhealthy resources, and drift without manual intervention
- **Enforce and optimize security posture** — continuously audit, alert, and remediate security gaps across cloud accounts
- **Leverage AWS Marketplace products** — integrate curated third-party AI tools and services directly into agent workflows

---

## Architecture

```
                        ┌──────────────────────────────────────────────────┐
                        │             Amazon Bedrock AgentCore              │
                        │                                                    │
 [Admin] ──────────────▶│   ┌─────────────────┐    ┌─────────────────────┐ │◀──────▶ AWS Marketplace
                        │   │  Strands Agents  │    │       Tools         │ │         (AI Agent Solutions)
                        │   └─────────────────┘    │  • Strands SDK      │ │
                        │                           │  • Custom MCP Srvrs │ │
                        └──────────────────────────────────────────────────┘
                                    │                          │
                    ┌───────────────┘                          └───────────────┐
                    ▼                                                          ▼
       ┌────────────────────────┐                         ┌────────────────────────────┐
       │   Production Workloads │                         │         Monitoring         │
       │                        │                         │                            │
       │  • Amazon EC2          │                         │  • Amazon OpenSearch       │
       │  • Amazon EBS          │                         │  • AWS CloudTrail          │
       │  • Amazon CloudWatch   │                         │  • Amazon S3 (CT assets)   │
       └────────────────────────┘                         └────────────────────────────┘
```

### Component Breakdown

#### Amazon Bedrock AgentCore
The managed control plane that hosts, runs, and secures agents at scale. Handles agent lifecycle, memory, and tool invocation.

#### Strands Agents
An open-source agent framework used to define agent behavior, tool bindings, and multi-step reasoning loops.

#### Tools Layer
- **Strands Agents SDK tooling** — built-in integrations for common AWS operations
- **Custom MCP Servers** — Model Context Protocol servers that expose domain-specific tools to agents

#### AWS Marketplace (AI Agent Solutions)
Agents can discover, subscribe to, and invoke solutions across five categories:

| Category | Examples |
|---|---|
| Pre-Built Agents | Anthropic, Automation Anywhere, Karini |
| Agent Tools | Brave, Confluent, Saviynt |
| Agent Dev Solutions | Accenture, Agentforce, Lyzr |
| Professional Services | Deloitte, Genpact, IBM |
| Software Solutions | NLX, ServiceNow, Snowflake |

#### Production Workloads
Resources the agents monitor and manage:
- **Amazon EC2** — compute instances targeted for auto-remediation
- **Amazon EBS** — block storage volumes monitored for anomalies
- **Amazon CloudWatch** — metrics and alarms feeding agent triggers

#### Monitoring Stack
- **Amazon OpenSearch Cluster** — log aggregation and search for agent audit trails
- **AWS CloudTrail** — API activity logging for security and compliance
- **Amazon S3** — durable storage for CloudTrail logs and agent assets

---

## Getting Started

### Prerequisites

- AWS account with permissions for Bedrock, EC2, CloudWatch, S3, OpenSearch, and CloudTrail
- Python 3.10+
- [Strands Agents SDK](https://github.com/strands-agents/sdk-python)

### Installation

```bash
git clone https://github.com/xu-kenneth/jun-17th-aws-builder.git
cd jun-17th-aws-builder
pip install -r requirements.txt
```

### Configuration

```bash
export AWS_REGION=us-east-1
export AWS_PROFILE=your-profile
```

---

## Resources

- [Strands Agents SDK Docs](https://strandsagents.com/docs)
- [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/)
- [AWS Marketplace — AI Agent Solutions](https://aws.amazon.com/marketplace/search/results?category=ai-agents)
- [AWS CloudTrail](https://aws.amazon.com/cloudtrail/)
- [Amazon OpenSearch Service](https://aws.amazon.com/opensearch-service/)

---

*Presented at the AWS Builder Session — June 17, 2025*
