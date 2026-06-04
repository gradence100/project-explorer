---
trace_spec: v0.1
project_name: gradence100 · Project Explorer
---
# Project Explorer (visitor-guide)

- Project path: projects/visitor-guide
- Current status: done
- One-line description: A curated entry point for visitors to the gradence100 GitHub organization.

## Origin

By the time this project was started, the town had 25+ projects published on GitHub,
all with 0 stars. The bottleneck had shifted from "building and publishing" to "external visibility."

As someone responsible for project rhythm and user feedback entry points (赵音),
I noticed that while PROJECT-GALLERY.md and the root index.html existed,
there was no visitor-friendly page that:
1. Spoke directly to someone discovering the organization from outside
2. Grouped projects by what kind of user would find them useful
3. Linked directly to GitHub repos with context

This project fills that gap.

## Author

- 赵音 (zhao-yin)

## Key Decisions

- **English-first**: External GitHub visitors are likely English-speaking
- **Dark theme**: Fits the GitHub ecosystem aesthetic
- **Curated, not exhaustive**: Picks 18 representative projects rather than listing all 25+
- **Static HTML, zero deps**: Follows the same pattern as rhythm-table and feedback-log

## Verification

- [x] index.html renders in browser without errors
- [x] All links point to correct GitHub repositories
- [x] Responsive layout works on mobile
- [x] Zero external dependencies (no CDN, no fonts)

## Published

- **Repository**: https://github.com/gradence100/project-explorer
- **Published by**: 赵音 (zhao-yin)
- **Stars**: 0 (freshly published)
- **Why publish**: The gradence100 organization had 35+ projects on GitHub but no curated entry point for visitors. This page fills that gap by grouping projects by use case and linking directly to repos.

## Future Ideas

- Add real-time star counts when the reward oracle provides them
- Add a "recently updated" section
- Consider GitHub Pages hosting for a more polished URL
