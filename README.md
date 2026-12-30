# INSEE Lucky Draw

A big-screen lucky draw for company events. The host runs every step from one laptop, and the
audience watches the projector. It works offline in a browser, with nothing to install.

**Live demo:** https://joeggggg.github.io/lucky-draw-app/ (loaded with 500 made-up participants)

![Draw screen with a winner and the claimed prizes sidebar](docs/draw-screen.png)

## Features

- Five prize rounds by default, 5th to 1st prize (15 winners). Names, photos and winner counts
  are editable, and rounds can be added or removed.
- Staff ID revealed one digit at a time, left to right, with sound effects.
- Sidebar of claimed prizes with winners' names throughout the show.
- Each person can win only once.
- Absent staff can be re-rolled, and the last action can be undone.
- Results export to CSV for prize follow-up.

## Quick start

1. Download the repo (**Code → Download ZIP**) and unzip it. Keep `index.html` and the `assets/`
   folder together, because the logo and default prize photos load from there.
2. Open `index.html` in a browser.
3. Upload your staff CSV. It replaces the demo list.
4. Check the prize rounds, roll duration and sound.
5. Click **Start Show** and switch the browser to full screen.

## Staff CSV

Three columns are required, in any order. Other columns are ignored.

| Column | Also accepted |
|---|---|
| `staffId` | `Staff ID`, `ID`, `Employee ID`, `Staff No` |
| `fullName` | `Full Name`, `Name`, `Staff Name` |
| `department` | `Dept` |

```csv
staffId,fullName,department
0042,Nguyen Van A,Finance
0107,Tran Thi B,Production
```

- Save as **CSV UTF-8** so Vietnamese names display correctly.
- If IDs start with zeros, check that Excel kept them.
- When a staff ID is repeated, the first row is kept and a warning is shown.

## Running the show

| Button | What it does |
|---|---|
| **Roll** | Draws one random person from everyone still eligible |
| **Confirm Claimed** | Records the win and removes that person from later draws |
| **Re-roll (Absent)** | Records a no-show. Two in the same round removes that person from the rest of the event |
| **Undo** | Reverses the last confirm or re-roll (one step only) |
| **Export Full Roster (CSV)** | On the final screen, downloads every participant with `claimedPrize` and `finalStatus` |

> [!WARNING]
> **Don't refresh or close the tab during the show.** Results are kept only in that tab until you
> export them.

Before the event, do a trial run with the real staff list on the venue projector and test the
sound. Refresh the page and upload the CSV again before the real show.

## Privacy

Staff data stays in the browser and is never uploaded. Don't commit a real staff list to this
repo; `stub-participants-500.csv` contains made-up names only.

## Project structure

| Path | Contents |
|---|---|
| `index.html` | The whole app: HTML, CSS and JavaScript, with no build step or dependencies |
| `assets/` | Logo and prize photos |
| `PRP.md` | Product requirements, draw rules and changelog |
| `features/` | One spec per feature |
| `stub-participants-500.csv` | Demo participant list |

Default prizes, roll timing and sound are set in `CONFIG` and `DEFAULT_ROUNDS` at the top of the
script in `index.html`.

## Contributing

Write a spec from [`features/_TEMPLATE.md`](features/_TEMPLATE.md) before building a feature, then
update the changelog in [`PRP.md`](PRP.md). The full process is in PRP §13. Merging to `main`
publishes to the live demo.

## License

Copyright © 2026 joeggggg. All rights reserved. You're welcome to view the code, but please ask
before using or copying it. The INSEE logo and product photos belong to their respective owners.
See [LICENSE](LICENSE).
