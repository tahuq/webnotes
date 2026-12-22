# Borupin: length() on awk arrays across gawk, mawk and BWK awk

Borupin is a note comparing 3 awk implementations on length(array), an extension that gawk rejects when run with --posix.

## What the call returns

Given an array name, `length` reports how many elements the array currently holds. It does not report the highest index, and it does not measure the stored strings.

```
BEGIN {
    a[10] = "x"; a[500] = "yy"
    print length(a)        # 2
    print length(a[500])   # 2, the string length of "yy"
}
```

## Where the behaviour comes from

The POSIX description of awk (2017 edition) defines `length` for a string argument, or for `$0` when no argument is given. Counting array elements is something implementations added on their own, so portability rests on which binary actually runs your script.

## Implementation notes

| Interpreter | length(array) | Watch for |

| gawk | Supported | Fatal under --posix |

| mawk | Supported in current 1.3.4 releases | Old builds still installed on some systems may refuse it |

| BWK awk (one true awk) | Supported | Vendor copies can lag behind the maintained source |

The command named `awk` may be any of these, or another program such as the BusyBox applet. A shebang line of `#!/usr/bin/awk -f` therefore promises nothing about which one you get. Find out before relying on the feature:

```
ls -l "$(command -v awk)"
awk 'BEGIN { a[1]; a[2]; print length(a) }'   # expect 2
```

## A fallback that works without the extension

A `for (key in array)` loop is standard, so counting by hand is safe everywhere.

```
function count(arr,    k, n) {
    for (k in arr) n++
    return n + 0
}

{ seen[$1]++ }
END { print count(seen), "distinct values" }
```

The extra spaces in the parameter list are the usual convention marking `k` and `n` as locals. Adding zero makes an empty array print `0` instead of an empty string. The loop visits every key, so avoid calling it once per input line on a large table; keep a running counter there.

```
!($1 in seen) { distinct++ }
{ seen[$1]++ }
```

## Gotchas

Merely reading an element creates it. A test such as `if (a["missing"] == "")` adds that key, and the next `length(a)` is one larger. Use `if ("missing" in a)`, which leaves the array alone.

A name that has not yet been used has no type. Calling `length(x)` before anything has been stored in `x` may lead an interpreter to settle on "scalar", after which `x["k"] = 1` fails with a type error. This bites hardest with arrays passed into functions while still empty. Initialising with `split("", x)` declares an empty array portably.

## Related idioms

- `n = split(line, parts, ",")` already returns the field count, so no second call is needed.

- `split("", a)` also clears an existing array in any POSIX awk, whereas `delete a` without a subscript began as an extension.

- Sparse or zero-based arrays make loops of the form `for (i = 1; i <= length(a); i++)` wrong. That loop is only correct when keys run from 1 without gaps.
