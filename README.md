# WiFi Pineapple Pager Themes

Choose from 13 unofficial themes for the Hak5 WiFi Pineapple Pager. Each one includes artwork for seven screens, six keyboard layouts, custom startup and lock screens, and a palette with HEX and RGB565 values.

**Collection v2.1.0** · 480 × 222 pixels · Target firmware 2.1.0-stable · Theme framework 0.9

[Installation](#installation) · [Theme catalog](#theme-catalog) · [Editing and compatibility](#editing-and-compatibility) · [Credits and license](#credits-and-license)

| Halo keyboard | GTA VI keypad | Dune III button lock |
| --- | --- | --- |
| ![Halo lowercase keyboard](themes/02_halo/assets/keyboard/keyboard_layout_lower.png) | ![GTA VI numeric keypad](themes/04_gta_6/assets/keyboard/keyboard_layout_numeric.png) | ![Dune III button lock](themes/01_dune_3/assets/buttons_locked.png) |

## Installation

1. Download and extract the repository. Open [themes](themes/) and choose a numbered folder.
2. Copy the entire folder to `/root/themes/` or `/mmc/root/themes/` on your Pager. For example, Halo’s manifest should be at `/root/themes/02_halo/theme.json`.
3. Open **Settings → General → Theme** and select the theme.

To update or remove a theme, switch to **Wargames** first. Back up the old folder before replacing it.

## Theme catalog

Select a theme name for keyboard previews, artwork and color values. Select a Dashboard image to see it at full size.

| Theme | Dashboard | Folder |
| --- | :---: | --- |
| [Dune III](themes/01_dune_3/) | <a href="themes/01_dune_3/preview.png"><img src="themes/01_dune_3/preview.png" width="360" alt="Dune III Dashboard"></a> | `01_dune_3` |
| [Halo](themes/02_halo/) | <a href="themes/02_halo/preview.png"><img src="themes/02_halo/preview.png" width="360" alt="Halo Dashboard"></a> | `02_halo` |
| [Star Wars](themes/03_star_wars/) | <a href="themes/03_star_wars/preview.png"><img src="themes/03_star_wars/preview.png" width="360" alt="Star Wars Dashboard"></a> | `03_star_wars` |
| [GTA VI](themes/04_gta_6/) | <a href="themes/04_gta_6/preview.png"><img src="themes/04_gta_6/preview.png" width="360" alt="GTA VI Dashboard"></a> | `04_gta_6` |
| [The Legend of Zelda](themes/05_the_legend_of_zelda/) | <a href="themes/05_the_legend_of_zelda/preview.png"><img src="themes/05_the_legend_of_zelda/preview.png" width="360" alt="The Legend of Zelda Dashboard"></a> | `05_the_legend_of_zelda` |
| [Apex Legends](themes/06_apex_legends/) | <a href="themes/06_apex_legends/preview.png"><img src="themes/06_apex_legends/preview.png" width="360" alt="Apex Legends Dashboard"></a> | `06_apex_legends` |
| [Call of Duty](themes/07_call_of_duty/) | <a href="themes/07_call_of_duty/preview.png"><img src="themes/07_call_of_duty/preview.png" width="360" alt="Call of Duty Dashboard"></a> | `07_call_of_duty` |
| [PUBG](themes/08_pubg/) | <a href="themes/08_pubg/preview.png"><img src="themes/08_pubg/preview.png" width="360" alt="PUBG Dashboard"></a> | `08_pubg` |
| [Free Fire](themes/09_free_fire/) | <a href="themes/09_free_fire/preview.png"><img src="themes/09_free_fire/preview.png" width="360" alt="Free Fire Dashboard"></a> | `09_free_fire` |
| [Fortnite](themes/10_fortnite/) | <a href="themes/10_fortnite/preview.png"><img src="themes/10_fortnite/preview.png" width="360" alt="Fortnite Dashboard"></a> | `10_fortnite` |
| [Fortnite MEGA](themes/11_fortnite_mega/) | <a href="themes/11_fortnite_mega/preview.png"><img src="themes/11_fortnite_mega/preview.png" width="360" alt="Fortnite MEGA Dashboard"></a> | `11_fortnite_mega` |
| [Mortal Kombat](themes/12_mortal_kombat/) | <a href="themes/12_mortal_kombat/preview.png"><img src="themes/12_mortal_kombat/preview.png" width="360" alt="Mortal Kombat Dashboard"></a> | `12_mortal_kombat` |
| [Fortnite The Island](themes/13_fortnite_the_island/) | <a href="themes/13_fortnite_the_island/preview.png"><img src="themes/13_fortnite_the_island/preview.png" width="360" alt="Fortnite The Island Dashboard"></a> | `13_fortnite_the_island` |

The three Fortnite themes can be installed together. **Fortnite** uses two rows of tiles, **Fortnite MEGA** places the menu on the left, and **Fortnite The Island** uses a single row.

## Editing and compatibility

These themes target [Pager firmware 2.1.0-stable](https://downloads.hak5.org/pineapple/pager) and retain the Wargames fallback menu. The previews use sample status indicators. I tested all 13 themes on my WiFi Pineapple Pager, including menu navigation, keyboard input and lock screens. I haven’t validated them in Theme Studio Pro.

1. Open a copy of one numbered folder in [Theme Studio Pro](https://themestudio.hak5.org/).
2. Review **Problems** and check for firmware changes.
3. Select **Emulate**. Use the arrow keys for the D-pad, Enter for A and Esc for B.
4. Test navigation, text input and both lock screens on the Pager before sharing your changes.

[Theme Studio guide](https://documentation.hak5.org/theme-studio/getting-started/your-first-theme) · [Official Pager themes](https://github.com/hak5/wifipineapplepager-themes)

## Credits and license

Based on [Wargames by Hak5](https://github.com/hak5/wifipineapplepager-themes/tree/master/themes/wargames). The original Hak5 files remain subject to the [Hak5 Software License Agreement](https://hak5.org/license). Copyright © 2010 Hak5 LLC. All rights reserved.

The [MIT License](LICENSE) covers the contributors’ original layouts, icons and documentation to the extent they own those rights. The illustrations are AI-generated fan art. Third-party characters, designs, logos and trademarks are excluded from the MIT grant.

This independent project has no affiliation with or endorsement from Hak5 or the featured franchises. Check permissions before redistributing third-party material.

WiFi Pineapple and DuckyScript are trademarks of Hak5 LLC.
