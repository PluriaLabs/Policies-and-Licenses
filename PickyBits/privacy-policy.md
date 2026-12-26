# PickyBits Privacy Policy

**Effective:** when PickyBits is first released

**Publisher:** PluriaLabs

**Privacy contact:** support@plurialabs.com

PickyBits is a hex editor and binary analyzer for Mac and iPad. It is designed to work without an account, advertising, analytics or tracking.

This policy explains how the PickyBits app handles information. It also explains what PluriaLabs receives if you contact us directly. It does not govern Apple, GitHub, a storage or sync service you use, a program you connect to PickyBits, or another third-party service. Those parties apply their own terms and privacy policies.

## The short version

- PickyBits does not require or provide an account. You need a GitHub account only if you choose to file a bug report.
- PickyBits contains no advertising, analytics SDK, tracking SDK or PluriaLabs-operated telemetry service.
- Your files, captures, searches and grammars are processed on your device. PluriaLabs does not receive them.
- PickyBits does not upload your files. If you ask it to show a position from a file on a map, the map for that position is loaded from Apple.
- A diagnostic log stays on your device unless you choose to copy, save or submit it. Bug reports are public.
- Every PickyBits feature is free. Supporting development and voting on the roadmap are optional.

## Your files

PickyBits reads and changes the files you open or create. They stay where you keep them. If that is a location that syncs or shares files, such as iCloud Drive, the provider handles them under its own terms.

Files and network captures can contain personal information, including other people's. You are responsible for having the right to open, capture and share them.

## Live streams on Mac

When you start a live stream, PickyBits listens for one program on your own Mac, at the address 127.0.0.1. Other computers cannot connect to it. It accepts only a program that presents the one-time token shown to you. The bytes received are stored on your Mac and are not sent anywhere else. Tools you run to produce them, such as tcpdump, are not part of PickyBits.

## Information stored on your device

- **Recovery data.** While you have unsaved changes, PickyBits keeps the changed bytes and the file's location so they can be recovered after a crash.
- **Grammars.** Grammars you make or import, and any test files you save with them.
- **Themes and settings.** Your themes and preferences.
- **Bookmarks.** The places you mark in files, with their names and comments.
- **Character tables and rules.** The character table (.tbl) and YARA rule files you add, kept as copies.
- **Diagnostic log and crash reports.** Described below.
- **Bug reports.** A list of the reports you filed or follow from PickyBits and what was last seen of each. If you sign in to GitHub, your user name and access token are kept in the Keychain on that device only.
- **Voting credits.** A list of the credits you bought, received and used, and a copy of the latest roadmap.

Saving a document or discarding its changes removes its recovery record. Deleting the app removes the files stored inside it; Keychain items and device backups are handled by Apple's systems and your settings.

## Copying, exporting and printing

When you copy bytes they go to the system clipboard, which other apps and, if you use it, Universal Clipboard can read. Exported, shared and printed material goes where you send it. An exported grammar contains whatever you put in it, such as names and descriptions.

## Diagnostic log and crash reports

PickyBits keeps a log on your device to help find faults. Warnings and errors are always recorded. More detailed recording is off until you turn it on, and stops by itself after 24 hours, or after 30 minutes when you record a problem in order to report it. PickyBits also keeps the crash and performance reports that Apple's system delivers to it.

An entry holds the time, what happened, technical details such as error codes, and the part of the app concerned. PickyBits is built to leave the contents of your files and your search patterns out, and removes web addresses, file paths, quoted file names and access keys before writing an entry. Automatic removal cannot catch everything, so read the log before you share it.

Nothing in the log is sent to PluriaLabs automatically. It leaves your device only when you copy it, save it as a report or add it to a bug report. A saved report can include the full crash details from Apple's system, which you can switch off. Text copied for a bug report is cleared from the clipboard after about 15 minutes. You can clear the log at any time.

## Bug reports

Bug reports are issues in PluriaLabs' public [support repository on GitHub](https://github.com/PluriaLabs/Support). **Anyone can read them, including your GitHub user name, what you wrote and any log you added.** Never include passwords, keys, the contents of private files or other people's personal information.

