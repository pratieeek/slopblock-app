# SlopBlock release notes

By Prateek. Newest first. Store links will be added to the README
when each listing is approved.

## 0.7.3

Downloadable release. Firefox and Edge store listings for 0.7.2 are
in review; 0.7.3 will be submitted as the next store update.

Download: https://github.com/pratieeek/slopblock-app/releases/tag/v0.7.3

- Hover preview no longer plays over blurred or hidden flagged
  videos. Hover only peeks at the static thumbnail.
- Removed the on-card Not AI button for a cleaner card. Correct a
  wrong flag with **Always allow** in the popup.
- Accuracy: Hinglish AI slop phrases, acronym channel names such
  as AIStoriesDaily, and a feed-pattern signal when the same
  channel or title template fills the feed. News and fact-check
  reporting on AI videos is protected.
- Speed: scans run at idle time, the observer ignores SlopBlock's
  own badges, and thumbnail checks reuse one canvas.
- UI: popup score bar with plain reasons, sensitivity labelled
  strict, balanced or relaxed, a settings Start here card, and a
  first-run welcome card. Label mode is still the calm start.
- Shorts: newer Shorts card titles are scored, and Hide mode
  auto-skip only fires for the Short actually on screen.
- Settings: cleaner layout and a **Check for updates** button.
  It checks only when you press it and sends nothing about you.

## 0.7.2

Downloadable release. Firefox and Edge store listings are in review.

Download: https://github.com/pratieeek/slopblock-app/releases/tag/v0.7.2

- Scores YouTube home, search, sidebar and Shorts video cards from
  0 to 100 on your device, using title and channel signals, AI tool
  names, faceless automation patterns and a capped learned
  title-pattern model.
- Label, Blur and Hide modes, with a sensitivity slider from 20 to
  80 (default 40) and reasons on badge hover.
- Human reviews, tutorials, comparisons and documentaries about AI
  are protected from being flagged like faceless AI channels.
- Local thumbnail style signals and a robot voice captions check,
  both capped so neither can flag a video alone.
- Report AI and Not AI buttons with Undo. Block and always-allow
  channel lists stay in your browser.
- Optional sponsor chapter skip using description timestamps, off
  by default.
- Optional community blocklist and channel-only reports and votes,
  off by default. Manual approval decides the public blocklist.
- Optional email updates with topics you tick yourself, off by
  default, kept separate from watching, reports and votes.
  Unsubscribe in settings deletes your email.
- Privacy: no account, no analytics, no tracking. With community
  mode off and no email signup, the extension makes no network
  calls. Full policy in [privacy.html](privacy.html).
- Firefox 140 or newer required on Firefox.

Known limits for this release are listed under Honest limits in
the [README](README.md).
