# ![Graphic Design Skill — Better graphics from the AI you already use.](assets/branding/graphic-design-skill-social-preview.png)

A free, open-source, provider-neutral skill for creating and redesigning static graphics, maintained by **petuja Systems**. Built for Instagram first.

[![Version](https://img.shields.io/badge/beta-0.7.0-2563eb)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-Apache%202.0-2563eb)](LICENSE)
[![Scope](https://img.shields.io/badge/platform-Instagram-687586)](platforms/instagram/README.md)

> Standardize the design process, not the design itself.
>
> Design for Instagram, not merely resize for Instagram.

## Why this exists

AI-generated posters often look interchangeable: too many effects, competing headlines, generic imagery and sometimes inaccurate text. If someone would already use AI to make a graphic, this skill gives their agent a better process: understand the message, research relevant context, choose an intentional visual direction, produce a graphic and check what was actually created.

It is **not a replacement for professional designers**, an image generator, or a collection of rigid templates. It is an attempt to make everyday AI-assisted design more considered, useful and varied. A simple, clear poster can stand out without being elaborate. An expressive or richly detailed poster can be equally effective when the occasion calls for it.

## Quick start

1. Open an agent that can access repository files and create or render images.
2. Attach an existing poster, or describe the graphic you need.
3. Ask:

```text
Redesign this poster using https://github.com/petuja-Systems/graphic-design-skill.
```

That's it. The agent should read [SKILL.md](SKILL.md), use the relevant linked knowledge and workflows, choose an appropriate direction, and deliver an actual graphic when its capabilities allow. It should ask only when missing or contradictory information really blocks a reliable result.

No prompt engineering, account with this project, or dedicated app is required. If the agent cannot retrieve repository files, [use a local copy or install the skill](docs/usage.md). URL invocation depends on the agent's available access and instruction-following; it is not guaranteed to activate automatically.

## What you can do

| Task | Example |
| --- | --- |
| **Create** | Create an Instagram announcement from a brief. |
| **Redesign** | Give an existing event poster a new visual treatment while preserving its facts. |
| **Refine** | Correct a time or improve readability without unnecessarily changing the approved design. |
| **Adapt** | Recompose a feed graphic into a story while retaining its visual identity. |

The same skill works with image generation, exact programmatic or editor-based composition, authorized imagery, or a combination. The method is selected for your request, not for a predefined aesthetic.

### Instagram profiles

| Placement | Default export |
| --- | --- |
| Native feed portrait | **1080 × 1440 · 3:4** |
| API-compatible feed portrait | 1080 × 1350 · 4:5 |
| Square feed (on request) | 1080 × 1080 · 1:1 |
| Story | 1080 × 1920 · 9:16 |

See the [platform profile](platforms/instagram/README.md) for all supported ratios, delivery-route differences, preview models and export requirements. If you ask for a different explicit supported format, it takes precedence over the default.

## What's inside

| | |
| --- | --- |
| [Design knowledge](knowledge/README.md) | Typography, composition, hierarchy, color, imagery, accessibility, branding and art direction |
| [Context and research](context/README.md) | Verify facts, identify communication goals, distinguish evidence from assumptions |
| [Event categories](categories/README.md) | 15 non-exclusive categories and a notice override |
| [Audience profiles](audiences/README.md) | 16 combinable need profiles, not demographic style presets |
| [Visual directions](styles/README.md) | 20 adaptable approaches, not templates |
| [Adaptive workflows](workflows/README.md) | Four task modes, proportionate reasoning and four production routes |
| [Quality assurance](quality/README.md) | 12 general artifact gates, evidence, optional rubric and revision |
| [Anti-patterns](anti-patterns/README.md) | 30 contextual diagnoses with remedies and valid exceptions |
| [Evaluation](evals/README.md) | Practical observations, limits and future comparisons |

The core knowledge is platform-independent. Instagram is the initial supported platform; other placements may be added later. Read the [design source register](knowledge/sources.md), [context evidence](context/sources.md), [workflow evidence](workflows/sources.md) and [QA evidence](quality/sources.md) for the basis and scope of the guidance.

## Beta status and limitations

**v0.7.0 — initial beta.** An [initial real-world smoke test](evals/initial-smoke-test.md) produced a format-correct, readable redesign and showed useful handling of contradictory source information. It was one limited observation, not an independent benchmark, a professional-quality guarantee or evidence of support across all agents.

The skill needs an agent capable of reading its files. The available tools determine whether it can browse sources, inspect an upload, generate imagery, render exact text, inspect the final result and deliver files. Check the actual result before publishing. The skill does not publish posts, schedule content, or replace a human's approval of facts, rights and identity.

## Contribute

Feedback is valuable, especially concrete examples of what went wrong, what improved, and what an ordinary prompt did differently. Please anonymize real tasks and avoid uploading confidential or unlicensed artwork or contact information.

- [Usage and installation](docs/usage.md)
- [Contributing guidelines](CONTRIBUTING.md)
- [Text-only usage examples](examples/README.md)
- [Roadmap](docs/roadmap.md)
- [Changelog](CHANGELOG.md)

The project deliberately includes no third-party visual reference assets. Future contributions of visual examples must document rights and be explicitly accepted.

## License

[Apache License 2.0](LICENSE) · Maintained by **petuja Systems**.

Independent project; not affiliated with Instagram.
