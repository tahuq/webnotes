# Streaming JSON text sequences with jq --seq: the Mebokalon notes

Mebokalon is a how-to note on jq --seq, which puts an ASCII RS byte (0x1E) before each JSON output and a line feed after it.

## Why a separator byte helps

Newline-delimited JSON works until a producer is killed mid-write or a value is pretty-printed across several lines. RFC 7464 defines a JSON text sequence, media type `application/json-seq`, in which every record opens with the record separator and closes with a newline. A reader that loses its place simply scans ahead to the next 0x1E and carries on. Raw control characters are not legal inside JSON strings, so that byte cannot appear unescaped within a valid record.

## Producing a sequence

Add the flag to any jq invocation. Combine it with `-c` for one record per line, and add `--unbuffered` when a consumer is waiting on a pipe:

```
$ printf '{"id":1}\n{"id":2}\n' | jq --seq -c --unbuffered . | od -c
0000000  036   {   "   i   d   "   :   1   }  \n 036   {   "   i   d
0000020    "   :   2   }  \n
0000025
```

Octal 036 is the separator. A terminal usually shows nothing for it, which is why `od` or `xxd` is the right way to confirm the framing.

## Reading a sequence with jq

The same option changes how input is parsed. With `--seq`, jq expects RS-delimited texts on stdin and skips ones it cannot parse, resuming at the following separator instead of aborting the run. It may print a warning about the ignored text on stderr.

```
# one damaged record between two good ones
printf '\036{"n":1}\n\036{"n":\n\036{"n":3}\n' \
  | jq --seq -c '.n'
```

The first and third values come through, each framed with its own RS on output.

## Consuming from another program

A reader in any language follows the same short procedure:

- Read bytes into a buffer.

- Split on 0x1E and discard empty pieces.

- Parse each complete piece; if parsing fails, drop it and continue.

- Hold the trailing piece until a newline or the next separator arrives.

```
def records(stream):
    buf = b""
    while chunk := stream.read1(4096):
        buf += chunk
        *done, buf = buf.split(b"\x1e")
        for piece in filter(None, done):
            yield piece
    if buf:
        yield buf
```

This version releases a record only when the next one starts, so for a quiet live feed, also emit the buffer once it ends in `\n` and parses cleanly.

## Things that bite

- Plain line-oriented tools will choke on the output: the leading byte is not JSON whitespace, so a strict parser rejects a line that still carries it. Strip it first, for example with `tr -d '\036'`.

- A top-level number, `true`, `false` or `null` that lacks trailing whitespace may have been truncated: `12` could be the front of `1234`. RFC 7464 tells parsers to treat such a value as incomplete and not use it.

- Both sides of a jq-to-jq pipeline need the flag. Giving it to only the first leaves the second reading RS bytes as invalid input.

- With `-r`, string results are no longer JSON texts, so the output stops being a conforming sequence.
