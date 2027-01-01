# Uma Musume Pedigree Planner (English / Global)

A web tool for planning sparks (inheritance factors) in *Umamusume: Pretty Derby* as a pedigree chart.
Enter the characters and sparks for the parents, grandparents and great-grandparents, and the tool works out the starting aptitudes, affinity and spark totals for you.

**▶ Open the tool: <https://armorkong.github.io/umamusume-factor-planner/?lang=en>** (no login, no install)

This page explains the English (Global) display. The Japanese manual is [README.md](README.md).

![Uma Musume Pedigree Planner](og.png)

## What it does

* **Build a pedigree**: slots from the trainee up to the great-grandparents are ready from the start. "＋ Add parent" adds as many further generations as you like.
* **Starting aptitudes**: calculated from the ★ totals of the parents' and grandparents' pink sparks (track, distance, running style).
* **Affinity (◎ ○ △)**: the base affinity of the trainee, parents and grandparents, with a breakdown.
* **Gold / silver frames**: white sparks shared by a parent and both of its parents are highlighted.
* **Spark totals**: "Inherited sparks" and "Sparks passed on" tables, exportable to Excel.
* **Priority white sparks**: register the sparks you want on the trainee and they are gathered in a "Priority" row on every ancestor card.
* **Support Cards**: enter up to 6 Support Cards and hide the white sparks those cards can already give you.
* **Read from screenshots**: read sparks and ★ from screenshots of the English game screens.
* **Replacement candidates**: line up a re-bred parent below the current card and compare before swapping.
* **Export**: PDF / PNG of the pedigree, Excel tables, and a JSON backup of everything.
* **Share via URL**: turn a plan into one URL to move it between phone and PC.
* **Works on phones.**

Everything you enter is saved in your own browser and is never sent to a server.

---

## 1. English (Global) display

* The page opens in English automatically when your browser's language settings do not include Japanese.
* You can also click **"English (Global)"** at the top, or add `?lang=en` to the URL. **"日本版 / Japanese"** switches back to Japanese (`?lang=ja`). Your choice is remembered.
* Character, outfit, Support Card and spark names use the **official Global English names**. The name data comes from GameTora and is cross-checked with uma-tools (skills, characters, outfits) and uma.moe (Support Cards).
* Things **not yet released on Global** are hidden: characters, outfits, Support Cards, white sparks and unique skills (green sparks). They appear automatically once their Global release date has passed. A character not yet on Global is shown as "(Not on Global)".
* Japan-only features are not used in English mode: gene sparks, awakening sparks, hidden sparks and the newer scenario sparks.
* Plans are stored with Japanese names internally, so switching the language never changes your data, URLs or backups.
* Names you type yourself that are not in the list are always shown, so you can delete them.

---

## 2. Opening the tool

| How | Where your data is saved |
|-|-|
| Web (recommended): open <https://armorkong.github.io/umamusume-factor-planner/?lang=en> | Inside that browser (localStorage), separately on each device |
| HTML file: download `index.html` from this repository and open it in a browser | Inside that browser only |

* **iPhone / iPad**: open the URL in Safari, tap Share → "Add to Home Screen" to launch it like an app.
* Data is not synced between devices. To move plans, use "Share via URL" or export / import JSON (section 6).

---

## 3. Screen layout

* **Top**: How to use / Example / plan selector / ＋ New plan / Duplicate plan / Share via URL / Rename / delete plan / Organize plans / My Veterans / Export PDF / Export image / Export / Import
* **View row**: Collapse white sparks / Hide sparks from Support Cards / Hide trainee's own skills / Compact / Zoom
* **Left (middle on phones)**: the pedigree. The trainee is on the far left; parents, grandparents and great-grandparents extend to the right.
* **Right (below on phones)**: three tabs, **Edit**, **Inherited sparks** and **Sparks passed on**.

On narrow screens the pedigree is shown vertically. The colour on the left edge of each card shows the generation (trainee: green, parent: blue, grandparent: orange, great-grandparent: purple, older: grey).

* **Example**: shows a ready-made plan you can play with (changes are not saved). Use "Duplicate plan" to keep a copy as your own.
* **▾ Hide parents / ▸ Show parents**: fold or unfold the ancestors of a card.
* **Shrink a card**: hover over a card (always shown on phones) and press the small "－" button on its top-right corner to show just that card in the compact style; "＋" restores it. The button sits on the corner, so the card size does not change. Whether a card is shrunk is saved in the plan, so it carries over in JSON export/import.
* **Tap for details**: tapping the affinity, the white-spark count, the "Priority" row or a white spark on a card opens a small popup (who holds it, gold / silver frame, whether your Support Cards or trainee can give it).
* On PC, drag the pedigree with the mouse to scroll it.

---

## 4. Basic use

1. Press **＋ New plan** to create empty slots up to the great-grandparents.
2. Select a card and fill it in on the **Edit** tab.
   * **Character**: type part of the name, outfit or unique skill and pick from the list. Base aptitudes and the unique skill are filled in automatically.
   * **Status**: Owned / Rental / Planned (press again to clear). **Memo**: free text.
   * **Blue / pink / green sparks**: choose the type and ★.
   * **White sparks**: search and pick. **Bulk input** accepts lines such as `Osaka Hai 3` or `Homestretch Haste 2` (one per line or comma-separated). English and Japanese names both work. Stat names (`Power 2`) become the blue spark, aptitude names (`Late Surger 3`) the pink spark, and unique skill names the green spark (the character is selected automatically).
   * **Read from screenshots** (top of the Edit tab): choose screenshots that show an Umamusume's sparks list (for example a Veteran's details screen or the legacy list). The tool reads the character (from the green spark) and the ★ of the blue, pink, green and white sparks. Several screenshots can be added at once or one at a time. You check the results, choose between "Current" and "Read" when they differ, and then add them to the card. Images are processed on your device only. The first time, about 11 MB of text-recognition data is downloaded, so an internet connection is required. **Always compare the results with the game screen.**
