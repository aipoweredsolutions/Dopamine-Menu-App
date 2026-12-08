# Dopamine Menu

**Attention Studio · Personal Productivity Collection**
Take control of your time. Protect your attention. Build better routines.

Dopamine Menu is a personal catalogue of activities you enjoy and find worthwhile. Use it when you have free time, feel bored, or notice yourself reaching for your phone without thinking. It is one file, `dopamine-menu.html`, which you open in your web browser. It needs no installation, account or internet connection.

“Dopamine Menu” is a familiar name for this kind of list. It isn’t a medical claim. The app doesn’t measure dopamine or anything else in your body, and it isn’t a treatment for any condition.

---

## Getting started

1. Save `dopamine-menu.html` somewhere easy to find, for example your Documents folder.
2. Double-click it. It opens in your default browser.
3. The welcome guide offers the **starter menu**: 25 everyday activities across all seven sections. These are your own activities, so you can edit or delete any of them. You can also load **sample data**, which adds eight weeks of made-up history so you can see the insights. Sample entries are labelled “Sample” and can be removed in one click.
4. Bookmark the page so you open the same file each time. Your data belongs to this file in this browser (see “Your data and backups” below).

Supported browsers: recent versions of Chrome, Edge, Firefox and Safari on desktop, tablet or phone.

---

## User guide

### My Menu
Your activities, laid out like a menu in seven sections:
- Quick activities
- Short activities
- Longer activities
- Social activities
- Outdoor activities
- Creative activities
- Rest and relaxation

Each item shows its name, usual length and a short description. Use the buttons at the top to jump to a section. Select an activity to see its details, then:
- **I’ll do this**: records your choice and reminds you to log it afterwards.
- **Log as done**
- **Save to favourites**
- **Edit**

### Activity Library
All your activities in one list, with the details the picker uses:
- Category and usual length.
- Energy needed: low, medium or high.
- Where: indoors, outdoors, or either.
- Company: on your own, with others, or either.
- The moods it suits: bored, restless, tired, stressed, low, content.

You can add, edit and delete activities. The list can be searched, filtered by category, energy, place, company or favourites, and sorted. If you delete a starter activity, you can restore it from here. Deleting an activity keeps its past history entries.

### Discover
About 58 activity ideas, organised by category and built into the file, so no internet is needed.
- **Add to menu** in one click, or **Adjust and add** to change the details first.
- **Edit** an idea, or **hide** ideas that aren’t for you. Hidden ideas can be shown again.
- **Add an idea** to keep your own suggestions in the collection.

### Activity Picker
Tell the picker about right now. Every question is optional:
- **Time available**: 5, 15, 30 minutes, 1 hour, or any length.
- **How you’re feeling**: bored, restless, tired, stressed, low or content.
- **Energy level**: low, medium or high.
- **Where**: indoors, outdoors or either.
- **Company**: solo, social or either.
- **Preferred category**.

Select **Find activities** and the picker suggests activities from your own library, with the best match first. It lists the reasons each one fits, for example “Fits in 15 min”, “You tagged it for when you feel tired” or “Matches your low energy”.

How it chooses:
- Activities longer than your time, or in the wrong place or company, are left out.
- Mood tags, energy, category and favourites raise an activity’s ranking.
- Anything you did earlier today ranks a little lower, for variety.
- If nothing fits every choice, the picker loosens the filters step by step and tells you which ones it loosened.

Other options:
- **Show another** moves to the next suggestion.
- **Surprise me** picks at random from the activities that fit.
- **Save to favourites** keeps a suggestion.
- **I’ll do this** records your choice. A reminder then asks you to log the activity when you’re done.

The picker remembers your last choices.

### Activity History
Log what you did. Each entry records:
- The activity, from your library or “something else”.
- The date and how long it took.
- **Mood before** and **mood after**, on a 1–5 scale. Both are optional.
- Personal notes.

Entries are grouped by day and can be searched, filtered by date range or category, edited and deleted. Undo is available.

### Insights (Activity History → Insights)
For the last 30 or 90 days, or all time:
- Activities logged, time spent, active days, activities per week, and picker choices.
- **Activity frequency** and **time spent** per week, over 12 weeks.
- **Most chosen in the picker** and **most often done**.
- **Favourite categories**, by count and time.
- **Personal mood observations**: how often you rated your mood higher, the same or lower afterwards, and the average ratings per activity.

These describe your own ratings only. They don’t show that an activity caused a change.

### Favourites
Everything you’ve saved with the heart button. From here you can choose an activity (**Do this now**), log it, remove it, or use **Surprise me from favourites**.

### Settings
- **Categories**: rename, reorder or change the icon of any menu section, add your own, or delete one. You choose where its activities move. **Restore the original sections** brings back the seven originals and keeps your own sections.
- Theme (light, dark or match your device), five colour palettes (white, light pink, light purple, light sage and light teal), page tips and the welcome guide.
- Backup and restore, sample data, and reset.

---

## Feature summary

- Menu-style catalogue in seven sections, with section shortcuts and activity details
- 25 editable starter activities, including every example in the brief, plus a Discover collection of about 58 ideas
- Full add, edit and delete for activities; search, filters and sorting
- Discover: add, adjust and add, edit, hide and restore ideas, and add your own
- Activity picker with time, mood, energy, place, company and category; ranked suggestions with stated reasons; filters loosened step by step when nothing matches; Surprise me; save to favourites
- “I’ll do this” choice tracking with a reminder to log afterwards
- History with date, length, mood before and after, and notes; search, filters, editing and undo
- Insights: frequency, time spent, most chosen and most done, favourite categories, mood observations with no medical conclusions
- Custom categories with icons and ordering
- Light and dark themes, responsive from phone to desktop, full keyboard support, screen-reader labels
- Optional, clearly labelled sample data; JSON backup and restore (replace or merge); reset with typed confirmation
- Works offline from a single file. No accounts, tracking, analytics or network requests.

---

## Your data and backups

**Where it’s stored.** Everything you enter is saved inside your browser on this device, in the browser’s built-in database (IndexedDB). If that isn’t available, the app uses the browser’s local storage instead. Settings → Your data shows which one is in use. Nothing is ever sent over the internet.

**When data can be lost.**
- Clearing your browser’s history or site data can delete it.
- Private or incognito windows delete it when closed.
- Another browser, another device or another user profile won’t see it.
- Moving or renaming the HTML file may make some browsers treat it as a new app with no data.
- If the browser blocks storage entirely, a warning appears at the top of every page. Your changes then last only until you close the tab.

**Back up regularly.** Go to Settings → **Export backup**. A file named like `attention-studio-dopamine-menu-backup-2026-12-07.json` is saved to your downloads folder. It contains your activities, categories, history, picker choices and Discover changes. Keep it somewhere safe. The app reminds you if your last backup was more than two weeks ago.

**Restoring or moving to another device.** Open Dopamine Menu on the new browser or device, go to Settings → **Import backup** and choose your file. You’ll see what the file contains before anything changes. Then pick:
- **Replace**: your current data is replaced with the backup.
- **Merge**: the backup is added to what’s there. Where the same record is in both, the most recently edited version is kept.

Files from other apps, including other Attention Studio apps, and damaged files are rejected without changing anything.

**Starting over.** Settings → **Reset all data** deletes everything after you type “Dopamine Menu” to confirm.

## Installing the app

This repository includes a Progressive Web App build. Deploy it from an HTTPS host such as GitHub Pages, open `index.html`, then choose **Install app** in the browser menu or address bar. After the first visit, the app shell is cached for offline use. `file://` opening still works for the HTML app, but browser installation requires HTTPS.
