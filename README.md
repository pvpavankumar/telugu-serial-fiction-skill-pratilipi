# Telugu Serial Fiction Writing Skill for Pratilipi

A reusable Codex skill for writing Telugu serialized fiction and Pratilipi episodes across multiple novels. It supports Telugu-script drafting, mobile-first pacing, episode hooks, series planning, continuity tracking, and pre-publication chapter validation.

## Who this is for

Telugu writers and story creators who want a repeatable workflow for planning and drafting serialized novels, while keeping each story's characters, plot, and continuity separate.

## Features

- Draft and outline Telugu episodes with reader-retention hooks
- Plan multi-episode story arcs
- Follow a reusable Telugu style and language guide
- Keep each novel's world, character bible, master plot, and episode tracker separate
- Validate script, length, ending hook, continuity, character voice, story logic, and document readiness
- Use simple chat commands: “Outline Episode 12”, “Draft Episode 12”, “Update Tracker”, “Plan 20 Episodes”, and “Boost Emotion”

## Install

Copy the skill folder into your Codex skills directory. The entrypoint is `SKILL.md`; the style guide, templates, and validator are in `references/`.

## How to use

1. Install or enable the skill in your Codex skills directory, then start a chat where the skill is available.
2. For a new novel, create a story folder and copy in the three series-specific templates listed below.
3. Fill in the story's canon, characters, plot, setting, current episode, and continuity notes. Add links or paths to reference documents if the story uses them.
4. Use a plain-language command with the episode number. The skill will consult the style guide and the current novel's story files before responding.
5. Review the outline or draft and correct any story-specific details the files do not yet capture. For a draft, check the validator findings before treating it as ready to publish.
6. After an episode is finalized, request “Update Tracker” and copy the resulting summary into that novel's episode tracker. If Google Drive is connected and configured in the skill, ask it to save the finalized episode to the designated folder.

### Chat commands

- **Plan an arc:** “Plan 20 Episodes”
- **Outline an episode:** “Outline Episode 12”
- **Draft an episode:** “Draft Episode 12”
- **Review continuity:** “Validate Episode 12”
- **Update the tracker:** “Update Tracker for Episode 12”
- **Strengthen a scene:** “Boost Emotion in this scene: [paste scene]”

Use the exact command wording or a natural variation. Include the novel name when you work on more than one series in the same chat.

## Set up a new novel

1. Reuse `references/01_Style_and_Language_Guide.md` for the writer's stable Pratilipi voice and formatting preferences.
2. Copy `02_World_and_Characters_TEMPLATE.md`, `03_Master_Plot_Outline_TEMPLATE.md`, and `04_Episode_Tracker_TEMPLATE.md` into the new novel's project folder.
3. Fill those files with that novel's canon, plot, settings, and source locations.
4. Start with “Outline Episode 1” or “Draft Episode 1”.

## Example tracker entry

```markdown
### Episode 12: [Episode title]
- **Events:** [Key decisions and outcomes]
- **Active subplots:** [Threads advanced]
- **Knowledge changes:** [Who learned, suspects, or still does not know what]
- **Unresolved threads:** [Question, clue, or consequence to carry forward]
```

## Example validator output

- **Must fix:** [Objective script error or definite continuity contradiction]
- **Review:** [Possible character-voice or pacing concern]
- **Passed:** [Checks with no issue found]

The validator uses editorial judgment for story and emotion checks; it flags concerns instead of silently changing the writer's intent.

## Contribute

Open an issue or pull request with a concrete example of the behavior to improve. Keep general writing preferences in the reusable style guide and templates. Keep individual characters, plot details, and episode facts in the files for that novel.

## Search phrases

Telugu fiction writing skill, Telugu novel writing, Pratilipi episode writing, Telugu serial story outline, Telugu story continuity tracker, Telugu character bible, AI Telugu writing assistant.

## License

Licensed under the MIT License. See [LICENSE](LICENSE).
