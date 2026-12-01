# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Delivery Driver
- **Goal , what this user is ultimately trying to achieve:** Complete every stop as quickly as possible while capturing proof of delivery and keeping dispatch informed without adding administrative overhead.
- **Friction / moment of misery , the specific pain blocking their goal:** Standing at a customer's doorstep, often in poor weather and under time pressure, Diego must navigate three screens just to mark a stop delivered. The process is so cumbersome that he skips RouteLogic entirely and texts his dispatcher instead, creating an off-platform workflow and bypassing the system of record. This behavior is reinforced by related reliability issues including failed photo uploads, offline failures, and app crashes. The result is a loss of trust in RouteLogic as a tool for getting work done.
- **Current workaround , the external tool or manual process they rely on (M2):** Phone Camera; SMS/Text Messages; WhatsApp; Phone Calls; Screenshots; Paper Manifest
- **Problem Hook , your one-sentence framing of the business crisis (M1):** RouteLogic is losing the frontline: drivers and dispatchers can't reliably complete core tasks in the product, forcing them into shadow workflows that undermine data quality, reduce adoption, and create growing competitive and renewal risk.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For drivers and field supervisors, we will make RouteLogic the easiest and most dependable way to complete deliveries, communicate exceptions, and capture proof-of-delivery because every moment users need a workaround is a moment RouteLogic loses trust, adoption, and strategic relevance.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Drivers and coordinators are overwhelmingly concentrated on a small set of operational features, suggesting that most of the platform's feature surface is irrelevant to their daily jobs. The data supports the finding that frontline users are being exposed to complexity that does not help them complete their primary tasks. The evidence also aligns with the drivers moment of misery: critical actions are competing for attention with features users rarely use.

A 42% adoption rate means:

*A majority of coordinators are not using the scheduling module daily.
*Coordinators likely rely on alternative scheduling processes.
*The module may not align with how coordinators actually manage work.

However, there is no concrete evidence to claim that scheduling adoption directly causes the moment of misery: doorstep frustration.

The possible conclusion at the moment is that both the scheduling data and the driver research point to the same underlying issue: RouteLogic contains capabilities that are not integrated into users' primary workflows.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** Yes, very strongly. The workflow data validates the exact pattern behind the workaround documented in M2: when core operational tasks become too slow and burdensome, users abandon the workflow and complete the work outside the system.

Both personas demonstrate:

"Do the essential work, then leave the system."

Data Point	Why It Matters
69% of coordinators abandon after Route Assignment	Users stop using RouteLogic immediately after completing their primary operational task.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Persona: Driver
Feature Cluster: Scheduling
CSAT: 1.9 (Critical)

Why it matters: Lowest score in the entire frontline experience; indicates drivers perceive supporting workflows as difficult, irrelevant, or obstructive.

Why?

Marking a stop delivered and capturing proof-of-delivery are operational compliance activities.
Failed uploads, delivery confirmation, exception handling, and delivery documentation all sit closer to compliance workflows than scheduling workflows.
The workflow data showed compliance as the largest time sink and abandonment point.
Drivers rate Compliance at 1.9, which is firmly in the Critical zone.

Pivot check:
Drivers are actually satisfied with Core Dispatch (4.3).

Red cell to highlight different painpoints:
Driver Scheduling (1.9)

This is actually the lowest score for drivers.

A score this low suggests:

Scheduling is difficult to use.
Drivers do not see value in it.
The workflow is disconnected from how they actually work.
The feature may represent "legacy noise" that gets in the way of core execution.

This aligns surprisingly well with:

"Every update adds a button. Nothing gets removed."

and

"My frontline people use maybe 5% of it and can't find that 5%."

The problem may not simply be:

Core tasks are broken.

The broader problem may be:

The product has become cluttered with workflows that frontline users neither need nor value.

Coordinator Compliance (2.2)

For Coordinators, this is arguably the strongest pain signal in the entire dataset.

Why?

Compliance takes 14.6 minutes versus a 3-minute benchmark.
Workflow completion drops dramatically after route assignment.
NPS has collapsed from +18 to -12.
Manual workarounds have increased 3.4×.

This is where frustration, abandonment, and wasted time converge.

That means the original friction around delivery completion and dispatch communication is real, but it is probably not the largest source of dissatisfaction in the account-health data. The frontline likes the core dispatch capabilities. The biggest pain points are elsewhere.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Drivers rate Compliance at 1.9 / 5.0 (Critical), making it one of the lowest-rated feature clusters and indicating significant frustration with documenting and validating completed work inside RouteLogic
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** A frontline delivery driver responsible for completing deliveries efficiently while providing accurate proof-of-delivery and status updates to dispatch
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Remove administrative friction from frontline workflows and protect the few actions users actually depend on.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Drivers stop using photos, texts, screenshots, and paper manifests as primary workflows and complete delivery execution directly inside RouteLogic.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** % of deliveries where proof-of-delivery, delivery confirmation, and exception handling are completed inside RouteLogic without requiring external tools or later reconciliation.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Driver CSAT for Core Dispatch must not decline from its current 4.3 / 5.0.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** Decision Window: 8–12 weeks.

Scale: if delivery workflows captured entirely in RouteLogic increase by at least 20%, Driver Compliance CSAT rises from 1.9 to 3.0+, and manual workaround time drops below 20 minutes per day.

Pivot: if adoption improves but shadow workflows remain common.

Kill: if behavior does not materially change after one operating cycle, indicating RouteLogic is still not the fastest path to completing frontline work
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on the qualitative evidence that Delivery Drivers are bypassing RouteLogic because marking a delivery requires multiple steps ("I've started just texting my dispatcher instead") and the quantitative evidence showing Driver Compliance CSAT of 1.9/5.0 and 31 minutes of daily time lost to manual workarounds, I believe that simplifying delivery completion, proof-of-delivery capture, and exception handling into the fastest and most dependable workflow in RouteLogic for the Delivery Driver will increase frontline adoption and reduce workaround behavior, as measured by a 20% increase in the percentage of deliveries completed entirely within RouteLogic, while maintaining Driver Core Dispatch CSAT at or above 4.3/5.0, with a go/no-go decision after a 12-week pilot.
