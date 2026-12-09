---
name: nestjs-architecture-decisions
description: Reason through significant NestJS architectural decisions - whether to add a layer, abstraction, module split, provider scope, platform adapter, CQRS or microservice boundary, or deviate from a NestJS convention. Use when the choice is hard to reverse, cross-cutting or surprising; not for ordinary endpoint implementation (nestjs-feature) or framework API details (nestjs).
license: MIT
---

# NestJS architecture decisions

This skill governs *reasoning and trade-off evaluation*, not NestJS API usage.
Concrete implementation guidance stays with the specialised skills - reference
them instead of restating them:

- Module/feature organisation, controller/service/repository responsibilities,
  avoiding over-engineering, circular dependencies: `nestjs-feature`
  (especially its `references/structure.md` and `references/modules.md`)
- Deep vs shallow modules, seam placement, the deletion test: `codebase-design`
- Domain terminology, glossary entries, ADR-worthiness: `domain-modeling`
- Platform adapters, performance facts, production trade-offs: `nestjs-production`
- Versions, project layout, current docs: `nestjs`
- Evolving an existing app (upgrades, breaking changes, deprecations):
  `nestjs-safe-evolution`
- Persisting, authenticating, testing: `nestjs-data`, `nestjs-auth`,
  `nestjs-testing`

## When to run the full workflow

Run it for a decision that is **hard to reverse, cross-cutting, or surprising
without context** - roughly the ADR test in `domain-modeling`. Adding a layer,
splitting modules or services, choosing a scope or an adapter for the whole
app, introducing CQRS/event sourcing/microservices, inventing a new term or
abstraction, or deliberately departing from a NestJS convention all qualify.

Do not run it for a small, reversible change that already follows the
conventions in `nestjs-feature`. Defaults exist so most changes do not need a
fresh architectural argument.

## Decision workflow

Work through these in order, in a few sentences each. Stop early if an answer
settles the decision.

1. **Name the actual problem in observable terms.** What hurts today, and how
   would you know - duplicated logic, a change that fans out across modules,
   tests that must boot HTTP, a measured latency/CPU cost, two teams editing
   the same module? "Enterprise-grade", "scalable" and future scale alone are
   not a problem statement.
2. **Inventory what already exists.** What do the current NestJS defaults,
   feature modules and first-party packages already provide (`nestjs`,
   `nestjs-feature`)? Many proposed layers re-solve a provided capability.
3. **Write down the simplest viable solution.** Usually the plain shape -
   one feature module, controller, service, repository - with no new layer.
   Only proceed if step 1 shows it is inadequate.
4. **Keep a complexity ledger.** List what the proposal *adds* (concepts,
   files, interfaces/tokens, indirection, runtime cost, test surface, terms a
   reader must learn) against what it *removes* (duplication, coupling,
   fan-out). Apply `codebase-design`'s deletion test: if deleting the new
   thing makes complexity vanish, it was a pass-through; if complexity
   reappears at every caller, it earns its keep.
5. **Check familiarity and developer experience.** Prefer concepts, names and
   shapes a NestJS (or Angular) developer already knows. A new concept or
   term costs every reader; if it survives, record it via `domain-modeling`
   rather than coining synonyms in passing. If the argument is "better DX",
   name who saves what work, on which task, how often.
6. **Check coupling and migration cost.** Does the seam reduce coupling or
   just move it? Does it create a cycle (a wrong boundary per
   `nestjs-feature`), spread request scope to dependents, or lock callers
   into an interface they must migrate off later? If evolution cost is the
   main risk, switch to `nestjs-safe-evolution`.
7. **Treat platform independence as a purchase, not a virtue.** An adapter
   seam pays when a second implementation/context is real or the framework
   already provides the seam (the bootstrap HTTP adapter is a *choice*
   between provided adapters, evaluated with current facts in
   `nestjs-production` - not an abstraction you build). One hypothetical
   future adapter is `codebase-design`'s hypothetical seam: skip it.
