# Artium PM Interview: Nurse Assignment Agent (Vela Health)

**Duration:** ~75 minutes
**Format:** Stakeholder roleplay + live design exercise
**Primary Interviewer:** [Artium PM Lead]
**Secondary Interviewer:** [Tech Lead / Engineer]

---

## Housekeeping (Internal)

- Give everyone on the line the chance to introduce themselves.
- Share a blank Miro board and explain that it is entirely up to the candidate how to use it. If they aren't familiar with Miro or simply prefer not to scribe, we can help.
- Make sure to record.

---

## Interview Agenda

| Time | Segment | Roles |
| --- | --- | --- |
| 0:00 – 0:05 | Welcome & Framing | PM leads |
| 0:05 – 0:25 | Discovery | Candidate leads; PM and Tech Lead act as stakeholders |
| 0:25 – 0:45 | Product Mapping | Candidate leads; Tech Lead will likely be more active here |
| 0:45 – 1:05 | Experiment Writing | Both |
| 1:05 – 1:20 | Q&A | Both |

---

## Intro: Welcome & Framing (5 min)

**Interviewer script:**

> "Thanks for being here. Before we get into the scenario, I want to set some context for how we're framing this interview. At Artium, we work on agentic engagements — meaning we're not building traditional software features, we're designing AI systems that can reason, retrieve information, take actions, and collaborate with humans to move the needle on real business outcomes. That's the lens we want you to use today. We'll give you a scenario and ask you to think through it live. We're not looking for clinical expertise — we're looking at how you think through a complex agentic product problem. Ask clarifying questions whenever you want. Ready?"

**Why this framing matters:**
Setting the "agentic engagement" context upfront primes the candidate to think in terms of AI capabilities and business outcomes rather than feature lists. It also signals what Artium values — and gives you signal early if the candidate shifts naturally into that mode or stays in traditional PM thinking.

---

## Section 1: Discovery (20 min)

**Purpose (as communicated to candidate):** Interact with a stakeholder to gather requirements for a product initiative. Explore business context, user needs, desired outcomes, constraints, success criteria, and where AI fits.

**Interviewer plays the stakeholder role.** Begin by reading the scenario aloud as the stakeholder, then let the candidate lead discovery through questions.

**Interviewer reads aloud as stakeholder:**

> **Company Context:**
> Vela Health is a B2B SaaS platform serving 120 hospital systems across the US. Our core product manages nurse scheduling and workforce operations for over 80,000 nurses. Hospitals pay us to solve one of their most operationally painful problems: staffing.
>
> **The Problem:**
> At the start of every shift — three times a day, every day — a charge nurse must manually assign each nurse on duty to specific patients. This takes 30 to 45 minutes and happens under intense time pressure. The charge nurse is cross-referencing: nurse certifications and competencies, patient acuity scores, unit census, state-mandated staffing ratios, hospital policies, and their own memory of who worked with which patient yesterday. Most of this information lives in different systems — EHR, HR, scheduling software, a policy binder on a shelf.
>
> Assignment errors contribute to patient safety events. Nurses assigned to patients outside their competency experience higher stress and burnout. And because charge nurses do this from memory and intuition, the process is inconsistent across shifts and units.
>
> **The Opportunity:**
> Vela Health wants to build an AI agent — working name: **Vela Assign** — that recommends nurse-to-patient assignments at every shift change. The agent would retrieve and reason over nurse certification records, hospital policies, state regulatory requirements, and clinical guidelines to generate a proposed assignment board. The charge nurse reviews, adjusts if needed, and approves. The agent never finalizes an assignment on its own.
>
> **Your Role:**
> You are the PM hired to lead Vela Assign. You've finished your company onboarding. Where do you start?

---

**Give the candidate 2–3 minutes to ask clarifying questions before deeper discovery begins.**

**Anticipated clarifying questions and suggested answers:**

