# SlopBlock Privacy Policy

By Prateek. Last updated 1 January 2027.

This policy is written in easy English. It explains what data
SlopBlock uses, what it never collects, and the choices you have.
Please also read the [Terms and Conditions](TERMS.md).

## The short version

- **Local by default.** Scoring happens on your device.
- **No account.** You never need to sign up to use SlopBlock.
- **No tracking.** No analytics, no advertising, no tracking
  cookies.
- **Optional extras stay optional.** Community mode and email
  updates are off by default and only work if you turn them on.
- **Your data is never sold.**

## 1. Data that stays on your device

SlopBlock reads video cards on YouTube pages you open: title,
channel name, and weak thumbnail or caption style signals. This is
used only to calculate the score on your device.

These stay in your browser and are not sent anywhere:

- your settings and sensitivity choice;
- your block list and always-allow list;
- your local votes and counters;
- video titles, video IDs and captions that were checked.

With community mode off and no email signup, SlopBlock makes no
network calls.

## 2. Optional community mode

Community mode is off by default. If you turn it on:

- SlopBlock downloads a weekly list of manually approved AI-slop
  channels from the SlopBlock server.
- Only when you press **Report AI** or vote does it send: the
  channel, a reason or vote code, and a coarse score bucket.
- It never sends video titles, video IDs, watch history, or your
  YouTube account details.
- Reporter identity is stored only as a salted hash, so reports
  from the same person can be counted once without knowing who
  they are.
- Reports and votes are kept for up to 180 days, then deleted by
  the weekly cleanup.

You can turn community mode off at any time in settings. Local
blocking and allowing keep working without it.

## 3. Optional email updates

Email updates are off by default, are never required, and the
consent box is never pre-ticked.

If you subscribe, the server stores only:

- your email address;
- the topics you ticked yourself (never guessed from videos you
  watch, reports or votes);
- when you consented, and the consent version.

Email data is kept in a separate table. It is never linked to your
reports, votes, watching or YouTube account. It is used only to
send updates about your picked topics. It is never sold or shared
for advertising.

You can update your topics, or unsubscribe and delete your email,
at any time in SlopBlock settings. Unsubscribing deletes your
email from the server. Subscriber emails are also deleted after
24 months without refreshed consent.

## 4. What is never collected

The SlopBlock service does not store:

- IP addresses or user agents;
- video titles, video IDs or watch history;
- YouTube account details or passwords;
- free-text reports;
- location data.

SlopBlock has no analytics and sets no tracking cookies.

## 5. Service providers

SlopBlock uses a small number of providers only to run the
service:

- **Cloudflare** hosts the optional community and email server.
  Like any host, Cloudflare processes network metadata to route
  requests. That routing data is outside SlopBlock's own storage.
- **GitHub** hosts the public SlopBlock page, privacy policy,
  terms and issue tracker. If you open an issue, GitHub's own
  privacy policy applies to that.
- **Browser stores** (such as Firefox Add-ons, Microsoft Edge
  Add-ons or the Chrome Web Store) handle installation and
  updates. Their privacy policies apply to that.

No provider is given your email or reports for advertising.

## 6. Security

- Community and email data is sent over HTTPS.
- Reports use hashed reporter identity, rate limits and manual
  review before any channel reaches the public blocklist.
- Email manage tokens are stored only as hashes.
- The extension asks only for the permissions it needs:
  `storage` and `alarms`, YouTube pages, and, only if you enable
  it, access to the community server.

No system is perfect. If you find a security problem, please open
an issue titled `Security` in the public repository, without
exploit details or private data, and wait for a reply.

## 7. Your choices and rights

You can at any time:

- turn community mode off;
- clear your local lists and settings by removing the extension
  or clearing its browser storage;
- update your email topics, or unsubscribe and delete your email,
  in settings;
- ask what email data is stored about you, or ask for it to be
  deleted, by opening an issue in the public repository. Please
  do not post your full email address or other personal
  information in a public issue; say that you need a private way
  to confirm it.

## 8. Children

SlopBlock is a general tool for YouTube users. Email updates
should only be used by someone old enough to consent to email
updates where they live. If a child's email was subscribed by
mistake, unsubscribe in settings to delete it, or ask through the
public repository.

## 9. Changes to this policy

This policy may be updated when SlopBlock changes. The new version
will be posted in this repository with a new "last updated" date.
Important changes will also be noted in the release notes.

## 10. Contact

Questions about privacy: please open an issue in the public
SlopBlock repository. Please do not post personal information,
passwords or private account details in an issue.
