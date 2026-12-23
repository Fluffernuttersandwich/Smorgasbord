# EFTX — Advanced Customization & Reinstallation Guide

## Overview

Smorgasbord includes a curated configuration of Expanded Firearms and Tactical eXperience (EFTX), selected and maintained as part of the overall mod list experience.

While EFTX offers numerous customization options through its FOMOD installer, users who wish to change these settings should create and maintain their own independent installation of EFTX rather than modifying the version included with Smorgasbord.

> [!IMPORTANT]
> This guide is intended for **Advanced Users**. Most users should continue using the default EFTX configuration provided by Smorgasbord.
>
> By creating a custom installation, you assume responsibility for maintaining its configuration, compatibility, and updates.

---

## 1. Create Your Personal EFTX Installation

Do not reinstall over or modify the official EFTX installation included with Smorgasbord.

Instead, create a separate copy using Mod Organizer 2 (MO2).

1. Locate the EFTX archive in MO2's **Downloads** tab.
2. Double-click the archive to launch the FOMOD installer.
3. Select your preferred installation options.
4. When naming the mod, give it a unique name beginning with `[NoDelete]`.
5. Complete the installation as a separate mod.
6. Disable the official Smorgasbord EFTX installation.
7. Enable your personal EFTX installation.
8. Position your personal installation in the appropriate location in MO2's left pane, maintaining the intended mod priority.

### Naming Example

If your username is CoolGuy87, you could name your personal installation:

`[NoDelete]CoolGuy87's EFTX`

The `[NoDelete]` prefix instructs Wabbajack to preserve your personal mod folder during Smorgasbord updates.

Your personal EFTX installation is now effectively an **off-list mod** that you are responsible for maintaining.

> [!WARNING]
> Do not enable both the official Smorgasbord EFTX installation and your personal EFTX installation simultaneously.

---

## 2. Document Your FOMOD Settings

Before completing your custom installation, document every selection you make in the EFTX FOMOD installer.

Recommended methods include:

- Taking screenshots of each FOMOD installation page.
- Writing down your selected options in a text file.
- Maintaining a personal configuration checklist.

Pay particular attention to:

- Weapon progression system.
- Ammunition configuration.
- Weapon attachment slots.
- Optional gameplay expansions.
- Custom workstations.
- EFTX vendors.
- Vanilla firearm and ammunition removal options.
- Additional firearms.
- Compatibility options.

Keep this documentation somewhere outside the Smorgasbord installation directory.

You will need it whenever EFTX itself is updated or your personal installation needs to be rebuilt.

---

## 3. Updating Smorgasbord

When Smorgasbord is updated through Wabbajack:

- The official EFTX installation may be replaced or restored.
- Your personal `[NoDelete]` EFTX installation will be preserved.
- Your personal installation will not automatically receive changes made to the official EFTX installation.

After updating Smorgasbord:

1. Launch MO2.
2. Confirm that your personal EFTX installation is still present.
3. Disable the official EFTX installation if it has been re-enabled.
4. Enable your personal EFTX installation.
5. Verify its position in the mod list.
6. Review any EFTX-related changes documented in the Smorgasbord changelog.

> [!NOTE]
> The `[NoDelete]` prefix protects your mod folder from deletion during a Wabbajack update. It does not guarantee that your mod's enabled status, priority, dependencies, or compatibility will remain unchanged.

---

## 4. Updating Your Personal EFTX Installation

If a Smorgasbord update includes a newer version of EFTX, you must manually update your personal installation.

Your `[NoDelete]` installation will not automatically inherit the newer EFTX files.

### Update Procedure

1. Back up your saved games.
2. Locate the updated EFTX archive in MO2's **Downloads** tab.
3. Launch the updated FOMOD installer.
4. Refer to your previously documented FOMOD selections.
5. Select the same configuration options.
6. Install using the exact name of your existing personal EFTX installation.
7. Select **Replace** when prompted by MO2.
8. Confirm that your personal installation is enabled and the official installation is disabled.
9. Review the EFTX and Smorgasbord changelogs for new requirements or compatibility changes.

> [!IMPORTANT]
> Select **Replace**, not **Merge**. Merging an updated release with an older installation may leave outdated files behind and cause unexpected issues.

If a previously selected FOMOD option has been removed or significantly changed, do not assume that another option is safe to substitute. Review the relevant changelogs before continuing an existing playthrough.

---

## 5. Save-Game Compatibility

EFTX contains numerous gameplay systems that may affect existing saved games.

Changing certain installation options during an active playthrough can cause missing items, progression issues, errors, or save corruption.

| Configuration | Mid-Save Changes |
| --- | --- |
| Weapon Progression System | Requires a new game |
| Ammunition Configuration | Do not change mid-save |
| Optional Gameplay Expansions | Strongly discouraged |
| Other FOMOD Options | Review compatibility before changing |

Whenever possible, configure EFTX before beginning a new playthrough and retain those settings for its duration.

When updating EFTX, reproduce your existing configuration rather than treating the update as an opportunity to change gameplay systems.

Always back up your saved games before updating or reinstalling EFTX.

---

## 6. Update Responsibilities

Creating a personal EFTX installation transfers responsibility for its maintenance from the Smorgasbord curator to you.

| Maintenance Task | Official EFTX | Personal EFTX |
| --- | --- | --- |
| Initial Configuration | Smorgasbord | User |
| EFTX Updates | Automatic through Smorgasbord | Manual |
| FOMOD Selections | Curated | User-managed |
| Compatibility Testing | Smorgasbord configuration | User |
| Configuration Preservation | Curated | User-managed |
| Official Smorgasbord Support | Yes | Limited |

Future Smorgasbord updates may introduce compatibility patches, configuration changes, or dependencies designed around the official EFTX installation.

Users maintaining a personal installation are responsible for reviewing these changes and determining whether their custom configuration remains compatible.

---

## 7. Returning to the Official Configuration

If you no longer wish to maintain a personal EFTX installation:

1. Disable your personal `[NoDelete]` EFTX installation.
2. Enable the official Smorgasbord EFTX installation.
3. Verify that the official installation is positioned correctly in MO2.
4. Remove your personal installation if it is no longer needed.

> [!WARNING]
> Returning to the official configuration does not guarantee compatibility with an existing saved game. If your personal configuration used different progression, ammunition, or gameplay systems, a new game may be necessary.

---

## Frequently Asked Questions

### Will Wabbajack delete my personal EFTX installation?

No. The `[NoDelete]` prefix is used to preserve your personal mod folder during Wabbajack updates.

### Will my personal EFTX installation automatically update?

No. You must manually reinstall newer versions of EFTX and reproduce your existing FOMOD selections.

### Can I enable both EFTX installations?

No. Your personal installation replaces the official installation within your active MO2 profile.

### Can I change my EFTX settings during a playthrough?

Certain changes require a new game, while others may introduce compatibility or save-game issues. Configure EFTX before starting a playthrough whenever possible.

### Will my custom configuration receive official Smorgasbord support?

Custom EFTX installations are considered off-list modifications. Users are responsible for troubleshooting issues introduced by their custom configuration.

---

## Final Recommendation

**Regular Users:** Continue using the official EFTX configuration provided by Smorgasbord. This provides the simplest installation, update, and support experience.

**Advanced Users:** Create a personal `[NoDelete]` installation only if you are comfortable managing FOMOD selections, manually updating EFTX, reviewing compatibility changes, and troubleshooting potential issues.

The flexibility to customize EFTX comes with the responsibility of maintaining it.
