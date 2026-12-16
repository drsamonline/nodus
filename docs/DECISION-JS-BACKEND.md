# Decision: the JavaScript backend — neither boa nor andromeda; QuickJS, as D6 already says

**Recorded 2026-12-16 by the fleet's integration plan (P2-12). Owner: DR SOHIL MOMIN.**
**Status: decided. Re-open only with an ADR and a measurement.**

## The question

The plan asked: replace Duktape with **boa** or with **andromeda**?

## The decision

**Neither.** The next backend is **QuickJS**, behind the interface that already exists — which is
what `DESIGN.md` D6 and `INNOVATIONS.md` I9 said before this question was asked.

## Why the question was already answered, and better

| Fact, read from this repository | Where |
|---|---|
| The backend interface exists: `content/handlers/javascript/` holds `duktape/`, `none/`, `js.h` and the WebIDL bindings. Adding an engine is a backend behind it, not a rewrite | `content/handlers/javascript/` |
| D6: "Duktape, default off, no compatibility claims. A backend interface allows a **QuickJS** build to be measured, and the comparison gets published." | `DESIGN.md:161-165` |
| I9: the measurement is named — size, memory and fixture pass rate, reproducible by `tools/js-bench.sh`, and **a negative result is worth publishing** | `INNOVATIONS.md:152-168` |
| Duktape is vendored C (101,209 lines in `duktape.c`) and the build is C | `content/handlers/javascript/duktape/duktape.c` |

So the work P2-12 describes is already scoped: write a second backend, measure it, publish the
table. Substituting a different candidate does not change that work, it only changes which engine
gets measured first.

## Why not boa, why not andromeda

| Reason | boa | andromeda |
|---|---|---|
| **Language** | Rust. Embedding it in a C browser means a Rust toolchain in the build and an FFI boundary, in a project whose stated shape is one C build | Rust, same problem, more of it |
| **What it is** | a JavaScript **engine** — the right *kind* of thing, in the wrong language | a **runtime for Rust embedders** built on the Nova engine and Oxc: it brings a process, timers, `fetch`, SQLite, workers. That is a host environment, not a script engine for a document renderer |
| **Maturity** | experimental; no compatibility promise | version **0.1.10**, and its own documentation says it is "not yet recommended for production use" |
| **Fit with the interface** | would need a C shim over a Rust API | would need a C shim *and* a decision about which of its 27 extension crates a browser page is allowed to touch |
| **What D6 wants** | a small embeddable engine to measure against Duktape | not an engine at all |

**Andromeda is a good project aimed at a different problem.** It belongs where the plan already
puts it: **KILN's capability-gated runtime (P3-01)** and an optional `weft8-kit` scripting layer —
generated apps that script themselves. A browser's page-script engine is not that job.

## What this commits us to

1. **The candidate list is the published table, not a name.** Duktape and QuickJS measured on size,
   memory and fixture pass rate; whatever wins is the default, and the loser stays available behind
   a build flag.
2. **No compatibility promises** until the table says otherwise (D6).
3. **The interface is the deliverable.** A third engine should cost a backend directory and a
   build flag, not a branch through the renderer.

## What would change this decision

QuickJS failing the measurement badly enough that a Rust engine is worth an FFI boundary and a
second toolchain. Then boa is the candidate to measure — as a second column in the same table, on
the same fixtures, with the same budget. **The measurement decides, not the language.**

## Sources read for this decision

- `drsamonline/nodus` — `DESIGN.md` D6, `INNOVATIONS.md` I9, `content/handlers/javascript/`.
- [tryandromeda/andromeda](https://github.com/tryandromeda/andromeda) and
  [tryandromeda.dev](https://tryandromeda.dev/docs/index): a Rust runtime with capability-selected
  extension crates, Nova engine, Oxc; `0.1.10`; "not yet recommended for production use".
