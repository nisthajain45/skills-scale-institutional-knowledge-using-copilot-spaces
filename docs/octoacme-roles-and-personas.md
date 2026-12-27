# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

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

## Release Manager / Release Coordinator

### Role Summary
Release Managers plan and coordinate the deployment of software to production. They confirm release readiness, maintain release procedures, and coordinate go/no-go decisions and rollback actions.

### Responsibilities
- Plan release windows and coordinate release dependencies
- Maintain deployment and rollback runbooks
- Confirm that implementation, quality, security, and operational prerequisites are complete
- Coordinate releases across teams and communicate delivery status
- Lead release incident decisions and post-release follow-up

### Goals
- Deliver releases predictably with minimal customer impact
- Ensure rollback options and operational ownership are clear
- Maintain auditable readiness and release records

### Typical Communication
- Release planning and go/no-go meetings
- Release checklists, runbooks, and status updates
- Deployment announcements and rollback coordination

### Interactions with Existing Roles
- With **Project Managers**, aligns releases to schedules, dependencies, and stakeholder communications.
- With **Developers**, verifies that deployment artifacts, changes, and rollback steps are ready.
- With **Product Managers**, confirms the released scope, customer impact, and communication priorities.

---

## Quality Assurance Lead

### Role Summary
Quality Assurance Leads define the test strategy and quality gates for a project. They promote consistent quality practices while coordinating defect resolution and release confidence.

### Responsibilities
- Define test scope, methods, environments, and quality gates
- Coordinate functional, integration, regression, and non-functional testing
- Facilitate defect triage and track quality risks
- Define acceptance and release confidence criteria with stakeholders
- Improve test coverage and quality practices

### Goals
- Prevent defects from reaching customers
- Provide clear, repeatable evidence of release readiness
- Improve defect detection and cycle time

### Typical Communication
- Test planning and defect triage sessions
- Quality dashboards and risk reports
- Release readiness reviews

### Interactions with Existing Roles
- With **Developers**, collaborates on testability, test automation, reproduction steps, and defect resolution.
- With **Product Managers**, validates acceptance criteria and customer impact.
- With **Project Managers**, reports quality risks, dependencies, and schedule effects.

---

## UX / Design Lead

### Role Summary
UX / Design Leads translate customer and stakeholder needs into clear, usable, and consistent experiences. They own the design process and quality of the proposed interaction.

### Responsibilities
- Conduct or synthesize user research and usability validation
- Create workflows, prototypes, and interaction specifications
- Define accessibility and design quality criteria
- Facilitate design reviews and resolve design trade-offs
- Support implementation and validate the resulting experience

### Goals
- Improve usability, accessibility, and consistency
- Reduce uncertainty through evidence-based design decisions
- Create designs that are feasible and deliverable

### Typical Communication
- Discovery sessions and usability studies
- Design reviews and annotated prototypes
- Handoff documentation and implementation feedback

### Interactions with Existing Roles
- With **Product Managers**, clarifies the customer problem, priorities, and success measures.
- With **Developers**, reviews feasibility and provides design intent and implementation feedback.
- With **Project Managers**, identifies design milestones, reviews, dependencies, and potential schedule impacts.

---

## Security / Compliance Lead

### Role Summary
Security / Compliance Leads establish and assess the controls needed to protect users and meet applicable obligations. They advise teams on security, privacy, and compliance risks and evidence.

### Responsibilities
- Define security and compliance requirements and review criteria
- Identify threats, control gaps, and required remediation
- Coordinate audits, approvals, and evidence collection
- Advise on risk acceptance and mitigation plans
- Track unresolved obligations and escalate significant issues

### Goals
- Reduce security and compliance exposure
- Demonstrate consistent control effectiveness
- Resolve risks early without delaying delivery unnecessarily

### Typical Communication
- Security and privacy reviews
- Risk assessments and compliance evidence requests
- Threat, vulnerability, and remediation status updates

### Interactions with Existing Roles
- With **Developers**, provides requirements and guidance and tracks secure implementation and remediation.
- With **Product Managers**, explains risk trade-offs and the impact of customer or regulatory commitments.
- With **Project Managers**, incorporates approvals, evidence, and remediation work into plans and escalations.

---

## Data / Analytics Lead

### Role Summary
Data / Analytics Leads ensure that project outcomes are measurable and supported by reliable data. They define measurement plans, validate instrumentation, and translate evidence into recommendations.

### Responsibilities
- Define success metrics and measurement plans
- Specify and validate event tracking and reporting requirements
- Analyze experiments, adoption, and product outcomes
- Verify data quality and document analytical assumptions
- Share findings and recommended follow-up actions

### Goals
- Enable accurate, timely outcome measurement
- Improve the quality and consistency of product decisions
- Detect unexpected trends and risks early

### Typical Communication
- Metrics and instrumentation planning
- Experiment reviews and data quality reports
- Outcome dashboards and findings summaries

### Interactions with Existing Roles
- With **Product Managers**, defines success measures and experiment hypotheses and evaluates outcomes.
- With **Developers**, agrees on telemetry requirements and validates event and data implementation.
- With **Project Managers**, identifies measurement workstreams, reporting milestones, and schedule dependencies.

---

## Support / Customer Success Lead

### Role Summary
Support / Customer Success Leads represent operational readiness and customer experience. They communicate customer needs, prepare support teams, and surface recurring issues or adoption risks.

### Responsibilities
- Represent customer feedback and support trends in planning
- Prepare knowledge, escalation, and support processes for launches
- Coordinate issue reproduction and customer communications
- Identify adoption barriers and recurring problems
- Summarize customer outcomes for retrospectives

### Goals
- Improve customer readiness and issue resolution
- Reduce recurring support volume and escalation time
- Ensure operational needs inform product and delivery decisions

### Typical Communication
- Support readiness and launch reviews
- Customer feedback summaries and escalation updates
- Adoption reports and retrospective findings

### Interactions with Existing Roles
- With **Product Managers**, raises customer needs and helps prioritize follow-up work.
- With **Developers**, provides reproduction details and validates fixes and operational workarounds.
- With **Project Managers**, coordinates launch readiness, communications, and cross-team escalation.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

