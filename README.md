# Flashcard Reps

A lightweight, accessible spaced-repetition flashcard web app designed for a student using **VoiceOver on an iPad**. The front end is a single-file HTML/CSS/JS app hosted on **GitHub Pages**, decks are stored in `cards.json`, and review progress syncs to **Supabase** with local `localStorage` fallback.

---

## Project Overview

* **Hosting:** GitHub Pages (`index.html` + `cards.json`)
* **Backend:** Supabase (`public.card_progress` table)

---

## Configuration & Setup

### 1. App Constants (`index.html`)
Near the top of the `<script>` block in `index.html`, check or update these key settings:

* `SUPABASE_URL` & `SUPABASE_ANON_KEY`: Your Supabase project URL and publishable/anon key.
* `STUDENT_KEY`: Non-identifying code for the student (for example, `"student_aw"`).
* `BASE_NEW_CARDS_PER_DAY`: Default daily cap for brand-new cards (`reps === 0`), set to `15`.
* `EXTRA_CARDS_STEP`: Number of additional new cards granted when the student taps **Try 3 More New Cards** (`3`).

### 2. Supabase Table & Permissions
Progress is stored per `(student_key, card_id)` in `public.card_progress` (with columns such as `student_key`, `card_id`, `reps`, `interval_days`, `ease`, `due_at`, and `updated_at`).

* Ensure **Row Level Security (RLS)** policies and `GRANT` permissions allow the `anon` role to `select`, `insert`, and `update` rows in `public.card_progress` as intended for your setup.

---

## Deck Format (`cards.json`)

Flashcards are loaded externally from `./cards.json` so you can add or update decks without editing the UI.

### Required Fields
Each item in `cards.json` is an object with four fields:

```json
[
  {
    "id": "mult_04_09",
    "deck": "Multiplication",
    "front": "4 times 9",
    "back": "36."
  }
]
```

* **`id`**: Unique string identifier per card. Keep `id` values stable once a student starts practicing so their Supabase progress stays linked to the right card.
* **`deck`**: Topic name used to populate the VoiceOver topic filter dropdown automatically. You can split large decks into smaller sub-topics later by changing `deck` while keeping `id` unchanged.
* **`front`**: Spoken question/prompt (formatted clearly for speech, such as `"4 times 9"` rather than symbols that screen readers may skip or read awkwardly).
* **`back`**: Concise answer text.

---

## Spaced Repetition & Daily Cap Behavior

### Rating Timers
When the student reveals the answer, four rating buttons appear:

* **Again:** Resets learning progress (`reps = 0`) and schedules the card again in **10 minutes**.
* **Hard:** Gives a shorter next interval (starting at **12 hours** on a new card, or a reduced step on reviewed cards) and slightly lowers `ease`.
* **Good:** Starts at **1 day**, then **6 days**, and then multiplies by `ease` on later reviews.
* **Easy:** Starts at **4 days** on a new card (or extends the interval further) and slightly increases `ease`.

### Daily New-Card Cap & "Try 3 More New Cards"
* **Reviews first:** Due review cards (`reps > 0`) are prioritized before brand-new cards (`reps === 0`).
* **Daily allowance:** Today's new-card count and limit are tracked per calendar day in `localStorage` (`vo_flashcards_daily_new_<STUDENT_KEY>`).
* **Opt-in boost:** When the daily new-card limit is reached, no cards are currently due in the selected topic, and unstarted cards remain in that topic, a single **Try 3 More New Cards** button appears. Tapping it adds `3` to today's new-card allowance and announces the update.

---

## VoiceOver & iPad Accessibility Notes

When editing `index.html`, preserve these accessibility behaviors:

* **Native `<select>` for topics:** Keep the topic filter as a standard `<select>` with a clear `<label>` so VoiceOver users get familiar rotor/picker behavior.
* **Clear headings & live regions:** Keep `<h1>` for the app title, `<h2>` headings for Question and Answer, and `aria-live="polite"` / `role="status"` on summary and status messages.
* **Predictable focus management:** Focus shifts to the revealed answer section when shown, and to the next card's topic/question area after a rating or topic change.
* **Single opt-in button at limit:** Avoid adding extra "No / Dismiss" buttons at the end of a session so VoiceOver users have fewer controls to swipe through.

---

## Resetting Test Progress in Supabase

Because the daily new-card counter is tracked in `localStorage` on each device, testing on your own computer does not increment the counter on the student's iPad. However, rating cards under `student_aw` does update rows in the `public.card_progress` table in Supabase.

Run either of the queries below in **Supabase > SQL Editor** when you want to clear out test activity before handing the deck back to the student.

### 1. Reset Today's Rows Back to Brand-New (Keeps Rows)
Use this if you want to keep the rows in `card_progress` but reset repetitions (`reps`), intervals (`interval_days`), ease factor (`ease`), and due timestamps (`due_at`) back to their starting values:

```sql
update public.card_progress
set
  reps = 0,
  interval_days = 0,
  ease = 2.5,
  due_at = 0,
  updated_at = now()
where student_key = 'student_science_aw'
  and updated_at >= current_date;
```

### 2. Delete All Progress for `student_science_aw`
Use this for a complete clean slate before launching with the student:

```sql
delete from public.card_progress
where student_key = 'student_science_aw';
```

> **Tip:** To preview which rows will be affected before running a `delete` or `update`, run a `select` first:
> `sql
> select *
> from public.card_progress
> where student_key = 'student_science_aw'
>   and updated_at >= current_date;
> ```

---

## Git & GitHub Pages Workflow

1. Edit `index.html` or `cards.json` locally and test in a browser.
2. Stage, commit, and push changes to the branch configured for GitHub Pages (typically `main`):
   ```bash
   git add index.html cards.json README.md
   git commit -m "Update flashcard deck and documentation"
   git push origin main
   ```
3. Wait a minute or two for GitHub Pages to finish publishing, then refresh the app URL (and reset any test rows in Supabase if needed before the student practices).
