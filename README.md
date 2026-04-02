# Soul

**Emotional quality scoring for AI-generated UI.**

Your AI writes code that compiles. It generates layouts that pass linting. It picks colors that meet contrast ratios. And the result looks like every other AI-generated interface: technically correct, emotionally dead.

Soul fixes the evaluation layer. Instead of asking "is the spacing right?" it asks "does this make someone exhale?"

---

## The Problem

AI-generated UI converges on the same output: dark gray background, blue/purple accents, centered layouts, Inter font, frosted glass cards. It's the statistical median of "modern UI" — safe, generic, forgettable.

Adding more CSS rules doesn't fix it. Prescribing exact tokens doesn't fix it. These approaches optimize the wrong thing. The issue isn't pixels — it's that nobody is measuring **how the UI makes people feel**.

You can have perfect spacing, perfect colors, perfect accessibility scores, and still produce something nobody would screenshot.

## The Solution

Soul is a two-phase methodology:

**Phase 1: Feel-First Brief** — 7 questions that force the AI to think about emotion, analogy, and memorable moments *before* generating any visual output. This prevents pattern-matching to safe defaults.

**Phase 2: Soul Check** — 7 weighted tests that score the result on emotional impact. Each test measures a different dimension of how the UI feels to use over time, not just how it looks in a screenshot.

### The 7 Tests

| Test | Weight | What it measures |
|------|--------|-----------------|
| **Breath** | 20% | Does the screen make you physically exhale in 2 seconds? |
| **Living** | 15% | Cover the text — is the screen still alive? |
| **Continuity** | 15% | Do multiple screens feel like one world? |
| **Repetition** | 10% | Is the 50th view still pleasant? |
| **Sound** | 15% | Mute and unmute — how much did you lose? |
| **Time** | 10% | Does 9am feel different from 9pm? |
| **Choreography** | 15% | Does a state change tell a micro-story? |

**Ship threshold: 7.0 overall, no single test below 5.**

## Install

### Claude Code
```bash
npx skills add srinitya/soul
```

### Manual
Copy the `SKILL.md` and `references/` directory into your project's `.claude/skills/soul/` folder.

### Any AI assistant
The methodology is tool-agnostic. Read `SKILL.md` and apply the two phases manually with any AI coding assistant.

## Quick Start

### Before designing:
Ask the AI to answer the 7 Feel-First questions. Example prompt:

> "Before building this dashboard, run the Soul Feel-First Brief. Answer all 7 questions about what this screen should feel like."

### After generating UI:
Ask the AI to score the result. Example prompt:

> "Run a Soul Check on this component. Score each of the 7 tests 1-10 and give the weighted average."

### When something feels off:
> "This settings page looks correct but feels flat. Run a Soul Check and tell me which emotional dimensions are scoring low."

## What's Inside

```
soul/
├── SKILL.md                      # Core skill — Feel-First Brief + Soul Check
├── references/
│   ├── rubric.md                  # Detailed 1-10 scoring for all 7 tests
│   ├── anti-patterns.md           # 8 specific traps AI falls into
│   └── examples.md                # Before/after across dashboard, settings, e-commerce
├── README.md
└── LICENSE
```

## Anti-Patterns Soul Catches

| Pattern | What it looks like | Why it scores low |
|---------|-------------------|-------------------|
| **Centered Void** | Everything centered, symmetrical, equidistant | Breath: neutral. No visual surprise. |
| **Token Trap** | Perfect design system compliance, zero soul | Living: dead. Correct but lifeless. |
| **Safe Palette** | #1a1a2e + blue accent + Inter font | Breath: cold. Same as every AI output. |
| **Static Premium** | Beautiful first view, identical 50th view | Repetition: failing. No time-awareness. |
| **Silent Treatment** | No sound design anywhere | Sound: 1. Missing 40% of the experience. |
| **Flat Background** | Single color or two-stop gradient | Living: dead. Surface, not a space. |
| **Linear Robot** | All animations ease-in-out or linear | Choreography: mechanical, not physical. |
| **Component Quilt** | Good parts, no composition | Breath: patchwork, not a place. |

See [references/anti-patterns.md](references/anti-patterns.md) for detailed breakdowns and fixes.

## How Soul Differs from Design Skills

| | Design Skills (frontend-design, etc.) | Soul |
|---|---|---|
| **Phase** | Generation | Evaluation |
| **Output** | Code | Score + diagnosis |
| **Question** | "What should this look like?" | "How does this make people feel?" |
| **Measures** | Aesthetics, patterns, components | Emotional impact over time |
| **Works with** | Specific frameworks | Any UI, any framework |

Soul complements design skills — it doesn't replace them. Use a design skill to generate, then Soul to evaluate.

## Philosophy

The insight behind Soul is simple: **AI is bad at taste, but it's good at rubrics.** If you tell an AI "make this look premium," it generates the statistical average of premium. If you give it 7 specific tests with detailed scoring criteria, it can honestly evaluate its own work and identify which emotional dimensions are failing.

The Feel-First Brief prevents the generation problem (pattern-matching to safe defaults). The Soul Check prevents the evaluation problem (rating everything 8/10 because the code is clean).

Together, they create a feedback loop: generate with intention → evaluate on emotion → iterate on the weakest dimension → repeat until the Soul Score passes threshold.

## Contributing

Soul is opinionated by design. The 7 tests and their weights reflect a specific philosophy about what makes UI feel good. If you disagree with a weight or want to add a test, open an issue and make the case.

Pull requests welcome for:
- Additional examples in `references/examples.md`
- New anti-patterns in `references/anti-patterns.md`
- Integrations with other AI coding tools
- Translations

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) — Free for personal and open-source use. Commercial use requires permission from the author.

## Author

Built by [@srinitya](https://twitter.com/srinitya) while building [Pebl](https://github.com/srinitya/pebl), a desktop wellness companion. Born from the frustration of having AI rate its own UI 8/10 while the founder rated it 3/10. The scoring was broken. Soul fixes the scoring.
