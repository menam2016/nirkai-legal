# ARB Review support

**JetBrains free edition · 0.23.1, 0.24.0, 0.25.0, 0.25.1, 0.26.0 and 0.26.1**

## Run your first scan

1. Check your IDE build in **Help → About**. This version declares compatibility with platform builds 243 through 252.* for 0.23.1 and 243 through 263.* for 0.26.1. Check the Marketplace compatibility information for your exact IDE.
2. Install Git and Node.js 20.12 or later. Make both available to the IDE before starting it.
3. Open a trusted local Flutter project at the folder containing pubspec.yaml. Save your ARB files. Git comparisons require a committed baseline.
4. Open **View → Tool Windows → ARB Review** and choose **Scan Changes**. Select a finding to inspect the source and translation.

## If a scan is incomplete

Check the project root, saved files, Git history and ARB syntax. If the IDE cannot locate Node.js, select a trusted local Node.js executable using **Node.js…** and retry. A partial result does not establish that every file passed.

## Get help from Nirkai Tools

[Open a public issue](https://github.com/menam2016/nirkai-legal/issues/new) for setup questions or reproducible problems. Include your IDE build, operating system, plugin version, Node.js version, expected result and a small fictional example.

Do not share private code, real translations, credentials, purchase receipts, identifying paths or unredacted logs. For a confidential matter, use the vendor contact on JetBrains Marketplace when available. If no private contact is listed, ask for a contact method without posting sensitive details.

This free JetBrains edition needs no purchase or activation. For help with a separate Gumroad order, contact the seller through your receipt.

## Flutter editor tools in 0.26.1

In a trusted project, right-click a simple Text literal or localization reference and choose **ARB Review: Extract or Navigate**. From empty space in Dart this lists candidate strings in the current file. After the first editor command, hover over a supported key for up to six saved translations. On an ARB key, the same action searches saved Dart references under lib. Save files first.

Extraction targets simple literals in code already using AppLocalizations.of(context) or the configured output class. Check that context is in scope. Interpolated, escaped, concatenated and constant expressions require manual editing. Confirm the preview, review both buffers and save. Run flutter gen-l10n and flutter analyze before committing. Update other locales manually. The analyzer verifies the generated getter and the type of context at the selected location. No translations are generated.

Dart editor actions require Dart 3.13+ on PATH or via DART_SDK or FLUTTER_ROOT. Restart the IDE after changing the environment. Save files, resolve dependencies and generate Flutter localizations before invoking Extract or Navigate. Resolve analyzer errors first. Scanning ARB files remains independent.

The initial build of the local analyzer can take longer than later sessions. An SDK or helper update creates a new cache entry. If local compilation is unavailable, the same Dart analyzer runs from bundled source. No network download is required by the plugin. For a damaged cache, close the IDE and remove arb-review-ast from the IDE system directory.
