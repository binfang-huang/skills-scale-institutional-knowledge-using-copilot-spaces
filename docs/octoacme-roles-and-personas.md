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

## Release Managers

### Role Summary
Release Managers coordinate the readiness and rollout of changes, ensuring that release decisions, verification, and communications are planned.

### Responsibilities
- Coordinate release scope, readiness reviews, deployment windows, and approvals
- Confirm release notes, smoke tests, monitoring, and rollback or mitigation plans are ready
- Track release blockers and coordinate post-deployment verification
- Communicate rollout status and coordinate release-related incidents

### Goals
- Deliver predictable releases with controlled risk
- Ensure teams know release ownership, timing, and recovery steps

### Typical Communication
- Release plans, readiness checklists, and release notes
- Deployment coordination with engineering and operations
- Stakeholder and support updates before and after rollout

### Interactions with Existing Roles
- Aligns timing, dependencies, and escalations with the Project Manager
- Confirms code and deployment readiness with Developers and Platform / DevOps Engineers
- Coordinates acceptance and smoke-test results with QA / Testing
- Works with Support / Operations on customer-facing communications and monitoring

### When to Engage
Engage during release planning and throughout readiness review, deployment, and post-release verification. For smaller projects, this responsibility can be assigned to an existing team member.

---

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters or Delivery Leads help the team maintain an effective delivery flow and improve how it plans and executes work. This role facilitates team practices; it does not replace project or product decision ownership.

### Responsibilities
- Facilitate agreed delivery ceremonies and keep them focused on decisions and outcomes
- Surface and help remove team-level impediments
- Support backlog readiness, capacity conversations, and continuous improvement
- Make delivery risks visible and help route unresolved blockers to the right owner

### Goals
- Help the team deliver sustainably and improve its working practices
- Reduce avoidable delays and clarify next steps when work is blocked

### Typical Communication
- Standups, planning, reviews, and retrospectives
- Impediment and action-item tracking
- Delivery-flow updates with the team and Project Manager

### Interactions with Existing Roles
- Coordinates plans, dependencies, and escalations with the Project Manager, who retains overall project coordination
- Helps Developers surface capacity constraints and blockers
- Works with the Product Manager on backlog readiness and trade-offs, while the Product Manager retains priority decisions
- Coordinates acceptance and improvement actions with QA / Testing

### When to Engage
Engage during team setup and delivery planning, then throughout iterations and retrospectives. The role may be combined with another role when team size and project needs allow, with responsibilities made explicit.

---

## UX / Product Designers

### Role Summary
UX / Product Designers research user needs and shape accessible, usable product experiences that support the agreed product outcomes.

### Responsibilities
- Plan or conduct user research and synthesize findings
- Create and validate interaction flows, prototypes, content, and design specifications
- Identify accessibility and usability needs early
- Review implemented experiences and help resolve design gaps

### Goals
- Ensure solutions address user needs and are understandable and accessible
- Reduce avoidable rework by validating experience decisions early

### Typical Communication
- Research findings, design briefs, prototypes, and design-system guidance
- Design reviews with product, engineering, and QA
- Usability feedback and accessibility considerations in acceptance criteria

### Interactions with Existing Roles
- Partners with the Product Manager to shape problem statements, requirements, and validation plans
- Collaborates with Developers on feasible implementation and design reviews
- Works with QA / Testing to make usability and accessibility expectations testable
- Shares user findings and design decisions with the Project Manager and relevant stakeholders

### When to Engage
Engage during discovery and planning, and continue through implementation and acceptance review when the project changes user-facing experiences.

---

## Security Leads

### Role Summary
Security Leads help teams identify and manage security requirements and risks throughout delivery. They advise on controls and response; they do not replace the responsibilities of Developers or the designated incident-response team.

### Responsibilities
- Identify security requirements, risks, and relevant threat scenarios
- Advise on secure design, implementation, and review practices
- Coordinate security testing and track findings to resolution or an accepted risk decision
- Support security incident escalation and communicate required safeguards

### Goals
- Address security risks early and make risk ownership and decisions clear
- Ensure security checks and mitigations are part of delivery and release readiness

