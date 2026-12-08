# GEMS Business Toolkit

Business skills for the Green Internship Programme. A small web app that interns add to their home screen. It works offline after the first open. No logins: answers stay on the intern's own phone.

## Managing it

Everything you need is at the top of the script in `index.html`, in the block called **RUBEN'S CONTROL PANEL**.

| What | Where | Example |
|---|---|---|
| Open a module for everyone (master switch) | `openForAll` | `openForAll: ['m1']` |
| Change a code word | `codes` | `m2: 'MSIKA'` |
| Your own code that opens everything | `trainerCode` | `'GEMSCOACH'` |

Current code words: Lead Yourself `MPHAMVU`, Know your customer `MSIKA`, Show me the money `NDALAMA`, Go far, go together `PAMODZI`, The launch `TIYENI`.

The code words sit in the page itself, so a curious intern could find them. That is fine for a giveaway.

## Publishing an update

1. Edit `index.html` on GitHub (pencil icon) and commit.
2. In `sw.js`, change `VERSION` to today's date, so phones fetch the new version.
3. GitHub Pages updates within a minute or two.

## Files

`index.html` the app, `logo.png` the GEMS logo, `icon-192.png` and `icon-512.png` home screen icons, `manifest.webmanifest` makes it installable, `sw.js` makes it work offline.
