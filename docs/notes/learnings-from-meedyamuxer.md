# Learnings from MeedyaMuxer for MeedyaSubtitler

Written 26 December 2026, updated 30 December 2026. MeedyaMuxer (our proof-of-concept app, public since late December 2026) is where new MeedyaSuite ideas are tried first, and what it learns is passed on (its decision D-306). "D-" numbers below are MeedyaMuxer decision numbers. Full list: https://github.com/MeedyaSuite/MeedyaMuxer/blob/wip/docs/notes/learnings-for-the-meedyasuite.md

**Not verified.** Everything below passes MeedyaMuxer's automated tests, mostly on made-up files. Nobody has yet tried the new screens by hand, HDR10+ or Dolby Vision on real films, the media-server apps (Plex, Jellyfin, Synology) with its output, or a real disc saved end to end. Treat it as a strong starting point, not proof.

## What to reuse
- **The subtitle writer** for SRT, WebVTT, TTML, ASS and MP4 text, with no ties to an app (D-449; its shared home is planned in MeedyaSuite-core).
- **Picture-subtitle reading lessons** (see #26) and the small table of proven corrections (D-300, D-391, D-446).
- **Sing-along work:** turning animated subtitles into timed text with their colours (D-445 to D-452; see #19).

## Watch
MeedyaMuxer no longer saves its reading drafts or review files (D-554). MeedyaSubtitler must open the original `.sup`, or `.idx` and `.sub`, files and read them itself. "Forced" and "SDH" are not in the file names, so ask the person or read the video.

## New since 26 December 2026

From internal test builds; not tried on real players yet.

- **An index at the front of an MP4 is not enough.** Subtitles, captions and chapters stored in one block at the end make a player jump there for nearly every line. Store every track in playing order (on a simulated 100 Mbit/s link, a 100-second clip went from 168 requests and 5.5 s to 1 request and 1.7 s) (D-594, MeedyaMuxer issue 747).
- **Before removing a working folder from what a person gets, list everything in it.** We also lost the sing-along text files kept there (D-554; found by reading the code).
- **Do not write a guide sentence nobody measured** (D-613, D-614).
- **A repository that becomes public needs its protections checked:** private vulnerability reporting, secret scanning, push protection and branch rules may not switch themselves on.

## File names and picture safety (30 December 2026)

Newer than our latest internal build; not tried on real players.

- **Sing-along files are saved as `<name>.<language>[.N].singalong.` then `ass`, `vtt`, `ttml` or `json`, with notes as `…singalong-notes.md`,** because Kodi and Infuse read a `.txt` as a subtitle (D-617).

## Ways of working that paid off
- One file per decision, searched before asking the owner anything (D-215).
- A strong model plans and reviews; a cheaper model builds.
- Hand over internal test builds first and run the long full checks afterwards (never for a published build).
- Compile with the real build options; a plain type check misses some errors.
- Build numbers only go up and never reset for a new version (D-225); update checkers depend on it.
- One order for every option: the choice for this file, then app Settings, then the built-in default (D-518). A privacy permission is the exception: Settings is a limit one file cannot override (D-548).
- Publish in one safe step: keep old files aside until everything has worked, then move them to the Trash last (D-395, D-399).
- Replace a file only when it is provably ours: a manifest naming this video, or a folder with no manifest and no other video. A similar file name proves nothing. If in doubt keep both and say so (D-555, D-556).
- Refuse early: find name clashes and lack of space before the long copy starts (D-142).
- One grouped pull request for dependency updates per target (D-406).
- Tag blocked work `blocked: no decoder or encoder` or `blocked: licence or patent` (D-308).

## Mistakes to avoid
- Checking a large MP4 searched the whole index again for every chunk; an 11 GB file took over 90 minutes. Walk the index once and keep a speed test with a file that has very many chunks.
- Never take "finished without error" as proof. FFmpeg once reported success for Eclipsa Audio with the sound in the wrong order, and kept a lone late chapter's own length. Read the file back and compare with the plan (D-558).
- A file rule that works with one title in a folder can destroy files when several titles share it. Test every file rule both ways (D-376, D-553, D-555).
- A subtitle file was trashed because a later run did not make it, and it was the only copy. Trash a file only after its replacement is published (D-556).
- Re-runs added another numbered copy of the same subtitle, and a hidden working folder was counted as another title. Compare contents before numbering; skip hidden folders (D-557).
- A new module left out of the app's copy list stopped the worker starting. Test by loading the program from a folder made only from that list.
- Running Python inside a signed app left a cache folder and broke the signature. Use `python3 -B` there and check the signature last.
- Helpers compiled on first use fail on a Mac without developer tools. Build and sign every helper into the app.
- Remembering every option froze old Settings values into new batches. Remember only what the person changed.
- Test builds quietly took an old FFmpeg by default. Print which tool was used and fail if it lacks a needed part.
