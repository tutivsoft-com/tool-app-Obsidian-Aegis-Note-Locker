# Aegis Note Locker

Protect note content locally with the existing password-based encryption workflow.

## Release 3.3.83

Preserves useful encryption error details without repeating reports for the same failure. Local build and tests passed. [Published on GitHub](https://github.com/tutivsoft-com/tool-app-Obsidian-Aegis-Note-Locker/releases/tag/3.3.83) and confirmed in Obsidian Community on 4 December 2026.

## Use

Install or update the plugin through Obsidian Community plugins, enable it, and open its settings. Enter a session password and choose **Set for session**. Keep a separate copy of the password somewhere safe. Aegis cannot recover it.

Open a Markdown note and run **Lock current note** to protect its body. The path and frontmatter stay visible. To protect individual values, choose **Advanced** in settings, enter the top-level names under **Protected properties**, then run **Lock selected frontmatter properties**. Leaving the field empty selects all eligible properties. For multiple notes, use the folder or file selection menu.

Use **Unlock current note** with the original password to restore protected content. **Lock now (clear session)** clears the password from memory. It does not encrypt open notes.

## Account and billing

Connect your Constance account in plugin settings. If you create an account, confirm the email link and then connect again. Authentication, current offers, free allowance, purchased balance and payment confirmation use the Constance v2 service at https://app.tutivsoft.com.

Current paid names, descriptions, prices, currencies and included units come from the payment provider through Constance. Refresh the displayed offers before buying. If current pricing cannot be verified, buying is unavailable. Only canonical payment fulfillment grants credits. A completed purchase stays saved until the refreshed balance is saved and acknowledged. Pending requests retain their original identity after a retry or restart. Account and Buy credits use separate theme-aware sections with standard Obsidian controls. Balance summaries stay with Account. Purchase progress and elapsed time appear directly below the offers. Automatic checks begin after three seconds, then every five seconds for up to five minutes. Check payment and Cancel current purchase are the only purchase-status actions. Completion requires canonical fulfillment, a saved refreshed balance and acknowledgement of the original purchase. A browser return or timer does not grant credits.

New purchases use Paddle and USD. Existing historical purchases retain their original provider. No payment credentials are bundled in the plugin.

In 3.3.83, **Check payment** can say "Purchase status checked" when the service is unavailable or returns no status. This message does not confirm payment. Keep the existing purchase, retry later and check your balance before buying again. See the [offline test results](docs/ui-verification/2026-12-17-3.3.83/README.md).

## Privacy and recovery

Account requests send authentication and billing information to Constance. Passwords are not saved. Session credentials and recovery state are kept in local plugin settings. Billing requests do not contain note or image contents. The main processing workflow stays local. Basic app usage events use the existing analytics service without note contents. The local diagnostic buffer is separate from automatic startup and plugin error reports sent to Datadog. Reports include the plugin version, platform, error details and recent action names. Credentials are redacted; details from a failed operation can include file paths or content.

Uncertain older billing records are retained and are never replayed as new v2 charges. Connect the original account and contact support if an earlier operation needs recovery.

## Earlier release 3.3.80

Improves desktop status and settings feedback. Preserves note bodies at the frontmatter boundary. [Release on GitHub](https://github.com/tutivsoft-com/tool-app-Obsidian-Aegis-Note-Locker/releases/tag/3.3.80).

## Version 3.3.78

Preserve edits to locked notes, bind protection work to the original session, and restore saved backups safely.

Requires Obsidian 1.5.0 or later. [GitHub releases](https://github.com/tutivsoft-com/tool-app-Obsidian-Aegis-Note-Locker/releases).

## Support

Choose **Open Help** in plugin settings or run **Open documentation** from the command palette. For a billing problem, retain the original purchase or operation identity and use the account portal. Do not share passwords or session tokens.
