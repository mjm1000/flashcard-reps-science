# flashcard-reps-science

A high-contrast, dark-themed flashcard web app designed for VoiceOver screen-reader navigation on iPad, with spaced-repetition scheduling and progress persistence via Supabase and browser `localStorage`.

## Features

* **High-contrast dark UI:** Low-glare dark background, clear focus rings, and large tap targets.
* **VoiceOver-friendly flow:**
  * **Setup view:** Shows cards due now, daily new-card allowance remaining, and a **Start Cards** button.
  * **Focused practice view:** Hides the top `<h1>` heading during active cards, displays a countdown (`15 cards left`, `14 cards left`, ...), reveals the answer on **Show Answer**, and presents stacked rating buttons (`Again`, `Hard`, `Good`, `Easy`) in a single vertical column.
  * **End-of-session view:** Displays `"You reached your new card goal for today!"` with an optional **Try 3 More New Cards** button (`+3` cards per click) when unstarted cards remain, along with the session sync status.
* **Unified card deck:** Loads all cards from `cards.json` into a single review queue (due reviews first, followed by new cards up to the daily cap).

## Project Files

* `index.html` — Complete web app (UI, spaced-repetition logic, `localStorage` cache, and Supabase sync).
* `cards.json` — Array of flashcard objects (`id`, `deck`, `front`, `back`).
* `README.md` — Project documentation.

## Hosting on GitHub Pages

1. Push `index.html`, `cards.json`, and `README.md` to a GitHub repository.
2. In GitHub, go to **Settings** > **Pages**.
3. Under **Build and deployment** > **Source**, select **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. Open the published `https://<username>.github.io/<repo-name>/` URL in Safari on the student's iPad.

## Running a Second Student Copy on the Same Supabase Project

You can host a second GitHub Pages site pointing to the same Supabase project without mixing student data:

1. Create a separate GitHub repository (or separate deployment) with its own copy of `index.html` and `cards.json`.
2. Keep `SUPABASE_URL` and `SUPABASE_ANON_KEY` the same, and set a **unique, non-identifying `STUDENT_KEY`** (for example, `"student_02"` instead of `"student_aw"`).
3. Because both `card_progress` rows (keyed on `student_key, card_id`) and `localStorage` keys (`vo_flashcards_cache_<STUDENT_KEY>` and `vo_flashcards_daily_new_<STUDENT_KEY>`) use `STUDENT_KEY`, each student's progress remains separate.

## SQL Safety Tip for Supabase

Whenever you run `DELETE`, `UPDATE`, or cleanup queries in the Supabase SQL Editor on `card_progress`, **always include `WHERE student_key = '...'`** so you only affect one student's records and never accidentally modify or erase another student's progress:

```sql
-- Example: inspect or clear progress for a single student only
SELECT * FROM card_progress WHERE student_key = 'student_science_aw';
-- DELETE FROM card_progress WHERE student_key = 'student_science_aw';