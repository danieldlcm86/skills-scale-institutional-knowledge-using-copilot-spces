# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A person may cover more than one role on a small team; the responsibilities and handoffs should still be explicitly assigned.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Business Analysts

### Role Summary
Business Analysts clarify business and stakeholder needs and translate them into actionable requirements, workflows, and acceptance criteria.

### Responsibilities
- Elicit and document stakeholder needs, assumptions, and constraints
- Break requirements into clear, testable outcomes and acceptance criteria
- Identify process impacts, gaps, and dependencies
- Maintain traceability between needs, backlog items, and validation

### Goals
- Ensure the team solves the intended problem
- Reduce ambiguity, rework, and requirement-related handoff gaps

### Typical Communication
- Requirements workshops and stakeholder interviews
- Backlog refinement with Product Managers and Developers
- Acceptance-criteria reviews with QA/Testing

### Interactions with Existing Roles
- Partners with Product Managers to connect requirements to product outcomes and priorities
- Works with Developers to assess feasibility, clarify edge cases, and refine implementation scope
- Collaborates with QA/Testing to make requirements verifiable and test coverage appropriate
- Aligns with Project Managers on scope, dependencies, decisions, and changes to plans

---

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters or Delivery Leads help the team maintain an effective delivery cadence, improve flow, and address impediments. They support the team’s process without replacing the Project Manager’s overall coordination responsibilities.

### Responsibilities
- Facilitate agreed delivery ceremonies and keep them focused
- Help identify and remove team-level blockers, escalating cross-team impediments when needed
- Encourage transparent work tracking and continuous improvement
- Monitor flow and capacity signals to help the team adapt its working practices

### Goals
- Improve collaboration and predictable, sustainable delivery
- Reduce avoidable delays and recurring process impediments

### Typical Communication
- Standups, iteration planning, reviews, and retrospectives
- Impediment follow-ups with team members and dependent teams
- Delivery-flow discussions with Project Managers

### Interactions with Existing Roles
- Coordinates with Project Managers on schedules, dependencies, risks, and status while keeping facilitation distinct from project accountability
- Works with Product Managers to ensure the team understands priorities and iteration goals
- Helps Developers and QA/Testing coordinate commitments, surface blockers, and improve team practices

---

## UX / Design Leads

### Role Summary
UX / Design Leads guide user research, interaction design, and usability so that solutions address customer needs and provide a coherent experience.

### Responsibilities
- Plan or synthesize user research and communicate relevant findings
- Create and maintain interaction designs, prototypes, and design guidance
- Validate proposed experiences with users or other appropriate feedback
- Identify usability and accessibility considerations early

### Goals
- Deliver useful, accessible, and consistent customer experiences
- Reduce usability risks and late design rework

### Typical Communication
- Research readouts and design reviews
- Prototypes and design specifications shared with Product Managers and Developers
- Usability acceptance discussions with QA/Testing

### Interactions with Existing Roles
- Partners with Product Managers to understand customer problems, test assumptions, and shape product outcomes
- Collaborates with Developers on feasibility, implementation trade-offs, and design-system use
- Works with QA/Testing to include usability and accessibility expectations in validation
- Keeps Project Managers informed about design dependencies and review timing that may affect milestones

---

## Security Leads

### Role Summary
Security Leads advise teams on security requirements, threat mitigation, and security readiness throughout delivery.

### Responsibilities
- Identify security risks and applicable security requirements early
- Advise on threat modeling, secure design, and remediation priorities
- Coordinate or review security testing and findings
- Support security incident readiness and route incidents through the established security runbook

### Goals
- Reduce security exposure and resolve significant findings before release
- Make security ownership and escalation paths clear

### Typical Communication
- Threat and risk reviews with Developers and Project Managers
- Security requirements and findings shared with QA/Testing
- Escalations to Security on-call according to the security incident process

### Interactions with Existing Roles
- Works with Developers to incorporate secure implementation practices and address findings
- Partners with QA/Testing on security test coverage and verification of remediations
- Coordinates with Product Managers on security-related product trade-offs and priorities
- Informs Project Managers of security risks, mitigation owners, and escalation needs; security incidents follow the designated security runbook

---

## Operations / Support Leads

### Role Summary
Operations / Support Leads represent production operations and customer support needs, helping ensure services are supportable and teams can respond effectively after release.

### Responsibilities
- Define operational readiness needs, support procedures, and monitoring expectations
- Prepare support teams with relevant release information and known issues
- Coordinate incident triage and communicate production feedback to delivery teams
- Identify recurring operational problems and propose improvements

### Goals
- Maintain reliable, supportable services
- Shorten time to detect, communicate, and resolve production issues

### Typical Communication
- Operational readiness and handoff reviews before release
- Incident updates with Project Managers and Developers
- Customer feedback and recurring issue summaries with Product Managers

### Interactions with Existing Roles
- Partners with Release Managers on deployment readiness, go-live coordination, and post-deployment checks
- Works with Developers to investigate incidents and prioritize fixes
- Collaborates with QA/Testing on production verification and recurring defect prevention
- Shares customer impact and operational signals with Product Managers and Project Managers for prioritization, risk tracking, and stakeholder updates

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and execution, ensuring that required approvals, testing, communications, and mitigation plans are in place.

### Responsibilities
- Maintain the release schedule and readiness checklist
- Confirm acceptance criteria, CI, security checks, release notes, smoke tests, and rollback or mitigation plans are accounted for
- Coordinate deployment communications and go/no-go inputs
- Track release outcomes and follow up on post-release actions

### Goals
- Make releases predictable, observable, and low risk
- Ensure accountable handoffs between delivery and operational teams

### Typical Communication
- Readiness reviews with Project Managers, Developers, QA/Testing, and Operations / Support
- Deployment updates and release announcements to stakeholders
- Post-release verification and follow-up summaries

### Interactions with Existing Roles
- Coordinates with Project Managers on milestones, dependencies, risks, and stakeholder communications
- Confirms merge and deployment readiness with Developers and release acceptance with QA/Testing
- Works with Operations / Support Leads on go-live readiness, monitoring, and incident handoffs
- Consults Security Leads when security findings or approvals affect release readiness

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads ensure that instrumentation and analysis can show whether delivered work achieves its intended outcomes.

### Responsibilities
- Define measurement plans and data-quality expectations with the team
- Advise on event instrumentation, dashboards, and analysis methods
- Validate that metrics are interpretable and appropriately scoped
- Report outcome signals and data limitations to decision-makers

### Goals
- Enable evidence-informed product and delivery decisions
- Make success measures observable and trustworthy

### Typical Communication
- Metric definition and instrumentation reviews with Product Managers and Developers
- Dashboard and data-quality reviews with project teams
- Outcome readouts at milestone or stakeholder reviews

### Interactions with Existing Roles
- Partners with Product Managers to translate success metrics into measurable indicators and interpret outcomes
- Works with Developers to plan and implement instrumentation and address telemetry gaps
- Coordinates with QA/Testing on data validation where measurement depends on application behavior
- Shares progress signals and caveats with Project Managers for reporting and milestone reviews

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Teams may combine roles where appropriate, but should explicitly assign the responsibilities and handoffs needed for their project.
