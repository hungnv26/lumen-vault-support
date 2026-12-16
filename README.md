# Lumen Vault: help and support

Lumen Vault is a Mac app that turns folders full of photos and videos into a library you
can find things in: by date, place, camera and kind. Everything is worked out on your Mac.
No account, no cloud, no network.

This page is for help. The app itself is on the Mac App Store.

- **A question or a problem:** [open an issue](https://github.com/hungnv26/lumen-vault-support/issues/new). Say
  which version you have (Settings and status > About and licences), your macOS version,
  and what you pressed. This page is public, so please do not attach private photos.
- **Privacy:** [the privacy policy](PRIVACY.md). In short: the app collects nothing.

## First steps

1. Press **Choose a folder…** and pick a folder that holds photos or videos. The app opens
   again by itself once, then lists what it finds.
2. Preview pictures and the kinds of photo fill in while the app is open. **Settings and
   status > Background work** shows how far it is. On a laptop this waits for mains power.
3. Add more folders, or take one away, under **Settings > Folders**.

## Common questions

**Does it change my photos?** Not by itself. A file is added, moved or deleted only when
you press the button for it. Edits are kept beside your photo, which stays as it is; "Save
a copy" writes a new file.

**Where do deleted files go?** Into a folder named "Lumen Vault Bin" inside your library
folder. Only you empty it. The original of a converted video goes there too.

**How do I import from an iPhone?** Connect it with a cable, unlock it and tap Trust, then
open **iPhone: import and free space**. Photos are copied; nothing leaves the
phone unless you ask for that separately and confirm it.

**My folder is on an external drive.** Connect the drive before you open the app. If macOS
no longer gives access to it, choose the folder once more.

**What does it need?** A Mac with Apple silicon and macOS 13 or newer.

**How do I remove everything the app made?** Delete the app, then the folder
`~/Library/Containers/net.hungngo.LumenVault`. Your photos stay where they are.

## Open-source parts

Lumen Vault contains FFmpeg 8.1.2 under the GNU Lesser General Public License 2.1 or later,
as two separate programs, built from the unchanged source at
[ffmpeg.org](https://ffmpeg.org/releases/ffmpeg-8.1.2.tar.xz), and the GeoNames list of
towns (CC BY 4.0). The licences, the build options and the build recipe are in the app:
**About and licences > Show the licence files**.
