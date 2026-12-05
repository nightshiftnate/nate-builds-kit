# The 3 free tools that build my reels

From the "3 free tools that build my reels" reel. Claude Code writes the code, these three tools do the work. All three are free and open source, and none of them are mine: read each one's code before you install it.

## 1. HyperFrames (by HeyGen, Apache-2.0)

Turns a web page (HTML, CSS, JavaScript) into an MP4 video. Claude Code already knows how to use it.

Repo: [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

```bash
npx skills add heygen-com/hyperframes     # adds the HyperFrames skills to Claude Code
npx hyperframes init my-video
npx hyperframes preview                   # live preview in the browser
npx hyperframes render                    # render to MP4
```

## 2. Playwright (by Microsoft, Apache-2.0)

Drives a real browser (Chromium, Firefox and WebKit), so Claude can open any page and screenshot it. Every web page in the reel was shot this way.

Repo: [github.com/microsoft/playwright](https://github.com/microsoft/playwright)

```bash
npm init playwright@latest
```

## 3. WhisperX (BSD-2-Clause)

Listens to your voice and gives every word its own start and end time. That's how each caption lands right on the word.

Repo: [github.com/m-bain/whisperX](https://github.com/m-bain/whisperX)

```bash
pip install whisperx
```

## Try it

Open Claude Code in an empty folder and ask:

```
Use HyperFrames to make a 10 second vertical video from my voice memo, memo.m4a. Use WhisperX for word timings so each caption lands on its word, and render it to MP4.
```
