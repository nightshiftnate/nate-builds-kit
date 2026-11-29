# Nate Builds kit

The prompts and code behind the reels at [@natecodesclaude](https://www.instagram.com/natecodesclaude/). Every reel there is motion graphics or video built in Claude Code, and each one gets a folder here with the prompt, what broke along the way, and the command that renders it. If you commented a keyword on a reel, the folder with that keyword is the one you want.

## Get it

```bash
git clone https://github.com/nightshiftnate/nate-builds-kit.git
cd nate-builds-kit
```

Every command below runs from this folder.

## Motion and video

Folders land here as each motion reel posts.

| Keyword | Folder | What it does | Setup |
|---|---|---|---|
| CUT | [cut/](cut/) | The exact prompt from the "How to edit a video with Claude Code" reel. One line that cuts the pauses out of a clip and burns in captions, plus what happened when I ran it. | Put your video in a folder as `clip.mp4`, run `claude` there, and paste the prompt from [cut/](cut/) (needs ffmpeg-full and whisper.cpp) |
| EDIT | [edit-check/](edit-check/) | A Python script that checks a rendered video before you watch it: length, size, frame rate, audio, loudness, peak, silence, black frames, frozen video, and an optional script match. Each check measures the file and prints PASS or FAIL. Claude Code runs it after every render and fixes what fails. | Copy [edit_check.py](edit-check/edit_check.py) into your video project, then paste [edit-check/CLAUDE.md](edit-check/CLAUDE.md) into its `CLAUDE.md` (needs ffmpeg) |
| BLENDER | [blender/](blender/) | Both prompts from the Blender camera-planning reel. Claude Code builds a grey-box street scene in Blender and renders a five-second clip, then you hand that clip to an AI video model so it follows your camera move. Includes the Blender connector setup. | Install Blender and its MCP add-on, connect it with `claude mcp add`, then paste the prompts from [blender/](blender/) (the video step is paid) |
| SOUND | [sound/](sound/) | The exact prompt from the ElevenLabs reel. You ask Claude Code in plain English for a short vertical clip, and ElevenLabs makes the shot, the music and the sound effects and joins them into one clip. Includes what Claude wrote, the fix, and the real credit cost. | One `claude mcp add` command, sign in with your ElevenLabs account, paste the prompt (uses your ElevenLabs credits) |
| ENGRAVE | [engrave/](engrave/) | The install line and exact prompt from the "My mug, drawn like a dollar bill" reel. A free open-source skill turns one photo into a bank-note style engraving whose sun still moves. Includes what happened when I ran it. | `npx skills add bumicodes/draw-beautiful -g -a claude-code`, then paste the prompt from [engrave/](engrave/) |
| STUDIO | [studio/](studio/) | The first prompt from the "Claude is now a video studio" reel. One command installs the HyperFrames skills into Claude Code, then one sentence gets you a rendered motion graphic. Includes what happened when I ran it. | `npx hyperframes skills`, then paste the prompt from [studio/](studio/) in an empty folder (needs Node.js) |
| RENDER | [render/](render/) | How I set up HyperFrames with Claude Code to make the film, plus re-rendering only the seconds you changed with `--start` and `--end` and splicing them back in. Real timings included. | `npx hyperframes skills`, then follow [render/](render/) (needs Node.js, and ffmpeg for the splice) |
| GRADE | [grade/](grade/) | Both prompts from the "Claude Code color grades your clips" reel. One line gives every clip from a shoot the same color grade through a HyperFrames grade group, a second fixes the shot that still looks off, and the look is saved as a `grade.cube` file. Includes what happened when I ran it. | `npx hyperframes skills`, then paste the prompts from [grade/](grade/) in a HyperFrames project that plays your clips (needs Node.js, and ffmpeg to use the `.cube` file) |
| STATS | [stats/](stats/) | The prompt from the "82% skipped in 3 seconds" reel. Claude reads your reel numbers through Metricool and ranks which openings lost people fastest in the first three seconds, so you know which one to rewatch. | Add Metricool under Customize, then Connectors in Claude, then paste the prompt from [stats/](stats/) (needs a Metricool account with your Instagram connected) |
| DESK | [desk/](desk/) | The 7 prompts and the rules file from the "Blender never opened" reel. Each prompt becomes a Python script that Blender runs headless, adding one object to a night desk and rendering the clip. | Install Blender, save the rules from [desk/](desk/) as `CLAUDE.md` in an empty folder, then send the 7 prompts one at a time |
| PROMPTS | [prompts/](prompts/) | All 7 prompts from the "7 prompts that edit video for me" carousel on one page, each linked to its setup folder. | None for the page; each prompt links to the setup it needs |

## Earlier builds

These came from the account's first reels, before it went all in on motion. They still work and they're still free. Comment TOOLS for five of them on one page: [tools/](tools/).

| Keyword | Folder | What it does | Setup |
|---|---|---|---|
| NIGHT | [overnight/](overnight/) | A Claude Code skill. Plans your open projects before bed, asks for one approval, works until 06:15, and writes a morning summary. It's told to draft and park anything that would send, spend, or post. | `mkdir -p ~/.claude/skills/overnight && cp overnight/SKILL.md ~/.claude/skills/overnight/SKILL.md` |
| JOURNAL | [decision-journal/](decision-journal/) | Logs the calls your AI agent made on its own, so you can review each one later. | `python3 decision-journal/decision_journal.py --help` |
| CLIPS | [clip-variants/](clip-variants/) | Cuts one folder of clips into many short videos with different hooks, so you can test which hook works. | See [clip-variants/](clip-variants/#setup) (needs ffmpeg and a Python venv) |
| GUARD | [send-guard/](send-guard/) | A Claude Code hook that checks email before it goes out. If the recipient isn't on your approved list, Claude Code stops and asks you. | `mkdir -p ~/.claude/hooks/send-guard && cp send-guard/{send_guard.py,config.json,approved.txt} ~/.claude/hooks/send-guard/` then add the hook from [send-guard/](send-guard/#setup) |
| SKILLS | [skill-usage/](skill-usage/) | Counts each Claude Code skill two ways (calls and file reads) from your own transcripts, so you only delete what both counts say is dead. | `python3 skill-usage/skill_usage.py --help` |
| CHIME | [chime/](chime/) | A Claude Code hook that plays a sound when Claude finishes, so you can work on something else and come back the second it's done. | `mkdir -p ~/.claude/hooks && cp chime/chime.py ~/.claude/hooks/chime.py` then add the hook from [chime/](chime/#setup) |
| OUTLIERS | [outliers/](outliers/) | Finds Instagram reels that beat a creator's normal views by 3x or more, from a watchlist you choose, using Instagram's official API. Search it in the terminal or ask your Claude Code through an MCP server. | `claude mcp add outliers -s user -- python3 "$PWD/outliers/mcp_server.py"` after the Meta setup in [outliers/](outliers/#setup) |

## The voice

The voiceover on the reels is me reading the script, run through ElevenLabs Voice Changer into a clone of my own voice. If you want to try ElevenLabs, this is my affiliate link: https://try.elevenlabs.io/roscozv4ojkx. I get a commission if you subscribe, and it costs you nothing extra.

## Requirements

- Claude Code for `overnight`, `send-guard`, `edit-check`, `cut`, `blender`, `desk`, `sound`, `studio`, `render` and `grade`.
- Blender for `blender` and `desk` (free, blender.org).
- Node.js for `studio`, `render` and `grade` (on a Mac: `brew install node`).
- Python 3.9 or newer for `decision-journal`, `send-guard`, `skill-usage`, `clip-variants`, and `edit-check`.
- ffmpeg for `clip-variants`, `edit-check`, the splice step in `render` and the `.cube` step in `grade` (on a Mac: `brew install ffmpeg`).
- For `cut`: an ffmpeg build that can burn in captions, plus whisper.cpp (on a Mac: `brew install ffmpeg-full whisper-cpp`).
- Tested on macOS. Linux should work. Windows isn't tested.

## Credit

The humanizer skill from the reels is by blader: https://github.com/blader/humanizer. It's linked here, not copied, so get it from the source.

## License

MIT. See [LICENSE](LICENSE).
