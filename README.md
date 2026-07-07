# An Identity-driven Skill Derivation Knowledge Chain

**An Ontological Design of Reasoning Paths from Identity to Skill**

*Not a completed database but a semantic blueprint for storing, connecting, and reasoning over knowledge.*

- Author: **Ha Woo Sung (Ryo Ha)** — sopia19910@gmail.com
- Date: June 23, 2026
- Papers in this repository:
  - 📄 [English — Identity-driven Skill Derivation Knowledge Chain](%5BEN%5DIdentity-driven%20Skill%20Derivation%20Knowledge%20Chain.pdf)
  - 📄 [한국어 — Identity-driven Skill Derivation Knowledge Chain](%5BKR%5DIdentity-driven%20Skill%20Derivation%20Knowledge%20Chain.pdf)

---

> **What Skill does an entity of a given Identity require, and through what logical path is that requirement derived?**

Almost every real-world capability judgment tacitly presupposes this path yet never makes it explicit — toward which goal the identity aims, which task that goal calls for, through which knowledge and method that task leads to that skill. As a result, skill requirements are **declared without grounds**, interpreted differently by each person, or hardened into unverifiable lists. This paper exposes exactly that omitted path, so a skill requirement becomes a **derivation, not a declaration**.

## The Chain — a Path, Not a Store

The minimal unit of knowledge is a single semantic link (subject–relation–object, stored as a W3C RDF triple). Many links form a directed graph, and on that graph a reasoning path is defined:

```
Identity ──definesGoal──▶ Goal ──requiresTask──▶ Task ──requiresKnowledge──▶ Knowledge ──appliedThrough──▶ Method ──developsSkill──▶ Skill
```

Where the graph holds *which facts exist*, the chain holds *how, by following those facts, one reaches a conclusion*. This distinguishes it from RAG — RAG retrieves documents to generate an answer; the knowledge chain connects knowledge units by relations to **derive** a conclusion.

Among the six nodes, **Goal** is the bridge: identity alone makes skill requirements too broad. The same identity with a different goal branches into entirely different derived skills, so a goal is defined as a verifiable node with four components — desired state, success criteria, horizon, priority.

## The Pivotal Design Shift: Identity ≠ Entity

An identity **defines** the agent — not the other way around. An identity logically precedes the agent, and one identity can be realized by many agents at once. Identity is therefore modeled as a two-layer structure:

- **Intension** — its internal meaning structure: the whole Goal→Task→Knowledge→Method→Skill bundle it intends
- **Extension** — the set of Entities that actually realize it (`realizedBy` / `instantiates`)

By separating the two axes — *what is derived and how* (meaning, principle) vs. *who realizes it* (agent, accountability) — you maintain **one shared structure per identity** instead of analyzing every agent individually, and that single structure regulates the skill requirements of all realizing agents at once.

## The Ontology — KC(I→S)

Seven node types (Identity, Entity, Goal, Task, Knowledge, Method, Skill), ten typed relations, two inference rules.

| Relation | Domain | Range | |
|---|---|---|---|
| definesGoal | Identity | Goal | stored |
| requiresTask | Goal | Task | stored |
| requiresKnowledge | Task | Knowledge | stored |
| appliedThrough | Knowledge | Method | stored |
| developsSkill | Method | Skill | stored |
| realizedBy / instantiates | Identity ↔ Entity | | stored |
| hasSkill | Entity | Skill | stored (as claim node with level & confidence) |
| **requiresSkill** | Identity | Skill | **derived — Rule 1** |
| **needsSkill** | Entity | Skill | **derived — Rule 2** |

**Rule 1** — when the full chain connects, the identity requires the terminal skill:
`(i, definesGoal, g) ∧ … ∧ (m, developsSkill, s) ⇒ (i, requiresSkill, s)`

**Rule 2** — an entity realizing the identity inherits the requirement:
`(i, realizedBy, e) ∧ (i, requiresSkill, s) ⇒ (e, needsSkill, s)`

## Stored vs. Derived — the Final Design Principle

Only primitive edges are ever written by hand. `requiresSkill`, `needsSkill`, and the skill gap are **never stored — always computed** from the chain:

```
S_gap(e) = S_req(e) − S_has(e),   Gap(e, s) = max(0, L_req − L_has)
```

This separation is what keeps the chain consistent as it grows: change one link (say, the goal an identity defines) and every dependent derived fact recomputes automatically, with no hand-fixing and no accumulated contradictions. Skill-holding facts themselves are not bare edges but **claim nodes** carrying level and confidence (the same idea as Wikidata's statement model).

## Validation Is a Whole, Not a Checklist

Segment type-checking (SHACL domain/range) is only a sub-condition. The real question is semantic:

```
ValidDerivation(π) ⇔ PurposeFit ∧ TaskFit ∧ KnowledgeFit ∧ MethodFit ∧ SkillFit ∧ ClosureFit ∧ Coherence
```

The decisive predicate is **ClosureFit(i, s)** — does the reached skill close into an ability that *realizes the identity*? Only when the whole structure passes is `requiresSkill` confirmed as a derived fact.

## Implementation — The File-Link Graph

The chain is implemented not as a document format but as a **file-link structure**:

- **folder = node type · file = node · file link = edge · a path of links = the knowledge chain**
- Relation meaning comes from **folder-type transitions**, not YAML properties — a link from `Identity/` to `Goal/` *is* `definesGoal`
- **A link is the result of validation** — validate first, then create the link. If the derivation does not close, the link is never created

A completed file-link chain is therefore not a mere connection but a structural record that *this skill was justifiably derived from this identity*. Directly realizable in any wikilink-capable vault (e.g., Obsidian).

## Companion Framework Papers

This chain operates alongside a family of organizational-AX research papers (unpublished manuscripts, 2026):

- **[R1]** Knowledge-Chain Deployment Index (KCDI)
- **[R2]** Review Communication Integrity (RCI v3.0)
- **[R3]** Augmented Role Balance Index (ARBI) · Augmented Human Capability Index (AHCI)
- **[R4]** Common Context and Governance Context

---

*The knowledge chain is not a format for storing information but a grammar for expressing and validating the process by which an identity is justifiably derived into a skill; generalizing to multi-path and weighted chains and verifying SHACL shape completeness remain future work.*
