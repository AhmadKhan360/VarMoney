<p align="center">
  <img src="icon-512.png" alt="VarMoney icon" width="128">
</p>

<h1 align="center">VarMoney</h1>

<p align="center">
  <b>You define the variables. You define the formulas. You enter the data. VarMoney does the math.</b><br>
  A local-first, formula-driven money manager that works like a spreadsheet and runs in your browser or as an installed app.
</p>

<p align="center">
  <a href="https://ahmadkhan360.github.io/VarMoney/"><b>Open the app</b></a>
</p>

---

## What is VarMoney?

Most expense trackers force you into fixed categories. VarMoney lets you build your own system instead.

You create **variables** (for example `Money_Added`, `Money_Spent`, `Savings`), connect them with **formulas**, and enter your numbers. Every total updates automatically whenever your data changes.

- **Input variables** collect entries you type in (salary, groceries, rent).
- **Calculated variables** are formulas built from other variables, such as `Money_Left = Money_Added - Money_Spent`.

Your data stays on your device. There is no account, no server and no tracking.

## Features

| Area | What you get |
| --- | --- |
| Variables | Input and calculated variables, rename, delete, change type, see what uses what, categories, colors and icons |
| Formula engine | `+ - * / %`, percentages such as `20%`, parentheses, comparisons, and the functions `SUM AVERAGE MIN MAX COUNT ABS ROUND IF AND OR` |
| Safety | A custom parser, never `eval`. Circular references, undefined variables, division by zero and bad syntax give clear error messages |
| Visual builder | Tap variables, operators and functions to build a formula without typing |
| Dashboard | Grid or list view, group by category, comparison chart |
| Spreadsheet | Connect any variable to a column; reorder, resize and remove columns without deleting the variable |
| Entries | Description, amount, date, category, tags and notes; search, sort, and monthly and yearly summaries |
| Currencies | BDT, USD, EUR, GBP, JPY, INR. Currencies are never mixed silently; set your own exchange rates to combine them |
| Workspaces | Separate sets of variables, sheets and data (for example Personal and Business) |
| Overrides | Manually override a calculated value, clearly marked on screen |
| Undo and redo | Recover from edits, deletions and formula changes |
| Themes | System, Light, Dark, Catppuccin Latte, Catppuccin Mocha, Dracula, Nord, Gruvbox, plus a custom accent color |
| Sound and haptics | Soft generated sound effects for taps, adding, deleting, undo and errors, with volume control and optional vibration on Android (Settings) |
| Offline | Installable, works without internet |
| Responsive | Phone, tablet and desktop layouts with keyboard shortcuts |

## How to use it

1. **Create variables.** Go to **Variables**, enter a name (letters, numbers and `_`), choose *Input*, and tap **Create variable**. Make one for money coming in and one for money going out.
2. **Add entries.** Go to **Entries**, pick an input variable, then add a description, amount, date and category.
3. **Create a formula.** Back in **Variables**, choose *Calculated* and write a formula, or tap the builder buttons:

   ```text
   Money_Left       = Money_Added - Money_Spent
   Savings          = Money_Added * 20%
   Available_Budget = Money_Left - Savings
   Alert            = IF(Money_Left < 0, 1, 0)
   ```

4. **Show it your way.** Tick **Show on dashboard** for the variables you care about, or open **Sheet** and add columns connected to variables.
5. **Back up.** In **Settings**, use **Copy backup** and keep the text somewhere safe.

### Example

| Variable | Type | Entries / formula | Result |
| --- | --- | --- | --- |
| `Money_Added` | Input | Salary 5,000 + Other 10,000 | 15,000 |
| `Money_Spent` | Input | Shopping 3,000 + Grocery 4,000 + Bill 3,000 | 10,000 |
| `Money_Left` | Calculated | `Money_Added - Money_Spent` | 5,000 |
| `Savings` | Calculated | `Money_Added * 20%` | 3,000 |

### Keyboard shortcuts (computer)

| Key | Action |
| --- | --- |
| Enter in an entry field | Add the entry |
| Enter in a variable field | Create the variable |
| Ctrl/Cmd + Z | Undo |
| Ctrl/Cmd + Y | Redo |

## Install

VarMoney is a Progressive Web App.

- **Android (Chrome):** open the link, tap the menu, then **Install app**.
- **Desktop (Chrome or Edge):** click the install icon in the address bar.
- **iPhone (Safari):** tap Share, then **Add to Home Screen**.

## Your data and privacy

- Everything is stored in your browser's IndexedDB on your own device.
- Nothing is sent to any server, and no account is needed.
- Uninstalling the app or clearing browser data deletes your data. Use **Settings > Copy backup** first.
- Changing the web address (for example renaming the repository) also changes where the data is stored. Restore from a backup if that happens.

## Project structure

```text
VarMoney/
├── index.html             # The whole app: UI, formula engine, storage
├── manifest.webmanifest   # Install metadata
├── sw.js                  # Offline support
├── icon.svg               # App icon (vector)
├── icon-192.png           # App icon
├── icon-512.png           # App icon
└── README.md
```

## Hosting and updating (GitHub Pages)

1. Create a public repository named `VarMoney` and upload the files above.
2. Open **Settings > Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. To update, upload the new file with the same name (**Add file > Upload files**). Wait a couple of minutes, open the app online once, and close it fully.
4. If something breaks, use the commit history to revert to an earlier version.

## Tech notes

- Plain HTML, CSS and JavaScript in a single file, with no build step and no dependencies. Sound effects are synthesized with the Web Audio API, so there are no audio files.
- Formulas are parsed by a hand-written recursive-descent parser and evaluated safely, with dependency and cycle detection.
- Storage is IndexedDB with a versioned data model and automatic migration of older data.

## Roadmap

- Rewrite in React and TypeScript with Vite
- All-variables transactions view
- CSV export
- Category totals
- Android APK build

## Contributing

Ideas and bug reports are welcome. Open an issue and describe what you expected and what happened.

## License

No license has been chosen yet. Add one (for example MIT) if you want others to reuse the code.
