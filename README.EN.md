# 🧹 Instagram Cleaner — Bulk cleanup scripts

JavaScript scripts to run directly in your browser console to bulk-delete your **comments** and your **likes** on Instagram, with no third-party app.

> ⚠️ **Deletions are irreversible. Read everything before you run anything.**

---

## 📁 Files

| File | Description |
|---|---|
| `comment-cleaner-tool` | Bulk-deletes all your comments |
| `like-cleaner-tool` | Bulk-removes all your likes |

---

## ✅ Requirements

- A **computer** (PC or Mac) — does not work on mobile
- **Chrome**, Edge or Brave (recommended)
- Be logged in to **instagram.com** in that browser

---

## 🚀 Usage

Both scripts work exactly the same way. The only differences are the page you need to open and the file you copy.

### Step 1 — Open the right page

**For comments:**
```
https://www.instagram.com/your_activity/interactions/comments
```

**For likes:**
```
https://www.instagram.com/your_activity/interactions/likes
```

You should see the list of all your comments, or the grid of all the posts you have liked.

---

### Step 2 — Open the developer console

Press **F12** (or right-click the page → "Inspect"), then click the **Console** tab.

---

### Step 3 — Paste the right script

**For comments** → copy the whole content of `comment-cleaner-tool`

**For likes** → copy the whole content of `like-cleaner-tool`

Paste the code into the console and press **Enter**.

> ⚠️ Be careful when copy-pasting: if the first character gets cut off (e.g. `rray` instead of `Array`), retype the missing letter by hand before running it.

---

### Step 4 — Let it run

The script runs by itself. In the console you will see in real time what is happening:

**Comments:**
```
▶ Cliqué sur Sélectionner
✅ Sélection de 15 commentaire(s) dans ce lot.
▶ Cliqué sur Supprimer (bas de page).
🗑 Confirmation de suppression dans la popup.
⏳ Attente de 12s avant le prochain lot...
👀 Cercles visibles après suppression : 12
```

**Likes:**
```
▶ Cliqué sur Sélectionner
✅ Sélection de 15 like(s) dans ce lot.
▶ Cliqué sur 'Je n'aime plus' (bas de page).
💔 Confirmation dans la popup.
⏳ Attente de 12s avant le prochain lot...
👀 Cases visibles restantes : 10
```

(These messages are what the scripts print, in French.)

The scripts process **15 items about every 12 seconds**. Do not close the window while it runs.

---

### Step 5 — Stop / Restart

To stop at any time, type in the console:
```javascript
stopAuto = true
```

To restart after a stop:
```javascript
// Comments
stopAuto = false; deleteLoop();

// Likes
stopAuto = false; unlikeLoop();
```

---

## ⚙️ Customizable settings

At the top of each script you can change these values according to your connection and your risk tolerance:

```javascript
const WAIT_AFTER_DELETE = 12000;     // Delay between batches in ms (recommended: 12000-15000)
const BATCH_SIZE = 15;               // Number of items processed per batch
const TIME_BETWEEN_SELECTIONS = 150; // Delay between each selection in ms
const MAX_POPUP_WAIT = 5000;         // Max time to wait for the confirmation popup in ms
```

---

## 💡 Tips & tricks

**Zoom out to 25% to go faster**
Reduce the page zoom to 25% with `Ctrl` + `-` — this loads more items on screen at the same time, so the script selects more per batch.

**Slow connection?**
Increase `WAIT_AFTER_DELETE` to `15000` or `20000` to give Instagram more time to refresh the list between batches.

**Script stops after one batch?**
This is often an Instagram rate limit. Wait 1-2 minutes and restart:
```javascript
stopAuto = false; deleteLoop(); // or unlikeLoop()
```

**Running both, one after the other**
Run one script all the way to the end first, then open the second URL and run the second script. Do not run them at the same time in two tabs.

**Keep an eye on the console**
The messages tell you exactly what is going on. If an error keeps repeating, stop the script with `stopAuto = true` and wait a few minutes.

**Do not close the window**
The script runs in your browser. If you close the tab or put the computer to sleep, it stops.

---

## 🔒 Security & privacy

- The scripts run **100% locally** in your browser
- No data is sent to any external server
- No password is read or transmitted
- The code is short and readable — you can check everything yourself before running it

---

## ⚠️ Warnings

- Deletions are **permanent** — no recycle bin, no undo
- Instagram may detect automated activity and **temporarily block** some actions on your account (rarely permanent, never observed in normal use)
- Do not launch thousands of deletions at once without pauses — the delays built into the scripts are there for that reason

---

## 🐛 Troubleshooting

| Problem | Solution |
|---|---|
| `rray is not defined` | The `A` of `Array` was cut off when copy-pasting. Retype the `A` by hand. |
| `Bouton introuvable` (button not found) | Refresh the page and run it again. If it persists, Instagram may have updated its interface. |
| Nothing happens at startup | Check that you are on the right URL (`/comments` or `/likes`). |
| The script runs but deletes nothing | Instagram rate-limited you. Stop everything, wait 30 min, run it again. |
| Syntax error when pasting | Make sure you copy the script **in full**, from start to end. |
| The page refreshes by itself | Normal — Instagram reloads the list after each deletion. The script handles this automatically. |
