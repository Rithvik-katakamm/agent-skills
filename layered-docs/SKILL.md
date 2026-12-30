---
name: layered-docs
description: Rithvik's way of documenting a codebase — by LAYER (taste, ui, ux, product, backend, infra, ai) and by COMPONENT, so he can read about any part of the system, understand it, and tune it without reading code. Use automatically whenever you add or change a component, a decision, a default value or a knob in any of his repos; when starting docs for a new project; or when he says "document this". Repo docs only (not issue trackers or product notes).
---

# Layered docs

Docs exist so Rithvik can **read about any part of the system, understand it, and manipulate it**
without opening the code. His docs used to sprawl; this structure keeps them parseable.
Two axes organize everything: **layer** (what kind of work) and **component** (which part).

## The layers

Base set. Every project starts here, then adapts (see below).

| Layer | It's about | Example question it answers |
|---|---|---|
| **taste** | Deciding what's *good* before building: judgment, references, saying no | Why neon and not flat color? |
| **ui** | What it *looks like and how it moves* | What are the corner radius and glow made of? |
| **ux** | How it *feels to get something done*: steps, interruptions, friction | How many keys to take a break? |
| **product** | *What* it should do and for whom | Do we need a dashboard? |
| **backend** | The rules and the data: server, events, logic | What happens to a break after an hour? |
| **infra** | How it *runs and ships* | How does a release reach the app he uses? |
| **ai** | Models that make decisions, and their evals | How does a typed line become a status? |

**Sub-layers** are named with an arrow when a topic is big enough: `ui → motion`,
`ui → rendering performance`, `backend → data shape`. Name the layer of everything; he always
wants to know which part of the stack he's in.

**Adapting per project:** list the project's layers at the top of `docs/README.md`. Add one
(`data`, `hardware`, `content`…) or drop one, with a one-line reason. Keep names identical across
projects whenever they apply, so time spent per layer is comparable between projects.

## The structure

```
docs/
  README.md          # the map: this project's layers, then every doc grouped by layer
  components.md      # one row per component, grouped by layer: THE index of the system
  <layer>/<topic>.md # a deep doc per topic worth explaining (ui/motion.md, ui/neon.md, backend/data.md)
```

### `docs/components.md`: the index

One table per layer. One row per component. Columns, always these:

| Component | Layer | What it is | Code | State | Open problems |
|---|---|---|---|---|---|

- **Component**: a name he'd say out loud ("the drop", "notch pill", "typed commands").
- **Layer**: one or more (`ui, ux`).
- **What it is**: one plain sentence.
- **Code**: file paths and type/function names, so the code is findable, not explained.
- **State**: what's true now, with the version or date it shipped ("Shipped v0.6").
- **Open problems**: what's still wrong, in his words where possible, plus the tracker ID if
  there is one. "—" when nothing is.

### Topic docs: `docs/<layer>/<topic>.md`

Write one when a component has *ideas* worth explaining: a visual language, a set of tunable
values, a protocol, a data shape. Shape (use `templates/topic.md`):

1. **Thesis**: one or two sentences: what this is and the principle behind it.
2. **Vocabulary**: a table of the words we use for its parts (body, tube, halo…). Naming things
   is half the value; he'll use these words in conversation.
3. **How it works and why**: short, causal ("three layers, because real neon has three parts").
4. **Knobs / rules**: every number, default and rule in a table: what it does, and how changing
   it *feels* ("below ~0.8 reads as sloppy"). If it can be tuned live, give the exact command.
5. **History**: dated lines, newest last: what changed, what was rejected, and his words
   ("Oct 11: 'more of a blend and glow than 3 distinct lines'"). Rejections matter as much as
   choices.

## Writing rules

- **Plain words first, jargon second.** Define a term the first time ("ProMotion (120 Hz)").
- **Tables over prose** for anything with more than two items.
- **Numbers carry meaning.** Never a bare value: say what it does and how it feels.
- **Quote him** with dates when a decision came from him. Label anything inferred as a hypothesis.
- **Describe what's true now.** Remove or rewrite behavior that no longer exists; keep the past
  only in History.
- **Explain, don't walk through code.** Point to files and symbols; never paste implementation.
- **Short.** A topic doc is one screen or two. Split it if it grows past that.

## Keeping it current (automatic, no need to be asked)

In the **same commit** as the code change:
- New component → add its row to `components.md` (and `docs/README.md` if it gets a topic doc).
- Changed component → update its **State** and **Open problems**.
- New decision, reversal or rejected option → add a **History** line to the topic doc.
- New default value or tunable → add it to the **Knobs** table, with how to tune it.
- Removed component → delete the row; note it in the related topic doc's History.
- Before ending a session: check every **State** cell matches what actually shipped.

## Starting a new project

1. Create `docs/README.md` from `templates/README.md`: decide the layers (base set ± changes, with reasons).
2. Create `docs/components.md` from `templates/components.md`, a row for each part that exists.
3. Write topic docs only when a component has ideas worth explaining. Don't pre-create empty ones.

## Out of scope

Issue trackers, product debates and personal notes live elsewhere (the project says where).
This skill is only about the docs that live in the repo.
