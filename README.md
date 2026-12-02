# Saha Planı

Saha Planı is a mobile-friendly football tactics board for recreational and amateur teams. Set up lineups for 7v7 through 11v11, draw your match plan, and share it with your team. The board runs in the browser without an account or installation.

[Open the tactics board](https://sahaplanionline.vercel.app/)

## Features

- **Lineups and formations** — Choose a formation preset for 7v7, 8v8, 9v9, 10v10, or 11v11, then drag players into position. Edit names, shirt numbers, and positions, and add substitutes as needed.
- **Quick substitutions** — Tap a player marker and choose a substitute. The incoming player inherits the outgoing player's pitch position and defensive assignment.
- **Tactical drawing** — Draw arrows for runs and passes, sketch freehand, assign player-to-player marking, and draw non-overlapping zones for zonal defending. Undo and redo changes from the toolbar or with `Ctrl+Z` and `Ctrl+Y`.
- **Opponent setup** — Choose your kit color, use an automatically contrasting opponent color, and adjust opponent opacity or hide the opposing team.
- **Notes and sharing** — Add match notes and use the share button to export the board and notes as a PNG. Supported browsers can share the file directly. Otherwise, the board downloads it.

## Plan a match

The app interface is in Turkish.

1. Select a match format and formation. Use **Bizim takım** (Your team) and **Rakip** (Opponent) to edit the lineups.
2. Drag players into position. Use **Ok** (Arrow), **Alan** (Zone), **Eşleştir** (Mark), or **Serbest** (Freehand) to illustrate the plan.
3. Add tactical notes and select **Görseli paylaş** (Share image) to export your plan. Select **Yardım** (Help) to reopen the guided tour.

### Autosave and backups

The board saves your changes in the current browser using `localStorage`. Open **Ayarlar** (Settings) to export or restore a JSON backup, or to reset the board. A backup includes the players, kit colors, pitch positions, tactical drawings, marking assignments, and notes. Use it to move a plan to another browser or device.

## Local development

The app uses HTML, CSS, and vanilla JavaScript. It has no build step or backend. With Node.js and npm installed, serve the repository locally:

```bash
git clone https://github.com/berksemerci/sahaplani.online.git
cd sahaplani.online
npx serve .
```

Open the local URL printed in the terminal.

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Board layout and interface |
| [`app.js`](app.js) | Board interactions, persistence, and exports |
| [`styles.css`](styles.css) | Base styles and pitch layout |
| [`responsive.css`](responsive.css) | Responsive layout |
| [`vercel.json`](vercel.json) | Vercel routing and response headers |

## Deployment

On Vercel, import the repository, select **Other** as the framework preset, and serve the repository root with no build command. Set the production branch to `main`.

## License

This project was developed for private use. Copying, redistribution, and commercial use require permission.
