# Take One

**An open-source AI video studio that runs in your browser.** Turn a photo or an idea into a video using the latest models (Seedance 2.0, Veo 3.1 and Kling 2.5), with cinematic camera moves, start and end frame control, and a multi-scene storyboard.

Built by Shane Unger, a Notre Dame film and economics student, as a small passion project to learn how AI video platforms work.

![Take One studio](screenshot.png)

## Try it

**[Open Take One](https://ungershane-dev.github.io/take-one/)**: no install and no sign-up. Bring your own [fal.ai](https://fal.ai) API key.

## Features

- **Text → video, image → video, and start + end frame → video.** The app picks the right model mode from what you give it.
- **15 camera moves:** dolly, orbit, crane, tracking, handheld, FPV drone, crash zoom, bullet time and more.
- **8 looks:** 35mm film, anamorphic, golden hour, noir, neon night, music video, product ad, 3D animated.
- **3 models, one workspace:**

  | Model | Strengths | Approx. price |
  |---|---|---|
  | Seedance 2.0 Fast | Native sound, up to 15 s | ~$0.24 / sec (720p) |
  | Veo 3.1 Fast | Realism, dialogue, up to 4K | $0.10–0.15 / sec |
  | Kling 2.5 Turbo Pro | Smooth motion, cheapest | $0.35 per 5 s clip |

- **Storyboard:** one character carried across several scenes. Each scene can start from the character image, or be *chained* so it begins on the last frame of the one before. Play the whole cut back in order.
- **Library:** every take with Remix, Copy prompt and a running estimate of what you've spent. Unfinished renders resume if you close the tab.
- The cost is estimated before every generation.

## Getting started

1. Create an account at [fal.ai](https://fal.ai) and add a little credit under **Billing** ($10 goes a long way).
2. Create an API key at [fal.ai/dashboard/keys](https://fal.ai/dashboard/keys). Leave the IP allowlist off.
3. Open Take One, paste the key when asked, and hit **Generate shot**.

Prefer to run it locally? Download `index.html` and double-click it.

## How it works

Take One is one HTML file with no build step and no backend. When you generate, it:

1. combines your idea with the camera and look presets into one prompt,
2. resizes any images in your browser,
3. sends the job to the matching model on fal.ai's queue API,
4. checks the status every few seconds, then plays the finished MP4.

## Privacy and your API key

- Your key is stored only in **your own browser** (and only if you tick "Remember"). It is sent only to fal.ai.
- There is no server. Nobody else, including the author of this repo, can see your key, prompts or videos.
- Everyone who uses the hosted page pays for their own generations with their own key.
- Videos are hosted by fal.ai and links can expire, so save the ones you want to keep.

## Disclaimer

Independent project. Not affiliated with fal.ai, ByteDance, Google, Kuaishou or any other AI video company. Prices are estimates based on fal.ai's listed rates and may change.

## License

[MIT](LICENSE)

---

Built by Shane Unger, Notre Dame '29, with [Claude Code](https://claude.com/claude-code) as a coding partner.
