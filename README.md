```
  ╔═╗╦═╗╔═╗╔╦╗╦ ╦╔═╗╔╦╗  ╦╔╦╗╔╦╗╔═╗╦═╗╔═╗╦╔═╗╔╗╔
  ╠═╝╠╦╝║ ║ ║║║ ║║    ║   ║║║║║║║║╣ ╠╦╝╚═╗║║ ║║║║
  ╩  ╩╚═╚═╝═╩╝╚═╝╚═╝  ╩   ╩╩ ╩╩ ╩╚═╝╩╚═╚═╝╩╚═╝╝╚╝

  Artium's PM candidate immersion interview toolkit
```

**Built for Artium PM interviewers.** A library of scenario-based immersion interviews for evaluating PM candidates on agentic product thinking, RAG system design, experiment writing, and AI product fundamentals.

---

## What this is

Product Immersion is a collection of live interview scenarios used to assess PM candidates at Artium. Each scenario drops a candidate into a realistic agentic product problem and asks them to think through it live — discovery, system design, experiment writing, and risk assessment.

These are not case studies. They are structured roleplay sessions where the interviewer acts as a stakeholder and the candidate leads.

---

## Interviews

| Scenario | Domain | Format |
|----------|--------|--------|
| [Nurse Assignment Agent (Vela Health)](interviews/pm-immersion-interview-nurse-assignment-agent.md) | Healthcare / Agentic RAG | Stakeholder roleplay + live design |

---

## Interview structure

Each interview follows a standard four-part format:

| Segment | Time | Who leads |
|---------|------|-----------|
| Welcome & Framing | 5 min | Interviewer |
| Discovery | 20 min | Candidate |
| Product Mapping | 20 min | Candidate |
| Experiment Writing | 20 min | Both |
| Q&A | 15 min | Both |

---

## What we're evaluating

Every scenario is designed to surface signal on four dimensions:

- **PM fundamentals** — problem framing, prioritization, communication
- **Agentic system thinking** — walking skeleton, orchestration, human-in-the-loop design
- **RAG and data architecture** — retrieval design, freshness, conflict resolution, citation
- **Experiment and eval thinking** — offline evals, guardrails, hypothesis-framed experiment design

---

## Scoring

All interviews use a **1–4 scale** per dimension:

| Score | Meaning |
|-------|---------|
| 1 | Needs Development |
| 2 | Approaching Bar |
| 3 | Meets Bar |
| 4 | Exceeds Bar |

Overall recommendation thresholds:
- **Strong Hire:** 3–4 across most dimensions
- **Hire:** 2–3 across most dimensions
- **No Hire:** 1–2 in multiple dimensions

---

## Contributing

Adding a new scenario? Each interview file should include:

- Stakeholder script the interviewer reads aloud
- Anticipated clarifying questions with suggested answers
- Probing follow-ups with reference answers
- Strong and weak candidate signals per section
- Evaluation rubric using the standard 1–4 scale
- Interviewer notes template

---

**Built by:** Artium PM team
