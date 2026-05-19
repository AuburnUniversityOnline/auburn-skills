# AU-Stack

A shared collection of **AI skill bundles** for Auburn University Online — reusable instruction packs that give any AI assistant (Claude, ChatGPT, Codex, etc.) Auburn-specific knowledge, brand standards, and document templates so that anyone at Auburn can produce on-brand, accessible, and consistent work without re-inventing the formatting every time.

AU-Stack is intended as a **community resource** for Auburn faculty, instructional designers, and staff. Skills here should be useful to the broader Auburn community — not personal one-offs.

## Why this is useful

- **Save time.** Instead of writing a 30-section syllabus or a branded report from scratch every time, install the relevant skill and ask once. What used to be hours of finding templates, copying boilerplate, and formatting becomes a few minutes of conversation.
- **Stay on-brand automatically.** Auburn Navy, Auburn Orange, Avenir Next LT Pro typography, the official letterhead and War Eagle footer — every output matches Auburn's brand standards without anyone having to remember the hex codes or hunt down the right template file.
- **Stay compliant.** The verbatim Provost-approved SB 129 / Act 2024-34 statement, the ADA / Office of Accessibility language, the Title IX statement, the 10 ADA 2025 transcript rules — they ship inside the skill, word-for-word. You can't accidentally paraphrase legal or policy language and create a compliance issue.
- **One source of truth.** When Auburn updates a policy, the skill maintainer edits one file and rebuilds the archive. Everyone who uses the skill gets the new language on their next run — no chasing down stale templates across departments.
- **Works wherever you work.** The same `.skill` file runs in Claude.ai, Claude Code, and (with a couple of extra steps) ChatGPT, Codex, Cursor, or any CLI assistant — see below. You're not locked into one AI tool.
- **Reusable across teams.** One person at Auburn builds it; every faculty member, instructional designer, and staffer at Auburn benefits. That's the point of putting these here instead of keeping them as personal prompts.

## Available Skills

### `auburn-docx`
Creates branded Auburn University Word documents with the official letterhead, War Eagle footer, Auburn Navy / Auburn Orange color palette, and Avenir Next LT Pro typography. Use it for reports, memos, proposals, letters, and any professional documentation that should follow Auburn's brand guidelines.

### `auburn-pptx`
Generates Auburn University PowerPoint presentations using the official "NEW AUBURN" theme with 36 pre-built slide layouts. Supports title slides, content layouts, quotes, stats, charts, tables, timelines, and closing slides — all in the official Auburn palette and typography.

### `ada-transcript-docx`
An all-in-one skill that converts a raw video transcript into an ADA 2025-compliant Word document using the Auburn Online / ADMH branded template. Applies all 10 ADA formatting rules (speaker labels, sound cues, audio descriptions, non-English language tagging, etc.) and outputs a finished, accessible `.docx`.

### `brainstorming`
A workflow skill that turns rough ideas into clear, written design documents through one-question-at-a-time dialogue. Auto-detects whether the work is a **code/technical project** (feature, script, agent, integration) or a **content/instructional project** (course, workshop, handout, campaign, new skill) and adapts its design template accordingly. Enforces a hard "design first, deliverable second" rule — no code, slides, Canvas pages, or documents get produced until you've reviewed and approved the design. Pairs naturally with `auburn-docx` and `auburn-pptx` for converting an approved design into a branded Word file or deck. Use it before starting any substantive build, write-up, or planning effort — even ones that feel "too simple to need a design."

**Typical flow:** you describe the rough idea → the skill asks a handful of clarifying questions one at a time → proposes 2–3 alternative approaches with trade-offs → walks through the design in sections and confirms each one → outputs a markdown design doc you can save, share, or hand to another skill for implementation.

## Using these skills

Each skill is distributed as a `.skill` file (a zip archive containing `SKILL.md` plus reference and asset files). The same archive works across multiple AI platforms — pick the one you use.

### Claude.ai (web / desktop) — native support

1. Download the relevant `.skill` file from this repository.
2. In Claude.ai, go to **Settings → Capabilities → Skills** (or the Skills section of your workspace), upload the `.skill` file, and enable it.
3. Trigger it in any conversation by stating the task — e.g. "Create an Auburn-branded report on …" or "Format this video transcript for ADA compliance."

### Claude Code (CLI) — native support

```bash
# Per-user (available in all your projects):
mkdir -p ~/.claude/skills && cp <skill>.skill ~/.claude/skills/
unzip -o ~/.claude/skills/<skill>.skill -d ~/.claude/skills/<skill-name>/

# Or per-project (only in this repo): drop the unpacked skill folder into .claude/skills/
```

Claude Code auto-loads the `SKILL.md` and triggers it on matching phrases.

### ChatGPT (web) — manual load

ChatGPT doesn't have a `.skill` installer, but the bundle is just markdown. Two options:

- **Projects (recommended):** create a Project, unzip the `.skill`, and upload `SKILL.md` plus everything in `references/` and `assets/` as project files. Add a one-line custom instruction: *"When the user asks for [skill purpose], follow SKILL.md."*
- **Per-conversation:** unzip the `.skill`, paste the contents of `SKILL.md` into the chat as your first message ("Use the workflow below…"), and attach the reference files when needed.

### Codex (OpenAI CLI) and other CLI tools

Most CLI assistants accept either a system prompt file or a project-level instruction file. Unzip the `.skill` archive into your working directory and:

- **Codex / `gpt` CLI:** point the assistant at `SKILL.md` as a system prompt or project context file.
- **Cursor / Windsurf / similar IDE assistants:** drop the unpacked folder into the project; reference `SKILL.md` in `.cursor/rules` or the equivalent project-rules file.
- **Generic LLM API:** use `SKILL.md` as the system prompt and `references/*.md` as retrieved context when the relevant section is needed.

### What's inside a `.skill`

```
<skill-name>/
├── SKILL.md          # the instruction file — triggers, workflow, rules
├── references/       # verbatim source-of-truth files the AI consults on demand
└── assets/           # templates, logos, source documents the skill produces from
```

`SKILL.md` is the entry point. It tells the AI when to fire, what to ask the user, what reference files to load, and what to output. Read it to understand exactly what the skill does.

## Repository Structure

```
.
├── auburn-docx.skill            # Auburn Word document template
├── auburn-pptx.skill            # Auburn PowerPoint template
├── ada-transcript-docx.skill    # ADA 2025 transcript generator
├── brainstorming.skill          # Idea-to-design workflow (code or project mode)
├── CONTRIBUTING.md              # How to contribute a new skill
└── README.md
```

## Contributing

We welcome contributions from anyone at Auburn. Skills here should be **reusable across teams** and reflect official Auburn standards (branding, accessibility, academic policy, etc.). See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines, the skill template, and the review process.

## License

Materials, logos, fonts, and templates are property of Auburn University and are provided for use within Auburn University Online. Do not redistribute Auburn brand assets outside the university without permission from the Office of Communications and Marketing.

## Maintainers

Maintained by Auburn University Online.

- Mazin Salim — [mzm0397@auburn.edu](mailto:mzm0397@auburn.edu)

For questions, open an issue in this repository.
