# Stick Figure Shorts — Viral Stickman Video Free Skill

A Google Antigravity skill that makes **stick-figure story videos** (20–60 s, 16:9 for YouTube by default, 9:16 on request). Antigravity writes the story, voices it, and draws every frame in code with [Remotion](https://www.remotion.dev): white round-head characters with stick limbs on moody one-light sets, plus music and sound effects. Every idea is **acted out by the characters**, so there are no fact cards or typography, only plain subtitles. No AI image or video generator is involved.

## 🎬 60-Second Demo Film ("The Lost Phone")

Watch the full **60-second stick-figure thriller** (`assets/examples/lost-phone-16x9`), rendered directly in Remotion with rain, lighting, narration, thriller score, SFX, and plain subtitles:

<p align="center">
  <a href="docs/demo/lost-phone-60s.mp4"><img src="docs/demo/lost-phone-preview.gif" alt="Preview of The Lost Phone 60s stick-figure thriller (click to watch with sound)" width="540"></a>
</p>

**[▶ Watch the full 60s Film with sound (lost-phone-60s.mp4)](docs/demo/lost-phone-60s.mp4)**

![Three Doors: one frame every 1.5 s](assets/preview/three_doors_sheet.jpg)

## Install
```bash
git clone https://github.com/SandeshYaar/stick-figure-shorts.git ~/.gemini/config/skills/stick-figure-shorts
```
Then follow [SETUP.md](SETUP.md): Node 18+, ffmpeg, Python 3, an ElevenLabs connection, and a restart of Google Antigravity.

## Use
Open Google Antigravity in an empty folder and say:

> Use the stick-figure-shorts skill. Make a 30-second 16:9 story for YouTube about the Monty Hall problem: "You're on a game show. Three doors." Act the odds out (no fact cards) and end on a question.

## What's inside
| Path | What |
|---|---|
| `SKILL.md` | The recipe Antigravity follows: story → voice → word timings → shots in code → sound → render → QA, and the rules (animation first, plain subtitles) |
| `SETUP.md` | Install and setup guide, licences |
| `references/` | Story formulas and fact rules, the visual grammar (how to act a fact out, two motion styles), the full pipeline, sound design |
| `assets/template/` | "Three Doors" (16:9): the Remotion kit (`kit.tsx`: stick figure, camera, subtitles, soundtrack) and the complete film (`Film.tsx`) |
| `assets/examples/lost-phone-16x9/` | "The Lost Phone", a 59 s thriller in two styles (frames-only and full animation) |
| `scripts/` | Scaffold a film, ElevenLabs TTS with timings, whisper timings, cue generation, ambience beds, QA stills, render |

## Licences
Check ElevenLabs' plan terms before monetising (the free plan has no commercial licence) and Remotion's licence (free for individuals and companies of up to 3 people). See [SETUP.md](SETUP.md).

Made by [@neuraltech.ai](https://www.instagram.com/neuraltech.ai).

## Credits
Adapted and converted for **Google Antigravity** from the original repository: [https://github.com/deenukhan/stick-figure-shorts](https://github.com/deenukhan/stick-figure-shorts).
