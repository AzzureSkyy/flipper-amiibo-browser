<div align="center">

![amiibo](https://assets.nintendo.com/image/upload/f_auto/q_auto/dpr_1.5/Dev/aem-component-demo/logo-amiibo-glow)

</div>

# Flipper NFC Figure Browser

A Flipper Zero app that browses amiibo `.nfc` files by game and emulates them.
Despite the supposed MIT license anyone does not have to right to sell this
Say outside of Nintendo direct use for intended purposes alone,
this app should not be taken and resold, and or distributed on any platform Other than official Flipper App distributions, acting as a free extension to Zelda notes for Flipper users, seeing as Nfc doesn't emulate on stock Devices.
The app is licensed by Nintendo and not MIT,granting resall permissions the official 
GitHub Readme is a required read of any software informations above and beyond vauge and misdirective 
licensing that doesnt have the authority to grant resale of a Nintendo Centric product.
Before any official implementation of an official nature the app would require work for appropriate behavior
for any truly licensed Ninendo device, the flipper is the only item that this function to a minimum standard on
and all flipper applications are free to use,for people who own a flipper and do not have capacity for physical Amiibos
only Nintendo reserves the right to sell digital Amiibos in the future on a choosen platform ad NFC to be used as a Nintendo
Product. However this application Violates no sales rights as it boasts the use and possible purchase of real Amiibos
and the sale of digitally licensed NFC by Nintendo if desired at a later date. 
Nothing in the app is Nefarious or Anti Nintendo, and does not to my knowledge and the knowledge of my AI companion collect or misue any data,
Further unofficial forks or approvals in other channels are not my responsibility and explicitly rely on the responsibility 
of the User but more importantly the methods and intentions of the person altering the app.

Rights Reserved:Nintendo Corporation 

## Features (v1.3)
- Browse amiibo `.nfc` files by game (folders become menus) and emulate them as NTAG215 tags.
- Console writes are saved: owner/registration data written by the Switch is kept in the `.nfc`
  file when you press **Back**.
- **Reset** wipes owner data back to the untouched copy with one press.
- On-screen status while emulating: pages changed and the console's password logins (ok/bad).
- Works with your own dumps as well as the included library.
- **About** entry at the bottom of the game list.

## Included library
The `.nfc` files in `Flipper_SD/nfc/Amiibo/By_Game` are cleaned: comment lines removed, trimmed to
the standard 135 NTAG215 pages, and previous-owner data and write counters wiped so they can be
registered fresh on a console.

The library is sorted by the game each figure comes from (e.g. `Legend_of_Zelda/Twilight_Princess`,
`Super_Mario/Super_Mario_Odyssey`, `Splatoon/Splatoon_3`), not by release series. Where a figure
works in more than one game it is duplicated: every Smash Bros. fighter is in `Super_Smash_Bros`
and also copied (as `<Name>_(Super_Smash_Bros)`) into the folder of the game it originates from.

## Contents
- `FlipperApp/nfc_figure_browser/` - app source (`nfc_figure_browser.c`, `application.fam`) and built `.fap` in `dist/`.
- `Flipper_SD/` - ready-to-copy SD card layout:
  - `apps/NFC/nfc_figure_browser.fap`
	- `nfc/Amiibo/By_Game/...`
  - `amiibo_index.csv` / `amiibo_index.md` - library index (not needed on the device)

## Install
Copy `Flipper_SD/apps` and `Flipper_SD/nfc` to the root of the Flipper SD card, then open
**Apps > NFC > NFC Figure Browser**.

## Using your own amiibo dumps
If you own physical amiibo, you can dump them yourself and use those instead of (or alongside)
the included files:
- Scan the figure/card/band with the Flipper's **NFC > Read** and save it. It must be read as
  **NTAG215** with all 135 pages.
- Copy the saved `.nfc` file into `SD:/nfc/Amiibo/By_Game/<Game>/`. Any new folder you create
  there shows up as its own game in the app.
- Files appear in the list by file name (underscores shown as spaces), so name them as you like.
- If you replace a file that has already been changed in the app, also delete
  `SD:/apps_data/nfc_figure_browser/baseline/` (see below) so Reset does not restore the old copy.

## Reading and writing owner data
The app behaves like a real amiibo: the console can write owner/registration data to the
emulated tag.
- While emulating, the screen shows **Changed N - Back saves** once the console has written
  something (N = number of data pages changed), plus **Login ok/bad**, how many times the console's
  password login succeeded or failed. If a write seems to do nothing, these two lines show whether
  the console logged in and whether anything was written.
- Pressing **Back** saves only the data pages (4-129) back to the `.nfc` file. The UID,
  lock bytes, config/password pages, signature and the rest of the file header are never touched.
- The first time a file is changed, an untouched copy is stored in
  `SD:/apps_data/nfc_figure_browser/baseline/`.
- **Reset** (left button, one press) restores that untouched copy to both the running
  emulation and the `.nfc` file, removing ownership. If the file was never changed there is
  nothing to restore.
- Changes are only written to the SD card when you press **Back**, not while the console is
  talking to the Flipper.

## Build
```
pip install ufbt
cd FlipperApp/nfc_figure_browser
ufbt          # build
ufbt launch   # install and run over USB
```
Built against official firmware SDK 1.5.1.
