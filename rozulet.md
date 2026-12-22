# Rozulet: print awk fields in reverse order with a loop over NF

Rozulet is a 1-line awk note that prints each record's fields from NF down to 1, joining them with OFS, a single space by default.

## The command

```
awk '{ for (i = NF; i >= 1; i--) printf "%s%s", $i, (i > 1 ? OFS : ORS) }' data.txt
```

Awk splits each record into fields and stores the count in `NF`. The loop starts at that last index and walks down. After every field except the final one printed (which is `$1`) it writes the output field separator; after `$1` it writes the output record separator, normally a newline. The result has no stray space at the end of the line.

## Worked example

```
$ printf 'alpha beta gamma\none two\n' |
    awk '{ for (i = NF; i >= 1; i--) printf "%s%s", $i, (i > 1 ? OFS : ORS) }'
gamma beta alpha
two one
```

## Spread over more lines

If the ternary is hard to read in a shell history, the same logic fits in a three-line program file. Run it with `awk -f rev.awk data.txt`.

```
{ out = $NF
  for (i = NF - 1; i >= 1; i--) out = out OFS $i
  print out }
```

This version builds the whole line in a variable and prints it once. That is convenient when you want to do something else with the reversed text, such as using it as an array key or comparing it with the original.

## Changing the separators

The input separator `FS` and the output separator `OFS` are independent. Setting `-F,` alone reads comma-separated data but writes spaces. Set both to keep the format:

```
$ echo 'id,name,city' | awk -F, -v OFS=, '{ for (i = NF; i >= 1; i--) printf "%s%s", $i, (i > 1 ? OFS : ORS) }'
city,name,id
```

Tabs work the same way: `-F'\t' -v OFS='\t'`. With `-F,`, empty fields are preserved, so `a,,c` comes out as `c,,a`.

## Things that bite

- Default splitting collapses whitespace. Runs of spaces and tabs count as one separator, and leading or trailing blanks are ignored. Column alignment in the input is lost.

- Empty lines. Here `NF` is 0, so the first loop never runs and prints nothing, not even a newline. Blank lines disappear from the output. The three-line version keeps them, because `$NF` is then `$0`, an empty string, and `print` still emits the newline.

- Never pass a field as the format string. `printf $i` breaks as soon as the data contains a percent sign. Always use `"%s"`.

- Quoted CSV is not handled. A value such as `"Lisbon, PT"` is split at its inner comma and reversed into two broken pieces. Use a real CSV parser for that input.

- Windows line endings. A trailing carriage return stays attached to the last field, which then moves to the front of the line. Strip it first with `sub(/\r$/, "")`.

## Variations

To reverse only the fields after the first, print `$1` and then loop while `i >= 2`, adding `OFS` before each item. To reverse the order of lines instead of fields, you need a different program that stores records in an array and prints them in the `END` block.
