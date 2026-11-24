
# PMO Copilot — Solution Architecture

**Version:** 1.0  
**Architecture:** Prototype / Minimum Viable Product (MVP)

## 1. Architecture Overview

PMO Copilot uses a modular, multi-agent AI architecture combining Lovable, n8n and OpenAI.

The solution transforms uploaded project documents into structured project intelligence and executive-ready outputs through five specialised AI agents.

## 2. Logical Architecture Diagram

```mermaid
flowchart TD
    U["User / Project Manager"]
    UI["Lovable — PMO Copilot Website<br/>Upload documents • Run analysis • View results"]
    N8N["n8n — Workflow Orchestrator"]
    D["Document Text Extraction"]

    U --> UI
    UI -->|"Project documents and analysis request"| N8N
    N8N --> D

    subgraph AI["OpenAI-Powered AI Processing"]
        PI["1. Project Intelligence Agent<br/>Structured project profile (JSON)"]
        RA["2. Risk Analysis Agent<br/>Risk register and mitigations"]
        AR["3. Action Register Agent<br/>Actions, owners, dates and priorities"]
        PR["4. PMO Reporting Agent<br/>Executive status report"]
        SC["5. Stakeholder Communication Agent<br/>Stakeholder update draft"]

        PI --> RA
        PI --> PR
        RA --> PR
        AR --> PR
        PR --> SC
        AR --> SC
    end

    D --> PI
    D -->|"Meeting minutes / action-bearing text"| AR

    PI --> OUT["Collect Generated Outputs"]
    RA --> OUT
    AR --> OUT
    PR --> OUT
    SC --> OUT

    %%OUT -->|"Results for user review"| UI

OUT --> EPMO["Executive PMO Intelligence<br/>Consolidated project insights and outputs"]
EPMO -->|"Results for user review"| UI

    NOTE["Logical information flow based on the solution design.<br/>Exact n8n execution order and dependencies require workflow verification."]
    NOTE -.-> N8N
```

## 3. Technology Components

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | Lovable | User interface and document upload |
| Workflow orchestration | n8n | Coordinates processing and agent tasks |
| AI capability | OpenAI | Language understanding and content generation |
| Document processing | Text extraction | Makes uploaded document content available for analysis |

## 4. Specialised AI Agents

1. **Project Intelligence Agent** — Establishes the structured project context.
2. **Risk Analysis Agent** — Identifies potential project risks and mitigation suggestions.
3. **Action Register Agent** — Extracts actions and available ownership, date and priority information.
4. **PMO Reporting Agent** — Produces an executive-ready project status report.
5. **Stakeholder Communication Agent** — Drafts professional stakeholder communications.

The agent outputs are consolidated into **Executive PMO Intelligence** for review through the Lovable interface.

## 5. MVP Scope and Future Integrations

The current MVP is based on user-uploaded project documents.

Potential future enterprise integrations include:

- Microsoft Project
- Jira
- Microsoft Teams
- SharePoint
- SAP BusinessObjects
- Power BI

These are future integration possibilities and are not represented as implemented connections in the current MVP.

## 6. Architecture Notes

This diagram represents the logical solution design documented in the PMO Copilot Solution Design & Technical Reference Guide.

It illustrates the intended information handoffs between components. It does not claim to reproduce the exact n8n node configuration, execution sequence, API connections or parallel-processing behaviour.

The actual n8n workflow configuration remains the authority for those implementation details.
```

