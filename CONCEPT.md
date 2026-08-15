# Echo — concept

## What it is

A link you drop into a conversation you're already having. It opens a warm, bounded space
where a named person's agent collects what's needed — conversationally, not as a form. The
responder can answer, ask back, or hand it to their own agent. It knows when it's done, posts
a typed payload to a configurable endpoint, and every session teaches it what to ask, how to
ask it, and what to stop asking.

**Not** a form builder. **Not** a document uploader. **Not** a dashboard.

## The gap it fills

Email can't hold structure. Slack can't end — you invite someone across an org boundary,
permanently, for a bounded exchange. What's missing is a shared space **scoped to one
completion condition** that then dissolves.

The closest existing shape is Stripe Checkout: you're mid-flow in your own context, you hand
off to a hosted surface that does one bounded job with high trust, it ends, and it posts a
payload to your endpoint. Same handoff, for information instead of money.

## Interaction principle

> **The checklist is the surface. The thread is the ground.**

Guided by default — you're being walked through something. But the conversation is always
underneath, and ejecting into it ("can I ask Sarah about this?") is one tap, never a mode
switch. That ejection is the warmth. Without it this is a form with a progress bar.

## What the responder should feel

> **"We have an objective, and I have a partner. I'm not alone in the form."**

Three escape hatches, always available, never a mode switch:

1. **Talk it through** — I don't understand this field, let's discuss it
2. **Skip it** — I can't do this now; we'll come back, and the session survives
3. **Forward it** — I'm not the right person; here's a link for someone who is

"Eject" means #1 or #2. Neither abandons the session or drops you into a different surface.

## Sub-delegation — the link inside the link

The responder can forward **a subset** of the request to a third party. A champion who can't
produce the IdP metadata URL hands *that field only* to their platform engineer, who gets
their own scoped link. They see the one thing that's theirs, the context for why it's needed,
and none of the rest.

This matters more than it looks:

- **It propagates.** The product spreads through the org chart without a sales motion.
- **It's minimal by construction.** The engineer sees one field, not the whole intake — the
  privacy story tells itself.
- **It's where the agent ladder ends.** The engineer is exactly the person who *would* hand
  it to an agent with internal access. The chain is Sarah → champion → engineer → engineer's
  agent, and every hop is a link.
- **It's memory-rich.** Which fields get forwarded, and to what kind of person, is a strong
  signal — a field forwarded by four of five champions should probably be addressed to the
  engineer from the start.

## Presence model

- The requester is a **real, named human**, honestly absent. "Sarah set this up. She's not
  here right now — I'm her agent, I'll pull her in if we need her."
- The agent is **visibly subordinate**. It's hers. She overrides it.
- **Two addressees, two latencies.** Ask the agent: instant, bounded. Ask Sarah: slower,
  authoritative.
- **The agent never speaks as Sarah.** This is the line. Cross it and this becomes the
  disguised-assistant product we explicitly rejected.

## Scenario

A solutions engineer onboarding a new enterprise customer. Today that's a spreadsheet of
config chased across six email threads over six weeks. Some of it is secret. Half of it the
buyer's champion can't answer without asking their own infra team.

### Demo schema — six fields, deliberately mixed

| # | Field | Role in the demo |
|---|---|---|
| 1 | Billing contact | Trivial. Browser autofill. Proves we're not a chatbot for easy things. |
| 2 | Technical contact | Trivial. Same. |
| 3 | Data residency region | **Inference.** They don't know the term. Agent asks "where are most of your users?" — because that ladder worked before. |
| 4 | SSO / IdP metadata URL | **Agent handoff.** No champion knows this. "Let my assistant pull it" is obviously right, not a gimmick. |
| 5 | Webhook endpoint + signing secret | **Secure.** Literal credentials. Justifies the safe-space premise without a word of explanation. |
| 6 | Legacy account ID | **Pruning.** Seeded as never-once-answered. System proposes killing it. |

Field 4 is why this scenario works: the responder is an engineer, so bring-your-own-agent is
the natural act rather than a novelty.

## Demo arc

Order is **C → A → B**. C is the friendliest way in, A is what the audience remembers, B is
what satisfies the theme.

1. **(C) Compile from precedent.** Requester types *"like the Acme onboarding, but drop the
   legacy ID."* Agent returns the schema — plus scar tissue: *field 3 stalled on 3 of 5
   responders, want the easier ladder?*
2. **Responder opens the link.** Warm, no login to read: who's asking, why, what's needed,
   how long it takes, where this sits in the process.
3. **Field 3 stalls.** Agent doesn't rephrase and retry — it runs the inference ladder and
   derives the answer from two easier questions.
4. **(A) Field 4 → "I'm not the right person."** Champion forwards that one field to their
   platform engineer. Engineer opens a scoped link — one field, full context, nothing else.
5. **The engineer hands it to their agent.** Fills from internal context, marked as
   agent-drafted, engineer confirms. It lands back in the champion's session, live.
6. **Responder asks something back.** Agent answers what it can; escalates what it can't.
   Requester replies from the other tab — live, via change stream.
7. **Agent proposes done → human confirms → payload posts.** Show the JSON hitting the
   webhook.