You can file a report on GitHub's website, which PickyBits opens with your PickyBits and system versions filled in, or, where the app offers it, from within the app. To file from the app, you sign in on GitHub with a short code; PickyBits never receives your GitHub password. It sends GitHub your title, description, steps, any file details you typed, the PickyBits and system versions and, if you choose, the diagnostic log.

PickyBits then checks GitHub from time to time for replies and status changes to those reports, including when it is in the background if your system allows it, and can notify you. When you are signed in it also looks for PickyBits reports you filed elsewhere. You can turn notifications off for a report, stop tracking it or sign out. Signing out removes the token from your device; to withdraw access at GitHub too, remove it in your GitHub account settings. Signing out or deleting the app does not delete reports on GitHub. GitHub handles what you send under [its privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Supporting PickyBits and roadmap voting

You may subscribe monthly for three voting credits, or buy single credits. Apple processes every purchase; PluriaLabs does not receive your payment-card details or Apple Account password.

- Your list of credits is kept on your device and, where iCloud voting is available and you are signed in to iCloud, in your private iCloud database, which PluriaLabs cannot read.
- When you vote, a record is written to a public iCloud (CloudKit) database that PluriaLabs operates. It holds the roadmap item and round, the number of credits used, a random identifier, an identifier CloudKit assigns to you for this app, and the time. It holds no name, email address or file. Others may be able to see vote records.

## Maps

The Preview tab can read a latitude and longitude from a file and show the place on a map. Nothing is sent until you select Show Map. PickyBits then loads the map from Apple Maps, so Apple receives the area shown, which tells it roughly where the position is, along with ordinary information such as your IP address. A new position is not sent until you select Show Map again. Apple handles this under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

## Other network connections

When PickyBits opens, it downloads the public roadmap from GitHub, asks Apple's App Store what support options are offered and, where voting is available, reads the vote counts from iCloud. These requests carry none of your files. As with any internet connection, GitHub and Apple can see ordinary information such as your IP address, the time and what was requested.

## Apple services and diagnostics

Apple processes App Store downloads, updates, purchases, device backups and other Apple services under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/). Apple may provide PluriaLabs with sales reporting and, if you have enabled sharing with app developers, crash or performance diagnostics. We use this only to distribute the app, understand crashes and improve reliability.

## Information you send to PluriaLabs

If you email us or otherwise contact us, we receive what you choose to provide, such as your email address, name, message and attachments. We use it to respond, provide support, investigate reliability or security problems, keep appropriate records and comply with legal obligations, and keep it only as long as reasonably necessary. Our email and infrastructure providers may process it on our behalf, possibly in other countries, with safeguards where law requires them. We do not sell it, share it for cross-context behavioral advertising or use it to train an AI model.

Do not send us files or captures that hold passwords, keys or other people's personal information.

## Your choices and privacy rights

You can leave detailed recording off, clear the diagnostic log, decide what goes into a bug report, stop tracking reports, sign out of GitHub, and use every feature without buying anything. To ask us to remove a public report or your vote records, email support@plurialabs.com.

Privacy laws may give you rights over personal information PluriaLabs holds about you, including access, correction, deletion, objection, restriction and portability. To make a request, email support@plurialabs.com. Because we do not receive your files or app data, we cannot retrieve or delete what is on your device. You may also complain to the data-protection authority where you live. PluriaLabs will not discriminate against you for exercising a privacy right.

## Children

PickyBits is not directed to children, and PluriaLabs does not knowingly collect personal information from children through the app. If you believe a child sent personal information directly to PluriaLabs, contact support@plurialabs.com.

## Security

PickyBits limits what reaches PluriaLabs by doing its work on your device. No storage or transmission method is completely secure. Protect your device and keep system software current.

## Changes to this policy

We may update this policy to reflect changes in PickyBits, law or third-party services. The current version will be posted at this address with a revised effective date.

## Contact

**PluriaLabs**

**Email:** support@plurialabs.com
