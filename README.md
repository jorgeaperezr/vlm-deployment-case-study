# Deploying a VLM Agent into Real-World Gate Operations

A sanitized case study of shipping a production vision-language-model (VLM)
agent into physical terminal/gate operations — the forward-deployed
engineering problem in its purest form: messy real-world inputs, hardware
in the loop, operators who did not ask for AI, and a system that has to
earn trust at ~20 sites.

> **Sanitization note:** This document describes the system in generic
> architectural terms using only facts from my public resume. No employer or
> customer names, site details, proprietary code, prompts, or data are
> included. Companion repos — [ops-mcp-server](https://github.com/jorgeaperezr/ops-mcp-server)
> and [agent-eval-harness](https://github.com/jorgeaperezr/agent-eval-harness) —
> are clean-room portfolio reimplementations of the *patterns*, built Dec 2026.

## The problem

Gate operations run on exceptions: damaged container codes, misrouted
trucks, blocked lanes, safety near-misses, equipment failures. Each
exception historically meant a human watching camera feeds, making a
judgment call, and manually routing the issue to the right team. That
does not scale across sites, shifts, or camera counts — and the cost of a
missed safety event dwarfs the cost of a false alarm.

**Goal:** an agent that watches gate activity, classifies what is happening
and how severe it is, and routes each event to the right humans with enough
context to act — while keeping humans in control of anything consequential.

## What shipped

- **Edge perception:** RTSP camera streams processed through GStreamer
  pipelines; inference on NVIDIA Jetson edge devices at the site, so the
  system keeps working through WAN outages and does not stream raw video
  to the cloud.
- **VLM agent:** vision-language model reasoning over frames + operational
  context (gate, lane, queue state) to classify events and severity
  (P1 safety → P4 minor) with a written rationale per decision.
- **Tiered routing:** severity policy decides the channel — SMS + ticket +
  email for P1 with a 5-minute acknowledgement target, ticket-only for
  P3/P4 — mirroring the policy table in the companion MCP server repo.
- **Evaluation gate:** a golden set of labeled incidents; prompt/model
  changes must pass severity-accuracy and zero-dangerous-undercall gates
  before rollout (see the companion eval harness repo).
- **Rollout:** piloted at one site, hardened with operators, then rolled
  out across ~20 sites with runbooks, training, and adoption support.
- **Impact:** ~1,000 person-hours/year of manual monitoring and routing
  returned to operations teams, with faster, more consistent escalation.

## Architecture

```mermaid
flowchart TB
    subgraph Site["Each site (edge)"]
        Cams["IP cameras<br/>RTSP streams"]
        Gst["GStreamer pipelines<br/>decode · sample · crop"]
        Jetson["Jetson inference<br/>detection + frame selection"]
        Buffer["Store-and-forward buffer<br/>survives WAN outages"]
    end
    subgraph Cloud["Cloud"]
        Agent["VLM agent<br/>classify event + severity<br/>with rationale"]
        Policy["Severity routing policy<br/>P1 SMS+ticket · P3/P4 ticket"]
        Eval["Golden-set eval gate<br/>severity accuracy ·<br/>zero dangerous undercalls"]
        Data["PostgreSQL / AWS<br/>events · metrics · audit log"]
    end
    subgraph Humans["Humans in the loop"]
        OnCall["On-call lead (P1)"]
        Sup["Site supervisor (P2)"]
        Maint["Maintenance queue (P3/P4)"]
        Ops["Operators<br/>confirm / override / label"]
    end
    Cams --> Gst --> Jetson --> Buffer --> Agent
    Agent --> Policy
    Policy --> OnCall & Sup & Maint
    Agent --> Data
    Ops -->|"corrections become golden cases"| Eval
    Eval -->|"gate before rollout"| Agent
```

## Why it worked — the FDE lessons

1. **Start with the operator's workflow, not the model.** The first version
   that mattered was not the smartest; it was the one that put the right
   alert in front of the right person with a photo and a one-line summary.
2. **Severity is a policy decision, not a model output.** The model proposes;
   the routing table disposes. Safety events page a human in minutes no
   matter what the model thinks, and low-severity noise can never page anyone.
3. **Edge-first is a trust feature.** Sites lose connectivity. A system that
   goes blind during an outage gets unplugged; store-and-forward at the edge
   kept events flowing and made the cloud agent an enhancement, not a dependency.
4. **Evaluation is the rollout mechanism.** Every operator correction became
   a golden case. Prompt and model changes shipped only after passing the
   golden set with zero dangerous undercalls — that gate is what let us move
   fast at 20 sites without re-litigating trust at each one.
5. **Adoption is engineering work.** Runbooks, training, on-site commissioning,
   and a named human who answers when the agent is wrong mattered as much as
   model quality. I was the customer-facing lead across deployments from 2017
   onward; that relationship is why operators labeled data honestly instead
   of working around the system.
6. **Auditability beats accuracy theater.** Every decision carries its
   rationale and inputs. When the agent was wrong, we could replay why —
   which turned arguments about "the AI" into fixable cases in the golden set.

## What I would do next

- Expose site status, incidents, and escalation as **MCP tools** so operators
  and agents share one auditable interface (prototyped in the companion repo).
- **Model-backed classification behind rule guardrails**, with confidence-based
  human review queues instead of hard thresholds.
- Per-site **drift monitoring**: camera changes, lighting, and layout shifts
  degrade vision systems silently; eval slices per site catch it early.
- Close the loop on **acknowledgement analytics** — time-to-ack by severity
  and site is the metric that proves operational value to leadership.

## Companion repos

| Repo | What it demonstrates |
|---|---|
| [ops-mcp-server](https://github.com/jorgeaperezr/ops-mcp-server) | MCP tool design, severity routing policy, agent guardrails |
| [agent-eval-harness](https://github.com/jorgeaperezr/agent-eval-harness) | Golden sets, asymmetric severity scoring, LLM-as-judge, CI regression gates |
| [vlm-deployment-case-study](https://github.com/jorgeaperezr/vlm-deployment-case-study) | This case study + FDE deployment playbook |

## Documents

- [FDE deployment playbook](docs/fde-playbook.md) — the checklist used to take
  an AI system from discovery to multi-site rollout.

## License

MIT — see [LICENSE](LICENSE). Text and diagrams only; no proprietary material.
