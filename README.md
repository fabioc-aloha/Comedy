![Comedy Writing: Templates and Techniques. Write a joke. Build a character. Land a 5-minute set.](assets/banner-comedy.jpg)

# Comedy Writing Templates and Workflows

Free, copy-and-use templates for writing jokes, building a comedy character, and putting together a 5-minute standup set. No setup required: open a template, copy it, and fill in the blanks.

**On the web:** [fabioc-aloha.github.io/Comedy](https://fabioc-aloha.github.io/Comedy/) is this same material as a readable web page: the templates, the 20 techniques, and the finished example set.

If you want more, the repo also includes a finished 5-minute routine, step-by-step workflows, and a set of GitHub Copilot instruction files for comedy writing.

## Start here

| What you want | Template | What you get | Time |
| --- | --- | --- | --- |
| Write one joke | [Basic joke template](templates/joke-templates/basic-joke-template.md) | Setup, punchline, variations, and a testing log | About 15 minutes |
| Create a character | [Character profile template](templates/character-profiles/character-profile-template.md) | Personality, voice, physical expression, and consistency rules | About 30 minutes |
| Build a short set | [5-minute set template](templates/routine-structures/5-minute-set-template.md) | Opening, three bits, closing, timing, and backup plans | About 45 minutes |

New to the templates folder? Start with the [templates index](templates/README.md).

Want the craft behind the templates? [Comedy Techniques](TECHNIQUES.md) explains all 20 techniques this repo is built around, each with a quick practice drill.

## What a filled template looks like

From the character profile for the husband in the Punta Cana routine:

- **Core contradiction**: A romantic who keeps injuring himself at the exact moment romance starts.
- **What makes him funny**: Confidence first, coordination never. He narrates his own disasters as if they were travel tips.
- **Consistency rule**: Self-deprecating, never self-pitying. He always ends grateful, not bitter.

The full filled example is here: [example character profile](templates/character-profiles/example-character-profile.md).

## See a finished set

[Punta Cana Disaster](comedy-projects/standup-routines/5-minute-sets/punta-cana-disaster-routine.md) is a complete 5-minute set built with the set template: a vacation injury story with an "all-inclusive" callback that runs from the opening to the last line. Read it to see where the templates lead.

## No setup needed

The templates are plain Markdown files. Copy one into your own project, a notes app, or a new document and write.

The optional full setup, with VS Code shortcuts, speech recognition for timing practice, and Copilot workflows, is in the [Quick Start Guide](QUICK-START-GUIDE.md) and [SETUP-COMEDY.md](SETUP-COMEDY.md). It is an upgrade, not a requirement.

## What is in this repo

```text
Comedy/
|-- .github/
|   |-- copilot-instructions.md    # Overall guidance for Copilot
|   |-- instructions/              # Copilot instruction files, one per comedy technique
|   `-- prompts/                   # Workflows for joke, character, and performance work
|-- assets/                        # Banner
|-- docs/                          # The web page (GitHub Pages)
|-- comedy-projects/
|   |-- joke-development/premises/ # Joke premises in progress
|   |-- standup-routines/          # 5-minute sets and works in progress
|   `-- work-in-progress/          # Early drafts
|-- templates/
|   |-- character-profiles/
|   |-- joke-templates/
|   `-- routine-structures/
|-- TECHNIQUES.md                  # All 20 techniques, with practice drills
|-- QUICK-START-GUIDE.md
|-- SETUP-COMEDY.md
|-- GIT-WORKFLOW.md
`-- GITHUB-SUCCESS.md
```

## Core rules

| Priority | Rule | Focus |
| --- | --- | --- |
| P1 | Timing | Comedic timing is everything. Pause placement creates laughter |
| P2 | Character | Maintain consistency while allowing personality to evolve |
| P3 | Audience | Adapt material while preserving your core comedic voice |
| P4 | Learning | Analyze what works, systematically, and improve |

## A simple working rhythm

Daily practice, 10 to 15 minutes:

1. **Observation**: notice 3 funny things and write them down.
2. **Character**: add one detail to a persona.
3. **Polish**: improve one existing joke.

Performance cycle: create with the templates, test in a safe setting, perform, analyze what landed, and fold what you learned back into the material.

## Current material

- **Punta Cana Disaster** (5-minute set): romance fail to relationship win. [Read it](comedy-projects/standup-routines/5-minute-sets/punta-cana-disaster-routine.md)
- Character in development: the self-deprecating hapless romantic husband.
- Joke pipeline: travel disasters, relationship humor, self-deprecation.

## Going deeper: the cognitive architecture

This repo grew out of a systematic approach to comedy development, built on three layers:

- **Techniques guide** ([TECHNIQUES.md](TECHNIQUES.md)): all 20 techniques in plain language, with a practice drill for each. This is the reader-facing version.
- **Instruction files** (`.github/instructions/`): one Copilot instruction file per technique, covering standup technique, timing, character development, crowd work, callbacks, misdirection, and more. Two files (timing and character development) have full content today and one (standup techniques) is a partial draft; the rest are starter placeholders that grow with use.
- **Prompt workflows** (`.github/prompts/`): step-by-step processes for developing a joke, creating a character, and reviewing a performance.
- **Tracking habits**: joke success, character consistency, and timing improvement, logged in the templates themselves so progress is visible over time.

You do not need any of this layer to use the templates. It is there when you want a system, not just a worksheet.

## Contributing

This is a personal creative project that learns from use:

1. Performance results feed back into the templates and workflows.
2. Character changes update the profile, so the persona stays consistent.
3. Patterns that work get written into the instruction files.

## Analytics

The web page carries the CorreaX Fleet Tracker (site key `comedy`, consent-first). For maintainers, the tag that lives in the page head is:

```html
<script src="https://tracker.correax.com/client/v1/tracker.js" data-site-key="comedy" data-consent-mode="eu-opt-in"></script>
```

It is shown here as documentation only; the live copy is in `docs/index.html`, with the consent banner wired by `docs/client/tracker-bootstrap.js`. The full contract is in [TRACKING-AND-DISCOVERY.md](TRACKING-AND-DISCOVERY.md).

## License

Personal comedy development project, shared for individual creative use. See the templates and examples for what you can copy and adapt for your own writing.

## Mission

Turn comedy writing from random attempts into a learnable craft, one joke, one character, and one set at a time.

Making people laugh, systematically.