| Question | Answer |
| --- | --- |
| What systems does Vela integrate with? | EHR (Epic, Cerner), HRIS (Workday), existing Vela scheduling module, credentialing system (CredentialStream) |
| What is patient acuity? | A score (1–4) assigned by nurses that reflects how much care intensity a patient requires |
| What are the state staffing ratios? | California mandates 1:2 ICU, 1:4 med-surg by law. Other states have guidelines. Non-compliance is a regulatory violation. |
| Does the charge nurse use our product today? | Yes — they use Vela for scheduling. Vela Assign would be a new module inside the existing app. |
| What's the shift change window? | 15–20 minutes. The charge nurse doesn't have time to review a complicated interface. |
| Are nurses unionized? | In many of our hospital customers, yes. Union contracts may restrict certain types of automated decision-making about assignments. |
| What does RAG mean in this context? | Tell the candidate: "The system retrieves relevant documents — policies, regulations, certification records — to ground its recommendations. Rather than hallucinating what a policy says, it cites the actual document it retrieved." (Retrieval Augmented Generation) |

**Probing follow-ups:**

- Who are the users in this system? What are their distinct goals and jobs to be done?
- What does the charge nurse actually need from this tool in a 15-minute window? What does "helpful" look like?
- What happens today when a charge nurse gets an assignment wrong? Walk me through the downstream effects.
- How do you think about the patient as a stakeholder — they're not a user of the product, but they're the one most affected?
- What would make a nurse distrust this system? What would make them override every recommendation?
- Once you've done discovery — what agent capabilities would actually move the needle on the business outcomes here?

**Strong candidate signals:**

- Identifies at least three user segments: charge nurse (primary), bedside nurses (affected), nurse manager / administrator (oversight), patient (downstream)
- Asks about the shift change workflow in detail before designing anything
- Connects discovery findings to specific agent capabilities — not just "we need AI" but "we need an agent that can match nurse credentials to patient conditions because that's where errors happen"
- Raises trust and adoption as the central product risk — a system charge nurses don't use is worthless
- Distinguishes between "fast and good enough" (charge nurse at 5am) vs. "comprehensive and auditable" (nurse manager reviewing incidents)
- Asks about where AI should fit, what the agent's role is, and what human-in-the-loop moments are required

**Weak candidate signals:**

- Jumps to algorithm design or data model before understanding the workflow
- Doesn't ask about time pressure or the 15-minute window constraint
- Treats the charge nurse as a passive recipient of recommendations rather than an expert collaborator
- Discovery outputs are feature ideas rather than agent capabilities tied to outcomes

---

## Section 2: Product Mapping (20 min)

**Purpose (as communicated to candidate):** Visualize the product from the user's perspective — user journey, key workflows, major product touchpoints — including how the agentic experience fits within that journey.

### Part A: Architecture & Walking Skeleton (~10 min)

**Prompt to candidate:**

> "Let's map the architecture. Think about the smallest version of the full path that actually works end to end — even if the agent isn't very good yet. You can improve quality as you go. Walk me through the major components, how they connect, and what data flow looks like from shift start to assignment board."

**What you're looking for:**
A candidate who can draw the system at a level above implementation. They don't need to name every component correctly — they need to show they understand the system as a connected whole, not a bag of features.

**Architecture concepts to listen for:**

| Component | What good looks like |
| --- | --- |
| Data ingestion | Separates real-time inputs (census, acuity, schedule) from the retrieval layer (policies, credentials) |
| Retrieval (RAG) | Identifies a knowledge base that grounds recommendations in actual documents |
| Matching / constraint enforcement | A reasoning step that applies hard constraints first, then soft preferences |
| Explanation | The agent surfaces its reasoning and cites sources — not just an output, but a rationale |
| Human in the loop | The charge nurse is the final decision node — no path to autonomous assignment |

**Probing follow-ups:**

- Where does the system start and end? What triggers it, and what does "done" look like?
- Which component carries the most risk if it fails?
- What's the minimum viable version of this skeleton — the fewest components you'd need to prove the concept works?
- If you had to cut one component for the first iteration, which would it be and why?

**Strong candidate signals:**

