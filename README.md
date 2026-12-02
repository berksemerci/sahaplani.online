# Saha Planı

**A browser-based football tactics board for recreational and amateur teams.** Build a lineup, show where players should move, and share a match plan for any format from 7v7 to 11v11.

[**Open the tactics board →**](https://sahaplanionline.vercel.app/) · [Plan a match](#plan-a-match) · [Run locally](#run-locally)

[![Desktop tactics board showing a 7v7 lineup in a 2-3-1 formation, three attacking arrows, two defensive zones, and a marking assignment](docs/images/tactics-board-desktop.webp)](https://sahaplanionline.vercel.app/)

*Example 7v7 match plan with a 2-3-1 formation, runs down both wings, two defensive zones, and a central marking assignment.*

## Plan a match

1. **Set the lineup.** Choose 7v7, 8v8, 9v9, 10v10, or 11v11 and apply a formation preset. Edit names, shirt numbers, and positions under **Bizim takım** (Your team) or **Rakip** (Opponent), then drag players into place.
2. **Show the tactics.** Use **Ok** (Arrow) for runs and passes, **Alan** (Zone) for zonal defending, **Eşleştir** (Mark) for player-to-player assignments, or **Serbest** (Freehand) to sketch directly on the pitch.
3. **Share the plan.** Add tactical notes and select **Görseli paylaş** (Share image). The app shares the board and notes as a PNG on supported devices and downloads the file otherwise.

### Mobile view

<img src="docs/images/tactics-board-mobile.webp" alt="The same 7v7 match plan in the mobile layout, with the drawing toolbar above the pitch" width="320">

The mobile layout puts the pitch and drawing tools first, with the roster and tactical notes below. Tap a player marker to bring on a substitute. The incoming player keeps the outgoing player's position and marking assignment.

The interface is in Turkish. Select **Yardım** (Help) to reopen the guided tour.

## Save and transfer plans

Changes are saved automatically in the current browser using `localStorage`. No account is required. In **Ayarlar** (Settings), export a JSON backup to move an editable plan to another browser or device. The backup includes players, kit colors, pitch positions, drawings, marking assignments, and notes.

## Run locally

Saha Planı is built with HTML, CSS, and vanilla JavaScript. It runs on any static file server without a build step or backend. To start it using Node.js and npm:

```bash
git clone https://github.com/berksemerci/sahaplani.online.git
cd sahaplani.online
npx serve .
```

Open the local URL printed in the terminal.

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Board layout and interface |
| [`app.js`](app.js) | Pitch interactions, roster state, storage, and exports |
| [`styles.css`](styles.css) and [`responsive.css`](responsive.css) | Pitch styling and responsive layouts |
| [`vercel.json`](vercel.json) | Deployment routing and response headers |

### Deploy to Vercel

Import the repository into Vercel, select **Other** as the framework preset, and serve the repository root with no build command. Set the production branch to `main`.

## License

This project was developed for private use. Copying, redistribution, and commercial use require permission.
