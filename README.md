# Graphic Design Skill

An open-source graphic design skill for AI agents, maintained by petuja Systems. It combines contextual research, professional art direction, design knowledge and iterative quality assurance to create, redesign and adapt static graphics.

## Design philosophy

> **Standardize the design process, not the design itself.**
>
> **Design for Instagram, not merely resize for Instagram.**

The first supported platform is Instagram. The underlying design knowledge and workflows are intentionally platform-independent.

## Quick start

Attach an existing graphic (or describe a new one) to an agent that can access this repository, then ask:

> Redesign this graphic using https://github.com/petuja-Systems/graphic-design-skill.

By default, the skill selects an appropriate design direction autonomously and produces a 3:4 Instagram feed graphic for native-app delivery. For explicitly API-compatible feed delivery, the default is 4:5; stories use 9:16. Optionally specify a format, mode, brand constraints or intended audience, for example:

> Use https://github.com/petuja-Systems/graphic-design-skill to redesign this poster for an Instagram feed post and story.

Agents should start with [SKILL.md](SKILL.md), and follow its linked instructions from the same repository revision. Agents that support installable skills can load the repository directory as a skill according to their own installation mechanism. No installation or separate service is required for URL-based use when the agent can retrieve the files.

## Scope

- Static Instagram feed graphics and stories, including event announcements, community notices and informational graphics.
- Creation, redesign, targeted refinement and format adaptation.
- Context-sensitive style selection, factual verification, mobile readability and revision.
- No publishing, social media management, print production, animation or video.

The skill is designed for any capable agent. Access to repository files, image inspection, web research and image production varies by environment. Generative imagery is optional; deterministic graphic rendering is an alternative. An agent without suitable production capabilities must explain the limitation rather than pretend to deliver a finished graphic.

## Project structure

| Area | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Canonical execution instructions |
| [AGENTS.md](AGENTS.md) | Repository entry point and maintainer conventions |
| [knowledge/](knowledge/README.md) | Platform-independent design knowledge |
| [platforms/](platforms/README.md) | Platform-specific specifications |
| [workflows/](workflows/README.md) | Four adaptive task modes, reasoning depth and capability-aware production |
| [context/](context/README.md) | Research, evidence, audience-aware concept selection |
| [categories/](categories/README.md) | 15 non-exclusive event categories and notice override |
| [audiences/](audiences/README.md) | 16 independent, combinable audience need profiles |
| [styles/](styles/README.md) | 20 adaptable visual directions, not templates |
| [anti-patterns/](anti-patterns/README.md) | 30 contextual diagnoses, remedies and valid exceptions |
| [quality/](quality/README.md) | Artifact gates, evidence, optional rubric, severity and revision |
| [references/](references/README.md) | Optional curated visual references |
| [examples/](examples/README.md) | Documented examples |
| [evals/](evals/README.md) | Evaluation methodology |
| [scripts/](scripts/README.md) | Optional deterministic tooling |

## Status

Early development (M7 initial practical validation). The core workflow, evidence-informed design modules, dated Instagram platform profile and context routing are defined. The context layer separates occasion, audience needs and aesthetic decisions, with a [supplementary evidence register](context/sources.md). The [adaptive workflows](workflows/README.md) now separate task intent, reasoning depth and production method, favor direct execution for simple work and expand selectively for complex tasks. The [QA framework](quality/README.md) and [diagnostic catalog](anti-patterns/README.md) distinguish critical requirements, material communication issues, minor defects and taste; review the final artifact and revise only with purpose. A limited [initial practical validation](evals/initial-smoke-test.md) has been documented. Broader real-output, baseline and cross-agent evaluation remains ongoing; a pre-1.0 beta is planned. The [Instagram profile](platforms/instagram/README.md) distinguishes native app, publishing API and approximate preview models. See the [design source register](knowledge/sources.md) for research, professional literature, standards and their limitations. See the [roadmap](docs/roadmap.md). No compatibility or output quality benchmark is claimed yet.

## License and contributions

[Apache License 2.0](LICENSE). See [CONTRIBUTING.md](CONTRIBUTING.md). Third-party assets are not included in the initial version and must retain their own documented licenses if accepted in the future.

Independent project by petuja Systems; not affiliated with Instagram.
