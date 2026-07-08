# CLAUDE.md

This file is the knowledge base for this Instruqt track repository. It is the primary
authority for repository-specific conventions, patterns, gotchas, and standards. It is
a knowledge base, not a configuration file — no feature flags or runtime settings.

It grows over time: new guidance is added through the Knowledge Review at the end of
each track build (with explicit approval), or by direct edits.

## Repository Overview

<!-- Describe this repository: who owns it, what kinds of tracks it contains,
     and any organizational context a contributor should know. -->

## Track Structure

Every track is a top-level directory following the standard Instruqt layout:

    track-name/
    ├── track.yml              # Track metadata (title, description, timing)
    ├── config.yml             # Sandbox infrastructure definition
    ├── track_scripts/         # Track-level lifecycle scripts (optional)
    │   ├── setup-<hostname>
    │   └── cleanup-<hostname>
    ├── 01-challenge-name/     # Numbered challenge directories
    │   ├── assignment.md      # Instructions (YAML frontmatter + Markdown body)
    │   ├── setup-<hostname>   # Per-challenge setup (optional)
    │   ├── check-<hostname>   # Validation script (exit 0 = pass)
    │   ├── solve-<hostname>   # Auto-solve script (optional)
    │   └── cleanup-<hostname> # Per-challenge cleanup (optional)
    └── assets/                # Images and media referenced in assignments

Reference: https://docs.instruqt.com/

## Conventions

<!-- Repository-specific conventions live here and grow over time. Examples of what
     belongs: script headers and error-handling style, naming rules, preferred base
     images, tab layout defaults, timing defaults. -->

## Promoted Standards

<!-- Advisory authoring standards promoted to required (blocking) for this repository.
     List each promoted standard explicitly. Empty means no promotions. -->

## Known Gotchas

<!-- Hard-won platform and tooling gotchas that apply across tracks. -->

## Track Memory Skeleton

Each track under construction carries a `MEMORY.md` — its implementation log. Seed new
track folders with this skeleton:

    # MEMORY — <track-name>

    Status: Discovery            <!-- Discovery → Build → Live -->
    Working name: <working-name>
    Final slug: (TBD)

    ## Track Concept

    ## Research Notes

    ## Design Decisions

    ## Open Questions

    ## Session History

    ## Deferred Work

    ## Track Architecture Notes
