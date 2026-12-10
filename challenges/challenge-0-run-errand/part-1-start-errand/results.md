# Results: challenge 0, part 1

Fill this in after Errand runs. Delete the lines in angle brackets.

## My setup check

Output of `node tools/check.mjs` when everything passes:

```
PASS node-version (Node 24)
PASS env-file
PASS line-endings
PASS docker
PASS postgres-image
PASS database
PASS migrations (1 applied)
PASS practice-api (answers on /version)
RESULT: all checks passed
```

## The check failing on purpose

Output of `node tools/check.mjs` while `.env` was renamed to `.env.off`. Paste the first two lines:

```
PASS node-version (Node 24)
FAIL env-file-missing: there is no .env file. Run: Copy-Item .env.example .env (macOS and Linux: cp .env.example .env)
PASS line-endings
PASS docker
PASS postgres-image
FAIL database: DATABASE_URL is not set, so Errand does not know where the database is. Fix the .env problem above first.
FAIL migrations: the tables are not created yet. Run: node tools/migrate.mjs
FAIL practice-api: PRACTICE_API_URL is not set. Fix the .env problem above first.
RESULT: 4 check(s) failed. Read the first FAIL line. Its name tells you which check.
```

What I saw: <Which word came after FAIL, and what did the rest of the line tell me to do?>

## My tasks

Output of `curl.exe http://127.0.0.1:3000/tasks`:

```
[{"id":1,"title":"Pay Electricity Bill","done":false,"due":"2026-12-20","dueIn":"10 days"},{"id":2,"title":"Pay the Internet bill","done":false,"due":"2026-12-17","dueIn":"7 days"}]
```

## Questions about what I saw

1. Why did the check print more than one `FAIL` line when `.env` was missing? 
- Because without `.env` the database settings were missing, which caused other checks to fail too.
2. The form sent `due` as text, but the list shows both `due` and `dueIn`. Why are there two? 
- Because `due` shows the actual date, while `dueIn` shows how many days are left.
3. Which of Errand's two partners did I never talk to directly? 
- I never talked to Postgres or the Practice Model API directly, Errand handled both.

