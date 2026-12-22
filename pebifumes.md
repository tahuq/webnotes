# Pebifumes: systime() and strftime() in gawk and recent mawk

Pebifumes is a two-function awk time reference, noting that systime() returns whole seconds since 1970-01-01 00:00:00 UTC.

## Where these functions exist

POSIX awk defines no clock-reading or date-formatting functions. GNU awk provides them as extensions, and recent mawk 1.3.4 builds do too. A script that calls them is therefore tied to particular interpreters, even if everything else in it is strictly standard. Running gawk with `--posix` or `--traditional` turns the extensions off, which is a quick way to find accidental dependencies.

## Signatures

| Call | Returns |

| systime() | Current time as an integer epoch value |

| strftime(fmt) | The current time rendered with fmt |

| strftime(fmt, ts) | Epoch value ts rendered in local time |

| strftime(fmt, ts, 1) | Epoch value ts rendered in UTC |

The format string uses the conversion specifiers of the C library function of the same name. The ones used most in logs are `%Y`, `%m`, `%d`, `%H`, `%M`, `%S`, `%j` (day of year) and `%z` (numeric zone offset). In gawk, calling `strftime()` with no arguments uses a default that resembles the output of `date`.

## Worked example: tagging and aging records

The input holds an epoch timestamp in column one and a job name in column two. The program prints a readable UTC stamp and the age of each record in whole hours.

```
$ cat jobs.txt
0 origin
86400 second-day

$ gawk 'BEGIN { now = systime() }
{
  stamp = strftime("%Y-%m-%dT%H:%M:%SZ", $1, 1)
  age = int((now - $1) / 3600)
  printf "%s %-12s %d h old\n", stamp, $2, age
}' jobs.txt
```

The first row renders as `1970-01-01T00:00:00Z` and the second as `1970-01-02T00:00:00Z`. The age column depends on when you run it. Reading the clock once in `BEGIN` gives every row the same reference point; calling `systime()` per record can produce ages that disagree across a long input.

## The gotcha: local time by default

Leaving off the third argument formats in the zone taken from `TZ` or the system setting. Appending a literal `Z` to such a string labels local time as UTC, and the error stays invisible on servers already set to UTC. Pass a nonzero third argument whenever the output claims to be UTC.

## Measuring elapsed time

Because the epoch value is an ordinary number, subtracting two readings gives a duration. The resolution is one second, so a step that finishes quickly reports 0 or 1 depending on whether a second boundary passed while it ran. Use it for jobs lasting minutes, not for benchmarking individual lines.

```
gawk 'BEGIN { start = systime() }
     { n++ }
     END { printf "%d records in %d s\n", n, systime() - start }' big.log
```

Durations formatted with `strftime` need the UTC flag as well. `strftime("%H:%M:%S", 3725, 1)` yields `01:02:05`, but without the flag the local offset is added to the hours. The hour field also wraps after a full day, so compute days by integer division first.

## Going the other direction

Both gawk and mawk also offer `mktime("YYYY MM DD HH MM SS")`, which turns a space-separated date into an epoch value. It interprets the fields as local time unless told otherwise, so set `TZ=UTC0` for UTC input.

## Fallback for other awks

When the interpreter is unknown, compute the time in the shell and hand it over as a variable. This keeps the awk program free of extensions:

```
awk -v now="$(date +%s)" '{ print now - $1 }' jobs.txt
```

Before relying on the built-ins in a deployed script, probe the target once with `awk 'BEGIN { print systime() }'`. An interpreter lacking the function reports an error instead of printing a number.
