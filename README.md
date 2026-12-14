# George Soros Archive

- [Stories and personal accounts](09-stories-and-personal-accounts/README.md): 30 sourced episodes with verification status.

A structured Markdown archive of George Soros's public speeches, essays, op-eds, interviews and Quantum Fund-era market writing (1984–2023), plus an index of his books and of profiles written about him. Same layout as [warren-buffett-archive](https://github.com/dmarlin-umich/warren-buffett-archive).

## Counts (honest)

**287 entries: 242 full-text documents (~372,000 words) and 45 index-only entries.** Every `source_url` was checked with `curl` and returned HTTP 200 on 2026-12-04.

| Collection | Entries | Full text | Index only |
| --- | ---: | ---: | ---: |
| [01-interviews](01-interviews) | 25 | 9 | 16 |
| [02-speeches-and-remarks](02-speeches-and-remarks) | 37 | 31 | 6 |
| [03-essays-and-op-eds](03-essays-and-op-eds) | 188 | 188 | 0 |
| [04-quantum-fund-era](04-quantum-fund-era) | 10 | 10 | 0 |
| [05-personal-and-reflective](05-personal-and-reflective) | 4 | 4 | 0 |
| [06-books-index](06-books-index) | 15 | 0 | 15 |
| [07-profiles-and-secondary](07-profiles-and-secondary) | 8 | 0 | 8 |

The full catalog is in [CATALOG.md](CATALOG.md) and machine-readable in [CATALOG.json](CATALOG.json).

## Sources and rules

- **Full text** comes from Soros's own official site, [georgesoros.com](https://www.georgesoros.com), which publishes his remarks and republishes his op-eds (Financial Times, Project Syndicate, NYRB, WSJ, NYT, Washington Post, Guardian and others) and interview transcripts free of charge. The `source` field names the original outlet; `source_url` is the georgesoros.com page the text was taken from. Original publishers hold their own rights; this repo is a research archive.
- **Index-only entries** have a title, date, source URL and a short summary, with no full text. They cover his books, video-only interviews, the Central European University lectures, third-party profiles and external pages.
- `date` is the date shown on the source page. Book entries carry the date of the book's page on georgesoros.com, not necessarily the publication date. Entries with `date: "2008"` or `"1998"` have a year only because the exact day could not be verified.
- `word_count` is 0 for index entries.
- Nothing was invented. Anything that could not be fetched and confirmed was left out.

## Gaps

- **Personal letters and private stories:** none are publicly available and verified. `05-personal-and-reflective` holds only 4 public reflective pieces (a tribute, "Why I Gave", "Reflections on Death in America", "My Philanthropy"). There is no archive of private correspondence.
- **Quantum Fund-era material is thin.** Only 10 market pieces from 1984–1999 are available as full text on his site. Quantum Fund investor letters and internal memos are not public. *The Alchemy of Finance* and *Soros on Soros* are index-only.
- **Books are index-only,** and the list covers only the books on georgesoros.com. It is not a complete bibliography.
- **Video interviews have no transcripts** (e.g. CNN GPS 2008/2010/2012, Bloomberg, Bill Moyers, BBC Newsnight, Charlie Rose, 60 Minutes). They are indexed with links only.
- **Speeches:** Davos (remarks 2012, 2018, 2019, 2020, 2022 plus 2013 video interviews) and the five-part Central European University lectures (index only, video) are covered. Open Society Foundations speeches appear only where georgesoros.com republishes them.
- **Pre-2008 interviews and profile journalism** (e.g. Time, New Yorker, Forbes, Bloomberg features) are not included because stable, verifiable free-text URLs were not confirmed.
- **No short quotes** are included on index entries; summaries are descriptive.
- The 3 "Poppy Harlow" 2013 Davos entries are separate video clips with identical titles, as listed on the source site.
