# ARB Review support

**JetBrains free edition · 0.23.1 and 0.24.0**

## Run your first scan

1. Check your IDE build in **Help → About**. This version declares compatibility with platform builds 243 through 252.* for 0.23.1 and 243 through 263.* for 0.24.0. Check the Marketplace compatibility information for your exact IDE.
2. Install Git and Node.js 20.12 or later. Make both available to the IDE before starting it.
3. Open a trusted local Flutter project at the folder containing pubspec.yaml. Save your ARB files. Git comparisons require a committed baseline.
4. Open **View → Tool Windows → ARB Review** and choose **Scan Changes**. Select a finding to inspect the source and translation.

## If a scan is incomplete

Check the project root, saved files, Git history and ARB syntax. If the IDE cannot locate Node.js, select a trusted local Node.js executable using **Node.js…** and retry. A partial result does not establish that every file passed.

## Get help from Nirkai Tools

[Open a public issue](https://github.com/menam2016/nirkai-legal/issues/new) for setup questions or reproducible problems. Include your IDE build, operating system, plugin version, Node.js version, expected result and a small fictional example.

Do not share private code, real translations, credentials, purchase receipts, identifying paths or unredacted logs. For a confidential matter, use the vendor contact on JetBrains Marketplace when available. If no private contact is listed, ask for a contact method without posting sensitive details.

This free JetBrains edition needs no purchase or activation. For help with a separate Gumroad order, contact the seller through your receipt.
