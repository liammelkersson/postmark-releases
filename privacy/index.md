---
title: Postmark privacy policy
permalink: /privacy/
---

# Postmark privacy policy

Effective 4 December 2026.

Postmark is a mail app for the Mac. It reads and sends your email straight between your Mac and your mail provider.
There is no Postmark server, no Postmark account and no analytics. We never see your email, your contacts or
how you use the app.

## What stays on your Mac

- **Your mail.** Postmark talks directly to Microsoft, Google and Apple. Email is fetched from them and sent through
  them, never through us.
- **Sign-in tokens and app passwords.** Stored only in your Mac's keychain, including the token from Sign in with Google. Never in files, settings or logs.
- **A cache of headers and previews,** so the inbox opens instantly. Full emails are never stored on disk; they are
  fetched again when you open them. Removing Postmark and its caches removes this.
- **Settings,** such as your signature, rules and blocked senders, in the app's own preferences on your Mac.
- **The assistant.** Questions you ask the assistant are answered by Apple Intelligence's on-device model. Your mail
  is never sent to a cloud model, not even Apple's Private Cloud Compute. Conversations are not saved.

## Who Postmark connects to, and why

| Service | When | What it receives |
| --- | --- | --- |
| Microsoft (`login.microsoftonline.com`, `graph.microsoft.com`) | You add a Microsoft account | Your sign-in, then requests for your mail, and for your calendar the first time you answer a meeting invite |
| Google (`accounts.google.com`, `oauth2.googleapis.com`, `imap.gmail.com`, `smtp.gmail.com`) | You add a Gmail account | Your Google sign-in (or your address and app password), then requests for your mail |
| Apple (`imap.mail.me.com`, `smtp.mail.me.com`) | You add an iCloud account | Your address and app password, then requests for your mail |
| DuckDuckGo favicons (`icons.duckduckgo.com`) | A sender has no bundled logo | The sender's web domain (like `example.com`), never your address or the email |
| svgl.app (`api.svgl.app`, `svgl.app`) | A sender is a brand in svgl's list | The list itself, and that brand's logo file |
| DuckDuckGo image proxy (`external-content.duckduckgo.com`) | You click Load images, with Hide IP address on | The image addresses in that email, so the sender sees DuckDuckGo instead of your IP address |
| The sender's own servers | You click Load images, with Hide IP address off | The image requests, as in any mail app; the sender may see your IP address |
| A newsletter's unsubscribe address | You unsubscribe, or turn on auto-unsubscribe | A one-click unsubscribe request, or an unsubscribe email from your own account |
| GitHub (`github.com`) | The app checks for updates | A request for the update feed, which includes your app version |

Logos and favicons are cached on your Mac, so each domain is asked for at most once in a while.
None of these services learns who emails you from Postmark.

Mail providers handle your mail under their own privacy policies: [Microsoft](https://privacy.microsoft.com),
[Google](https://policies.google.com/privacy) and [Apple](https://www.apple.com/legal/privacy/).

## What Postmark does not do

- No tracking, advertising, analytics or crash reporting.
- Emails load nothing from the internet until you click Load images. Tracking pixels are removed.
- Scripts in emails never run. Links open in your browser only after you click them.
- Postmark never sells, shares or uploads your data. It has no data to share.

## Access on your Mac

Postmark runs in the macOS App Sandbox. It can use the network, the files you pick and your Downloads folder, and
nothing else on your Mac. Notifications are shown by macOS and never leave your Mac.

## Google user data

When you connect a Gmail account, Postmark uses the data only to show, search, organize and send your mail inside
the app on your Mac. It is not transferred to anyone else, used for ads, or read by people. Postmark's use of
information received from Google APIs follows the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## Removing your data

Remove an account in Settings, Accounts: its token or app password is deleted from the keychain and its mail
leaves the inbox and the cache. Deleting the app and its folder in `~/Library/Containers` removes everything Postmark kept.
To stop Postmark's access to a Microsoft or Google account from the provider's side, remove the app in your
account's security settings.

## Children

Postmark is not directed at children under 13.

## Changes

If this policy changes, the new version is published here with a new date, and the app's release notes say so.

## Contact

Questions about privacy: [liammelkersson@live.se](mailto:liammelkersson@live.se).
Postmark is made by Liam Melkersson in Jönköping, Sweden.
