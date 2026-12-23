# kalogef

kalogef is a small command-line program. You'll use it when something in your project keeps changing its mind and you're tired of shrugging it off. It does the dull, patient part for you: it tries the same thing over and over, writes down what happened each time, and then tells you which results you can't trust. You sit back, grab a coffee, and read the summary when you return.

We've all been in that meeting where someone says, "Oh, it just does that sometimes." It sounds harmless, yet it costs hours. People rerun pipelines, wait around, and slowly stop believing the red marks on their screens. A short, honest list of the troublemakers changes the mood. Suddenly there's a name for each problem, someone can own it, and the rest of the team can relax about everything that isn't on the list. That's the spirit of this little helper, and the rest of this page shows you around it.

## Say hello

kalogef is a flaky test detector written in Go. It runs your suite many times and points out the cases that pass on some rounds and fail on others. A handy feature lets you watch progress on a local port while it works.

## Setting it up

Take the single file called `kalogef`, pop it into a folder on your path, and make it executable. If you'd like to compile it, build from source; you get one binary and you're done.

## A first try

```bash
kalogef -- npm-style-runner --all
```

When one folder is under suspicion, narrow things down and repeat more often:

```bash
kalogef --rounds 40 --only billing/ -- ./suite.sh
```

## Knobs you can turn

Tuck your usual choices into `kalogef.json`, so your teammates get the same behaviour.

- `--rounds` is how many times we repeat.
- `--only` keeps the run to matching paths.
- `--batch-size` groups results, 1000 items at most.
- `--timeout` gives each round 30 seconds unless you say more.
- `--port` moves the progress page from 5529.

## Exit codes

| Code | How to read it |
|---|---|
| 0 | ok, everything agreed with itself |
| 1 | problems found, so check the list |
| 2 | bad input, perhaps the command didn't start |

## What shows up

```
watching at http://localhost:5529
round 40/40
  ~ upload retries after drop      fails 1 in 8
  ~ report sorts by date           fails 1 in 3
2 shaky, 0 broken, 96 solid
```

The tilde means "can't make up its mind". Start with the one that wobbles most, since it's the easiest to catch in the act.

## Honest limits

Repeating something can't prove it's reliable. A rare wobble may hide through forty rounds and pop up next week, so raise the count when a case has bitten you before.

It won't explain the cause, either. Shared data, clocks, ordering and slow networks are common suspects, but you'll have to do the sleuthing. And every round really executes your suite. If it sends messages or charges a sandbox account, it'll do that many times over, so point those calls at local fakes first.

Big suites take a while. Try a small folder during the day and leave the full sweep for the night. Next morning you'll have a tidy list waiting, and you can share the top two names at standup without wading through pages of logs.

Organisations cultivating dependable automation generally assign identifiable ownership whenever instability is discovered, documenting suspected contributory conditions alongside remediation expectations. Periodically reconsidering accumulated observations distinguishes persistent deficiencies from environmental disturbances, particularly following infrastructure migrations, dependency upgrades or reorganised continuous integration arrangements. Consequently, engineering discussions increasingly reference measured frequency rather than individual recollection, substantially improving prioritisation.
