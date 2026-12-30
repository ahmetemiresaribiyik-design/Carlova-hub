<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="site/wordmark-dark.svg"><img src="site/wordmark.svg" alt="Carlova" width="330"></picture></p>
<h1 align="center">Carlova Hub</h1>
<p align="center">The public home of <b>Carlova</b>, a hobby operating system written from scratch in Rust.</p>
<p align="center">
  <a href="https://ahmetemiresaribiyik-design.github.io/Carlova-hub/">Website</a> ·
  <a href="https://github.com/ahmetemiresaribiyik-design/Carlova-hub/releases">Releases</a> ·
  <a href="About/">About Carlova</a> ·
  <a href="CONTRIBUTING.md">Make an app</a>
</p>

![Carlova desktop and app menu](About/screenshots/menu.png)

| | |
|---|---|
| ![BetaCode, the code editor](About/screenshots/betacode.png) | ![Settings](About/screenshots/settings.png) |

> **Status: early development (0.5.16).** There is no public download yet.
> The first public release is planned as **Carlova 27**. It will appear on the Releases page and on the website.

## What's here

| Folder | Contents |
|---|---|
| [`About/`](About/) | What Carlova is, screenshots and roadmap |
| [`Updates/`](Updates/) | Carlova version information and release notes |
| [`Store/`](Store/) | Official apps |
| [`Community/`](Community/) | Apps made by other people |

## How it works

Carlova has no server of its own. It reads this repository directly:

1. Apps and updates are listed in signed files.
2. The files are signed offline with a private key that is never stored on GitHub.
3. Carlova checks the signature and the SHA-256 of every package, and refuses to install anything that does not match.

## License

**Carlova is proprietary, closed source software, released under the Carlova Standard License.**

- Carlova is free of charge to use.
- Its source code is not published, and this repository does not contain it.
- This repository being public does not make Carlova open source. All rights to Carlova, its name, logo and screenshots are reserved.
- Carlova comes with no warranty.

The full license text will be published with the first public release.

The license above covers Carlova only. Each app in `Store/` and `Community/` has its own license, in its own folder,
and the open source libraries used by Carlova keep their own licenses.
