# Brush Layer for DaVinci Resolve

Draw frame-by-frame animation in DaVinci Resolve with your own Photoshop brushes and pen pressure.

**Free.** Windows 10 and 11, DaVinci Resolve free or Studio (tested on Resolve 21). **This is a beta:** save often, and [tell us what goes wrong](https://github.com/mohand168-png/brush-layer/issues/new/choose).

<!-- images/hero.png: a drawing in progress in Resolve's viewer, with the brush window pinned on the left -->

## What it does

- **Your Photoshop brushes.** Import `.abr` files, or follow your Photoshop's brushes: they come in automatically each time Photoshop quits. Brush Layer reads the whole preset (tip, spacing, shape and color dynamics, scattering, texture, dual brush, wet edges, noise), not just the tip image. Photoshop doesn't need to be running, and its files are never changed.
- **Draw in Resolve's viewer** with pen pressure, tilt and rotation. The stroke shows while you draw, exactly as it renders.
- **Strokes stay strokes.** They're saved in the project as data, not pictures, so they render sharp at any resolution and can be redrawn with another brush (Rebrush).
- **Animation tools:** a new drawing per frame or per hold, onion skin, write-on, and boil.

## Install

1. Download `Brush Layer <version> Setup.exe` from [Releases](https://github.com/mohand168-png/brush-layer/releases).
2. Close DaVinci Resolve and run it. The beta isn't signed yet, so Windows may say "Windows protected your PC": click **More info**, then **Run anyway**.
3. Start Resolve. Brush Layer is in **Effects > Open FX > Filters > Brush**.

Windows 10 PCs without Microsoft Edge WebView2 get a link to install it; Windows 11 has it.

## First drawing

1. On the **Edit** page, put an **Adjustment Clip** (Effects > Toolbox > Effects) on a track above your footage.
2. Drag **Brush Layer** onto it.
3. Select the clip. Below the viewer, click the small arrow at the far left and choose **Open FX Overlay**.
4. In the Inspector, click **Brushes...** and import a brush file, or pick your Photoshop version under Sync. Choose a brush.
5. Draw. Hold **Ctrl** to erase; **Ctrl+Z** takes back a stroke.

<!-- images/first-drawing.png: the Inspector with Brushes... and New Drawing, and the overlay menu below the viewer -->

## Animating

| | |
| --- | --- |
| **New Drawing** | Starts an empty drawing at the playhead. Move the Drawing keyframes to retime. |
| **Onion skin** | In the brush window: the drawings before and after, faded behind the one you're drawing. Never rendered. |
| **Write-on** | Strokes draw themselves in the order you drew them: keyframe Progress, or play them at Recorded Speed. |
| **Boil** | Wobble and Jitter make held drawings shimmer; Boil Rate sets how long each look holds. |
| **Drawings** | Duplicate, clear, copy and paste drawings, also between clips. |
| **Rebrush** | Redraw a drawing with another brush, size or color. |

## Shortcuts

| Where | Keys | Does |
| --- | --- | --- |
| Viewer | Ctrl while drawing | Erase |
| Viewer | Alt + right-drag | Size (left and right) and hardness (up and down) |
| Brush window | X / D | Swap colors / black and white |
| Brush window | E / B | Eraser / brush |

## Reporting a problem

In the brush window, click **Make a bug report...** at the bottom. It saves a text file on your desktop with version numbers, your graphics card, your PC's speed and your pen details: no drawings, no brushes. Then [open an issue](https://github.com/mohand168-png/brush-layer/issues/new/choose), describe what happened, and attach the file.

A brush that looks wrong next to Photoshop? Use the **Brush looks wrong** issue, with a screenshot from each.

## Privacy and terms

Brush Layer collects nothing and sends nothing over the internet. See the [terms of use](TERMS.md).

Brush Layer is not made, endorsed or supported by Adobe or Blackmagic Design. Photoshop is a trademark of Adobe; DaVinci Resolve is a trademark of Blackmagic Design.