- Draws the system sequentially: ingest → retrieve → match → explain → human approves
- Identifies the RAG layer as load-bearing — without it, the system can't be trusted or audited
- Frames the first version as end-to-end but low-quality on purpose — pipeline first, agent quality improves iteratively
- Spots integration complexity (EHR, credentialing system, scheduling) as a technical risk that needs to be surfaced early

**Weak candidate signals:**

- Describes features instead of components ("it would have a dashboard, a notification system, a reporting page")
- Treats the system as a single AI model rather than an orchestrated set of agents
- Can't identify which component is highest risk

### Part B: Agentic Flow Deep Dive (~10 min)

**Prompt to candidate:**

> "Let's go component by component. Walk me through each stage of the agentic flow in detail — what it does, what it needs to work, and what breaks it. Also describe how the agentic experience works within the user journey — how the agent receives context, reasons through tasks, interacts with the charge nurse, escalates when needed, and delivers value."

#### Data Ingestion

- What data does this stage pull, and from where?
- What happens if a data source is unavailable at shift change?
- How do you handle data quality problems — stale acuity scores, nurses who swapped shifts last minute?

#### Retrieval (RAG)

**Prompt:**

> "Let's go deeper on the retrieval layer. The agent's recommendations need to be grounded in real documents — hospital policies, state regulations, clinical guidelines, certification records. Walk me through how you'd design that."

- What documents go into the knowledge base? Give me a taxonomy.
- How does the agent know which documents to retrieve for a given patient assignment?
- What happens when two retrieved documents conflict — hospital policy says one thing, state law says another?
- Certifications expire. How does the agent know a nurse's LVAD cert is still valid?
- Who owns keeping the knowledge base current? Is that a product problem or an ops problem?
- If the charge nurse challenges a recommendation, can the agent show which specific documents it retrieved?

**RAG knowledge taxonomy:**

| Knowledge Type | Examples | Update Frequency | Owner |
| --- | --- | --- | --- |
| Regulatory documents | State staffing ratio laws, CMS Conditions of Participation | Annual or ad hoc | Vela Health (centrally maintained) |
| Hospital policies | Assignment policies, float pool rules, escalation protocols | Quarterly | Hospital admin |
| Clinical guidelines | Competency requirements by condition (LVAD, vent, chemo) | Periodic | Clinical informatics |
| Nurse credentials | Certifications, competencies, license status | Per event | HR / credentialing system |
| Collective bargaining agreements | Seniority rules, float restrictions | Per contract cycle | Hospital HR |

#### Matching / Constraint Enforcement

- How does the agent prioritize hard constraints vs. soft preferences?
- What does the agent do when no valid assignment exists — e.g., no certified nurse for a patient type?
- How does it handle continuity of care — same nurse, same patient across shifts?

#### Explanation

- What does the charge nurse actually see? Walk me through the UI.
- How does the agent communicate uncertainty vs. confidence?
- What does a citation look like in practice?

#### Human in the Loop

- Where exactly does the human enter the flow? What do they see, and what can they do?
- How do you make override fast, easy, and non-punitive?
- What does the system log when the charge nurse changes a recommendation?

**Autonomy spectrum — reference for probing:**

| Action | Autonomy Level | Rationale |
| --- | --- | --- |
| Retrieve nurse certification status | Autonomous | Read-only data lookup |
| Pull patient acuity scores | Autonomous | Read-only data lookup |
| Generate a draft assignment board | Autonomous | Recommendation only — no action taken |
| Flag a ratio violation | Autonomous | Hard constraint enforcement |
| Suggest a float nurse from another unit | Surfaces for human review | Cross-unit decisions have staffing and labor implications |
| Notify a nurse of their assignment | Requires charge nurse approval | Charge nurse must confirm the board first |
| Reassign a nurse mid-shift | Requires charge nurse approval | Real-time clinical judgment required |
| Flag a nurse as not competent for an assignment | Requires charge nurse approval | HR and credentialing implications |

**Why the RAG layer is structurally necessary — interviewer context:**

