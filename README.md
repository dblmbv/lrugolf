# Lenoir-Rhyne Golf Website

Website for the Lenoir-Rhyne University men's and women's golf programs.
Live site: https://dblmbv.github.io/lrugolf/

## How changes go live (read this first)

The site is protected by a **Content gate**: nothing can be saved straight to the live site.
Every change, by a person or by an automation, goes through a **pull request**:

1. Make the change on GitHub (edit a file with the pencil icon, or **Add file → Upload files**).
2. At the bottom, choose **Create a new branch for this commit and start a pull request**, then **Propose changes** and **Create pull request**.
3. Wait about a minute for the **Content check** to finish.
   - **Green ✓**: check the change, then click **Merge pull request → Confirm merge**. The site publishes about a minute later.
   - **Red ✗**: merging is blocked. Click **Details** to see exactly what's wrong, fix it in the same pull request, and the check runs again.
4. Refresh the live site with Cmd+Shift+R (Ctrl+Shift+R on Windows).

The Content check blocks a change if:
- `content.js` has a typo that would break the site
- a result is entered for an event that hasn't finished
- a player's round scores don't add up to the total in the same sentence
- a news story names a player from the other team's roster
- a result isn't in the form "3rd of 15 teams", or a news source isn't an lrbears.com link

It can't catch a wrong number that is consistent with itself, so always compare results to the official lrbears.com story before merging.

## What runs automatically

| What | When | Needs your approval? |
|---|---|---|
| **Weekly results and news draft**: checks lrbears.com, drafts new results and recaps with suggested timing | Wednesdays 7:43 AM, Feb–May and Sep–Nov | Yes. It arrives as a pull request; you merge it. |
| **Latest from lrbears.com box**: newest official golf headlines, linked to lrbears.com | About 6 AM and 6 PM daily | No. Headlines and links only. |
| **Photo preparation**: crops and resizes photos in `photos-to-add/` | Every time the site publishes | The upload itself goes through a pull request. |
| **Content check** | Every pull request and every publish | It is the gate. |

## Files

| File | What it is |
|---|---|
| `index.html` | The website: design, layout, pages. You rarely need to edit it. |
| `content.js` | **All content**: rosters, bios, coaches, schedules, results, news, links. Edit this for updates. |
| `README.md` | These instructions. |
| `images/` | All photos and the logo. |
| `photos-to-add/` | Drop folder: photos named after a person are cropped and placed automatically. |
| `headlines.json` | The lrbears.com headlines box (refreshed automatically when the site publishes). |
| `.github/` | The automations and the Content check. Don't edit unless you know what you're changing. |

**Both `index.html` and `content.js` must be at the top level of the repository**, not inside another folder.

## Photos

**Easiest way:** open the `photos-to-add` folder, click **Add file → Upload files**, and drag in photos
named after the person (`Eve Neild.jpg`, `chris jones.png`). Choose **Create a new branch and start a
pull request**, then merge it once the check is green. Each photo is cropped, resized and shown on the
right player or coach when the site publishes.

**Or by exact name:** upload into the `images` folder with exactly the file name below (lowercase,
hyphens, `.jpg`), the same pull-request way. Until a photo exists, the person's initials are shown.
Headshots look best tall (4:5, e.g. 800 × 1000 pixels) and under 1 MB.
Use only photos the program has permission to publish (ask LR Athletics communications for official headshots).

### Logo
| Item | File name |
|---|---|
| Header logo | `images/lr-logo.png` |

### Coaches
| Name | File name |
|---|---|
| Chris Jones | `images/chris-jones.jpg` |
| Dilyara Bulambayeva | `images/dilyara-bulambayeva.jpg` |