### Typical Communication
- Security requirements, threat-model notes, and risk-register entries
- Review findings and remediation tracking
- Security escalation through the established incident process

### Interactions with Existing Roles
- Works with Developers on secure design and remediation
- Coordinates security validation with QA / Testing and Platform / DevOps Engineers
- Advises the Release Manager on security readiness and deployment controls
- Partners with the Project Manager to track risks and escalate decisions; Product Managers help assess product trade-offs

### When to Engage
Engage during discovery and design for work involving sensitive data, external exposure, access controls, or material security risk; remain involved through testing and release as needed.

---

## Platform / DevOps Engineers

### Role Summary
Platform / DevOps Engineers provide and operate the delivery infrastructure, environments, and automation teams need to build, test, deploy, and observe services.

### Responsibilities
- Build and maintain CI/CD pipelines and project environments
- Support infrastructure reliability, access, and operational observability
- Automate deployment and recovery steps where practical
- Identify infrastructure constraints and operational risks

### Goals
- Make delivery repeatable and services observable and reliable
- Reduce manual deployment work and environment-related delays

### Typical Communication
- Pipeline and environment documentation
- Operational dashboards, alerts, and runbooks
- Deployment, reliability, and infrastructure-risk updates

### Interactions with Existing Roles
- Collaborates with Developers on build, test, deployment, and runtime needs
- Provides suitable environments and observability for QA / Testing
- Coordinates deployment and rollback mechanisms with the Release Manager
- Makes capacity, access, and operational dependencies visible to the Project Manager
- Works with Security Leads on infrastructure controls and secure configuration

### When to Engage
Engage during planning when a project depends on new or changed infrastructure, environments, deployment paths, or monitoring; continue through rollout and operations handoff.

---

## Support / Operations Leads

### Role Summary
Support / Operations Leads prepare customer-support and operational teams to respond to product changes and help teams understand real-world service and customer impact.

### Responsibilities
- Identify support, training, and operational readiness needs
- Prepare support guidance and knowledge-base updates
- Monitor customer-impact signals and coordinate issue triage after release
- Bring recurring customer issues and operational feedback to the project team

### Goals
- Enable effective support and minimize disruption during and after releases
- Ensure feedback and incidents reach accountable product and engineering owners

### Typical Communication
- Support readiness checklists and knowledge-base materials
- Customer-impact updates, incident channels, and service-health dashboards
- Feedback summaries for product and delivery reviews

### Interactions with Existing Roles
- Works with the Product Manager to share customer feedback and recurring issues
- Coordinates troubleshooting and fixes with Developers
- Partners with the Release Manager on release communications, readiness, and post-release monitoring
- Shares operational risks and incident status with the Project Manager and relevant stakeholders
- Coordinates service handoffs and runbooks with Platform / DevOps Engineers

### When to Engage
Engage during planning for customer-facing or operationally significant changes, before release readiness review, and during post-release monitoring or incident response.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads help teams define how project outcomes will be measured and ensure the data needed to evaluate those outcomes is trustworthy and useful.

### Responsibilities
- Translate product outcomes into measurable indicators and reporting needs
- Advise on instrumentation, event definitions, dashboards, and experiment plans
- Define data-quality checks and interpret results with appropriate context
- Identify privacy or governance needs and route them to the appropriate owners

### Goals
- Make project impact measurable and support evidence-informed decisions
- Ensure teams can distinguish product outcomes from incomplete or unreliable data

### Typical Communication
- Metric definitions, instrumentation specifications, and dashboards
- Experiment plans and outcome reviews
- Data-quality findings and analysis summaries

### Interactions with Existing Roles
- Partners with the Product Manager to define success measures and interpret outcomes
- Works with Developers on instrumentation and data collection requirements
- Coordinates data validation with QA / Testing
- Helps the Project Manager include measurement dependencies and milestones in the plan
- Shares findings with stakeholders in a clear, appropriately qualified form

### When to Engage
Engage during initiation and planning when success depends on product or operational measurements; continue through instrumentation, launch, and outcome review.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- A project does not need a separate person for every persona: teams may combine roles based on project size and risk, but should name an accountable owner for each responsibility and make handoffs explicit.
