# HSH_RESOURCES Work-in-Progress LLM Workspaces

Status: active umbrella workspace home.

**Visibility notice — 2026-12-05:** `Satobloc/HSH_RESOURCES` is a public GitHub repository. This directory and every committed file beneath it are publicly readable. Here, “private workspace” is a historical/workflow label for **noncanonical, work-in-progress, or workstream-specific material**; it is not an access-control boundary. Do not store credentials, personal data, confidential source material, or anything that requires restricted access in this repository. Use a genuinely private repository or storage location for such material.

`PRIVATE_WORKSPACE/` is the umbrella home for provisional, editor-facing, experimental, or not-yet-canonical work areas that should remain separate from the durable/canonical project surfaces.

## Governing rule

Each workstream workspace should normally live as a sibling beneath this directory:

```text
PRIVATE_WORKSPACE/
  SITES/
  MAG_RECON/
  <FUTURE_PRIVATE_LLM_WORKSPACE>/
```

Create a new sibling workspace when a distinct LLM role/workstream needs its own durable working context. Do not turn this root into one giant shared scratchpad.

Material here is **workspace state, not publication state**. Presence here does not make anything public-ready, canonical, or approved.

## Current workspaces

### `SITES/`
Sites-specific work-in-progress workshop; publicly visible.

It is an adjunct to, **not a replacement for**, the main Sites workspace in the Glass Sausage Factory. Use it for noncanonical handoffs, experiments, alternate implementations, editorial questions, and feedback that should not live in the main Sites workspace yet. Store only material that is appropriate to expose in a public repository; genuinely source-sensitive or confidential details belong in restricted storage.

### `MAG_RECON/`
Publicly visible, noncanonical LLM work-in-progress workspace for magazine/document reconstruction: experimental reconstructions, editor scratch, prompt/image work, ambiguity handling, module candidates, and source-linked notes behind the durable `MAG_RECON/` layer.

## Future workstream workspaces

Other workstream-specific LLM workspaces should be created here when appropriate, for example:

```text
PRIVATE_WORKSPACE/<WORKSPACE_NAME>/
  README.md
  INBOX/
  NOTES/
  EXPERIMENTS/
  REVIEW_QUEUE/
```

Only create the subfolders a workspace actually needs.

## What belongs here

Good candidates include:

- LLM-to-LLM handoff state;
- noncanonical editorial scratch and working syntheses suitable for public repository storage;
- experimental versions / alternate reconstructions;
- source-linked notes and unresolved questions that are appropriate for public repository storage;
- provisional image-prompt harvests and generation experiments;
- one-off or maybe-reusable helper modules under evaluation;
- review queues and ambiguity cards;
- temporary cross-archive maps;
- project/workspace configuration under active development.

## What does not belong here by default

- raw historical sources that already have a canonical archive location;
- reviewed outputs intended to be durable public/navigation surfaces;
- clearly graduated general-purpose tools;
- material whose natural private home is a more specific repo-local workspace;
- public/current Sites planning that belongs in the main Glass Sausage Factory Sites workspace.

## Promotion / routing

A work-in-progress artifact may later move or be promoted to:

- its project's durable documentation;
- a public/Sites-ready packet;
- a canonical index/manifest;
- a shared reusable tool/module;
- a reviewed corpus;
- another repository better suited to the mature artifact.

Preserve source links and review status when promoting.
