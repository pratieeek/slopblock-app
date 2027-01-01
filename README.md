# SlopBlock

<img src="media/icon128.png" alt="SlopBlock icon" width="72">

**Auto label, blur or hide AI slop on YouTube and Shorts.**

Local by default. No account, no tracking. Optional community votes
and email updates, both off by default.

By Prateek · Version 0.7.2

![SlopBlock slideshow of real screenshots](media/slopblock-slideshow.gif)

The GIF above is a slideshow of real screenshots, not a screen
recording. Nothing in the screenshots is mocked up.

> This repository is the public home for SlopBlock: screenshots,
> privacy policy, release notes and support. It does not contain
> source code. SlopBlock is not open source. See
> [Licence](#licence) below.

## Screenshots

| Blurred with badge and Not AI button | Not AI clears the flag, with Undo |
| --- | --- |
| ![Flagged video blurred, badge 68, Not AI button](media/01-blur-badge-not-ai.png) | ![Flag cleared after Not AI, Undo toast](media/02-not-ai-allow-undo.png) |

| Popup controls | Human tutorial left alone |
| --- | --- |
| ![SlopBlock popup with Label, Blur and Hide modes](media/03-popup-controls.png) | ![Human Sora tutorial and review, not flagged](media/04-human-tutorial-not-flagged.png) |

| Badge in search results |
| --- |
| ![Badge on a flagged result in YouTube search](media/05-search-badge.png) |

## What it does

SlopBlock reads the title and channel name of every video card on
YouTube (home, search, sidebar and Shorts) and gives it a score
from 0 to 100, on your device.

Signals it looks for:

- The video says it is AI generated, AI voice, or AI narration, or
  hashtags itself `#ai`, `#aivideo`, `#aiart` and similar
- AI tool names such as Sora, Veo, Gemini Omni, Kling, Seedance,
  Hailuo, Dreamina, Higgsfield, Grok Imagine and ElevenLabs
- Brainrot and faceless automation channel patterns
- A small learned title-pattern model trained on public labelled
  data. Its contribution is capped, so it can never flag a clean
  human title alone
- Clickbait listicles, hashtag stuffing, emoji spam and all caps
  titles
- Thumbnail style signals, checked locally on your device. Weak on
  purpose and capped, so a thumbnail alone can never flag a video
- Captions on a watch page that read like robot voice. No audio is
  captured and caption text stays in memory
- Shorts shelves and the Shorts player, labelled, blurred or hidden
  like normal videos. In Hide mode the player moves to the next
  Short

Human coverage is protected. Reviews, tutorials, comparisons and
documentaries about AI get their score lowered, so a person testing
Sora is not flagged like a faceless AI channel.

You stay in control:

- **Report AI button** on video cards. One click blocks the channel
  locally, with an Undo toast.
- **Not AI button** on flagged videos. One click always-allows the
  channel and clears the badge at once, with Undo. Allow wins over
  block and community lists on your device.
- **Block or always allow a channel** from the popup, or edit both
  lists in settings. Lists live only in your browser.
- **Skip sponsor chapters (optional, off by default).** Uses chapter
  timestamps in the description, for example `05:00 Sponsor`, and
  seeks past that chapter. No timestamps means no skip.

## Modes

| Mode | What happens |
| --- | --- |
| **Label** | A badge shows the score. Hover it to see the reasons. |
| **Blur** | The thumbnail is blurred until you hover it. |
| **Hide** | The video card is removed from the page. |

Sensitivity slider: 20 to 80, default 40. Lower catches more, with
more false alarms.

## Install

> Store links are not live yet. This section will be updated with
> real links when each listing is approved. Do not install
> SlopBlock from any other site claiming to offer it.

| Browser | Status |
| --- | --- |
| Firefox Add-ons | Coming soon, link to be added after approval |
| Microsoft Edge Add-ons | Coming soon, link to be added after approval |
| Chrome Web Store | Coming soon, link to be added after approval |
| Direct download | Release packages will be attached to the Releases page of this repository when a public release is approved |

Firefox note: Firefox 140 or newer is required. You may also need
to grant SlopBlock access to youtube.com in its permission
settings, because Firefox treats site access as opt in.

## Privacy

Plain English summary. Full policy: [privacy.html](privacy.html)

- Local by default. With community mode off and no email signup,
  the extension makes no network calls.
- No account, no analytics, no tracking. Settings, channel lists,
  votes and counters stay in your browser.
- Community mode is optional and off by default. If you turn it on,
  SlopBlock downloads a weekly list of manually approved AI slop
  channels. If you press Report or vote, only that channel, a
  reason or vote code and a coarse score are sent. No video title,
  video ID, watch history or YouTube account is ever sent.
- Email updates are optional and off by default. The consent box is
  never pre-ticked. Your email and the topics you ticked are kept
  separate from watching, reports and votes, are never sold, and
  you can unsubscribe and delete your email anytime in settings.
- Permissions: `storage` and `alarms`, plus YouTube pages.
  Community server access is an optional permission requested only
  if you enable it.

## Honest limits

- The score is a signal, not proof that a video is AI. SlopBlock
  never claims certainty.
- Thumbnail and caption checks are style signals, not proof. Both
  are capped and need other signals to flag a video.
- Slop with a clean title, normal thumbnail and human voice can
  still pass.
- Sponsor skip only works when the creator added timestamps. It is
  not SponsorBlock and has no community database.
- YouTube changes its page layout often, so card detection may
  need updates.
- In Hide mode a flagged card is gone, so switch to Label to
  correct a false flag, or allow the channel from the popup.

## Release notes

See [RELEASE-NOTES.md](RELEASE-NOTES.md).

## Feedback and support

Please use the Issues tab of this repository.

Good reports include:

- Browser name and version, and your SlopBlock version
- What you expected, and what happened instead
- For a wrong flag: the channel name, the score, the reasons shown
  when you hover the badge, and your sensitivity setting
- A screenshot of the video card, with anything personal cropped
  out

Please do not post personal information, passwords, or private
account details in an issue. Reports about a channel help most
when they name the channel, not just one video.

Security problems: please open an issue titled `Security` without
posting exploit details or private data, and wait for a reply
before sharing more.

## Licence

Copyright (c) 2027 Prateek. All rights reserved.

SlopBlock is not open source. This repository contains
documentation, screenshots and release information only. No
licence is granted to use, copy, modify, distribute or reverse
engineer the SlopBlock extension or server, except to install and
use the official release packages for your own personal use.

SlopBlock is an independent project by Prateek. It is not made by,
endorsed by, or affiliated with YouTube or Google.
