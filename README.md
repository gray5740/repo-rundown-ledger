# Repo Rundown Ledger

Persistent memory for the **Daily Repo Rundown** cloud routine (claude.ai scheduled agent). The routine clones this repo every morning, reads `ledger.json` to know what it has already covered, and commits an updated ledger after publishing each edition.

## ledger.json schema

```json
{
  "last_edition": "YYYY-MM-DD",
  "repos": {
    "owner/name": {
      "first_featured": "YYYY-MM-DD",
      "last_featured": "YYYY-MM-DD",
      "times_featured": 1,
      "stars_at_last_feature": 12345,
      "last_release_seen": "v1.2.3",
      "note": "one line on why it was featured"
    }
  }
}
```

## Rules the routine follows

- Any repo — including perennial trending fixtures (freeCodeCamp, awesome-* lists, etc.) — may be featured **once**.
- A previously featured repo returns **only on a massive update**: a new major release, +30% or +5,000 stars since `stars_at_last_feature`, a license change, an acquisition, or comparably big news. Re-features are marked in the digest and refresh the ledger entry.
- The ledger is the only cross-run memory the routine has (`persist_session` is off). If a push fails, the edition includes a "LEDGER DELTA" block to apply manually.
