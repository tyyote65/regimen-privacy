# Regimen Privacy Policy

**Effective date:** pending approval. This draft was prepared December 3, 2026 and does not replace the October 9, 2026 policy until Ty Melancon reviews it, sets the effective date, and publishes it.

**Draft status:** not in effect. The live policy remains the October 9, 2026 text until this draft is approved and merged.

Regimen is a personal health tracker for iPhone, with a web portal at `https://regimen.reardenresearch.com`. It helps you log supplements, peptide schedules, workouts, food intake, and lab results, and to sync that information between your phone and the portal when you turn sync on.

## Account

The only login in this build is **Sign in with Apple**. There is no email magic-link and no other identity provider. Apple may hide your email behind a private relay address. Regimen does not require a real email address.

One Apple identity is used on iPhone and on the web. Signing out stops sync and removes the Apple session from the device keychain. It does not erase the health data already stored on that device. Deleting the account is a separate action, described below.

Regimen is not offered to residents of Washington at launch. Creating an account asks you to confirm that you are 18 or older, in the United States, and not a Washington resident. A Washington resident cannot create an account in this build.

## What is stored, and where

Until you turn sync on, what you type stays on your device, in Regimen's own app storage. After you sign in and opt in for a data type, that type is also stored in a private database and file store operated for Regimen by **Supabase** (Postgres, Auth, and private Storage). Cloudflare hosts the portal website and the DNS and TLS certificate for `regimen.reardenresearch.com`. Cloudflare is not the database, the login system, or the file store.

Data categories that can sync, each only after you turn that type on:

- Supplements, doses, dosing schedules, and peptide cycle plans you create
- Workouts, routines, sets, and rest choices
- Food, protein shake, and macro logs, plus saved favorites
- Dietary goals
- Lab panels and marker values you enter or confirm, and the lab PDF or photo you choose to upload
- Supplement label photos you choose to upload
- Optional daily summaries read from Apple Health, if you opt in
- Optional CPAP night summaries you import
- A display name, if you type one
- Your Sign in with Apple identifier, account status, and the residency attestation

Lab files and other health files stay on the device until you opt in for that type. Reference ranges shown with labs are the ranges from the lab report you provide. Regimen does not invent doses or markers.

Photos and documents are stored in a private bucket. They are not on a public URL. The app and the portal request a short-lived signed link to open a file you own.

## Sharing you start

A clinician does not get an account and cannot browse patients. If you want someone to see part of your record, you create a share link. You choose the categories, the date range, an optional label, and an expiry. The link is read-only. You can revoke it, and revocation takes effect immediately. A revoked or expired link does not open the record.

That share is the only way another person sees your Regimen data. It is not a second login method.

## Apple Health (HealthKit)

HealthKit access on the device stays **read-only**. Regimen does not write to Apple Health. If you opt in, daily aggregates you choose may be copied to your Regimen account so the portal can show them. Those values are not sold, not used for advertising, and not shared with a third party except Supabase as the processor that stores your account, and except a share link you create.

You can turn Health access off in the Health app or in iOS Settings.

## Deletion

You can delete your account from the iOS app and from the portal. Deletion removes the account, the synced rows, the stored files, and any share links. A later sign-in is a new empty account. Deleting the account does not by itself erase a separate on-device copy unless you also choose to delete local data.

## Retention and backups

Synced data is kept until you delete it or delete the account. Supabase and Cloudflare may keep encrypted backups for a limited period under their own operations. The published policy, once approved, should name that backup window after Ty confirms it with the processor. This draft does not invent a retention number.

If you use iPhone backups (iCloud or a computer), Apple may include the on-device copy of Regimen under your own backup settings. That device backup is separate from Regimen's server.

## Encryption

The portal and the API are served over TLS. The processor encrypts stored data at rest. Optional encryption of lab originals on the device, before upload, may be added; this draft does not claim that it is already on.

## No ads, no sale

Regimen does not sell your information and does not use it for advertising. The portal does not include an advertising or analytics SDK unless a later, separate change is approved and this policy is updated first.

## Other device permissions

- **Bluetooth:** used only to connect to a meter you choose to pair.
- **Photo library:** used only for files you pick.
- **Notifications:** local reminders and rest timers stay on the device. They are not sent from a server.
- **Face ID:** iOS handles any Face ID check. Regimen does not receive face data.

## Links and exports

Some screens link to outside sites, such as PubMed. Those sites have their own policies. Export sends a file only where you choose to send it.

## TestFlight

If you test through TestFlight, Apple collects crash and usage information under Apple's policies and may share it with the developer. That is separate from the account sync described above.

## Not medical advice

Regimen is for personal tracking. Peptide and supplement information is educational and is not medical advice, not a prescription, and not a dosing instruction. Discuss changes with your clinician.

## Changes

If this policy changes, the updated version will be posted at this same address with a new effective date. No sync build is submitted for review until this rewrite is approved and the App Store privacy labels are updated to match it.

## Contact

Questions about this policy: ty.melancon@reardenresearch.com
