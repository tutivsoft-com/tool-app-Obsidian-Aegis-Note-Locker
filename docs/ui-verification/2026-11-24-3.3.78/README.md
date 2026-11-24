# Aegis Note Locker 3.3.78 desktop verification

Tested on 24 November 2026 UTC in Obsidian 1.15.1 on Windows. The plugin ran in a separate desktop profile with four synthetic Markdown notes, disposable backup files and a nested folder. Account, email recovery, balance and checkout responses came from a local fixture. Checks used the normal settings, command palette, ribbon, dialogs and context menus. Assertions compared the note and backup bytes on disk before and after the actions.

## Release

The Obsidian Community listing and GitHub latest release both showed 3.3.78. The release tag resolves to `3e555fbaf581dfc8f0ea5f4b81ab8f7232437b6f`. The three downloaded release assets matched the published SHA-256 digests and the tagged Git blobs byte for byte. Obsidian loaded those exact downloads. [Community listing](https://community.obsidian.md/plugins/aegis-note-locker) · [GitHub release](https://github.com/tutivsoft-com/tool-app-Obsidian-Aegis-Note-Locker/releases/tag/3.3.78)

| Installed release asset | SHA-256 |
| --- | --- |
| `main.js` | `96991f27fa80909e622207080de02124575016c54059266564500f724cffaaee` |
| `manifest.json` | `1052c798d8718fd0dbef8d27dfd9d587418be19287fe724c668eeb751de2d583` |
| `styles.css` | `48fa30e5b7cb37aa2d15e9a4dd4818465bb3c9068053931f140a6588d180e254` |

## Cases

| Case | Observed result | Screenshot |
| --- | --- | --- |
| Settings mode and version | Simple and Advanced expose the expected controls. Settings accepted 30 minutes and 5 minutes. Advancing the isolated renderer clock past five minutes expired the session. Advanced saved the property list, backup folder, review preference and automatic-window toggle. Both modes show two identical 3.3.78 footers. | [Version footer](screenshots/01-settings-version.png), [Advanced settings](screenshots/02-advanced-controls.png) |
| Status bar | Starting with the status bar disabled and toggling it on saved the preference, but the item remained absent until the plugin reloaded. On reload, the item appeared and could be toggled off and on. An open tab could keep its previous state after a protection change until the note reopened in a new tab. | [Locked body](screenshots/06-body-locked.png), [Protected properties](screenshots/07-properties-protected.png) |
| Help and diagnostics | The settings shortcut, Open documentation command and Open Help button worked. The command palette registered 13 Aegis commands. Both debug toggles and both diagnostic copy actions worked. The copied text was checked locally for fixture credential values, note text and the local vault path. | [Help](screenshots/03-help.png), [Command palette](screenshots/04-command-palette.png) |
| Review and signed-out protection | Missing session password and canceling review left the original bytes alone. The ribbon entered the lock workflow. A signed-out lock staged a preview and wrote no change before account connection and Retry. Both email recovery controls and the registration-to-connect flow reached the local fixture. | [Note-lock review](screenshots/05-review-lock.png) |
| Body lock, unlock and rollback | Retrying the reviewed lock protected the body and preserved its frontmatter. Clearing the session blocked unlock until a password was set. An incorrect password left the encrypted bytes intact and produced generic Aegis feedback. The correct password restored the original bytes and rollback restored the exact encrypted bytes. Unlock and rollback added no protection charges. | [Locked body](screenshots/06-body-locked.png) |
| Property lock and unlock | The file menu protected two configured values while preserving the synthetic body and the unselected value. Unlock restored the original file bytes. The property-lock palette command, individual file lock and both editor context actions also changed and restored the expected bytes. | [Protected properties](screenshots/07-properties-protected.png) |
| Batch and cancellation | Canceling the command-palette review left all four notes alone. Folder context actions protected and restored two notes, including one in a nested folder. Rollback restored exact prior bytes. Canceling an active batch after the first in-flight note left one completed change, which rollback restored. | [Folder menu](screenshots/08-folder-menu.png) |
| Encrypted backup and restore | Export wrote an encrypted backup and left the original note intact. An incorrect password created no note. Restoring from the vault picker and importing the same backup from the device each created a separate note identical to the original. | [Backup picker](screenshots/09-backup-picker.png) |
| Account and purchase controls | Currency selection, priced and unavailable offers, the failed-catalog state and manual payment check worked in the fixture. An immediate retry before cancellation finished did not start a second checkout. After the Purchase closed message appeared, a new order started and the fixture granted 500 credits on fulfillment. A manual balance refresh sent an acknowledgement. Sign-out cleared the linked session. | [Purchase progress](screenshots/10-checkout-progress.png) |

The screenshots are captures from the live Obsidian renderer. The ten PNGs were checked for distinct image bytes, visible case labels and private data. The report covers desktop behavior in this fixture. It leaves mobile, minimum-version compatibility, real email delivery and real provider checkout unverified.
