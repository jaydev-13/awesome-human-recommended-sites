# Contribution guidelines

Thanks for helping. The list stays useful by being honest about what has been checked.

## What qualifies

A site belongs here when all of these are true:

1. **It collects human recommendations or curation.** For example commenters recommending videos, experts recommending books, or volunteer editors building a directory.
2. **You can say whose judgment it reflects.** Name the community, the experts, or the editors in the description.
3. **Discovery is the main purpose.** It helps people find things, not just store or search them.
4. **It does not hide AI use.** AI-assisted sites are fine when the original human recommendations stay traceable.

Not accepted: general search engines, plain registries, AI-generated lists without traceable human input, and analytics sites that do not recommend anything.

## Disclose commercial relationships

Affiliate links and paid placement do not disqualify a site, but they must be mentioned in the description, for example "with Amazon affiliate links". Pay-to-win inclusion in the ranking does disqualify it.

## Check levels

Every row in `data/sites.csv` has a `status`:

- `opened`: a person opened the site and read its About page or documentation.
- `search-confirmed`: existence and purpose confirmed through independent sources such as the project's repository or press coverage.
- `name-confirmed`: the project was confirmed to exist, but its URL came from a third-party list.
- `unchecked`: copied from a third-party list. These appear under "Not yet checked".

Set `checked_on` to the date you checked. Never mark a site `opened` unless you opened it.

## How to add or promote a site

1. Edit `data/sites.csv`, never `README.md` directly.
2. Descriptions are one sentence, start with a capital letter, and end with a period.
3. Use the site's own homepage URL with no tracking parameters.
4. Run `python3 scripts/build.py`. It validates the CSV and regenerates the README.
5. Run `npx awesome-lint`.
6. Title the pull request `Add Name`, one site per pull request.

## Mirrors and clones

Many HackerTube-style sites reuse the same Hacker News data. Check the About page for the data source, and if a site is a re-skin of another listed one, put it in `candidates.md` instead.

## Fixing and removing

Dead, renamed, or changed sites are fixed by pull request. Sites that stop being human-curated are removed.
