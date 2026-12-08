# Changelog

Completed portfolio updates and deployment verification. Dates are in UTC.

## 2026-12-08 — Development statuses and Ripple live site

- Changed Neuron and Nexus from “Planned” to “In development” on the website
  and GitHub profile README. Removed “Planned” prefixes from their descriptions
  and stack labels while retaining in-progress wording for product goals.
- Added Ripple's verified [live site](https://aaryan-mk7.github.io/Ripple/) and
  availability badge to the profile README, matching the other project links.
- Identified the Ripple deployment as documentation and setup guides, not a
  hosted workbench. Ripple's project entry remains free of a development label.
- Removed the developer-infrastructure sentence from the website introduction.

## 2026-12-08 — Project diagrams and README consistency

- Replaced the Ripple, Crimson, Bridge, and Ticketjack illustrations with
  architecture-style concept diagrams consistent with Neuron and Nexus.
- Updated each illustration's caption and Ripple's initial caption. Existing
  project links, descriptions, and the featured Ripple preview are preserved.
- Removed Ripple's remaining “In development” label from the separate GitHub
  profile README to match the website.
- Clarified that project status labels are optional in the maintenance guide.

## 2026-12-08 — Ripple status

- Removed the “In development” label from Ripple's featured introduction and
  project panel on the portfolio website.
- Preserved Ripple's description, repository link, and featured placement.
  Other project statuses are unchanged.

## 2026-12-08 — Repository links

- Created public repositories for [Neuron](https://github.com/Aaryan-MK7/Neuron)
  and [Nexus](https://github.com/Aaryan-MK7/Nexus) on 2026-12-08.
- Added repository links to both website project panels and the GitHub profile
  README.
- Retained the planned-product status: repository creation does not imply an
  implemented or released product.

## 2026-12-08 — Neuron and Nexus portfolio update

### Added

- Neuron: intelligent, observable AI inference infrastructure, with a description
  covering inference runtimes, request routing, latency, throughput, cache reuse,
  and GPU telemetry.
- Nexus: personal distributed computing infrastructure, with a description
  covering trusted-machine clusters, resource-aware scheduling, independent task
  execution, failure recovery, and distributed observability.
- Distinct concept diagrams, captions, categories, planned technology stacks,
  and direct project anchors for Neuron and Nexus.

### Changed

- Removed Packet from the website and GitHub profile README.
- Kept Ripple featured and made it the initially selected project, with its
  diagram, caption, category, and counter aligned.
- Updated project numbering and counts to six: Ripple, Neuron, Nexus, Crimson,
  Bridge, and Ticketjack.
- Updated the introduction, page description, and biography to emphasize
  developer infrastructure, AI inference, and distributed computing.
- Updated the separate GitHub profile README with the same infrastructure focus,
  the combined Neuron/Switchyard direction, Nexus-first implementation priority,
  and the intended independence of both products. Preserved newer upstream
  README edits, including the existing BlackBox removal.

Neuron and Nexus are presented as **planned standalone, open-source products**,
not released software. Their listed capabilities and stacks describe intended
work; no benchmark results or completed implementations are claimed. Neither
entry included a repository link in this initial publication because no
repository was available to link at that time.

### Published

- Portfolio commit:
  [`33633d3`](https://github.com/Aaryan-MK7/AaryanMk-profile/commit/33633d37d60cfae25cac5a582b5245712135196e).
- Coordinated profile README commit:
  [`fe80e9f`](https://github.com/Aaryan-MK7/Aaryan-MK7/commit/fe80e9f6eed96a8272708ee2a74505ab56d2409c).
- [Validation and GitHub Pages deployment](https://github.com/Aaryan-MK7/AaryanMk-profile/actions/runs/47955444010)
  completed successfully. The live HTML and published profile README were
  compared with their committed versions.

### Verified

- HTML structure, unique IDs, internal fragment targets, résumé presence,
  project/artwork matching, numbering, JavaScript syntax, and whitespace checks.
- Live Chrome rendering and project interactions at viewport widths of 1440,
  390, and 320 pixels, with reduced motion enabled.
- All six project panels synchronized their diagrams, captions, categories, and
  counters. The featured Ripple link and Neuron/Nexus deep links worked.
- Ripple, Crimson, Bridge, and Ticketjack repository links returned HTTP 200.
- No horizontal page overflow, overflowing project descriptions, clipped SVG
  labels, JavaScript exceptions, or HTTP asset errors were detected in these
  checks. Desktop and mobile screenshots were visually inspected.
- Packet and BlackBox were absent from the published website and profile README.

These were one-off verification checks, not additions to the CI test suite.
Mobile viewport testing used desktop Chrome; it does not establish Safari,
physical-device, audio-playback, or full accessibility compatibility.

## 2026-12-05 — BlackBox removal

- Removed the BlackBox project entry, repository link, and concept diagram.
- Renumbered the five remaining projects and updated the displayed counts.
- Made the interactive project counter derive its total from the project list.
- Published commit
  [`4af755d`](https://github.com/Aaryan-MK7/AaryanMk-profile/commit/4af755d6b17a56e22e6af4ab96e38388e62989a3).
  After an initial Pages failure and a duplicate-artifact error on retry, a
  [fresh deployment run](https://github.com/Aaryan-MK7/AaryanMk-profile/actions/runs/47519840335)
  succeeded. The live site returned HTTP 200 with five projects and no BlackBox
  references.