### Men's golf
| Name | Year | File name |
|---|---|---|
| David Gee | Fr. | `images/david-gee.jpg` |
| Adam Gregg | Sr. | `images/adam-gregg.jpg` |
| Phillipp Hottinger | Sr. | `images/phillipp-hottinger.jpg` |
| Will Johnston | Fr. | `images/will-johnston.jpg` |
| Kadan Jones | So. | `images/kadan-jones.jpg` |
| Conley Killian | Jr. | `images/conley-killian.jpg` |
| Stanislaus Koch | Jr. | `images/stanislaus-koch.jpg` |
| Flynn Lewis | Fr. | `images/flynn-lewis.jpg` |
| Nicholas Lombardo | So. | `images/nicholas-lombardo.jpg` |
| Rodrigo Lugo | Gr. | `images/rodrigo-lugo.jpg` |
| Johnny Malinowski | Fr. | `images/johnny-malinowski.jpg` |
| Archie Mathers | Sr. | `images/archie-mathers.jpg` |
| Brady McIntyre | Fr. | `images/brady-mcintyre.jpg` |
| Jared Myers | So. | `images/jared-myers.jpg` |
| Nicklaus Newton | So. | `images/nicklaus-newton.jpg` |
| David Quinones | Fr. | `images/david-quinones.jpg` |

### Women's golf
| Name | Year | File name |
|---|---|---|
| Danielle Bekker | Sr. | `images/danielle-bekker.jpg` |
| Charlotte Colley | Sr. | `images/charlotte-colley.jpg` |
| Sarah Durham | Sr. | `images/sarah-durham.jpg` |
| Emily Gilmour | So. | `images/emily-gilmour.jpg` |
| Gabriella Gonzalez | Fr. | `images/gabriella-gonzalez.jpg` |
| Kajsa Hederas | Fr. | `images/kajsa-hederas.jpg` |
| Pink Mangan | So. | `images/pink-mangan.jpg` |
| Reese Merrell | Fr. | `images/reese-merrell.jpg` |
| Eve Neild | Sr. | `images/eve-neild.jpg` |
| Ava Palmer | Fr. | `images/ava-palmer.jpg` |
| Jaya Wilkinson | Sr. | `images/jaya-wilkinson.jpg` |

### Other photos (optional)
- **Homepage banner:** in `content.js`, under `program:`, add a line `heroPhoto: "images/team-photo.jpg",`
- **News stories:** set `photo: "images/file-name.jpg"` on the news item
- **Gallery:** replace `gallery: [],` with entries like
  `{ src: "images/lr-invite.jpg", caption: "LR Fall Invitational", category: "Tournament" },`

## Bios

All bios are in `content.js`, taken from the official player and coach pages on lrbears.com (Nov. 2026).
- **Coaches:** each has `bio` (paragraphs) and `background` (list).
- **Players:** each has `major`, `height`, and `bio` (one line per season or highlight).
  Clicking a player card on the site opens their full profile.
- Freshmen have `bio: []` because lrbears.com has no bio for them yet; the site shows "Bio to be added".

To add or change a bio line, keep the format: text in double quotes, followed by a comma:
```js
bio: [
  "2026-27 (Freshman): First line here.",
  "Second line here.",
],
```

## Common updates (edit `content.js` with the pencil icon, then open a pull request as above)

- **Post a result:** find the event in `mensSchedule` or `womensSchedule` and set `result: "3rd of 12 teams"`. Add `win: true` for a team title.
- **Add a news story:** copy a line in `news`, paste it at the top, change the date, team, title and summary.
- **Add or remove a player:** copy or delete one line in `mensRoster` or `womensRoster`.

The live site updates 1–2 minutes after the pull request is merged.

## If something breaks

The Content check should stop a broken `content.js` before it goes live: the pull request will show a red ✗.
If the live site ever shows a blank page, open `content.js` → **History**, compare the last change,
and fix that line in a new pull request.

## Before publishing

- [ ] Coaching staff approves all content
- [ ] Official logo and headshot use approved by LR Athletics / Marketing
- [x] Draft banner removed from `index.html`
- [x] Content gate turned on (Settings → Rules → Rulesets → Content Gate)
