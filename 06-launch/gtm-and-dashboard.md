# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | Driver Alert Notifications (Velocity Initiative) |
| Goal | Conversion |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Conversion, The research indicates that awareness is not the problem.

Drivers already know RouteLogic exists and use key operational features daily:

Live Dispatch Board: 88% adoption
Route Optimizer: 72% adoption

The issue is that when a route change occurs, users leave the system and complete the workflow elsewhere.
- **Target audience:** Delivery Drivers

## Launch Tier
- **M, Targeted**, Reach

The launch targets:

Primary: Delivery Drivers
Secondary: Fleet Dispatchers

This is not a company-wide capability used by managers, finance teams, or executives. It affects a focused operational audience and should be communicated directly to those users rather than broadly across the customer base.

Revenue Impact

Driver Alert Notifications is primarily a retention and adoption investment.

It supports:

Higher Integrated Workflow Adoption
Reduced reliance on WhatsApp, SMS, and calls
Increased trust in RouteLogic as the operational channel
Reduced risk of complexity-driven churn

The feature itself is unlikely to drive immediate upsell revenue, but it protects the business outcome behind the Velocity initiative, which aims to address the frontline adoption issues contributing to the NPS decline and increasing churn risk.

What Silence Would Risk

If no targeted communication is provided:

Drivers continue relying on text messages.
Dispatchers continue making phone calls.
Pilot users may never discover the intended workflow.
Adoption metrics become unreliable because users remain in established habits.
The team could incorrectly conclude the feature lacks value when the real issue is low awareness.

The biggest risk is not customer backlash.

The biggest risk is:

Failing to generate enough behavior change to validate the Velocity hypothesis.

## Channels
1. **Owned: In-App Driver Notification Center - Drive driver adoption at point of work**
2. **Owned: Customer Success-Led Pilot Enablement - Ensure behavior change across the 3 pilot accounts**
3. **Owned: Dispatcher Quick-Start Campaign - Reduce reliance on calls and texts and reinforce RouteLogic as the operational channel**

## Enablement & Assets
Customer Success
Assets Needed
Pilot Launch Deck
Problem statement
Why Velocity exists
Feature overview
Expected behavior change
Success metrics
Pilot Playbook
Account kickoff checklist
Weekly review template
Escalation process
Feedback collection framework
Driver FAQ
What happens when a route changes?
How are alerts delivered?
What if connectivity is lost?
Where do I view updates?
Support
Assets Needed
Troubleshooting Guide
Alert not received
Multiple updates received
Offline behavior
Route update visibility
Known Limitations Document
No route acknowledgement in Phase 1
No messaging functionality
Pilot-specific constraints
Sales
Assets Needed
One-Page Value Brief

Problem

Drivers rely on texts and calls.
Route changes create off-platform workflows.

Solution

Route updates delivered directly inside RouteLogic.

Value

Reduces operational friction.
Increases integrated workflow adoption.
Reinforces RouteLogic as the operational channel.
Product & Leadership
Assets Needed
Pilot KPI Dashboard

Track:

Integrated Workflow Adoption (+20pt target)
Route updates delivered
Route updates viewed
Route update comprehension rate
Driver Core Dispatch CSAT (≥4.3 guardrail)
Dispatcher call/text reduction
Weekly Pilot Review Template

Track:

Adoption
Risks
Escalations
Driver feedback
Go / Pivot / Kill recommendation

## Ownership, Budget & Timeline
- **Ownership & budget:** Persona / Stakeholder	Owner	Responsibility	Budget / Asset Gap
Delivery Driver	Designer	Design route alerts, route update view, and notification UX that reduces reliance on texts and calls	No additional budget; requires high-fidelity prototype and notification design assets
Delivery Driver	Engineer #1	Build notifications, direct route access, and offline handling	Existing engineering capacity (3 weeks build + 1 week stabilization)
Fleet Dispatcher	Engineer #2	Build route change visibility and update highlighting	Existing engineering capacity
Fleet Dispatcher	CS Lead	Create dispatcher enablement, quick-start guide, and pilot onboarding	No additional budget
Pilot Customers (3 accounts)	CS Lead	Run onboarding sessions, collect feedback, support rollout	Existing CS capacity
Leadership & Product	Daniel Stephen (PM)	Define success metrics, monitor adoption, run pilot reviews, make Go/Pivot/Kill decision	KPI dashboard and pilot repor

Incremental Budget Required: None

The pilot can be executed entirely within the existing team allocation:

2 Engineers → Delivery & reliability
1 Designer → Driver experience
1 CS Lead → Adoption & enablement
1 PM (Daniel Stephen) → Measurement & launch ownership

Biggest risk is not budget, but adoption. Success depends on convincing drivers and dispatchers to use RouteLogic for route changes instead of continuing with texts and phone calls.
- **Timeline:** Phase 1 · Beta Pilot (Weeks 1–4)
Launch Driver Alert Notifications to 3 pilot accounts and validate that route changes are consumed inside RouteLogic rather than through texts or phone calls.
Measure notification discovery, time-to-route (<10 seconds), and reduction in dispatcher workarounds.
Confirm no drop in Driver Core Dispatch CSAT (≥4.3).

Phase 2 · Launch / GA (Weeks 5–8)
Roll out to broader customer accounts based on pilot feedback.
Drive adoption through in-app announcements, dispatcher enablement, and CS-led onboarding.
Achieve +20 percentage point improvement in Integrated Workflow Adoption.

Phase 3 · Post-Launch Optimization (Weeks 9–12)
Introduce Phase 2 enhancements such as Driver Acknowledgement, reminder notifications, and alert prioritization.
Optimize based on route update engagement and driver feedback.
Make Scale / Pivot / Kill decision based on adoption, CSAT, and reduction in off-platform communication

## Success Metrics
- **Metrics:** We will consider Driver Alert Notifications successful if we achieve a +20 percentage point increase in Integrated Workflow Adoption, reduce route-change-related texts and phone calls by 25%, and maintain Driver Core Dispatch CSAT at or above 4.3/5.0.

1. Integrated Workflow Adoption (Primary Metric)

Target: +20 percentage points vs. pre-launch baseline

Definition: Percentage of eligible stops completed entirely within RouteLogic, including route updates, delivery confirmation, proof-of-delivery, and exception handling. This is the clearest indicator that drivers are choosing RouteLogic over texts, calls, screenshots, and paper-based workarounds.

2. Reduction in Route-Change Texts & Phone Calls

Target: 25% reduction during pilot

Definition: Number of dispatcher-initiated texts and calls related to route changes compared with the baseline period.

Why it matters: Driver Alert Notifications only succeeds if RouteLogic replaces the external communication channels currently acting as the operational system.


3. Driver Core Dispatch CSAT (Guardrail)

Target: Maintain ≥ 4.3 / 5.0

Definition: Satisfaction score for Core Dispatch workflows among drivers.

Why it matters: Velocity must simplify frontline work without damaging one of the few areas where drivers already report high satisfaction. If CSAT drops while adoption increases, we may be creating new friction elsewhere in the workflow.
- **Bad signal to watch for:** Notifications are viewed but dispatcher texts and calls do not decrease.
- **Likely post-launch decision:** Scale the feature while introducing Driver Acknowledgement and reminder capabilities to further reduce dependency on external communication channels and strengthen RouteLogic's role as the system of work.
