# grade (keyword: GRADE)

The two prompts from the "Claude Code color grades your clips" reel. The first gives every clip from one shoot the same color grade from a single line. The second fixes the one shot that didn't match. Prompt one also saves the look as a `grade.cube` file you can load in other tools.

HyperFrames is open source and made by HeyGen, not me: [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes).

## 1. Setup

You need Claude Code and Node.js (on a Mac: `brew install node`). Install the HyperFrames skills into Claude Code and restart it:

```bash
npx hyperframes skills
```

You also need a HyperFrames project whose `index.html` already plays your clips. Mine had three shots from one desk shoot, three seconds each. If you don't have a project yet, [render/](../render/) shows how to start one.

Grade groups came in with HyperFrames 0.8.214. I ran 0.9.46.

The second half of prompt one saves the look as a file. For that, Claude Code needs the HyperFrames package inside your project folder:

```bash
npm install hyperframes
```

Two things to know about that step. My run used a copy of HyperFrames that was already on my computer, so I checked a fresh `npm install hyperframes` afterwards (version 0.9.104). The bake function is in there, and it baked my grade into the same file, byte for byte. Also, that function isn't part of the package's documented API. It sits in an internal file whose name changes from version to version, so Claude Code has to find it inside the installed package. Mine did that without being asked. A later version could move it or drop it.

ffmpeg is only for the last section (on a Mac: `brew install ffmpeg`).

## 2. Prompt one: one grade for every clip

Open Claude Code in the project folder and paste this. It's the prompt I ran with one change: mine pointed at the copy of HyperFrames on my computer, and this one says `npx hyperframes`.

```text
index.html is one camera lane: three shots from the same desk shoot, but shot3 looks murkier and greener than the other two. Give the whole lane one shared colour grade with a HyperFrames grade group (hf-color-group), so a single element grades every clip. Go for a warm, clean, slightly punchy look. Then bake that exact grade into a 3D LUT at ./grade.cube with the installed hyperframes package's bakeHfColorGradingCube, so I can reuse it in other editors. Run the CLI as npx hyperframes. Don't render, and only touch files in this folder.
```

Rewrite the first sentence for your own clips: how many there are and what looks off. Swap "warm, clean, slightly punchy" for the look you want.

## 3. Prompt two: fix the shot that still looks off

One grade on everything won't fix a shot that started out different. Mine got worse. This is the follow-up, word for word:

```text
Shot3 still reads greener and flatter than shot1 and shot2 under the shared grade. Give shot3 alone a correction so it sits with the other two, and leave the group grade as it is for shot1 and shot2. Check it against the other shots before you finish. Don't render, and only touch files in this folder.
```

Swap `shot3` for the id of your own odd clip, and say what's wrong with it in your own words.

## What happened when I ran it

Both runs were Claude Code on Sonnet 5.5, started from the command line.

- Prompt one took 64 seconds. Claude Code added one `hf-color-group` line holding the grade and tagged all three clips to it:

  ```html
  <hf-color-group id="deskgrade" data-color-grading='{"adjust":{"contrast":0.18,"temperature":0.16, ...}}'></hf-color-group>
  <video id="shot1" data-color-group="deskgrade" ...></video>
  <video id="shot2" data-color-group="deskgrade" ...></video>
  <video id="shot3" data-color-group="deskgrade" ...></video>
  ```

  Change the numbers on that first line and all three clips change with it.
- The shared grade made my green shot stand out more. I measured it with ffmpeg's average saturation reading: how far shot3 sat from the average of the other two. The gap was 6.0 before the grade and 10.7 after. Claude Code's own report ended with a warning: "A single shared grade can't fully match shot3 to the others."
- Prompt two took 57 seconds and gave shot3 its own grade. The gap came down to 5.6. Closer, not identical.
- A clip's own grade replaces the group grade. It doesn't stack on top. So Claude Code copied the group settings onto shot3 and adjusted from there.
- HyperFrames has no command for the bake. Claude Code wrote a five-line Node script that reads the grade out of the `hf-color-group` line and calls `bakeHfColorGradingCube`. The file came out as a 33-point 3D LUT.
- `grade.cube` holds the group grade only. Shot3's fix isn't in it.

Your grade won't match mine number for number. Same prompt, different run.

## Use the look outside HyperFrames

I loaded `grade.cube` onto the raw clips with ffmpeg, a free video tool. This is the color part of the command I ran. Mine also resized each clip to 1920x1080 and cut it to three seconds.

```bash
ffmpeg -i shot1.mp4 -vf "scale=in_range=tv:out_range=pc,format=rgb24,lut3d=file=grade.cube,scale=out_range=tv,format=yuv420p" -c:v libx264 -crf 14 shot1_graded.mp4
```

The result was near identical to the HyperFrames render. Color averages landed within about 1 point on a 0 to 255 scale. ffmpeg is the only tool I tested the file in.

## Change it

Ask Claude Code for one change at a time: "make the group grade cooler", "less contrast on all three", "bake grade.cube again". To see it in the browser before you render, ask it to run `npx hyperframes preview`.

## Cost

I paid nothing for HyperFrames. It's open source and everything here ran on my own computer. ffmpeg is free. Claude Code is whatever plan you're already on.
