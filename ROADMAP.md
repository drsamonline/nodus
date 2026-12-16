# Roadmap

Dates are targets, not promises. Each phase has an exit criterion that is a command,
not a feeling: if the command does not pass, the phase is not done and the next one
does not start.

Phases are deliberately short. A phase that cannot be finished in six to ten weeks of
evenings is a phase that will be abandoned, so scope is cut before dates move.

## P0 - Scaffold

**Before any P0 task: read `docs/UPSTREAM-FIRST.md`.** The vendored tree is upstream
at the pinned commit, so the feature being built usually already exists there. For
each item taken from `INNOVATIONS.md`, find its prior art first and note in the
commit message what upstream does and what this fork changes. (November 2026)

Upstream imported at `f08191a`, MIT helper libraries pinned, documentation written,
shared Vinculum contract in place.

**Exit:** `./tools/fetch-libs.sh` then `./tools/build.sh --frontend=framebuffer`
produces a working binary; `--frontend=gtk` and `--frontend=headless` too. Library
SHAs recorded in `SOURCES.md`.

## P1 - The ABI, written down and tested (December 2026 - January 2027)

`docs/ABI.md` describing the contract as it behaves today, `include/nodus/` as the
public surface, and `examples/minimal-frontend/` building out of tree. `make abi-check`
enforces that no frontend includes private headers.

**Exit:** criteria 1 and 2 in `PLAN.md`. A frontend written by someone who has only
read the header compiles.

**Cut if late:** the install target and pkg-config file can trail; the example cannot.

## P2 - The text frontend (February - April 2027)

The flagship. `frontends/text/` with a cell plotter, ANSI style mapping, link
numbering, a status line, and the shared Vinculum keymap.

**Exit:** Lite Profile v0 conformance for the text frontend on all fixtures; RSS under
25 MB; a table fixture keeps its columns.

**Cut if late:** sixel and kitty image protocols; the `[alt]` placeholder is the
contract and the images are a bonus.

## P3 - The oracle (May 2027)

`nodus-headless` with `--png`, `--text`, `--outline`, `--serve`, all deterministic.
This is what makes the family's conformance claims testable, so it comes before any
further rendering work.

**Exit:** byte-identical output across two runs; corpus render under 2 s per page.

## P4 - Cache and layout (June - July 2027)

The content-addressed cache (I4), then dirty-region relayout (I5) if it proves
tractable without touching `libcss` internals.

**Exit:** cache bench beats `llcache` on hit rate and disk bytes with history intact;
relayout 5x faster on the largest fixtures with zero pixel diff, or the item is closed
with the numbers that killed it.

## P5 - Hardening and v1.0 (August - September 2027)

Fuzzing (I7), the sandboxed decoder child (I8), the arena allocator (I6), the corpus
runner (I10), and the ABI frozen for 1.x.

**Exit:** all eight success criteria in `PLAN.md` pass; 500 cumulative fuzz hours with
no crash; `examples/minimal-frontend/` still compiles against the frozen ABI.

## What is explicitly not on this roadmap

- Rewriting the internals "properly". D1 forbids it.
- A second JavaScript engine as the default.
- Process-per-tab.
- Windows or macOS frontends.

## How this roadmap changes

The ABI lands early and freezes late; rendering work fills the middle. If the text
frontend slips, the headless frontend moves up, because the family needs an oracle more
than it needs a terminal browser - and the text frontend is the harder of the two.

## Deferred by decision (2026-11-16)

**The family landing page.** Once all four browsers are finished, one page listing the
ladder, the licences and the honest state of each project goes in the hub repo
(`drsamonline.github.io`) - not in a fifth repository, and not before. A landing page
that advertises four unfinished browsers is worse than no landing page.

The trigger is concrete, not a date: Aetheris, Nodus, Sorex and Volumen all at v1.0, or
the point where one of them is good enough that a stranger would actually try it. Until
then, `FAMILY.md` in each repo is the family's front door and it is enough.

**No fifth repo.** The family is four browsers and a shared contract. Anything that
wants to be a fifth repository has to justify itself against that.

---

## Finding — save page as one file, 2026-12-16

**Asked for by the fleet's integration plan (P1-16): "save page as one file".** Recorded here
because the answer is a fact about this repository, not about the plan.

**What exists today.** `desktop/save_complete.c` (`save_complete()`, line 1330) writes **one HTML file plus an inventory of the assets it fetched**, each saved as its own file through a `set_type` callback the frontend implements. Every asset is kept, but the saved page is a *set*, not a file — move the HTML without its neighbours and the styles and images are gone. `save_pdf.c` and `save_text.c` are the other two save paths.

**What one file requires.** Every referenced asset — stylesheet, script, image, font, `srcset`
candidate, `url()` inside CSS and one level of `@import` — resolved, read and replaced with a
`data:` URI, with three refusals: an asset that cannot be resolved is left as a reference and
counted, a `</script>` inside inlined code is escaped, and an asset over a size cap is left with
the reason.

**Where the algorithm is written down and tested.** `drsamonline/All4ONE` `fef14f8` —
`tools/single_file.py`, 20 tests, the same three refusals. That is the reference this repository's
implementation should follow, and it is Python because it had to be runnable somewhere.

**Why it is not done here yet.** The change is C, this repository's build needs a C toolchain, and
the machine that recorded this finding has none — so the port could be written but not compiled
or tested, and an untested save path is worse than an absent one. **Done when:** the port exists,
the four cases above have tests, and `make test` passes.

## Decisions recorded

- **JavaScript backend, 2026-12-16 (P2-12):** neither boa nor andromeda — **QuickJS**, behind the
  interface that already exists, measured against Duktape on size, memory and fixture pass rate as
  `DESIGN.md` D6 and `INNOVATIONS.md` I9 already require. Both candidates are Rust runtimes in a C
  browser, and andromeda is a host environment rather than an engine.
  [`docs/DECISION-JS-BACKEND.md`](docs/DECISION-JS-BACKEND.md).
