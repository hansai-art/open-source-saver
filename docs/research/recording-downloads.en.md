# Recording Post-production and Download Research Guide

Evidence date: 2026-10-10. This page records reviews of official documentation, releases, and source code; no acceptance test has run on the user's Windows, Mac, or Linux device.
Versions and features are snapshots. Recheck downloads, licenses, platforms, and extension compatibility before recommending.

## Contents

- [Selection rules](#selection-rules)
- [Recording requirements](#recording-requirements)
- [Recording boundaries](#recording-boundaries)
- [Download tools](#download-tools)
- [Social media download extensions](#social-media-download-extensions)
- [Social media download verification](#social-media-download-verification)
- [Varia Traditional Chinese review](#varia-traditional-chinese-review)
- [Five-minute acceptance check](#five-minute-acceptance-check)
- [Official sources and exclusions](#official-sources-and-exclusions)

## Selection rules

- For post-recording automatic zoom, captions, and further customization, try the maintained OpenScreen continuation first.
- For entirely local silence cuts, use Auto-Editor as a workflow component alongside a recorder, not as a complete screencast editor.
- For consistent Traditional Chinese captions, check recognition, character conversion, and subtitle output separately; a Traditional Chinese UI does not prove Traditional Chinese recognition output.
- Prefer Varia's existing download features. On Mac, compare Gopeed when a usable native release matters, and check the video extension version separately.
- When one small feature is missing, patch upstream or add a processing step before creating another equivalent product.

## Recording requirements

| Tool | License / recent release | Remove unwanted content | Automatic zoom | Chinese captions / main gap |
| --- | --- | --- | --- | --- |
| [Maintained OpenScreen](https://github.com/getopenscreen/openscreen) | MIT, v2.0.0, 2026-10-03 | Smart cuts requires an LLM; transcript deletion is interactive editing | Click data captured by its own recorder | Local Whisper Chinese; no fixed Traditional Chinese setting found; no SRT / VTT |
| [Recordly](https://github.com/webadderallorg/Recordly) | AGPL-3.0 plus branding terms, v1.4.0, 2026-09-08 | Manual timeline editing verified; semantic automatic cuts unverified | Zoom suggestions from cursor activity | Local captions and SRT / VTT output; fixed Traditional Chinese conversion unverified |
| [Auto-Editor](https://github.com/WyattBlue/auto-editor) | Unlicense, 31.7.2, 2026-10-03 | CLI silence cuts based on audio thresholds | Not cursor-tracking zoom | Do not present as a ready-made Traditional Chinese caption tool |
| [Flowtake](https://github.com/JNX03/Flowtake) | MIT, v1.7.2, 2026-09-12 | Trim / split verified | Cursor-driven zoom / pan | Reviewed language dropdown lacks Chinese; do not claim ready-made Traditional Chinese captions |
| [OpenCC](https://github.com/BYVoid/OpenCC) | Apache-2.0, Chinese conversion engine | No video editing | None | Offline Simplified-to-Traditional and Taiwan wording conversion; cannot fix ASR errors |

## Recording boundaries

Use `getopenscreen/openscreen` for OpenScreen. The original `siddharthvaddem/openscreen` repository is archived; do not present it as the maintained line.
Automatic zoom reads the recording's `.cursor.json`. Imported MP4s can be edited and captioned, but without equivalent cursor data they lack the same automatic zoom capability.
Holding the pointer still over something without clicking also does not create an automatic zoom for that moment.

Local Whisper transcription, burned-in captions, and transcript deletion are free. Deleting selected words or silences cuts the video, but still requires user action.
Smart cuts lets an external LLM decide edits and requires a chosen provider; its API may cost money. Do not label it entirely offline, free automatic editing.
Local MCP lets an existing AI agent operate the editor; the CLI records, captions, and exports. Both shipped in v2 and avoid GUI automation; the CLI still needs a desktop/display session, and a Linux capture portal may require user selection. Do not describe capture as fully unattended.
Silero VAD skipping silence during recognition does not mean the exported video automatically removes every silence.

For consistent Traditional Chinese output, add OpenCC after transcription, preserve caption timestamps, then burn in or export the result.
OpenCC converts characters and regional wording; proper nouns, Taiwan-accent recognition errors, and caption segmentation need separate review.
When a course platform requires SRT / VTT, OpenScreen needs an output addition; Recordly already provides subtitle sidecar output.
Old Recordly forks may still say MIT. Review the current upstream AGPL and branding terms rather than mixing license descriptions.

## Download tools

| Tool | Free scope and license | Verified uses / platforms | Updates and selection conditions |
| --- | --- | --- | --- |
| [Varia](https://github.com/giantpinkrobots/varia) | Free, MPL-2.0 | aria2 + yt-dlp for files, torrents, and media; Windows / Linux; experimental Mac Intel / ARM builds | v2026.8.5-1, 2026-08-23; `next` received code updates on 2026-10-03 |
| [Gopeed](https://github.com/GopeedLab/gopeed) | Free, GPL-3.0 | Multi-connection downloads on Mac / Windows / Linux; video extensions available | Stable v1.9.3, 2026-03-18; current YouTube extension requires 2.0 |

Gopeed 2.0.0-beta.3 was published on 2026-09-18 UTC, which is 09-19 in Taiwan. List beta and stable releases separately.
The current [monkeyWie YouTube extension](https://github.com/monkeyWie/gopeed-extension-youtube) requires Gopeed 2.0; old store summaries do not establish 1.9.3 compatibility.
The extension's `package.json` declares ISC; record it separately from Gopeed's GPL-3.0. Test an actual video download to verify extension compatibility.

## Social media download extensions

Store listings, official documentation and packages were reviewed on 2026-11-14. See the [verification record](#social-media-download-verification) for the installation and download checks.

| Task | Candidate | Installation and free scope |
| --- | --- | --- |
| YouTube videos, Shorts and audio | **Video Downloader Legal** | [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/video-downloader-legal/). Free and open source with no helper app. Requires access to all sites and may fall back to real-time recording for some videos. Simplified Chinese is listed. |
| Another Firefox option for YouTube | **Video DownloadHelper** | [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/video-downloadhelper/). Direct files have no quota. Advanced streams start with three free downloads, then one every two hours. V10 needs no helper app. The Chrome edition excludes YouTube. [Free limits](https://help.downloadhelper.net/article/29-non-premium-restrictions) · [Browser differences](https://help.downloadhelper.net/article/9-q-a) |
| Facebook feed videos and Reels | **Video Downloader for Facebook (phamhoa)** | [Install for Chrome](https://chromewebstore.google.com/detail/video-downloader-for-face/hhakiinbnbpffdhegefcdaoiiacincog). Hover over the video and use the download button to save an MP4 with audio. The store lists free use, and package 0.2.1 has no observed meter or payment code. No Traditional Chinese UI. |
| Facebook Watch or Traditional Chinese UI | **Facebook Video Downloader (SortFeed)** | [Install for Chrome](https://chromewebstore.google.com/detail/facebook-video-downloader/pecoipmnplfbbdaoohemjkobbhgdbhnm). Five free downloads per day, resetting at midnight UTC. See the [paid plan](https://sortfeed.app/pricing/facebook-video-downloader/) for album batches and the HD/SD picker. |
| Instagram photos, videos, carousels, Reels and Stories | **Media Resources Enhancer / Instagram Downloader** | [Chrome](https://chromewebstore.google.com/detail/media-resources-enhancer/oejjpeobjicdpgaijialfpfcbdnanajk) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/ins-downloader/). Both listings distribute the same free MIT extension. Look for the download control on the post or video. Trial one Reel and one Story first. Chrome lists English. |
| One extension for videos on all three sites | **Youwee** | [App and extension downloads](https://github.com/vanloctech/youwee/releases/latest). Install and open the free desktop app first. On Chrome/Edge, unzip the GitHub package and load the folder in extension developer mode. On Firefox, open the signed XPI. [Official setup](https://github.com/vanloctech/youwee/blob/v0.21.0/docs/browser-extension.md) |
| Command-line video downloads | **yt-dlp** | [Official downloads](https://github.com/yt-dlp/yt-dlp/releases/latest). Try individual video URLs from all three platforms. Full YouTube support requires a JavaScript runtime and yt-dlp-ejs. FFmpeg merges separate audio and video streams. [Dependencies and setup](https://github.com/yt-dlp/yt-dlp#dependencies) |

To back up your own uploads, use [YouTube Studio or Google Takeout](https://support.google.com/youtube/answer/56100?hl=en) or [Meta Accounts Center](https://about.fb.com/news/2023/10/manage-your-information-across-apps/). To trial an extension, download a video you have permission to save and play it back to check the picture and sound.

## Social media download verification

The tests ran on Linux x86_64 on 2026-11-14 with a fresh browser profile. Controlled browser tests used a self-generated two-second H.264/AAC MP4. Downloads were compared by SHA-256 and fully decoded with FFmpeg. File downloads from the three live platforms are pending.

| Tool and version | Verified | Pending |
| --- | --- | --- |
| Video Downloader Legal 1.6.8 | Official signed package installed and active on Firefox 160.0. Detected and saved an MP4 from the local test page. The file matched the original. Detected 31 selectable formats for an official Blender YouTube video. | YouTube downloads, Shorts and recording fallback. |
| Video DownloadHelper 10.7.1.2 | Official signed package installed and active on Firefox 160.0. | Actual YouTube downloads. |
| Instagram Downloader 2.5.0 | Official signed package installed and active on Firefox 160.0. The injected download button on a locally simulated post saved an MP4 identical to the original. The Chrome 2.5.0 package was also inspected. | Live Instagram posts, Reels, Stories and Chrome downloads. |
| Facebook extensions (phamhoa 0.2.1 and SortFeed 1.10.31.0) | Official Chrome packages inspected. The isolated SortFeed quota code allowed the first five downloads and rejected the sixth. The phamhoa package showed no comparable metering or payment code. Mock data verified HD preference, SD fallback and rejection of non-Facebook CDN URLs. | Chromium failed to launch in the test environment. Chrome installation and live downloads are pending. |
| Youwee 0.21.0 | Signed Firefox extension installed and active. Chromium ZIP and Linux AppImage obtained. | The Linux AppImage extracted, but GTK could not initialize in the container. Desktop handoff and download are pending. |
| yt-dlp 2026.10.26 | Downloaded local MP4 and HLS fixtures and W3C’s public [Sintel test video](https://www.w3.org/2010/05/video/mediaevents.html). All outputs decoded fully. Detected formats for YouTube, Facebook video and Reels, and Instagram Reels. | The live checks fetched format information only. Live media file downloads are pending. |

To rerun a yt-dlp check, use `--list-formats` first. Then use a video URL that you have permission to download. Run `ffmpeg -v error -xerror -i output.mp4 -f null -` to verify that FFmpeg can decode the entire file.

## Varia Traditional Chinese review

Varia already includes Traditional Chinese; do not build a duplicate localized product. `po/zh_TW.po` has the same file SHA in `next` and the stable release.
This review counted 194 catalog messages: 125 translated and non-fuzzy, 26 fuzzy, and 43 empty.
125 / 194 = 64.4% is the translated, compilable share of that catalog, not completeness of the entire current interface.
The POT lags behind code; new or changed strings may be absent. Existing PO statistics cannot establish whole-product coverage.
`zh_TW` appears in `po/LINGUAS`, and the build's `msgfmt` does not include fuzzy translations.

On Windows / Mac, try setting the system preferred language to Traditional Chinese and restarting Varia, then check the display. A specific in-app language switch and each package's locale behavior have not been verified; do not invent a settings path.
On Linux, try `LANGUAGE=zh_TW varia`; results across packages and desktop environments remain untested.
Translation entry point: [Varia Traditional Chinese Weblate](https://hosted.weblate.org/projects/varia/varia/zh_Hant/).
Upstream [CONTRIBUTING.md](https://github.com/giantpinkrobots/varia/blob/next/CONTRIBUTING.md) rejects AI-generated translations, PR descriptions, and comments.
This work records gaps only; it creates no translations or upstream PR. Later, a human should refresh the POT, resolve fuzzy and empty entries, and verify the actual interface.

## Five-minute acceptance check

1. Record a one-minute demo with the candidate: three clicks, a two-second pause, Chinese narration, and one proper noun.
2. Check that automatic zoom follows clicks, then import an ordinary MP4 to compare behavior without cursor data.
3. Identify whether pause removal is manual, audio-threshold based, or LLM driven; ensure useful silent actions survive the export.
4. Generate Chinese captions; check Traditional characters, proper nouns, segmentation, and synchronization after cuts; export ten seconds to verify burn-in or SRT / VTT.
5. For a downloader, test pause / resume on an available test file, then video downloading and the Traditional Chinese UI; record OS, CPU architecture, package, and extension versions.

This is initial screening. Separately test long recordings, varying audio levels, batch exports, and platform-specific problems. Report source review as reviewed, not runtime-tested.

## Official sources and exclusions

- OpenScreen: [v2.0.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.0.0), [downloads](https://github.com/getopenscreen/openscreen/releases), [automatic zoom](https://getopenscreen.com/features/auto-zoom/), [captions](https://getopenscreen.com/docs/captions/), [AI / MCP](https://getopenscreen.com/docs/ai-editing/), [CLI](https://getopenscreen.com/docs/cli/).
- OpenScreen Chinese captions: [v2 language codes](https://github.com/getopenscreen/openscreen/blob/v2.0.0/src/lib/ai-edition/transcription/languageLabels.ts), [Whisper calls](https://github.com/getopenscreen/openscreen/blob/v2.0.0/electron/stt/whisperServer.ts).
- Recordly: [downloads](https://github.com/webadderallorg/Recordly/releases), [license and branding terms](https://github.com/webadderallorg/Recordly/blob/main/LICENSE.md), [subtitle output source](https://github.com/webadderallorg/Recordly/blob/v1.4.0/electron/ipc/register/exportCaptionSidecars.ts).
- Auto-Editor: [31.7.2](https://github.com/WyattBlue/auto-editor/releases/tag/31.7.2), [documentation](https://auto-editor.com/docs/), [license](https://github.com/WyattBlue/auto-editor/blob/master/LICENSE).
- Flowtake: [v1.7.2 / downloads](https://github.com/JNX03/Flowtake/releases/tag/v1.7.2). OpenCC: [official documentation](https://github.com/BYVoid/OpenCC), [license](https://github.com/BYVoid/OpenCC/blob/master/LICENSE).
- Varia: [official downloads](https://giantpinkrobots.github.io/varia/), [release](https://github.com/giantpinkrobots/varia/releases/tag/v2026.8.5-1), [Traditional Chinese catalog](https://github.com/giantpinkrobots/varia/blob/next/po/zh_TW.po), [language list](https://github.com/giantpinkrobots/varia/blob/next/po/LINGUAS), [build](https://github.com/giantpinkrobots/varia/blob/next/po/meson.build).
- Gopeed: [downloads](https://gopeed.com/download), [v1.9.3](https://github.com/GopeedLab/gopeed/releases/tag/v1.9.3), [2.0.0-beta.3](https://github.com/GopeedLab/gopeed/releases/tag/v2.0.0-beta.3), [extension requirement](https://github.com/monkeyWie/gopeed-extension-youtube/blob/main/README.md), [extension license field](https://github.com/monkeyWie/gopeed-extension-youtube/blob/main/package.json).

Excluded from first choices: XDM 8 is still a 2023 release and 9 is unreleased; Persepolis has 2025 releases but this review found no verified 2026 maintenance evidence.
Coherence has insufficient recent core progress. Cursor inactivity is not audio silence and cannot establish automatic removal of narration pauses.
