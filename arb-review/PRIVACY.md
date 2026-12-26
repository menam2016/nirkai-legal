# Privacy notice

**ARB Review 0.23.1, 0.24.0, 0.25.0, 0.25.1, 0.26.0 and 0.26.1 · Free edition for JetBrains IDEs**

Nirkai Tools provides this notice for plugin ID `tools.nirkai.arb.review`. It covers the JetBrains plugin. Separate products, including the VS Code extension and purchases through Gumroad, have their own terms.

## Project data

When you scan a trusted project, the plugin runs its bundled analysis tools locally using Node.js and Git. The tools read project configuration, saved translation files, file paths and local Git history to compare messages. Optional project analysis can inspect additional local files and metadata. The IDE displays findings that may include keys and excerpts of your translations.

The plugin does not send project content to Nirkai Tools for analysis. This free edition requires no license key and includes no plugin analytics. Your IDE, its marketplace, Git configuration and other software may have separate network and privacy settings.

## Local changes and retention
 
For local Dart previews the IDE reads the active buffer and project ARB files. Reference search reads saved Dart files in lib. Confirming extraction edits the Dart document and, for a new key, the template ARB document. Review the changes before saving. Undo the command in the IDE to revert.

Scanning does not rewrite translations. If you confirm a description edit, it changes the editor document. Saved changes may remain in local history, backups or Git. Review diffs before saving or sharing. Removing the plugin does not remove project edits or copies you have exported.

## Support and privacy requests

If you open a GitHub issue, your account name and the content you submit are public. Nirkai Tools uses information you choose to share to investigate and respond. GitHub controls hosting and retention under its [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Public copies may persist after edits or deletion. Use fictional examples. For sensitive requests, use the vendor contact on JetBrains Marketplace when available. See [Support](SUPPORT.md).

Editor commands and hover use a local Dart SDK process in trusted projects. The analyzer reads saved sources, generated code, SDK and dependency files, and project configuration. It checks prospective edits in memory. No source is sent to an online service by this helper. The session ends after 90 idle seconds or project disposal.

Version 0.26.1 compiles the bundled analyzer locally when supported. Its compiled code and integrity digest are retained under arb-review-ast in the IDE system directory. Compilation receives plugin code only. No project source or scan result is stored in this cache. Close the IDE before removing this directory to force regeneration.
