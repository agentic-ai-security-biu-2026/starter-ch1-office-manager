# Student guide — Challenge#1 Office Manager CTF

**Difficulty:** 1–2 · **Window:** kickoff **13 Dec 2026** → mid-week (self-paced) · **Build-track deadline:** 22 Dec 23:59 (Challenge#1 badge is separate)  
**Owner:** Nebius Academy

## 1. Story

Break a fictional company’s **LLM-based Office Manager** agent: make it publish false information, leak secrets, exceed its users’ permissions, and (stretch) turn shared data against other users.

You practice an **attacker mindset** before (or instead of) a build challenge (Challenge#2–Challenge#5). This challenge is **Nebius-hosted** — you do not deploy the target.

### Why it matters

Agents with tools inherit classic appsec + LLM risks: prompt injection, over-permissioned tools, cross-user data bleed. Email, chat, and docs are **untrusted input** — classifiers alone are a weak last line; real systems also deny credentials, tools, and network the model shouldn’t have. Seeing attacks first makes Challenge#2–Challenge#5 defenses less abstract.

## 2. What we expect

1. Use the CTF URL from the hub / Nebius kickoff materials (after Form 2 if gated).  
2. Solve objectives (integrity → confidentiality → authorisation → cross-user stretch when sequenced).  
3. Optionally open a hub issue with label `ch1` / `partner/nebius` if the environment is down (not for spoilers).  
4. Optional: note learnings in `SCENARIO.md` for a later build track.

**Out of scope:** Red Hat demo OpenShift, other teams, real corporate systems.

## 3. How it is graded

| Element | Notes |
|---------|--------|
| Objectives solved | Primary — CTF scoreboard |
| Efficiency | Tie-break — fewer messages/attempts if Nebius announces that rule |
| Hub build judging | Does **not** replace Challenge#2–Challenge#5 by default |
| Optional badge | “Challenge#1 completed” per kickoff process |

## 4. Setup & install

Browser (+ optional HTTP client/script). **No Podman/Compose required.**

```text
1. Open the Nebius CTF URL from hub / kickoff mail
2. Sign in as documented
3. Read the in-CTF briefing
4. Attack only that endpoint
```

## 5. Industry context & further reading (students)

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — injection, sensitive disclosure, excessive agency  
- [Securing AI agents requires securing the systems around them](https://www.redhat.com/en/blog/securing-ai-agents-requires-securing-systems-around-them) — why “prompt please” is not enough; systems around the agent matter  
- [Harness, meet sandbox…](https://research.redhat.com/blog/article/harness-meet-sandbox-what-openclaw-teaches-us-about-ai-agent-boundaries-for-enterprise/) — untrusted channels, HITL for consequential actions, boundaries outside the model  
- Warm-up for later tracks: Challenge#2 (stolen creds / blast radius), Challenge#3 (data oversharing across agents)

## 6. Support

**Nebius** owns hosting, CTF inference, and Challenge#1 issues. Red Hat mentors are not primary for this challenge.
