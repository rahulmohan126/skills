# Skills

A collection of [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) for Claude Code, packaged as a plugin marketplace so you can install just the ones you want.

## Install

Add this repo as a marketplace, then install any skill by name:

```
/plugin marketplace add rahulmohan126/skills
/plugin install prod-readiness@rahul-skills
/plugin install execution-protocol@rahul-skills
/plugin install canon@rahul-skills
/plugin install canon-unslop@rahul-skills
```

Or from a terminal:

```bash
claude plugin marketplace add rahulmohan126/skills
claude plugin install prod-readiness@rahul-skills
claude plugin install execution-protocol@rahul-skills
claude plugin install canon@rahul-skills
claude plugin install canon-unslop@rahul-skills
```

`canon-unslop` runs two other skills, so install `canon` with it, along with [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky:

```bash
claude plugin install unslop --marketplace heydamir/unslop
```

You only need to install a skill once: it then works in every repo on your computer. Run `/reload-plugins` in any session that was already open.

Once installed, skills trigger on their own when a request matches. You can also ask for one by name.

### Share a skill through a repo

To turn a skill on for everyone who works in a repo, run this from its root folder and commit `.claude/settings.json`:

```bash
claude plugin install <skill-name>@rahul-skills --scope project
```

Each teammate then adds the marketplace and runs the same install command once in their own copy.

### Update

```bash
claude plugin marketplace update rahul-skills
claude plugin update <skill-name>@rahul-skills
```

Then start a new session to use the new version.

## Available skills

| Skill | What it does |
|---|---|
| [prod-readiness](skills/prod-readiness/) | Checks whether a React app (Next.js, Astro, Vite) is ready for production. Runs ~50 launch, SEO and security checks against the source and, optionally, a live URL. Writes a pass/fail report with evidence and offers to apply fixes. |
| [execution-protocol](skills/execution-protocol/) | A plan → tests → implement → verify loop for building features and fixing bugs. Writes a behavior-level plan with testable success criteria, writes tests from the plan before any implementation, then implements and loops until everything passes. Complex plans split test writing and implementation across separate subagents. |
| [canon](skills/canon/) | Rebuilds a page, module, or flow from your project's bible, the document that says what the product is for and what belongs on screen. Writes a brief from the bible before studying the current screen, traces every element against it, and waits for your approval before it rebuilds. The result has to make sense to someone new within five seconds. |
| [canon-unslop](skills/canon-unslop/) | Runs canon, then unslop, on the same screen: canon settles what belongs on it, then unslop fixes how it looks. Checks every state after each step, and stops for your approval before rebuilding and again before polishing. Needs both skills installed. |

<!-- Add a row here for each new skill. -->

## Repo layout

```
.
├── .claude-plugin/
│   └── marketplace.json     # one plugin entry per skill
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md         # frontmatter (name, description) + instructions
│       ├── references/      # docs the skill loads when it needs them
│       ├── scripts/         # helper scripts the skill runs
│       ├── assets/          # templates the skill copies into a project
│       └── evals/           # test cases (claude plugin eval format)
```

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md`. The folder name must match the `name` in its frontmatter.
2. Add an entry to `plugins` in `.claude-plugin/marketplace.json`:
   ```json
   {
     "name": "<skill-name>",
     "description": "One line on what it does.",
     "version": "0.1.0",
     "source": "./",
     "strict": false,
     "skills": ["./skills/<skill-name>"]
   }
   ```
3. Add a row to the table above.
4. Validate: `claude plugin validate .`

Each skill is its own plugin, so people can install them one at a time. To try a skill locally before publishing, symlink it into your personal skills folder:

```bash
ln -s "$PWD/skills/<skill-name>" ~/.claude/skills/<skill-name>
```

Edits to a linked skill take effect without publishing. Remove the link before you install the plugin, or the skill shows up twice:

```bash
rm ~/.claude/skills/<skill-name>
```

## Changing a skill

1. Edit the files in `skills/<skill-name>/`.
2. Raise its `version` in `.claude-plugin/marketplace.json`. Installed copies only update when the version changes.
3. Validate with `claude plugin validate .`, then push to `main`.
4. [Update](#update) your own copy.

## Testing

Skills with an `evals/` folder can be tested with and without the skill. Run this from the skill's folder:

```bash
claude plugin eval . --allow-tools Write,Edit,Bash --scaffold
```

These are real, billed model runs.
