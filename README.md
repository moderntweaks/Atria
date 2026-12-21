# Atria

## Modern Tweaks build

This is [Modern Tweaks](https://mtweak.dev/)'s fork of **[ren7995/Atria](https://github.com/ren7995/Atria)**, by ren7995, through [CySxL's fork](https://github.com/CySxL/Atria) for iOS 16 and 17, which this one starts from. All credit for the tweak goes to its authors; this fork only makes it work on iOS 27. It was tried on iOS 27.2.1 in [Carryseed](https://carryseed.com/) on an iPhone 14 and an iPhone Duo.

Get it from the package source **https://mtweak.dev/repo/** (rootless and RootHide), or build it with Theos: `make package THEOS_PACKAGE_SCHEME=rootless FINALPACKAGE=1`, or for RootHide with [RootHide's Theos](https://github.com/roothide/theos) and `THEOS_PACKAGE_SCHEME=roothide`. More: https://mtweak.dev/tweaks/atria/

What this fork changes:

- Edit Layout, Edit Page Dots and Edit Page Labels in an icon's menu open Atria's editor on iOS 26 and later, where SpringBoard asks the icon manager before it acts on a menu item.
- Lifting an icon to move it no longer hangs SpringBoard: a list model Atria has not placed yet no longer reports a 32767 × 32767 grid, which iOS 27 walks cell by cell.
- A folder's icon on the Home Screen shows its small icons again: Atria's stand-ins for a list model it has not placed yet now leave folders' own lists alone.
- The floating dock's background is found on iOS 26 and later, where `-[SBFloatingDockView backgroundView]` is gone (SpringBoard crashed on an unfolded iPhone Duo).
- On an iPhone Duo the rows and columns you set apply to the outer screen; the unfolded screen keeps iOS's own grid, which is laid out like an iPad's.
- Builds with today's Theos and clang.

The license is the original's. Report problems with this build at https://github.com/moderntweaks/Atria/issues, not to the original authors.

---

A proper homescreen layout editor for iOS 13-16

This fork adds roothide support, icon label offsets and App Library category
editing, and carries a batch of bug fixes on top of 1.4.1. [Changes.md](Changes.md) has the details.

## License
Please refer to LICENSE file
