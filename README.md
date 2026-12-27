<h1 align="center">Fontforge Portable 2024 - Portable OpenType and TrueType Font Editor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7e57c2?style=flat" alt="Version 2026"></p>

<p align="center"><i>Fontforge Portable 2024 - portable font editor, OpenType editing, TrueType fonts, USB workflow</i></p>

<p align="center"><img src="./assets/cover.png" alt="Fontforge Portable 2024 on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://c0llinskirill1987.github.io/fontforge-portable-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance type designer who splits time between a studio desktop and a laptop borrowed for client visits. They have used Fontforge Portable 2024 for about three years, mostly building and repairing small text families and fixing spacing problems in fonts handed over by other people.

## Opening question
​
> Q: What does a normal day with Fontforge Portable 2024 actually look like?
​
Most mornings start with the Font View open and one or two glyphs that look wrong in a proof. They jump straight into the Metrics View to fix sidebearings, then run a quick OpenType lookup check before exporting. Nothing dramatic. It is a tool for finishing work, not for starting manifestos.

## On the workflow

> Q: How do you start a new project?

Usually by importing an existing TTF or OTF instead of drawing from scratch. File, Import picks up the source, then Encoding, Reencode sets the character map to Unicode Full so glyph slots stay predictable. They save the .sfd early, on the USB drive, because that file travels between machines better than the exported font does.

> Q: What happens in the middle of a long session?

Element, Font Info is where most time disappears. They set the ascent and descent there, adjust the OS/2 metrics, and confirm the naming fields before touching outlines. When spacing drifts, a round of View, Show ATT in the glyph window and manual sidebearing edits in the Metrics View settles it faster than any automated pass.

> Q: How do you finish and deliver?

They generate the font with File, Generate Fonts, choosing OpenType (CFF) or TrueType depending on what the client asked for. Before handing it over they run Validate in the same dialog and read the warnings instead of clicking past them. The .sfd source and the exported file go out together.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Autohinting | overrated for small text families |
| Sidebearings | worth learning early |
| Lookup order | best kept simple |
| Validation warnings | never skip them |
| USB workflow | the whole point of portable |

## Closing question

> Q: What would you tell someone starting with Fontforge Portable 2024 today?

Save as .sfd first, before any edits, and keep that file on the drive next to the export. Also set Encoding to Unicode Full in the first five minutes. Those two habits avoid most of the confusion people hit in their first week, when glyph slots and unsaved work both go missing.

## Notes

Fontforge Portable 2024 is a portable build of the open source FontForge font editor. FontForge is developed by its own community and is not affiliated with this page. Windows is a trademark of Microsoft Corporation. Packaging and portability changes belong to the portable build's maintainers.

<!-- m:39abe210ff -->

