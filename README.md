# Training Log

A bodyweight training web app (iPhone), hosted on GitHub Pages:
https://github.com/mrzeroff7/training-log-2

## Files (this is the whole app)
- `index.html`: all screens, styles, exercise ladders, rules and data handling
- `sw.js`: offline cache (bump `tl-v24` on each change)
- `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`
No build step, no server, no other code. Fonts load from Google Fonts.

## Update (iPhone)
1. In the installed app: Profile > Backup (new version: Profile > Settings) > Copy backup, and paste it into Notes.
2. Unzip in Files. GitHub in Safari > repo > Add file > Upload files > pick the six app files (and this README) > Commit.
3. Wait 2 minutes, fully close and reopen the app.
4. `mon.jpg`, `thu.jpg`, `fri.jpg`, `login.jpg` are now unused and can be deleted.
The Home Screen icon only changes if you remove and re-add the app. Removing it can erase its data, so back up first and import afterwards.

## Rules (do not weaken)
- A workout opens only on its day: Mon, Tue, Thu, Fri. Missed sessions stay missed. Unsaved sets cannot be saved after midnight.
- Level up only when all planned sets reach the top of the range. Average below the bottom drops one level. "Form broke" blocks changes.
- Power index counts only saved exercises: ((level + progress) / levels)^2.
- Rep ranges cannot be edited in the app.

## Data
Stored on the phone in `localStorage.arc`. Keep that key and its shape. Old weight entries stay stored but are not shown.

## For another developer or AI
Give it these files and say: "This is the complete app. Keep the data key and the rules in the README. Change only what I ask. Syntax-check with node."
Muscle map: `FR` and `BK` path lists in `index.html`, one path per muscle half, mirrored.

## Monthly test
Opens only on the 1st of each month, starting 1 January 2027, one attempt. A test day counts as trained.

## Design (match `training-log-concept-v2.html` in the continue pack)
Ink #0B1020, deep #171E33, porcelain #F4F5F0, volt #C8FF3D. Urbanist for numbers, Instrument Sans for text.
Train and Journal are light; Lock, Workout, Ranks and Profile are dark. Hairlines, no cards, one volt action per screen.
No weight tracking or body metrics. No streak flame. Do not change the muscle map or the consistency calendar unless asked.
