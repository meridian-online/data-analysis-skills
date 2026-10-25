# Data analysis skills

Agent skills for analysts. They take your agent from a data file to a linked dashboard, and record each step in a Protocol you can re-run, so the analysis can be checked and repeated rather than taken on trust.

Install them if you want your agent to profile and type your data, scope the question before it queries, build a dashboard from the result, and show its working.

## Install

The skills need [`arc`](https://github.com/meridian-online/arcform), the tool that runs Protocols. Install it first:

```sh
curl -fsSL https://install.meridian.online/arc | bash
```

Then add the skills:

```sh
npx skills add meridian-online/data-analysis-skills
```

## The skills

- `using-arcform`: the entry point for any question about tabular data. It covers what a Protocol is, the safety model, an environment check, the size of the work, and which skill to load next.
- `dashboard-from-data`: compose a linked dashboard from a dataset or a folder of related files.
- `scoping-an-analysis`: pin down the question and what would answer it before any query is run.
- `profiling-and-typing-data`: profile a dataset and settle the type of each column.
- `building-and-checking-a-protocol`: write a Protocol and check it before you rely on it.
- `presenting-findings`: report what the analysis found, with the evidence behind it.

The dashboards and charts are drawn in Brightfield.

## Where changes go

The skills are written in [arcform](https://github.com/meridian-online/arcform) and copied here on each arc release. Open issues and pull requests there; edits made in this repository are overwritten by the next release.

## Licence

MIT.
