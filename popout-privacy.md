---
layout: page
title: PopOut Privacy Policy
permalink: /popout/privacy/
---

**Effective date:** 22-09-2026 (last updated 15-12-2026)

<!-- Maintainer note (not shown on the page): this file is published at https://ajphukan.github.io/popout/privacy/ (copy it to the Pages repo as popout-privacy.md). It describes PopOut's real behaviour and must be re-checked against the app whenever that behaviour changes. -->

PopOut ("the app") turns your phone into an instant-film camera. This
policy explains what data the app collects, how it's used, and what stays
on your device versus what leaves it.

## Summary

PopOut does not have accounts, does not need the internet for any of its
features, does not show ads, and does not track you. Every photo you take
stays on your device unless you personally choose to share it or export a
backup file — PopOut never uploads anything anywhere on its own. The one
thing that leaves your phone is a small amount of technical information
(no pictures, no personal details) that Google's ML Kit libraries inside the
app send to Google, described under "Technical diagnostics" below.

## Data the app collects

**Photos.** When you take a photo, PopOut saves the finished print to
`Pictures/PopOut` on your device, exactly like a normal camera app, and
keeps a private, unprocessed "negative" copy in the app's own storage so
you can change its look or border later. A collage you export from
Collage Studio is saved separately, to `Pictures/PopOut Canvas`. None of
this ever leaves your device except when you explicitly choose to share a
photo (Android's own share sheet) or create a backup file (see below) —
you control exactly where that copy goes.

**Photo metadata.** A local, on-device database records details about
your own photos — capture date, which film look/border was applied,
favorites, album membership, and any short note you write on the back of a
print — so the app can show your scrapbook,
filter it, and let you re-edit a print later. This database is never sent
anywhere; it exists only to make the app work.

**Approximate place (optional, off by default).** If you turn on "Remember where photos are taken" in Settings, Android asks you for permission to use your *approximate* location. While the setting is on, each new photo taken with the PopOut camera stores where your phone last was, rounded to about one kilometre, in the same on-device database. It uses the position your phone already knows; PopOut makes no network request for it. The "Places" list in the Scrapbook shows these places and, when you tap one, hands that spot to the map app you have installed (which then works under its own policy). Photos you import, and photos taken before you turned the setting on, have no place. Turning the setting off stops new places being saved; places already saved stay until you delete the photos. If you create a backup file, saved places are in it.

**What is in your pictures (on-device).** The "Name what is in my prints" option in the Scrapbook's menu uses a small image-recognition model that is part of the app and runs entirely on your phone, with no internet. It stores a few plain words per print (such as "beach" or "dog") in the on-device database so the Scrapbook search can find the print. Nothing is sent anywhere. Animated GIFs and MP4 videos (for example for Instagram) are made on the phone in the same way, can be saved to your gallery (`Pictures/PopOut Canvas` and `Movies/PopOut Canvas`), and go only where you share them.

**Faces in the camera and in your prints (on-device).** The optional smile shutter, and the stickers that sit on faces (such as glasses or a hat), use a small face-detection model that is part of the app. It finds where faces are, and whether they are smiling or have their eyes open, on your phone only. Nothing about a face is stored or sent anywhere, and PopOut does not identify anyone.

**Settings (on-device).** Your choices, such as the theme, camera options, speed for GIFs and videos, and reminders, are kept in the app's settings on your phone.

**Android's automatic backup.** If you have Android's own backup turned on, Android may copy PopOut's small settings file (your choices, such as the theme and camera options) to your Google account, under Google's terms. PopOut keeps everything that holds a picture out of that backup and out of a phone-to-phone transfer: the photo database, the private negatives, the uncut originals, the Recently deleted copies, your own backgrounds and stickers. To move your photos to a new phone, use PopOut's own encrypted backup file.

**Technical diagnostics (sent to Google by ML Kit).** PopOut uses Google's ML Kit libraries for its on-device face finding, picture words, text reading and cut-out features. Those libraries send Google technical diagnostics and usage statistics over an encrypted (HTTPS) connection: your phone's make, model and Android version, PopOut's package name and version, a random per-installation identifier that is not meant to identify you or your phone, and how a feature performed (timing, image size and format, event and error codes). Your pictures, their contents, your location and anything you type are never part of this. Google says it does not pass this data to third parties. PopOut itself does not receive it and cannot turn it off; it is governed by Google's privacy policy.

**Days the app was opened (on-device).** PopOut keeps, in its settings on your phone, a count of the different days you opened the app and the last day counted. It is used only to decide how much of a short message in the About screen is shown. It is not sent anywhere by PopOut, is not part of PopOut's own backup file, and is gone when you delete the app's data. (It is kept in the settings file, so Android's automatic backup, described above, may copy it if you have that turned on.)

**Biometric confirmation.** If you use the optional Locked Album feature
to hide specific photos, PopOut asks Android's own `BiometricPrompt`
system (your fingerprint, face, or device screen lock) to confirm it's
you. PopOut never builds, sees, or stores your fingerprint, face data, or
PIN/pattern/password itself — it only receives a yes/no answer from
Android.

## What PopOut does not do

- No account creation or sign-in of any kind.
- No cloud photo backup or sync — PopOut has no server to sync to.
- No analytics, crash reporting, or usage tracking of PopOut's own, and no advertising or tracking SDKs. (The only technical data sent is Google's ML Kit diagnostics, described above. If you have chosen to share usage and diagnostics data with Google on your phone, Google Play may show the developer anonymous crash reports; that is Google's feature, not something PopOut sends.)
- No advertising, and no data shared with advertisers or any other third
  party.
- No location access unless you turn on the optional setting "Remember where photos are taken" (off by default; see "Approximate place" below). When you import a photo, PopOut reads only the date it was taken; the photo's own location is never read or stored, and the original photo is never changed.
- PopOut's camera, editing, and scrapbook features all work fully offline.
  PopOut's own code makes no network requests. The only network use is by
  Google's libraries inside the app: ML Kit's technical diagnostics (above),
  and Google Play services, which may download an on-device model once (see
  below), and by your browser or the Play Store when you open a link from
  PopOut.
- A backup file is encrypted with your passphrase and saved where you choose; if you tick "Include uncut originals" it also holds the full camera pictures. PopOut never uploads it.
- When you delete a photo in PopOut, a private copy is kept inside the app
  for 30 days in "Recently deleted" so you can get it back, then it is removed
  for good. It is never sent anywhere; you can empty it at any time.
- The "Cut out" sticker feature uses a small on-device model. The first
  time you use it, Google Play services (not PopOut) may download that
  model, which needs a connection once. Your picture is processed on your
  phone and is never sent anywhere.
- The "Read the text in this print" button works the same way: it uses a
  small on-device text reader that Google Play services (not PopOut) may
  download once. Your picture is read on your phone and is never sent
  anywhere, and nothing is kept unless you choose to add the words to the
  note on the back of the print.

## Sharing, contact sheets and feedback

When you share a print (including the "on a table" pictures), PopOut hands
the picture to Android's share sheet through a temporary file in its own
cache; where it goes after that is up to the app you choose. A contact sheet
PDF is saved only to the location you pick. "Rate" opens PopOut's page in
the Play Store app, "Privacy policy" in About opens this page in your browser, and "Send feedback" opens your own email app with a
pre-addressed message — nothing is sent unless you send it, and PopOut adds
nothing to it beyond the app version, phone model and Android version, which you can see and delete before sending.

## Backup files

Settings includes an optional "Backup & Restore" feature that exports your
whole scrapbook (photos, edits, favorites, albums, notes, your own backgrounds, stickers, looks and borders, and your camera settings) to a single file,
encrypted (AES-256-GCM) with a passphrase only you know. This file is
created only when you explicitly choose to create one, is saved only to a
location you pick yourself, and is never transmitted anywhere by PopOut —
it exists purely so you can move your photos to a new phone or keep your
own backup copy.

## How to delete your data from PopOut

PopOut has no account and no server, so there is no "request" to submit or
wait on — every deletion below happens instantly, entirely on your own
device, the moment you take the action.

**To delete an individual photo:** open it in the Scrapbook and choose
Delete. This removes it from your device (and, per Android's own delete
flow on newer versions, may ask you to confirm) — its private negative and
metadata row are cleaned up as part of the same action.

**To delete everything at once:** uninstall PopOut. This immediately
removes all of the app's own private data from your device — every
negative and the whole metadata database — with nothing left behind and
nothing recoverable afterward. Note that the prints themselves (in
`Pictures/PopOut` and `Pictures/PopOut Canvas`) live in your device's
general photo storage, not inside PopOut itself, so uninstalling the app
does not delete them — remove those separately from your Gallery/Photos
app if you want them gone too.

**What's kept, and by whom, after any of the above:** nothing from PopOut. There is no
PopOut server, so there is no copy anywhere for anyone to retain or delete
on your behalf. (Google's ML Kit diagnostics, described above, contain no
pictures or personal details and cannot be linked back to you by PopOut.)

## Permissions PopOut requests, and why

| Permission | Why |
|---|---|
| Camera | To take the photo you're capturing. |
| Storage (read/write, Android 9 and below only) | To save prints to, and read them back from, `Pictures/PopOut`. Not requested on Android 10+, which needs no permission for an app to manage its own gallery files. |
| Notifications (Android 13+) | Only if you turn on the optional "Reminders" setting (off by default): a local reminder if you haven't taken a photo in a while and, if you also turn on "One print a day", an evening nudge on days with no print yet. Both are created on your device; nothing is sent over the network. |
| Approximate location | Only if you turn on the optional "Remember where photos are taken" setting (off by default): to save roughly where each new photo was taken, to about a kilometre. PopOut never asks for precise location. |
| Internet and network state | Listed in the app because Google's ML Kit libraries include them. They are used for the technical diagnostics described above and so Google Play services can download an on-device model once. PopOut's own code makes no network requests. |
| Biometric | Only used if you turn on the optional Locked Album feature — see "Biometric confirmation" above. |

## Children's privacy

PopOut does not knowingly collect any personal information from anyone,
including children. Everything described above stays on-device, apart from
the technical diagnostics that Google's ML Kit libraries send to Google,
which contain no pictures and no personal details.

## Changes to this policy

If PopOut's data practices ever change, this document will be updated
before that change ships, and the "Effective date" above will change to
match.

## Contact

PopOut is published by ANKUR JYOTI PHUKAN.

Questions about this policy: ajphukans@gmail.com, or the contact address
listed on PopOut's Google Play Store page.