In most agentic systems, retrieval is optional — a nice-to-have for grounding. In Vela Assign, it's load-bearing for three reasons:

- **Correctness.** Regulatory and policy requirements are too specific and too consequential to trust to model training data. State staffing ratios change. Hospital policies get updated. A model trained 6 months ago doesn't know your hospital's new float pool rules. The agent must retrieve the current document, not recall a cached version.
- **Explainability.** Charge nurses are clinical experts. They won't accept "the AI said so." They need to see which policy was applied and why a nurse was or wasn't matched. Citation UI — showing the retrieved source alongside the recommendation — is what converts a skeptic into a user.
- **Auditability.** If a patient safety event occurs and Vela Assign was used at shift change, someone will ask: what did the system recommend, and what was it based on? Every retrieved document and every matching decision must be logged. RAG makes that audit trail possible because the reasoning is document-grounded, not opaque.

**RAG-specific strong signals:**

- Distinguishes document retrieval (policies, guidelines) from structured data lookup (certifications, ratios) — doesn't conflate them
- Raises the freshness problem unprompted — stale knowledge base is a patient safety risk
- Proposes citation UI: every recommendation shows which policy or credential was retrieved and why
- Identifies that conflicting documents need a hierarchy: law > accreditation standard > hospital policy > preference

**RAG-specific weak signals:**

- Treats RAG as "it looks stuff up" without reasoning about retrieval failure, conflict, or staleness
- Assumes the agent can infer regulatory requirements from training data
- Doesn't address what happens when a new hospital customer hasn't uploaded their policies yet

---

## Section 3: Experiment Writing (20 min)

**Purpose (as communicated to candidate):** Define clear and actionable experiments — not traditional user stories — that engineering and AI teams could use to validate product direction. Frame experiments that test assumptions, reduce risk, and move toward desired outcomes.

### Part A: Experiments & Evals (~10 min)

**Prompt to candidate:**

> "Let's say you've got the walking skeleton running in a staging environment. Instead of writing user stories, frame this as experiment design. How do you build confidence before putting this in front of a charge nurse at 5am — and what does an experiment look like here, as opposed to shipping a feature?"

**Probing follow-ups:**

- What's the first thing you'd want to evaluate — before any human ever sees a recommendation?
- How would you set up an eval for the RAG layer specifically? What does a good retrieval result look like vs. a bad one?
- What guardrails would you put on the system before go-live — things it should never do under any circumstances?
- If you were writing a story for the matching agent, how would you frame acceptance criteria? Would you use deterministic Gherkin, or something else?
- Walk me through one specific experiment — hypothesis, what you'd build or test, how you'd measure success.

**Key concepts to listen for:**

| Concept | What good looks like |
| --- | --- |
| Evals | Candidate proposes offline evaluation against known-good assignment data before any live exposure |
| RAG evals | Proposes evaluating retrieval quality separately from recommendation quality — precision, recall, citation accuracy |
| Experiments | Frames rollout as a hypothesis test: "We believe showing citations increases charge nurse acceptance rate — here's how we'd measure it" |
| Guardrails | Names specific hard stops: agent cannot recommend a nurse without verifying certification; agent cannot finalize without human approval; agent cannot access data outside current shift context |
| Non-deterministic AC | Understands that "Given X, the agent recommends Y" is not the right frame — proposes behavioral or outcome-based criteria instead |

**Strong candidate signals:**

- Proposes golden dataset evaluation: a set of past shift assignments with known outcomes, used to benchmark recommendation quality offline
- Separates RAG eval (did the right documents get retrieved?) from end-to-end eval (did the recommendation make sense given what was retrieved?)
- Frames story writing as experiment design: what are we testing, what's the hypothesis, how do we know it worked?
- Names guardrails unprompted — especially around certification verification and human approval as non-negotiables

**Weak candidate signals:**

- Writes traditional Gherkin AC without acknowledging that AI outputs aren't deterministic
- Conflates "the feature shipped" with "the experiment succeeded"
- No mention of offline evals before live exposure
- Guardrails are vague ("it should be safe") rather than specific system constraints