8. **(B) Run it again.** Same field, and now it leads with the easier questions — and
   proposes addressing field 4 to the engineer from the start, because four of five champions
   forwarded it.

**Protect beats 4–5** — the delegation chain ending in an agent is the audience vote.
**Never cut beat 8** — it's the theme gate.

## Memory — four places retrieval changes a decision

| Collection | What it stores | What it changes |
|---|---|---|
| `requests` | A precedent: schema + how it went | **What gets asked** ("like Acme, minus the legacy ID") |
| `sessions` | One run: turns, stalls, escalations, resolution | The raw material everything else is derived from |
| `field_strategies` | Per field: phrasings + hit rate, inference ladders | **How it asks**, and the ladder it falls back to |
| `model_routes` | Task class → model → acceptance rate | **Which model writes the next turn** |

Plus the counterweight: precedent memory calcifies. The system must **prune, not just
accumulate** — a field never once answered gets proposed for removal. "Stop asking this,
nobody has ever known it" is more impressive than remembering.

## OpenRouter — four task classes

1. Compile schema from plain language
2. Elicit / rephrase warmly
3. Infer from partial answers
4. Responder-side assistant

Routing memory = which model's output got **accepted**, per class. Cheap and fast for
extraction, strong for inference. Fallback is the mechanism, not plumbing. Surface the choice
somewhere visible or the integration score goes unclaimed.

## Responder-agent ladder

Not building an agent. Making the ask machine-readable and letting them bring their own.

| Responder | Has | We do |
|---|---|---|
| Normal | Browser autofill | Semantic field tagging. Free. |
| Prosumer | Claude/ChatGPT in a tab | "Copy request as prompt" button |
| Advanced | Browser agent | Clean DOM semantics — that *is* the integration |
| Technical | Agent with internal access | Session URL returns its schema as JSON |

**Asymmetry:** the requester's agent knows *what's needed*; the responder's agent knows
*what's true*; the schema is where they meet.

**Provenance:** agent-drafted values arrive visually distinct and require one human confirm.
**Minimality is a privacy feature:** a narrow, machine-readable ask means their agent fetches
only what was asked.

For the build, the responder's agent is a second model call over a small seeded profile.
Behaves identically at demo scale; architecture is unchanged when a real one swaps in.

## Layout — decided

Adopt openshare's room composition, which is already the hybrid we converged on:

```
header
├── Rail  (left, fixed width)
│   ├── attention head — a count phrased as a state ("3 left to fill"), not a label
│   ├── open fields only
│   ├── receipt — completed items fold away into a collapsible summary
│   └── chat — lives inside the rail, always present
└── Stage (main column) — the current field, one at a time
```

Two changes from openshare:

1. **The Stage carries the question as a headline**, in plain language, in the agent's
   voice — "Where are most of your users?" not "Data residency region". This is where the
   inference beat becomes visible instead of being a backend trick.
2. **Rail rows carry live state vocabulary** — "out with Priya", "agent-drafted · needs you",
   "parked" — so delegation and realtime are legible without a board.

This resolves the focus-mode tension: the Stage *is* focus mode. Scope lives in the rail,
the conversation is always in reach, and the middle column stays uncluttered.

## Build path

openshare already implements most of the session mechanics, under different names:

| Echo needs | openshare has |
|---|---|
| Secure field | `field.sensitive` + lock affordance |
| Forward to Priya | `assignedTo` / `invitedAt` → "sent to Priya" |
| Agent-drafted, needs confirm | `status: awaiting_signoff` + sign-off flow |
| Skip / park | `status: blocked` + `blockedNote` |
| Realtime multiparty | `lib/events` SSE + `lib/presence` |
| Schema / precedent | `lib/template` |

**Port the presentation, write the backend fresh.** Bring over `Rail` / `Stage` /
`RoomChat` / `types` — the UI is the expensive part and it's already right. Do *not* port
`lib/store` (Upstash Redis): Atlas is required for eligibility, and the store has to be
memory-shaped anyway. OpenRouter goes in via the same `@ai-sdk/openai-compatible` provider
openshare already uses.

That leaves the remaining hours for the memory layer — which is the only genuinely new part,
and the part that gets scored.

## Scope

**Real:** responder session view (thread + checklist), requester compose (textarea → schema),
webhook delivery with visible payload, Atlas memory, realtime via change stream → SSE.

**Mocked:** the email/iMessage thread the link is dropped into. Static image.

**Skipped:** auth, presence avatars, typing indicators, cursor sync, conflict resolution,
multi-tenant anything.

Realtime = shared session doc + change stream + SSE + append-only thread. Two browser tabs
side by side *is* the multiparty demo. Nobody needs a green dot to understand what happened.

## Non-negotiables

- [ ] **Atlas cluster created through the Hackathon Sandbox link** — finalist eligibility gate
- [ ] Public repo
- [ ] Live deploy
- [ ] Submission draft with fields stubbed
- [ ] **Seed data in Atlas** — with zero history nothing demos. Prior sessions with stalls, a
      rejection, and one dead field. This is Slice 0, not polish.
- [ ] Video slot held in the schedule, not squeezed at the end

## Open

- **Name.** Repo is `echo` — which happens to fit (what comes back, and what's remembered).
  Five minutes, then never revisit.
