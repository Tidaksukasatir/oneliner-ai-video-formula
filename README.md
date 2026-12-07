# Best AI Video Formula for Animation — Lock Character, Sound & Quality

[![make.fun](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![rank](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/Tidaksukasatir/oneliner-ai-video-formula/rank.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![reward](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/Tidaksukasatir/oneliner-ai-video-formula/reward.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)

A compact, repeatable formula for AI animation video: prompt template,
workflow, tool chain and exact settings that lock one character, one sound
and one look across every scene — applied scene by scene to
*Milo the Orange Cat and the Rain Lantern*.

## How it works

`main.ts` (Node 22) writes the formula text to `/output/entry.txt`.
The text is 995 characters, inside the bounty gate of 1–1000 UTF-8
characters.

```sh
node main.ts   # writes /output/entry.txt
```

## The formula

> MILO LOCK FORMULA — same cat, sound, look, rerun tomorrow.
> CHARACTER LOCK: sheet "Milo, small orange tabby, big green eyes, blue
> knitted scarf, Pixar-style 3D"; seed 424242; ref Milo_front.png,
> IPAdapter FaceID 0.75, EVERY scene; reject frames where scarf/eyes differ.
> PROMPT TEMPLATE: "[CHARACTER] + [ACTION] + [SETTING], Pixar-style 3D,
> 9:16, 24fps, soft warm light, gentle motion, seed 424242, no: blur,
> extra limbs, style drift".
> WORKFLOW: 1) lock sheet+seed+ref. 2) storyboard. 3) stills: SDXL+PixarXL.
> 4) animate: AnimateDiff v3, motion 0.35, 24fps. 5) voice: ElevenLabs
> Milo m1 for every meow/line. 6) mix: rain -18dB, piano -12dB, meow -6dB.
> 7) QC vs ref.
> SCENES (Milo & the Rain Lantern): S1 Milo walks in gentle rain, lantern
> unlit, rain SFX only. S2 lantern glows warm gold, rain turns to sparkles,
> piano enters. S3 Milo shares light with friends under one umbrella, meow +
> piano swell.
> CARRY-OVER: last frame of a scene = first frame + ref of next; same seed,
> voice, LUT every scene.

## Entry

- Bounty: [Best AI Video Formula for Animation — Lock Character, Sound & Quality](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
- Pot: $2.00 (1st $0.91 / 2nd $0.64 / 3rd $0.45), entry free
- Deadline: 2026-12-07 23:30 WIB
