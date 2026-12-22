# Ropavin: empty matches in re.split and re.sub since Python 3.7

Ropavin is a short note on empty regex matches: since Python 3.7, re.split() splits on them, so re.split(r'x*', 'abc') gives 5 items.

## What moved, and when

A pattern that can match zero characters, such as `x*`, `\b` or a bare lookahead, used to get uneven treatment. Before 3.7, `re.split` ignored empty matches. A pattern that could only match empty raised `ValueError` starting in 3.5, and before that it emitted a `FutureWarning` or silently returned the string unsplit. Python 3.7 made empty matches real split points.

`re.sub` changed too, more quietly. An empty match directly after a previous non-empty match is now replaced. Earlier versions skipped it.

## Side by side

| Call | Older result | 3.7 and later |

| re.split(r'x*', 'axbc') | ['a', 'bc'] | ['', 'a', 'b', 'c', ''] |

| re.sub(r'x*', '-', 'abxd') | '-a-b-d-' | '-a-b--d-' |

In the second row, `x*` consumes the `x`, then matches the empty string immediately before `d`. Both matches get a dash, which explains the doubled hyphen.

## Worked session

```
>>> import re
>>> re.split(r'\b', 'Words, words.')
['', 'Words', ', ', 'words', '.']
>>> re.split(r'(?=[A-Z])', 'parseHttpHeader')
['parse', 'Http', 'Header']
>>> re.split(r'(?=[A-Z])', 'HttpHeader')
['', 'Http', 'Header']
>>> re.sub(r'x*', '-', 'abc')
'-a-b-c-'
```

The lookahead form is the big win: camel-case identifiers can be cut without consuming the capital letter. Note the third call, though. A match at position 0 produces a leading empty string, exactly as a consuming delimiter at the start of the input would.

## The trap when upgrading

Code written with `\s*` as a separator is the usual casualty. Under the old rules, `re.split(r'\s*', 'a b')` behaved like a split on runs of whitespace and returned `['a', 'b']`. Now it also cuts between every pair of adjacent characters and at both ends, giving `['', 'a', 'b', '']` here, and shredding longer words into single letters.

```
# fragile: can match nothing
re.split(r'\s*', 'ab cd')   # ['', 'a', 'b', 'c', 'd', '']

# fix: require at least one character
re.split(r'\s+', 'ab cd')   # ['ab', 'cd']
```

## Audit checklist

- Search for separators built from `*`, `?` or `{0,n}`. Decide whether zero width was ever intended.

- Check patterns assembled from variables. An empty alternative such as `a|` can match nothing.

- Where empties are unwanted, filter with `[p for p in parts if p]`, but remember this also discards meaningful blank fields, such as the middle one in `'a,,b'`.

- With capturing groups in the pattern, `split` inserts each group's text into the result, including empty strings or `None` for groups that did not participate.

A related 3.7 detail for replacement strings: unknown escapes made of a backslash and an ASCII letter, for instance `\q`, are errors in the `repl` argument of `re.sub`. Pass a function when the replacement text comes from users, because its return value is inserted literally.
