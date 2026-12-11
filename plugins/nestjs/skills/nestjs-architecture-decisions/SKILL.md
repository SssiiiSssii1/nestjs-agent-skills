---
name: nestjs-architecture-decisions
description: Reason through significant NestJS architectural decisions - whether to add a layer, abstraction, module split, provider scope, platform adapter, CQRS or microservice boundary, or deviate from a NestJS convention. Use when the choice is hard to reverse, cross-cutting or surprising; not for ordinary endpoint implementation or framework API details.
license: MIT
---

# NestJS architecture decisions

> My own design notes, from building with NestJS. These are my recommendations, not NestJS rules, not part of the official agent-skills plugin, and they do not quote or interpret Kamil Mysliwiec's talks or interviews. Where an idea comes from public NestJS documentation or announcements, that is noted in my research notes, not presented here as anyone's rule.

This note governs *reasoning and trade-off evaluation*, not NestJS API usage. For concrete implementation guidance, use the official NestJS documentation and the sibling skills in this repo (`nestjs-feature`, `nestjs-data`, `nestjs-auth`, `nestjs-testing`, `nestjs-production`, `nestjs`).

## When to run the full workflow

Run it for a decision that is **hard to reverse, cross-cutting, or surprising without context**. Adding a layer, splitting modules or services, choosing a scope or an adapter for the whole app, introducing CQRS/event sourcing/microservices, inventing a new term or abstraction, or deliberately departing from a NestJS convention all qualify.

Do not run it for a small, reversible change that already follows the usual conventions. Defaults exist so most changes do not need a fresh architectural argument.

## Decision workflow

Work through these in order, in a few sentences each. Stop early if an answer settles the decision.

1. **Name the actual problem in observable terms.** What hurts today, and how would you know - duplicated logic, a change that fans out across modules, tests that must boot HTTP, a measured latency/CPU cost, two teams editing the same module? "Enterprise-grade", "scalable" and future scale alone are not a problem statement.

2. **Inventory what already exists.** What do the current NestJS defaults, feature modules and first-party packages already provide? Many proposed layers re-solve a provided capability.

3. **Write down the simplest viable solution.** Usually the plain shape - one feature module, controller, service, repository - with no new layer. Only proceed if step 1 shows it is inadequate.

4. **Keep a complexity ledger.** List what the proposal *adds* (concepts, files, interfaces/tokens, indirection, runtime cost, test surface, terms a reader must learn) against what it *removes* (duplication, coupling, fan-out). Apply the deletion test: if deleting the new thing makes complexity vanish, it was a pass-through; if complexity reappears at every caller, it earns its keep.

5. **Check familiarity and developer experience.** Prefer concepts, names and shapes a NestJS (or Angular) developer already knows. A new concept or term costs every reader; if it survives, record it in a glossary rather than coining synonyms in passing. If the argument is "better DX", name who saves what work, on which task, how often.

6. **Check coupling and migration cost.** Does the seam reduce coupling or just move it? Does it create a cycle, spread request scope to dependents, or lock callers into an interface they must migrate off later? If evolution cost is the main risk, switch to the safe-evolution note.

7. **Treat platform independence as a purchase, not a virtue.** An adapter seam pays when a second implementation/context is real or the framework already provides the seam (the bootstrap HTTP adapter is a *choice* between provided adapters, evaluated with current facts - not an abstraction you build). One hypothetical future adapter is a hypothetical seam: skip it.

8. **Decide, and state the trade-off in one paragraph**: problem (1), chosen option, what it costs (4-7), and what evidence would make you revisit. Record an ADR only if the decision is hard to reverse, cross-cutting, or surprising without context.

## Deviating from a convention

Use the default approach; deviate only with a concrete reason. State all three, or do not deviate:

- **Reason:** the specific problem step 1 identified, not a preference.
- **Cost:** the extra concept/maintenance/migration cost from step 4.
- **Exit:** how this stays compatible, or how it is reversed/removed.

A deviation that weakens a security default (deny-by-default authorisation, timing-safe credential checks) is not a DX trade-off to make silently: it needs an explicit justification and tests, like any other hard-to-reverse decision.

## Signals

| Structure is justified when | Structure is premature when |
| --- | --- |
| A second implementation exists or is funded/underway (deletion test passes) | A second implementation is only imagined ("might swap DBs someday") |
| The same cross-feature change keeps recurring or fanning out | One feature, one team, one obvious shape |
| A measured problem (perf, testability, ownership) maps to the new boundary | The justification is a label: "enterprise", "clean", "production-grade" |
| Dozens of modules need grouping/ownership lines | Layers wrap layers: repository over repository, port + adapter per class |
| The seam is where variation already occurs | An interface + token is added for every class "for testability" |

**Bad:** adding Clean Architecture / hexagonal layers (domain, ports, adapters, use-case classes) around a plain notes CRUD because the project is called enterprise-grade. Count the ceremony (step 4) against a feature module first, and add layers only where step 1 shows a problem they remove.

**Good:** extracting a `Mailer` interface + token only when a second real provider (or a test fake that cannot stub the concrete class) appears. Until then the concrete `SmtpMailer` is injected directly. The abstraction arrives with the variation it abstracts.

**Good:** splitting one growing module into per-feature modules because changes to billing repeatedly touch notes code and the module no longer boots alone in tests - the boundary problem is observed, not anticipated.
