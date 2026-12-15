# WiFi Pineapple Pager Themes

Thirteen unofficial fan themes for the Hak5 WiFi Pineapple Pager. Each folder includes a Dashboard preview, seven main scenes, six keyboard layouts and themed system screens for the 480 × 222 display. Pick a theme below to see its inspiration, palette and installation notes.

## What’s included

Each theme covers the Dashboard, Pager Portal, Alerts, Payloads, Recon, PineAP and Settings. The same palette carries through to the keyboards, startup screens, lock screens, status indicators, dialogs, quick settings and system warnings. The Pager draws live text and input at runtime.

| Halo keyboard | Vice City keypad | Dune III button lock |
| --- | --- | --- |
| ![Halo keyboard](themes/02_halo/assets/keyboard/keyboard_layout_lower.png) | ![GTA VI numeric keyboard](themes/04_gta_6/assets/keyboard/keyboard_layout_numeric.png) | ![Dune III button lock](themes/01_dune_3/assets/buttons_locked.png) |

## Install a theme

If you already use a theme with the same folder name, switch to Wargames and back up the old folder first. Replace the whole folder so that the lock screen text, keyboard outlines and backgrounds stay in sync.

1. Open [themes/](themes/) and copy one numbered folder to `/root/themes/` or `/mmc/root/themes/` on the Pager. Create the destination folder if needed.
2. Keep `theme.json`, `components/` and `assets/` together. For example, Halo’s manifest should be at `/root/themes/02_halo/theme.json`.
3. Open **Settings → General → Theme** and select the theme. To restore the original interface, select **Wargames** before deleting the custom folder.

## Theme catalog

The three Fortnite themes use different layouts. **Fortnite** has two rows of controls, **Fortnite MEGA** has a vertical menu, and **Fortnite The Island** has a single row beneath the Battle Bus. All three have separate installation folders.

These are fan theme names. **Dune III** follows the lettering on the Dashboard. **GTA VI** features the “Vice City” title. **Fortnite The Island** takes its name from the on-screen caption.

| Theme | Dashboard | Folder | Theme version |
| --- | --- | --- | --- |
| [Dune III](themes/01_dune_3/) | <img src="themes/01_dune_3/preview.png" alt="Dune III Dashboard" width="240"> | `01_dune_3` | 2.1.0 |
| [Halo](themes/02_halo/) | <img src="themes/02_halo/preview.png" alt="Halo Dashboard" width="240"> | `02_halo` | 2.1.0 |
| [Star Wars](themes/03_star_wars/) | <img src="themes/03_star_wars/preview.png" alt="Star Wars Dashboard" width="240"> | `03_star_wars` | 2.1.0 |
| [GTA VI](themes/04_gta_6/) | <img src="themes/04_gta_6/preview.png" alt="GTA VI Dashboard" width="240"> | `04_gta_6` | 2.1.0 |
| [The Legend of Zelda](themes/05_the_legend_of_zelda/) | <img src="themes/05_the_legend_of_zelda/preview.png" alt="The Legend of Zelda Dashboard" width="240"> | `05_the_legend_of_zelda` | 2.1.0 |
| [Apex Legends](themes/06_apex_legends/) | <img src="themes/06_apex_legends/preview.png" alt="Apex Legends Dashboard" width="240"> | `06_apex_legends` | 2.1.0 |
| [Call of Duty](themes/07_call_of_duty/) | <img src="themes/07_call_of_duty/preview.png" alt="Call of Duty Dashboard" width="240"> | `07_call_of_duty` | 2.1.0 |
| [PUBG](themes/08_pubg/) | <img src="themes/08_pubg/preview.png" alt="PUBG Dashboard" width="240"> | `08_pubg` | 2.1.0 |
| [Free Fire](themes/09_free_fire/) | <img src="themes/09_free_fire/preview.png" alt="Free Fire Dashboard" width="240"> | `09_free_fire` | 2.1.0 |
| [Fortnite](themes/10_fortnite/) | <img src="themes/10_fortnite/preview.png" alt="Fortnite Dashboard" width="240"> | `10_fortnite` | 2.1.0 |
| [Fortnite MEGA](themes/11_fortnite_mega/) | <img src="themes/11_fortnite_mega/preview.png" alt="Fortnite MEGA Dashboard" width="240"> | `11_fortnite_mega` | 2.1.0 |
| [Mortal Kombat](themes/12_mortal_kombat/) | <img src="themes/12_mortal_kombat/preview.png" alt="Mortal Kombat Dashboard" width="240"> | `12_mortal_kombat` | 2.1.0 |
| [Fortnite The Island](themes/13_fortnite_the_island/) | <img src="themes/13_fortnite_the_island/preview.png" alt="Fortnite The Island Dashboard" width="240"> | `13_fortnite_the_island` | 2.1.0 |

## Compatibility and editing

The themes target [firmware 2.1.0-stable](https://downloads.hak5.org/pineapple/pager) and use theme framework 0.9. Theme versions in the catalog refer to the designs. Each theme retains the Wargames fallback menu. On both Open Source Licenses pages, A and B are mapped to Back.

Open the numbered folder in [Theme Studio Pro](https://themestudio.hak5.org/). Review **Problems** and **What’s new in the firmware**, then select **Emulate**. The arrow keys move the selection, Enter acts as A and Esc acts as B. Save a copy before replacing any shared assets.

The previews use sample data. Validation in Theme Studio Pro and testing on a physical Pager are pending. See the [editing guide](https://documentation.hak5.org/theme-studio/getting-started/your-first-theme) for details.

## Credits and license

The [MIT License](LICENSE) covers the contributors’ original layout work, icons and documentation to the extent they hold the rights. The illustrations are AI-generated fan art. The MIT grant does not cover third-party characters, designs, logos or trademarks.

The themes adapt **Wargames** by Hak5 LLC. The inherited components and assets remain subject to the [Hak5 Software License Agreement](https://hak5.org/license). Copyright © 2010 Hak5 LLC. All rights reserved. This is an independent fan project. Neither Hak5 nor the featured rights holders endorse it.

WiFi Pineapple and DuckyScript are trademarks of Hak5 LLC. Franchise names and imagery belong to their respective rights holders. Check permissions before redistributing any third-party material.

[Official Pager themes](https://github.com/hak5/wifipineapplepager-themes) · [Hak5 documentation](https://docs.hak5.org/)