### Part B: Risk, Safety & Metrics (~10 min)

**Prompt to candidate:**

> "Healthcare is unforgiving. What risks keep you up at night with a product like this — and how would you design experiments to surface and reduce those risks before they become real? How would you measure whether Vela Assign is working?"

**Probing follow-ups — risk:**

- What's the worst thing Vela Assign could do? How do you prevent it?
- What happens if the knowledge base contains an outdated policy and the agent recommends based on it?
- How do you handle a situation where the agent's recommendation is technically compliant but clinically wrong — the charge nurse knows this patient needs a specific nurse the algorithm didn't pick?
- What are your HIPAA obligations? What data can the agent access and log?
- If a patient is harmed and the care team was using Vela Assign at the time, what happens? Who is liable?

**Risk dimensions to evaluate:**

| Dimension | What to listen for |
| --- | --- |
| Patient safety | Assignment errors that put patients at risk from under-qualified nurses |
| Knowledge staleness | Outdated policies or expired certifications leading to bad recommendations |
| Charge nurse override | System must make overrides easy, fast, and non-punitive |
| HIPAA / data privacy | Patient acuity and condition data used for matching; logging and retention rules |
| Liability | Who is responsible when the AI recommends and a human approves a harmful assignment |
| Adoption failure | If charge nurses don't trust it, they'll work around it — creating two parallel processes |
| Union / labor compliance | Assignment systems may be subject to collective bargaining; involving union reps early is a product decision |

**Probing follow-ups — metrics:**

- What's your north star metric?
- How do you measure recommendation quality when you can't always know if an assignment was "right"?
- What does a healthy override rate look like? What would worry you?
- How do you separate system performance from charge nurse behavior?
- What's the first metric you'd look at on Day 1 of a pilot?

**Metrics framework to listen for:**

| Layer | Example Metrics |
| --- | --- |
| Adoption | % of shifts where Vela Assign was used; % of recommendation board accepted without modification |
| Speed | Time from shift start to assignment board finalization (target: under 10 min) |
| Quality | Override rate by unit type; % of recommendations flagged as non-compliant post hoc |
| Safety | Assignment error rate (nurse-patient mismatch on required certification); ratio violations detected |
| Knowledge health | % of nurses with current credentials loaded; policy document freshness score |
| Outcomes (long-term) | Nurse burnout/retention on units using Vela Assign vs. control; patient safety events on assigned units |

---

## Section 4: Q&A (15 min)

**Purpose (as communicated to candidate):** Candidate asks clarifying questions and reflects on the interview. Open-ended discussion around product thinking, approach to AI-enabled products, and collaboration with technical teams.

Open the floor for candidate questions, then use remaining time for background calibration and open discussion.

**Background calibration questions (use if time allows):**

- Walk me through a product you owned that had real consequences for users if something went wrong.
- Have you worked on any AI-powered features? Where did humans stay in the loop, and why?
- How do you use AI in your own work as a PM? Walk me through a recent example.

**Signals to watch:**

- Do they distinguish between "inconvenient failure" and "safety-critical failure"?
- Do they use AI tools actively and fluently, or is it surface-level ("I use ChatGPT sometimes")?
- Does their personal AI usage show genuine curiosity and experimentation?

**Candidate questions — note what they ask:**

| What They Ask | Signal |
| --- | --- |
| How Artium thinks about healthcare vs. other verticals | Strategic curiosity, market thinking |
| Clinical validation process or FDA considerations | Deep domain awareness |
| How the team is structured (clinical advisors, etc.) | Collaborative, builds the right team |
| Nurse satisfaction or end-user research process | User empathy beyond the primary buyer |
| How Artium approaches AI risk in regulated industries | Sophisticated understanding of the space |
| No questions or surface-level questions | Possible disengagement |

Use remaining time for open-ended discussion: candidate's approach to AI-enabled products, how they collaborate with engineering, their biggest takeaway from the exercise.

---

## Evaluation Rubric

### Differentiating Signals

