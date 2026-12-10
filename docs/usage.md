# Usage and installation

The skill is a portable directory of instructions and knowledge. It does not contain a standalone graphic editor, model, image generation API or publishing integration.

## Use by repository URL

Give an agent the repository URL alongside your source graphic or brief. For example:

```text
Redesign this graphic for Instagram using https://github.com/petuja-Systems/graphic-design-skill.
```

The agent should retrieve [SKILL.md](../SKILL.md) and the relevant linked files from a consistent repository revision. It should not rely on a repository summary, search snippet or memory of earlier versions. If retrieval fails, provide the directory as described below, or explain that the skill could not be consulted. Do not claim URL-based activation without actual access.

## Use as a local Agent Skill

The repository follows the [Agent Skills directory and frontmatter specification](https://agentskills.io/specification). Support and installation paths vary by agent.

1. Obtain the entire repository directory at your chosen revision, e.g.:

   ```sh
   git clone https://github.com/petuja-Systems/graphic-design-skill.git
   ```

   If downloading a source archive, extract it and name the skill directory `graphic-design-skill`.
2. Install or register that directory using the instructions of your own agent, or give the agent access to the folder and instruct it to read `SKILL.md`.
3. Keep the directory structure intact: the entry point links to modular knowledge, workflows, platform requirements and QA.
4. Invoke the skill by name or ask for a design using the local directory. For reproducible work, choose a specific commit or release and record the revision.

Do not install only the entry file; its relative references need the rest of the repository. Review instructions from any third-party skill before using it. No specific model, vendor, API key, executable script or external dependency is mandatory for loading this skill. Actual graphic production depends on the agent's capabilities.

## Tell the agent what you need, only when necessary

Provide a source poster or factual brief, requested changes, logo/assets and any constraints that matter. The user need not specify a visual style, category or workflow. Examples:

- Create a static announcement from this brief.
- Correct only the time on this design.
- Create a story version of this poster, retaining its identity.
- Use this original logo and preserve the event information.
- Create the feed graphic at 4:5 for API-compatible delivery.

See [examples](../examples/README.md) for fictional prompts. The default is one final graphic in the native 3:4 feed profile; [Instagram requirements](../platforms/instagram/README.md) cover other placements.

## Capabilities and expected result

| Available capabilities | Expected behavior |
| --- | --- |
| Image generation or editing | Use it where fit, inspect the actual result; do not assume generated facts or logos are exact. |
| Deterministic composition/rendering | Build exact typography and layout, with original authorized imagery if useful. |
| Both | Choose or combine routes for the brief, not for a predetermined style. |
| No research | Use supplied facts, disclose material verification limits, ask about unresolved critical facts. |
| No image inspection or export | Perform available checks and disclose the missing critical evidence; do not call an unchecked graphic ready. |
| No graphical production | Offer an honest editable alternative or production brief if feasible; a prompt is not a finished graphic. |

See the [adaptive production guidance](../workflows/production/README.md). File access and the ability to render an artifact are required for an actual reviewed graphic. No public compatibility matrix is claimed at beta launch.

Users remain responsible for deciding whether the graphic is suitable for the intended publication. Never publish or transfer source assets externally merely because the skill is invoked.
