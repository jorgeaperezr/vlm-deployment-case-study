# Forward Deployed Engineering Playbook

The checklist I use to take an AI system from first customer conversation
to trusted multi-site rollout. Written from production deployment experience;
generic enough to reuse anywhere agents meet operations.

## 1. Discovery (before writing code)

- [ ] Shadow the operators. Map the actual workflow, exceptions, and handoffs —
      not the org-chart version.
- [ ] Identify the decision the system will make or accelerate, and who owns
      the consequences when it is wrong.
- [ ] Inventory constraints early: connectivity, hardware, latency, data
      residency, safety/compliance review, union or works-council considerations.
- [ ] Agree the success metric with the customer in their units (person-hours,
      time-to-ack, queue minutes), not model units (accuracy alone).
- [ ] Find the champion and the skeptic. You need both: one to open doors,
      one to tell you why it will fail.

## 2. Pilot (one site, narrow scope)

- [ ] Pick the site with a cooperative team and representative messiness —
      not the flagship, not the hardest site.
- [ ] Ship the smallest end-to-end slice: real inputs, real routing, real
      humans receiving output. No demo-mode branches.
- [ ] Humans confirm or override every consequential action during the pilot.
- [ ] Instrument everything from day one: inputs, decisions, rationales,
      overrides, acknowledgement times.
- [ ] Daily feedback loop with operators; fix annoyances within 24 hours.
      Early responsiveness buys months of patience.

## 3. Evaluation gate (before any expansion)

- [ ] Build a golden set from pilot data and operator corrections, labeled
      with policy notes ("near-miss is always P1").
- [ ] Define asymmetric metrics: what is the dangerous error, and what is
      its budget? (Ours: zero dangerous undercalls.)
- [ ] Gate prompt/model/code changes in CI on the golden set.
- [ ] Slice metrics by site, shift, and category — averages hide the site
      where it does not work.
- [ ] Keep a rule-based guardrail layer for safety-critical paths; models
      propose, policy disposes.

## 4. Rollout (site by site)

- [ ] Commission on-site or with a named local owner: cameras/hardware,
      network, accounts, alert routing verified end-to-end with a test event.
- [ ] Train operators and supervisors separately; each group needs a
      different mental model of the system.
- [ ] Runbooks for the top failure modes: connectivity loss, camera offline,
      model service down, alert storm, wrong severity.
- [ ] Rollback plan per site that does not require the vendor (you) to be awake.
- [ ] Hypercare period with a named human on call for the deployment itself.

## 5. Adoption and trust

- [ ] Publish the metrics operators care about, per site, where they can see them.
- [ ] Make overriding easy and blameless; every override is labeled training data.
- [ ] Close the loop visibly: "you flagged this, the golden set now covers it,
      here is the fix." Nothing builds trust like a corrected mistake.
- [ ] Watch for workarounds — they are unfiled feature requests.

## 6. Operate and improve

- [ ] Drift monitoring: input distribution, confidence, override rate by site.
- [ ] Scheduled golden-set reviews; retire stale cases, add fresh failures.
- [ ] Quarterly value review with leadership in business units.
- [ ] Roadmap from the exception log, not from model-release announcements.

## Red flags that stop a rollout

- No named owner on the customer side.
- Success metric defined only as model accuracy.
- Safety-critical routing depends solely on model output.
- No way to replay why the system made a decision.
- Operators learn about the system from the alert it sends them.
