# Inkwell — Notepad App

A single-file, browser-based notepad with rich text formatting — built as a creative, feature-rich take on the classic Notepad app.

**Live demo:** enable GitHub Pages on this repo (see below) to get a shareable link.

## Features

- **Rich text formatting** — bold, italic, underline, strikethrough, bulleted/numbered lists, clear formatting
- **Fonts & sizes** — serif, mono, sans, casual, Georgia, with 5 size levels
- **Custom ink colors** — 5 preset text colors + a full custom color picker
- **Highlighter** — 4 preset highlight colors + custom picker, with a "no highlight" option
- **Save / Open** — Save exports a real `.html` file with all formatting preserved; Open reloads any `.html`/`.txt` note
- **Autosave** — notes persist in the browser's local storage between visits
- **Keyboard shortcut** — `Ctrl+S` saves instantly
- **Live word/character count**

## Usage

Just open `notepad.html` in any browser — no install, no build step, no dependencies beyond a Google Fonts link.

## Tech

Plain HTML, CSS, and vanilla JavaScript (`contenteditable` + `document.execCommand` for rich text, Blob download for saving).

## Roadmap ideas

- Multiple saved notes with a sidebar
- File System Access API so Save writes back to the same file
- Light/dark theme toggle
