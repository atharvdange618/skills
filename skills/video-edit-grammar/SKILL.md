---
name: video-edit-grammar
description: Picks and applies the 20 video editing techniques for cuts, movement, sound, and look, including J-cut, L-cut, match cut, jump cut, smash cut, cutaway, cross-cutting, invisible cut, cut on action, montage, whip pan, punch-in, speed ramp, freeze frame, split screen, cut to the beat, silent beat, sound layers, color grade, and masking. Use when editing, cutting, assembling, or reviewing footage, a reel, a short, a talking head, B-roll, a transition, or when a join feels abrupt, slow, cheap, or hard to follow. Named render and reel pipelines still own their stack; this skill owns which cut to make and why.
license: MIT
metadata:
  author: Atharv
  version: "1.0"
---

# Video edit grammar

A cut is a decision about time. Pick the technique that does the job of that join. Then build it with the stack already in use.

Read [techniques.md](techniques.md) when you need the how-to, the numbers, or the failure mode for a named technique. Quote the card names. Do not invent a 21st technique for a join that one of these already covers.

## Work loop

1. Name the job of the join in one sentence: carry the voice, hide a seam, skip dead time, show a thing, compress weeks, hit a beat, change mood.
2. Pick one technique from the table below. Add a second only when the first cannot do the job alone (an L-cut over a cutaway is the usual pair).
3. Build it with the route in **Build with**.
4. Watch the join at full speed, with sound. A still frame cannot prove a J-cut, a smash cut, or a silent beat.

Done when every join has a named technique and the watch-through matches that technique's card.

## Job to technique

| The join needs to | Use |
| --- | --- |
| Pull the viewer into the next place | J-cut |
| Keep the voice while the picture moves on | L-cut |
| Make two shots feel like one thought | Match cut |
| Drop pauses and "ums" in one locked-off take | Jump cut |
| Shock from quiet to loud | Smash cut |
| Show the thing just named, or hide a messy cut | Cutaway |
| Run two places at the same time | Cross-cutting |
| Hide the cut so it plays as one take | Invisible cut |
| Carry one move across two angles | Cut on action |
| Compress weeks into seconds | Montage |
| Jump place with a camera swing | Whip pan |
| Land the line that matters | Punch-in |
| Stretch the peak of a move | Speed ramp |
| Stop the picture and name a person | Freeze frame |
| Show two shots at once | Split screen |
| Change picture when the music hits | Cut to the beat |
| Empty the sound before the hit | Silent beat |
| Make a picture feel present | Sound layers |
| Set mood before anyone speaks | Color grade |
| Put a word behind a person | Masking |

## Defaults

These numbers come from the cards. Start here, then adjust by ear or eye.

- J-cut: next clip's sound starts 0.5 s before its picture.
- L-cut: outgoing voice runs 1 s into the next shot.
- Smash cut: hold the quiet shot 2 s longer than feels right, then cut hard.
- Punch-in: jump to 150% on the key word. Source needs to be 4K, or the crop goes soft.
- Speed ramp: slow at the top of the move. Film or source at 60 fps or more.
- Freeze frame: freeze on a face, add a name, hold 2 s. Sound keeps going.
- Silent beat: mute everything for 0.5 s, then let the hit land.
- Sound layers: add the room, the touch, and the move.
- Color grade: fix brightness first, then push the mood.
- Masking: one big word behind the head. Three or four letters is plenty.
- Montage: four moments, same framing, one song under all of them.
- Cross-cutting: each shot a little shorter than the last.
- Jump cut: camera stays still. If the camera moved, it is a different cut.

Use one technique per join unless the table says otherwise. Leave unused techniques unused.

## Build with

Stay on the stack the request already named.

| Need | Route |
| --- | --- |
| HTML rendered to video, punch-in, freeze, speed ramp, J/L audio | `/hyperframes`, then `references/motion.md` |
| Grade, cutout, music, SFX, mix | `/media-use` |
| Green-glass talking-head reel | `/famous-reel-editor` |
| Copy an existing video | `/reverse-any-video` |
| Script, hook, story | `/viral-video-writing` |
| Raw ffmpeg cut with no named stack | ffmpeg, with picture and sound on separate tracks for any J-cut or L-cut |

HyperFrames notes that change the build:

- J-cuts and L-cuts are a separate `<audio>`. Do not leave the sound glued to the picture clip.
- Punch-in, zoom, and reframe tween `scale` on a wrapper inside the clip.
- A speed ramp is a `rate` lane in `data-automation`. Speech stays between 0.85 and 1.15.
- A freeze mid-source needs a still exported first and placed as its own clip.
- A grade goes through `npx hyperframes media-treatment`, never a CSS filter.
- Text behind a person: full shot, then the word, then a cutout of the person. Read `references/captions.md` for the cover amount.

## Check

Watch the finished join, not the timeline diagram.

- J-cut: you hear the next place before you see it.
- L-cut: the old voice is still there after the picture changes.
- Jump cut: the pause is gone and the framing did not drift.
- Smash cut: the quiet hold is long enough that the loud cut feels sudden.
- Cutaway: the voice never stops, and the picture shows the named thing.
- Cross-cutting: two places, same time, and the shots get shorter.
- Invisible cut: a stranger cannot point at the seam.
- Punch-in: the crop is still sharp.
- Silent beat: half a second of nothing, then the hit.
- Masking: the word sits behind the head and stays readable.
- Grade: brightness is even before the mood push.

If a check fails, fix that join. Do not add another technique on top of a failed one.
