<div align="center">

<img src="media/icon128.png" alt="SlopBlock icon" width="88">

# SlopBlock

### See less AI slop on YouTube.

SlopBlock labels, blurs or hides likely AI-generated videos and Shorts,
so you can choose what deserves your time.

**Local by default · No account · No tracking · By Prateek**

Version 0.7.6 · Live on Microsoft Edge · Firefox in review

[Install](#install) · [How it works](#how-it-works) ·
[Screenshots](#screenshots) · [Privacy](#privacy) · [Terms](TERMS.md) · [FAQ](#faq) ·
[Get help](#feedback-and-support)

<img src="media/slopblock-slideshow.gif" alt="SlopBlock screenshots showing flagged videos and the popup controls" width="820">

<sub>Slideshow made from real screenshots. Nothing is mocked up.</sub>

</div>

> **New here? Start with Label mode.** It only adds a small badge.
> Nothing is hidden until you choose Blur or Hide.

## What SlopBlock does

YouTube is filling up with faceless AI videos, robot voices and
copied Shorts. SlopBlock checks each video card on your device and
gives it a score from **0 to 100**.

- **High score:** strong signs of AI slop. The badge shows why.
- **Low score:** left alone.
- **You decide:** label it, blur it, hide it, report it, or mark it
  **Always allow** it from the popup.

It works on YouTube home, search, the sidebar and Shorts. Human
reviews, tutorials and comparisons about AI are protected, so a
person testing Sora is not treated like a faceless AI channel.

## How it works

1. **SlopBlock reads the video card.** Title, channel name and weak
   thumbnail style signals are checked on your device.
2. **It scores the signs.** For example: the video calls itself AI
   generated, uses an AI tool name, hashtags itself `#ai`, or comes
   from a faceless automation style channel.
3. **You stay in control.** Hover a badge to see the reasons. Use
   **Report AI** to block a channel, or **Always allow** in the
   popup to correct a wrong flag.

The score is a signal, not proof. SlopBlock never claims a video is
certainly AI.

## Choose your mode

| Mode | Best for | What happens |
| --- | --- | --- |
| **Label** | First week, careful users | A small badge shows the score. Nothing is hidden. |
| **Blur** | Cleaner feed, still curious | Flagged thumbnails blur until you hover them. |
| **Hide** | Cleanest feed | Flagged video cards are removed. In the Shorts player, it moves to the next Short. |

**Sensitivity:** 20 to 80, default **40**.
Lower catches more, with more false alarms. If good videos get
flagged, raise it. If slop slips through, lower it.

## Screenshots

| v0.7.3 live on YouTube search | v0.7.3 popup with welcome card |
| --- | --- |
| ![SlopBlock v0.7.3 badges and blurred thumbnails on YouTube search, human videos left alone](media/06-v073-search.png) | ![SlopBlock v0.7.3 popup with welcome card and balanced sensitivity](media/07-v073-popup.png) |

| Simple popup controls | Human tutorial left alone |
| --- | --- |
| ![SlopBlock popup with Label, Blur and Hide modes](media/03-popup-controls.png) | ![A human Sora tutorial and review with no flag](media/04-human-tutorial-not-flagged.png) |

| Badge in search results |
| --- |
| ![SlopBlock badge on a flagged result in YouTube search](media/05-search-badge.png) |

## Install

> **Microsoft Edge users: install from the official store.**
> [Get SlopBlock on Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/slopblock/jonpimellblgphmenioigapehhllgpeb)
> The store version updates automatically. Do not install
> SlopBlock from any other site claiming to offer it.

For other browsers, download **v0.7.6** from this repository's
Releases page. The Firefox store listing is in review.

| Browser | Download |
| --- | --- |
| Microsoft Edge (recommended) | [Install from Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/slopblock/jonpimellblgphmenioigapehhllgpeb) |
| Microsoft Edge (manual zip) | [slopblock-edge-0.7.6.zip](https://github.com/pratieeek/slopblock-app/releases/download/v0.7.6/slopblock-edge-0.7.6.zip) |
| Chrome, Brave and other Chromium browsers | [slopblock-chrome-0.7.6.zip](https://github.com/pratieeek/slopblock-app/releases/download/v0.7.6/slopblock-chrome-0.7.6.zip) |
| Firefox | [slopblock-firefox-0.7.6.zip](https://github.com/pratieeek/slopblock-app/releases/download/v0.7.6/slopblock-firefox-0.7.6.zip) |
| All packages and checksums | [Release v0.7.6](https://github.com/pratieeek/slopblock-app/releases/tag/v0.7.6) |

### Install the download

**Chrome, Brave or Edge (manual zip):**

1. Download the zip for your browser and unzip it.
2. Open `chrome://extensions` (Edge: `edge://extensions`).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and choose the unzipped folder.
5. Open YouTube, refresh, and keep **Label** mode for your first
   few days.

**Firefox:** the store listing is in review. The zip can be loaded
for testing from `about:debugging` with **Load Temporary Add-on**,
but Firefox removes temporary add-ons when it restarts. For a
permanent install, wait for the Firefox Add-ons listing.

Firefox needs version **140 or newer**. Firefox may also ask you to
allow SlopBlock on youtube.com in its permission settings. That is
normal: Firefox treats site access as opt in.

## Trained and tested on real data

SlopBlock is not guessing from a handful of examples. Its scoring
was built and measured on public, labelled YouTube data. No user
data, watch history or private information was used.

| Stage | Data used | Result |
| --- | --- | --- |
| Training set | 12,704 labelled titles: 3,349 AI slop and 9,355 human, from 824 AI channels and human creators | The model learns which title and channel patterns mean slop, and which mean a real person |
| Holdout test | 2,472 titles the model never trained on, split by channel so no channel appears in both sets | Precision 99.8%, recall 84.8% at the default sensitivity of 40 |
| Unseen test | 140,359 public rows never used for training, including 41,811 labelled titles | Precision 99.95%, recall 77.4%, with only 2 false flags in 36,855 human titles |
| Million scale test | 1,043,111 rows scored in total, including a held out pool of 998,828 titles | False flags on human AI news and review channels were found and fixed in v0.7.6 |

What the numbers mean, in plain words:

- **Precision** is how often a flag is right. At 99.95%, almost
  every flagged video in the unseen test really was AI slop.
- **Recall** is how much slop is caught. At 77 to 85%, most slop
  is caught, but slop with a clean, normal title can still pass.
  That is why Report AI, thumbnail signals, robot voice checks and
  the optional community blocklist exist.
- Human reviews, tutorials, news and comparisons about AI are
  protected on purpose. A person testing Sora should not be
  treated like a faceless AI channel.

The model keeps improving in weekly rounds: new labelled data,
community votes with manual approval, and a fresh holdout test
before every release. A bigger model that scored worse on the
million row test was rejected, not shipped. Numbers first,
marketing second.

## Your controls

- **Report AI:** hover a video card and click Report AI. The channel
  is blocked on your device, with Undo.
- **Always allow:** in the popup for the current channel. Your
  allow list wins over every other list on your device.
- **Block or allow a channel:** use the popup, or edit both lists in
  settings. Lists stay in your browser.
- **Skip sponsor chapters:** optional and off by default. It only
  works when the creator added timestamps such as `05:00 Sponsor`
  in the description. No timestamps means no skip. It is not
  SponsorBlock and has no sponsor database.
- **Robot voice check:** captions on a watch page can add a warning
  sign. No audio is recorded and caption text stays in memory.

## Privacy

Plain English summary. Full policy: [PRIVACY.md](PRIVACY.md) · [privacy.html](privacy.html) · [Terms and Conditions](TERMS.md)

- **Local by default.** With community mode off and no email
  signup, SlopBlock makes no network calls.
- **No account, no analytics, no tracking.** Settings, channel
  lists, votes and counters stay in your browser.
- **Community mode is optional and off by default.** If you turn
  it on, SlopBlock downloads a weekly list of manually approved AI
  slop channels. If you press Report or vote, only that channel, a
  reason or vote code and a coarse score are sent. Your video
  titles, video IDs, watch history and YouTube account are never
  sent.
- **Email updates are optional and off by default.** The consent
  box is never pre-ticked. Your email and the topics you tick are
  kept separate from watching, reports and votes, are never sold,
  and you can unsubscribe and delete your email anytime in
  settings.
- **Permissions:** `storage` and `alarms`, plus YouTube pages.
  Community server access is asked for only if you enable it.

## Terms

Easy English terms: [TERMS.md](TERMS.md) · [terms.html](terms.html)

The short version: the score is a signal, not proof; report
channels honestly; SlopBlock is not open source; and it is not
affiliated with YouTube or Google.

## FAQ

### Does SlopBlock prove a video is AI?

No. It shows a score based on visible signs, with reasons on hover.
Treat it as a warning label, not a verdict.

### A human video got flagged. What do I do?

Open the popup on that channel and click **Always allow**. That
channel is always allowed on your device from then on. You can
also raise the sensitivity slider.

### AI slop got through. Why?

Slop with a clean title, normal thumbnail and human sounding voice
can pass. Lower the sensitivity slider, or click **Report AI** to
block that channel.

### Does it work on Shorts?

Yes. Shorts shelves and the Shorts player are labelled, blurred or
hidden like normal videos.

### Does it slow YouTube down?

Checks run locally on video cards as they appear. There is no
account check and, by default, no network call.

### Does it upload my watch history?

No. Watch history, video titles and video IDs are never sent.
Community reports send channel information only, and only if you
turn community mode on and press Report or vote.

### Why is there no source code here?

This repository is SlopBlock's public home: screenshots, privacy
policy, release notes and support. The source is private and
SlopBlock is not open source. See [Licence](#licence).

### Where do I report a bug or a wrong flag?

Use the Issues tab. The templates ask for the few details that make
a fix possible.

## Honest limits

- Thumbnail and caption checks are style signals, not proof. Both
  are capped, so neither can flag a video alone.
- Clean titled slop can still pass. No title based tool catches
  everything.
- Sponsor skip needs creator timestamps.
- YouTube changes its page layout often, so card detection may
  need updates.

## Release notes

See [RELEASE-NOTES.md](RELEASE-NOTES.md).

## Feedback and support

Please use the Issues tab of this repository.

A helpful report includes:

- Your browser name and version, and your SlopBlock version
- What you expected, and what happened instead
- For a wrong flag: channel name, score, badge reasons and your
  sensitivity setting
- A screenshot of the video card, with anything personal cropped
  out

Please do not post personal information, passwords or private
account details in an issue.

Security problem? Open an issue titled `Security` without exploit
details or private data, and wait for a reply before sharing more.

## Licence

Copyright (c) 2027 Prateek. All rights reserved.

SlopBlock is not open source. This repository contains
documentation, screenshots and release information only. No licence
is granted to use, copy, modify, distribute or reverse engineer the
SlopBlock extension or server, except to install and use official
release packages for your own personal use.

SlopBlock is an independent project by Prateek. It is not made by,
endorsed by, or affiliated with YouTube or Google.