3. Pink sparks can also be chosen directly from the drop-down on each card.
4. **Inherited sparks** shows the ★ totals the selected card inherits from its 2 parents and 4 grandparents.
5. **Sparks passed on** shows what the selected card passes on when used as a parent (itself + its 2 parents).

### Replacement candidates

1. Select a card and press **Create replacement candidate** (under "Actions").
2. An empty candidate appears just below the card. Enter the new sparks (by hand or from screenshots).
3. Press **Update with this** to swap the candidate in, or **Delete candidate** to discard it. Changed white sparks are framed on the candidate.

### Undo

* **↶ Undo / ↷ Redo** at the top (up to 50 steps). Keyboard: Ctrl+Z / Ctrl+Shift+Z or Ctrl+Y (⌘ on Mac).

### Plans

* **Duplicate plan** copies the current plan so you can try variations.
* **Organize plans** lets you sort plans into folders and reorder them.
* **Share via URL** turns the current plan (including priority white sparks and Support Cards) into one URL. The plan sits after the `#` in the URL, so it is never sent to a server. Open the URL on the other device and press the button to add it.

### Card actions (Edit tab → Actions)

* **＋ Add parent**: add a slot (also beyond great-grandparents).
* **Copy card / Paste**: copy a card's character and sparks (and its parents) and paste them into another slot, even in another plan.
* **Save to My Veterans / Place from My Veterans**: keep frequently used parents with their ancestors.
* **Clear sparks**: clear the card but keep its parents.
* **Delete this slot and its ancestors**.

---

## 5. Calculation rules

### Starting aptitudes

* The ★ totals of the same pink spark held by the 2 parents and 4 grandparents raise the base aptitude by one rank at **1, 4, 7 and 10** (up to 4 ranks, maximum A).
* Example: base Dirt G with Dirt ★7 among the parents and grandparents → starts at Dirt D.

### Pink spark restriction

* The pink-spark drop-down only offers aptitudes that **start at A or higher**.
* If a Veteran reached A through inspiration during its career, turn on **No limit**. Pink sparks that do not reach A by the starting calculation are marked with ⚠.

### Affinity

* Total of: trainee × each parent (2), parent × parent, and trainee × parent × grandparent (4). Outfits of the same character count as the same character.
* ◎ 151 or more, ○ 51 or more, △ 50 or less.
* The values are character-pair points published from game-data analysis. **Bonuses from races both a parent and grandparent won are not included**, so the in-game value can be higher.
* Combinations that repeat the same character (not allowed in the game) are shown as "Duplicate".

### Gold / silver frames

* Only on parent and grandparent cards. A parent and its two parents form one group.
* **Gold frame**: a white spark all three hold. **Silver frame**: a white spark held by two of the three.

### Priority white sparks

* Add them on the trainee's Edit tab. On every ancestor card, matching sparks are gathered in the purple **"Priority"** row just below the green spark. Race sparks that give a hint for the same skill are included.
* The Inherited / Passed-on tabs show a ★ total for each priority spark. Race sparks are listed separately because their inherit rate is low.

### Support Cards

* Add up to 6 Support Cards on the trainee's Edit tab.
* **Hide sparks from Support Cards** hides white sparks for skills those cards can give (hints and events). **Hide trainee's own skills** hides skills the trainee can get herself.

### Comparing plans

* On the trainee's **Inherited sparks** tab, choose **Compare with another plan** to see the two plans side by side (A: current plan, B: other plan, difference B − A). **Export comparison to Excel** saves the comparison.

---

## 6. Export, saving and backup

| Button | What it does |
|-|-|
| Export PDF | Saves the pedigree as a one-page PDF (internet connection required) |
| Export image | Saves the pedigree as a PNG |
| Export to Excel (Inherited / Passed-on tabs) | Saves the spark totals of the selected card |
| Export / Import | Saves or restores everything as JSON |

* Your input is saved automatically in the browser. Data is lost if you use private browsing or clear the browser's website data. On iPhone, Safari may delete website data that has not been used for a long time, so **export a JSON backup regularly**.
* **Export everything to JSON** saves all plans, My Veterans and settings. **Export current plan only** saves one plan.
* To restore, open **Export / Import**, choose the JSON file, then **Add as new plan** or **Replace everything**. When a plan with the same name exists, you can choose **Overwrite** or **Add as a separate plan**. After deleting a plan or replacing everything, the plan you opened most recently is shown.

---

## 7. Offline use

* The web version needs a connection when the page is opened. The HTML-file version works offline.
* PDF and Excel export and screenshot reading need an internet connection. Image export works offline.

---

## Notes

* This is an unofficial fan tool.
* The web version uses Cloudflare Web Analytics to count visits (no cookies; nothing you enter is sent).
* All rights to *Umamusume: Pretty Derby* data belong to Cygames, Inc.
