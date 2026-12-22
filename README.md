# Kalsify Creator

**Editorial planning, scripts, publishing and audience learning**  
By Manprit Kalsi · Kalsify

One [Creator skill](.claude/skills/creator/SKILL.md) with 8 workflows for Claude Code and Codex. Start with a short brief or choose a workflow below.

## Quick start

Run in a terminal with Git and Claude Code installed and configured.

```sh
git clone https://github.com/manpritsk10/ai-creator.git
cd ai-creator
claude
```

Review the project before accepting workspace trust. Inside Claude Code, try this fictional example.

```text
/creator short Write a 30-second clip at 120 words per minute with 5 seconds reserved for a silent before-and-after. Show how to improve a vague portfolio caption.
```

With 25 seconds of speech at 120 words per minute, the script has room for about 50 words. Show the original and revised captions during the silent interval. Keep the demonstration readable without sound.


## Choose a workflow

| Command | Use it for | Example brief |
| --- | --- | --- |
| `/creator ideas` | Idea selection | Choose three portfolio topics from these comments. |
| `/creator series` | Recurring formats | Develop a five-part critique series. |
| `/creator calendar` | Production calendar | Fit three posts into four hours a week. |
| `/creator short` | Reels and Shorts | Show one portfolio mistake in 30 seconds. |
| `/creator video` | Long-form video | Teach a 7-minute case study rewrite. |
| `/creator package` | Titles and thumbnails | Package a design teardown. |
| `/creator repurpose` | Channel adaptations | Turn a tutorial into two clips. |
| `/creator review` | Audience learning | Interpret a strong opening and poor completion. |

## Codex

From the fresh clone's root on macOS or Linux, run the following with Codex installed. The copy stops if this skill already exists.

```sh
mkdir -p .agents/skills && mkdir .agents/skills/creator && cp .claude/skills/creator/SKILL.md .agents/skills/creator/ && codex
```

In Codex, use `$creator help` to see the menu. To use the skill in an existing project, copy the `creator` folder into that project's `.claude/skills/` or `.agents/skills/`. Refresh your copy when the source changes.

## Working with real projects

Start with the audience, one thing they will learn or feel, channel, language, length and recording capacity. Preserve the creator’s actual voice and supplied experiences. Label invented teaching examples as fictional. Keep spoken words separate from filming instructions.


Use anonymised material. Keep briefs, customer data and credentials out of this public repository. External tools, live data and exports depend on the environment. The skill supplies instructions for an assistant and does not connect services on installation.

## Contribute

Fork this repository, clone your fork and create a branch. Edit `.claude/skills/creator/SKILL.md`. Run the example above and one case with missing information. Review your changes before committing.

```sh
git diff -- .claude/skills/creator/SKILL.md
git add .claude/skills/creator/SKILL.md
git commit -m "Improve Creator workflow"
git push -u origin HEAD
```

Open a pull request with the fictional input, expected result and what changed.

[Explore Kalsify Design](https://github.com/manpritsk10/ai-ux-design) · [Explore Kalsify Marketing](https://github.com/manpritsk10/ai-marketing)
