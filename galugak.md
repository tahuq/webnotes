# Galugak, a stylesheet scanner that reports every !important

Galugak is a small Python script that flags CSS declarations marked !important and exits with status 1 when it finds any.

## Why grep is not enough

Searching for the literal text gives wrong answers in both directions. It matches inside comments and quoted strings such as `content: "!important"`, and it misses legal spellings: CSS allows whitespace or a comment between `!` and the keyword, and the keyword is case-insensitive. So `! IMPORTANT` counts.

This script walks the file with a tokenizing regular expression, so comments, strings and punctuation are told apart before anything is judged.

## The code

```
import re, sys

TOKEN = re.compile(r'''
    (?P<comment>/\*.*?(?:\*/|\Z))
  | (?P<string>"(?:\\.|[^"\\\n])*"|'(?:\\.|[^'\\\n])*')
  | (?P
[{};()])
  | (?P<other>\\.|[^{};()"'/\\]+|.)
''', re.S | re.X)

BANG = re.compile(r'!\s*important\s*$', re.I)

def scan(css):
    buf, start, depth = "", None, 0
    for m in TOKEN.finditer(css + ";"):
        kind, text = m.lastgroup, m.group()
        if kind == "comment":
            buf += " "
            continue
        if text == "(":
            depth += 1
        elif text == ")":
            depth -= 1
        if kind == "punct" and text in "{};" and depth <= 0:
            if text != "{" and BANG.search(buf):
                yield start, " ".join(buf.split())
            buf, start, depth = "", None, 0
            continue
        if start is None and text.strip():
            lead = len(text) - len(text.lstrip())
            start = css.count("\n", 0, m.start() + lead) + 1
        buf += text

found = 0
for path in sys.argv[1:]:
    with open(path, encoding="utf-8-sig") as fh:
        for line, decl in scan(fh.read()):
            print(f"{path}:{line}: {decl}")
            found += 1
sys.exit(1 if found else 0)
```

## Sample session

Take a file called `theme.css`:

```
/* old: color: red !important; */
.note::after { content: "!important"; }
.btn {
  margin: 0 ! IMPORTANT;
  color: blue !important
}
```

Running it prints two hits and leaves the comment and the string alone:

```
$ python3 galugak.py theme.css
theme.css:4: margin: 0 ! IMPORTANT
theme.css:5: color: blue !important
```

The last declaration has no semicolon, which is valid before a closing brace, so the scanner treats `}` as a terminator too.

## Using it as a gate

Because the exit status is nonzero on any match, a CI step or pre-commit hook fails without extra shell logic. Pass several files at once and each report line carries its own path and line number, the usual format editors can jump to.

## What it will not catch

- It reads plain CSS. Sass and Less permit `//` comments, which this tokenizer treats as ordinary text, so scan the compiled output.

- Inline `style` attributes and styles set from JavaScript with `setProperty(name, value, "important")` live outside the stylesheet.

- A match is not always a mistake. Utility classes and overrides of third-party inline styles may need the flag. Note also that for important declarations the order of cascade layers is reversed, so an earlier layer beats a later one; removing flags from layered CSS can change which rule wins.
