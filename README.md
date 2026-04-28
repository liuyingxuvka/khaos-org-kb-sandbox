# Khaos Brain Organization KB Sandbox

<!-- README HERO START -->
<p align="center">
  <img src="./assets/readme-hero/hero.png" alt="Khaos Brain Organization KB Sandbox concept hero image" width="100%" />
</p>

<p align="center">
  <strong>A private organization sandbox for testing shareable Khaos Brain knowledge without private history leaks.</strong>
</p>
<!-- README HERO END -->

This private repository is a sandbox for testing Khaos Brain organization mode.

It intentionally contains only organization-shareable knowledge:

- public model cards;
- reusable engineering and Codex workflow heuristics;
- sanitized candidate cards;
- demo Skill registry records.

Knowledge exchange uses the current `kb/main` / `kb/imports` layout:

- `kb/imports` is the incoming lane for uploaded proposals.
- `kb/main` is the reviewed exchange surface that local machines read from.

It must not contain private preference cards, credentials, local machine paths,
customer secrets, or raw unsanitized observations.
