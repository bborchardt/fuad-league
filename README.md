# FUAD league chores

FUAD's daily chores and published data, for [the FUAD site](https://github.com/bborchardt/fuadmflsite).
The code, the league's settings (`settings/48571/`) and the site are there; this repository holds:

- `.github/workflows/daily.yml`: the schedule, which calls the site's chores workflow
  (`chores.yml@master`) with this repository's variables and secrets;
- the `league-data` branch, which only the job writes: franchise snapshots, team icon stills and the
  chore log;
- `.github/workflows/pages.yml`: publishes `league-data`'s `data/` folder at
  https://bborchardt.github.io/fuad-league/data/, where the site reads it.

What each chore does, and the variables and secrets: the site's docs/commissioner.md (The daily job).
Another league can start its own from a copy of this repository: its variables and secrets, an empty
`league-data`, Pages from GitHub Actions, and its settings file in the site's `settings/`.
