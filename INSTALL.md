# Installing CrewDB

CrewDB is a small app for running a student film set as the 1st AD: crew,
schedules, call sheets, locations, budgets and gear, all in one place.

## What you need

- **A Mac with Apple silicon** (M1 or newer). To check, open the Apple menu
  and choose **About This Mac**. It should say **Chip: Apple M…**. Macs with
  an Intel processor can't run this version.
- **macOS 13 Ventura or newer** (same window, next to "macOS").

## Install

1. Download CrewDB:
   **https://github.com/tommyvd02-ui/crewdb-releases/releases/latest/download/CrewDB_AppleSilicon.dmg**
2. Open **CrewDB_AppleSilicon.dmg** from your Downloads folder. A window opens
   with CrewDB and a shortcut to your Applications folder.
3. **Drag CrewDB into Applications.**
4. Close the window and eject the disk image (click ⏏ next to "CrewDB" in the
   Finder sidebar). You can delete the .dmg file now.
5. Open CrewDB from your Applications folder, or press ⌘-Space and type
   "CrewDB".

> **Run CrewDB from Applications.** Don't open it straight from the disk image
> or your Downloads folder. CrewDB can't install its own updates from either
> place.

## The first time you open it

macOS asks: *"CrewDB" is an app downloaded from the Internet. Are you sure you
want to open it?* Click **Open**. CrewDB is signed and checked by Apple, so
you'll only see this once.

If macOS says CrewDB **can't be opened at all**, your Mac is probably an Intel
Mac or is running a macOS version older than 13.

## Saving exports

The first time you export something (a call sheet PDF, a spreadsheet), macOS
asks whether CrewDB may use your **Downloads** folder. Click **Allow**. Exports
are saved there.

If you clicked "Don't Allow" by mistake, open System Settings › Privacy &
Security › Files and Folders, find CrewDB, and turn on **Downloads**.

## Updates

CrewDB checks for new versions by itself. When one is ready, you'll see
**Restart to update**. Click it and CrewDB reopens on the new version with
your data untouched. You never need to download the disk image again.

Your version number is at the bottom of **Settings**.

If you see a message instead of **Restart to update**, it says what to fix:

- **Running from the disk image or another drive.** CrewDB only updates
  itself on your Mac's own disk, so a copy on a USB stick or external drive
  (anything under /Volumes) never updates, even if you can save to that
  drive. Drag CrewDB into Applications and open it from there.
- **Locked in Finder.** Select CrewDB (or the folder it names) in Finder,
  choose **File › Get Info**, untick **Locked**, then open CrewDB again.
- **Quote marks or backslashes in the path.** The updater can't handle a
  folder or app name with `'`, `"` or `\` in it. Drag CrewDB straight into
  Applications, named just CrewDB.

## Where your data lives

Everything is stored on your Mac, in:

```
~/Library/Application Support/com.tommyvandyke.crewdb.public
```

To open that folder, click **Show Data Folder** in **Settings › Backups**
(or go to Finder › Go › Go to Folder…, then paste the path).

- CrewDB keeps backup snapshots while you work, when you quit, and before any
  restore. To go back to an earlier state, open **Settings › Backups** and
  click **Restore** next to the snapshot you want.
- Your Google sign-in and API keys are kept in that folder too, in their own
  file, **credentials.json**, which only your Mac account can read. Backups,
  Export All Data and the recovery screen never copy it, so restoring a
  backup keeps you signed in.
- Deleting the app doesn't delete your data. If you install CrewDB again,
  everything is still there.
- **Moving to a new Mac:** quit CrewDB, then copy that whole folder to the
  same place on the new Mac before you open CrewDB there. Or click **Export
  All Data** in Settings › Backups, copy the file it saves to Downloads to the
  new Mac, and use **Import Data…** there. An export leaves out your Google
  sign-in and API keys, so connect Google again on the new Mac.

## Optional: Google Maps and Google Drive

CrewDB works fully without Google. Two extras live under **Settings ›
Advanced**, and both use your own Google Cloud account:

- **Google Maps:** add your own Maps API key to get address and business
  search, plus a **Map** tab in each project's Production section.
- **Google Drive:** connect your own Google OAuth client, and CrewDB can create
  a folder for each project and upload call sheets to it. Re-exporting a call
  sheet replaces its PDF there, so a link you've already shared shows the new
  version. This one is for people comfortable with the Google Cloud console.

## Reporting a bug

Send Tommy a message and include:

1. **Diagnostics:** in Settings › Reporting a Bug, click **Copy Diagnostics**
   and paste it into the message. It has your CrewDB and macOS versions,
   how many people and projects you have, and whether Maps and Drive are set
   up; never a sign-in or key.
2. **What you did, step by step,** what you expected to happen, and what
   happened instead.
3. **A screenshot.** Press ⌘-Shift-4 and drag over the problem, or press
   ⌘-Shift-5 to record the screen.
4. **The log, if he asks for it.** Settings › Reporting a Bug › **Show Logs**
   shows CrewDB's log file in Finder; attach it to the message.

Please don't send your data folder unless he asks for it. It holds your
crew's phone numbers and emails, and your Google sign-in and API keys (in
credentials.json; never send that file). If he
asks for your data, send an **Export All Data** file instead: it has no
sign-ins or keys (it still has your crew's contact details).

## Uninstalling

Drag CrewDB from Applications to the Trash. Your data folder (above) stays
behind. Delete it too if you want to remove everything.