8. **Decide, and state the trade-off in one paragraph**: problem (1), chosen
   option, what it costs (4-7), and what evidence would make you revisit.
   Record an ADR only if it meets `domain-modeling`'s three criteria.

## Deviating from a convention

Use the default approach; deviate only with a concrete reason. State all
three, or do not deviate:

- **Reason:** the specific problem step 1 identified, not a preference.
- **Cost:** the extra concept/maintenance/migration cost from step 4.
- **Exit:** how this stays compatible, or how it is reversed/removed.

A deviation that weakens a security default (deny-by-default authorisation,
timing-safe credential checks - `nestjs-auth`) is not a DX trade-off to make
silently: it needs an explicit justification and tests, like any other
hard-to-reverse decision.

## Signals

| Structure is justified when | Structure is premature when |
| --- | --- |
| A second implementation exists or is funded/underway (deletion test passes) | A second implementation is only imagined ("might swap DBs someday") |
| The same cross-feature change keeps recurring or fanning out | One feature, one team, one obvious shape |
| A measured problem (perf, testability, ownership) maps to the new boundary | The justification is a label: "enterprise", "clean", "production-grade" |
| Dozens of modules need grouping/ownership lines (`nestjs-feature` #47) | Layers wrap layers: repository over repository, port + adapter per class |
| The seam is where variation already occurs | An interface + token is added for every class "for testability" |

**Bad:** adding Clean Architecture / hexagonal layers (domain, ports,
adapters, use-case classes) around a plain notes CRUD because the project is
called enterprise-grade. Kamil's 2018 slides call Clean Architecture
"boilerplate" and not developer-friendly **[Direct, slides]** -
[*Rethinking Enterprise Architectures with Node.js*](https://speakerdeck.com/kamilmysliwiec/rethinking-enterprise-architectures-with-node-dot-js).
This skill's recommendation is narrower - count the ceremony (step 4)
against a feature module first, and add layers only where step 1 shows a
problem they remove.

**Good:** extracting a `Mailer` interface + token only when a second real
provider (or a test fake that cannot stub the concrete class) appears. Until
then the concrete `SmtpMailer` is injected directly, per `nestjs-feature`
#23. The abstraction arrives with the variation it abstracts.

**Good:** splitting one growing module into per-feature modules because
changes to billing repeatedly touch notes code and the module no longer boots
alone in tests (`nestjs-feature` #44-45) - the boundary problem is observed,
not anticipated.

## Attribution guardrails

These grounding notes come from
[research.md](https://github.com/SssiiiSssii1/nestjs-creator-research/blob/main/research.md)
in the nestjs-creator-research repository. Keep the labels intact when you
cite them:

- Finding the balance between flexibility, rules and abstraction is one of
  the hardest challenges in designing a tool like Nest **[Direct]** -
  [Angular.love interview, Part 1](https://angular.love/interview-with-kamil-mysliwiec-part-1).
- Nest lets developers instantiate guards/interceptors themselves or let Nest
  do it - the choice is theirs **[Direct]** -
  [Nest 5 announcement](https://medium.com/@kammysliwiec/nest-5-the-official-release-node-js-in-2018-1b6d3a47b104).
  That Nest provides defaults with ways to bypass them is an **[Inference]**
  in the research, not a quoted rule.
- Concepts repeated across technologies under different names waste learning
  time; Nest reuses Angular-familiar terms to reduce cognitive overhead
  **[Direct]** (same interview), while not being Angular-only **[Direct]**
  (Nest 5 announcement). Step 5 above is this skill's practical extension.
- No verified statement from Kamil was found on CQRS as a personal
  recommendation, convention-over-configuration, or the rationale for dynamic
  modules/lifecycle hooks. Do not invoke his authority for or against them -
  decide with the workflow above and say so.
- The workflow, signals table and examples in this skill are engineering
  recommendations contributed with it, informed by the sources above. They
  are not presented as Kamil's rules.
