# Dologusit: shell glob to Python regex with fnmatch.translate

Dologusit is a Python script that turns each command-line glob into a regex with fnmatch.translate, wrapped in a (?s:...) group.

## Why convert at all

Plenty of programs accept a regular expression but not a wildcard: log filters, database REGEXP hooks written in Python, routing tables kept in code. Retyping `*.log` as a pattern by hand invites a forgotten backslash before the dot. The standard library already performs the translation, so the script only has to expose it and let you try names against the result.

## The script

```
#!/usr/bin/env python3
import argparse
import fnmatch
import re

ap = argparse.ArgumentParser(prog="dologusit")
ap.add_argument("globs", nargs="+")
ap.add_argument("-i", "--ignore-case", action="store_true")
ap.add_argument("-t", "--test", action="append", default=[])
args = ap.parse_args()

flags = re.IGNORECASE if args.ignore_case else 0
for glob_pattern in args.globs:
    regex = fnmatch.translate(glob_pattern)
    print(glob_pattern, regex, sep="\t")
    compiled = re.compile(regex, flags)
    for name in args.test:
        verdict = "match" if compiled.match(name) else "no"
        print(f"  {name}: {verdict}")
```

## A session

Quote every glob, or your shell expands it before Python sees it. This output comes from Python 3.12; 3.14 ends the expression with `\z` where earlier releases print `\Z`.

```
$ ./dologusit.py 'report-??.csv' -t report-07.csv -t report-7.csv
report-??.csv   (?s:report\-..\.csv)\Z
  report-07.csv: match
  report-7.csv: no
```

## What each wildcard becomes

| Glob | Regex piece | Meaning |

| * | .* | any run of characters, including none |

| ? | . | exactly one character |

| [abc] | [abc] | one of the set |

| [!abc] | [^abc] | one character outside the set |

A literal star or question mark is written inside brackets: `[*]` or `[?]`. A backslash does not escape anything in this dialect. The `s` flag in the wrapper lets the dot cross newlines, and the end anchor stops `*.csv` from accepting `data.csv.bak`.

## Where it differs from your shell

The biggest trap is the path separator. To `fnmatch`, a slash is an ordinary character, so `src/*.py` also matches `src/vendor/old/x.py`. Leading dots get no special treatment either: `*` happily matches `.env`. Brace lists such as `{a,b}` stay literal text, and `**` has no recursive meaning.

If you need filesystem rules, Python 3.13 added `glob.translate()`, which has `recursive`, `include_hidden` and `seps` parameters and keeps `*` within one path segment.

## Case and stability

`fnmatch.translate` knows nothing about the platform's case rules, whereas `fnmatch.fnmatch` normalizes both strings with `os.path.normcase`. That is why the script offers `-i` explicitly. Also avoid tests that compare the generated string character for character: its exact form has changed between Python releases, particularly for patterns with several stars. Assert on which names match instead.
