<div align="center">

<img src="logo.png" width="150" alt="KanaWorks_AI" />

# 🚿 Clean Code

**Power-wash the garbage out of your codebase — only the perfect lines survive.**

A tongue-in-cheek, deliberately over-engineered single-file web toy by **KanaWorks_AI**.

</div>

---

## What is this?

Clean Code is a joke developer tool that looks far too high-end for what it actually does.

You drag a "legacy" code file onto a macOS-style editor, grab a high-pressure washer, and blast the spaghetti code off the screen. The junk characters detach, fall under gravity, and pile up at the bottom — leaving behind the one genuinely clean function that was buried in the mess. Reach 95% and you get a celebratory **"Mission complete"** with some... refreshingly honest industry metrics.

It's the visual gag of *power-washing satisfaction*, applied to code review.

## Features

- **Single file, zero dependencies, fully offline.** It's just `clean-code.html` — double-click to run. The logo is embedded as base64.
- **Drag-to-load.** Drag the desktop code file into the editor to "upload" it; the code then unfolds into place.
- **High-pressure washer.** Hold the mouse to fire a thick water jet, complete with a verlet-simulated hose and recoil.
- **Per-character physics.** Washed-off junk detaches into individual falling glyphs that heap up at the bottom of the screen.
- **The garbage looks like real code.** Junk is procedurally generated, syntax-highlighted code — at a glance you can't tell it apart from the one perfect function hidden inside.
- **Trilingual UI.** Japanese / English / Chinese, switched from the native-style `あ / A / 中` indicator in the menu bar.
- **macOS desktop dressing.** Menu bar, dock, a draggable progress widget, glassmorphism throughout.

## Run it

**Easiest:** double-click `clean-code.html` (opens via `file://`, works everywhere).

**Or serve locally:**

```bash
python3 -m http.server 8123
# then open http://localhost:8123/clean-code.html
```

Best experienced in a Chromium-based browser or a recent version of Safari.

## How to play

1. **Start** on the splash screen.
2. **Drag** the `legacy_final_FINAL_v3.tsx` file from the desktop into the editor to load it.
3. **Hold and drag the mouse** to power-wash. Junk washes off and falls; the perfect code can't be moved no matter how hard you spray it.
4. Reach **95%** clean → 🎉 Mission complete.
5. Switch language anytime via the **あ / A / 中** icon in the menu bar.

## How it works

Plain Canvas 2D, no build step, no framework. The reveal effect combines a per-character grid model (every glyph is flagged *junk* or *keep*) with a lightweight particle system:

- water droplets do **impact-based cleaning** where the stream lands;
- detached glyphs fall under gravity and **bake into a static "pile" canvas** so performance stays flat no matter how much debris accumulates;
- the hose is a small **verlet rope**;
- the junk code is generated from token fragments and colored with the **same syntax highlighter** as the hero function, so it blends in until you wash it away.

## Credits

Made by **KanaWorks_AI**. Logo and concept © KanaWorks_AI.

🤖 Built with [Claude Code](https://claude.com/claude-code).