A strong candidate will surface the hard parts without being prompted. A weak candidate will design a system where "the AI figures it out" and skip past them.

| Signal | What It Reveals |
| --- | --- |
| Immediately asks about the 15-minute shift change window | Understands that speed is a UX constraint, not just a nice-to-have |
| Distinguishes static knowledge (policies) from dynamic data (census, acuity) | Genuine RAG architecture intuition |
| Raises certification expiration as a data freshness problem | Understands that a stale knowledge base is a patient safety risk |
| Proposes citation UI unprompted | Connects explainability to charge nurse trust |
| Holds the human-approval line without being pushed | Internalizes that autonomy is earned, not assumed |
| Asks about union contracts | Understands regulated workforce environments |
| Asks who owns knowledge base updates | Frames ops problems as product design problems |

### PM Fundamentals

| Dimension | 1 — Needs Development | 3 — Meets Bar | 4 — Exceeds Bar |
| --- | --- | --- | --- |
| Problem framing | Jumps to solutions; no user grounding | Identifies charge nurse as primary user; asks about workflow | Maps all stakeholders (charge nurse, bedside nurse, patient, administrator); deeply understands time pressure |
| Prioritization | No clear framework | Scopes to a pilot unit; identifies cold start problem | Ties phasing explicitly to trust-building and risk reduction; designs for learning |
| Communication | Verbose or vague | Clear and structured | Crisp narrative that translates clinical complexity for a non-clinical audience |

### Agentic System + RAG Thinking

| Dimension | 1 — Needs Development | 3 — Meets Bar | 4 — Exceeds Bar |
| --- | --- | --- | --- |
| Walking skeleton | Describes features, not components | Identifies the 5 major components and how they connect | Maps data flow end-to-end; identifies highest-risk component; frames skeleton as a learning vehicle |
| System architecture | Treats AI as a black box | Separates data ingestion from retrieval; identifies constraint types | Full orchestration model: ingest → retrieve → match → explain → human review |
| RAG design | "It looks things up" — no depth | Names document types; mentions freshness | Full taxonomy, update cadences, conflict resolution hierarchy, and citation UI |
| Human-in-the-loop | Doesn't hold the line on human approval | Correctly says charge nurse approves all assignments | Designs approval UX for speed and trust; makes override easy and non-punitive; logs all changes |
| Experiments & evals | Ships features; no eval thinking | Proposes some form of offline testing before live exposure | Golden dataset eval, separate RAG eval, behavioral guardrails, and hypothesis-framed experiment design |
| Safety & failure modes | Doesn't address patient risk | Names a few failure modes | Systematic taxonomy covering knowledge staleness, liability, HIPAA, union, and adoption failure |
| Metrics | Vanity metrics | Balances adoption and quality | Layered framework including knowledge health, safety events, and long-term nurse retention |

### Overall Recommendation

- **Strong Hire:** Scores 3–4 across most dimensions; grasps RAG architecture without needing it explained; holds patient safety as a non-negotiable design constraint
- **Hire:** Scores 2–3 across most dimensions; strong PM fundamentals; coachable on RAG and clinical domain nuance
- **No Hire:** Scores 1–2 in multiple dimensions; unable to reason about safety-critical failure modes or dismisses human oversight requirements

---

## Interviewer Notes Template

**Candidate:**

**Date:**

**PM Lead:**

**Tech Lead:**

**Miro Board:**

**Discovery (stakeholder roleplay — requirements, user needs, AI fit):**

**Product Mapping — Architecture / Walking Skeleton:**

**Product Mapping — Agentic Flow (Ingest → Retrieve → Match → Explain → HITL):**

**Product Mapping — RAG Design:**

**Experiment Writing — Evals & Guardrails:**

**Experiment Writing — Risk & Safety:**

**Experiment Writing — Metrics:**

**Q&A — Candidate questions & background calibration:**

**Standout moments:**

**Concerns:**

**Recommendation:** [ ] Strong Hire  [ ] Hire  [ ] No Hire

**Overall score (1–4):**
