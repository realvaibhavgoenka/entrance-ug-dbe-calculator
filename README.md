# Exam Rank Calculator — first prototype

Deploy this folder to Cloudflare Pages. The included Pages Function imports approved Digialm response-sheet URLs server-side, so users do not upload or paste HTML.

## What it does

- Collects mobile number, email, and category as simple profile identifiers.
- Imports Digialm-style response-sheet URLs containing `Question ID` and `Chosen Option`.
- Scores answers using a configurable answer key.
- Calculates a deterministic rank by score, then earliest saved submission.
- Persists data in the browser's local storage.

## Before sharing publicly

This is deliberately a **local-first prototype**. The URL importer requires Cloudflare Pages Functions (opening `index.html` directly will not work). To create a real cross-user leaderboard and return a user's rank after they sign in on another device, replace `localStorage` with Supabase:

1. Create tables for `answer_keys`, `submissions`, and a ranking view.
2. Add Supabase Auth with phone OTP. A passwordless phone number alone is not authentication.
3. Allow students to read only their own submissions; expose only masked data in the leaderboard.
4. Move URL fetching to a server function which allows only `https://*.digialm.com`, limits response size, and stores no raw HTML after parsing unless there is a stated retention policy.
   Do not persist the original response-sheet URL either: it can be a bearer-style link to a candidate's personal information.
5. Deploy this static frontend to Cloudflare Pages.

## Answer key format

One line per question:

```text
question_id,correct_option,correct_marks,wrong_marks
602967426,D,1,-0.25
```

The official answer key and marking rules are required for accurate results.
