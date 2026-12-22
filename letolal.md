# Letolal: checking OnCalendar= expressions before you ship a timer

Letolal is a short cheat sheet for OnCalendar= syntax, where the shorthand "weekly" normalizes to Mon *-*-* 00:00:00 in systemd.

## Shape of an expression

A calendar expression has up to three parts in this order: an optional weekday filter, a date written as year-month-day, and a time written as hour:minute:second. A time zone such as UTC may follow at the end. Leaving out the date means every day. Leaving out the time means midnight. Omitting the seconds means second zero.

| Operator | Meaning | Sample |

| * | any value | *-*-* 04:00 |

| , | list of values | Mon,Thu 09:00 |

| .. | inclusive range | Mon..Fri 18:30 |

| / | start value, then repeat by step | *:0/15 |

| ~ | day counted back from month end | *-*~01 |

## Named shortcuts

- `minutely` is `*-*-* *:*:00`

- `hourly` is `*-*-* *:00:00`

- `daily` is `*-*-* 00:00:00`

- `monthly` is `*-*-01 00:00:00`

- `yearly` is `*-01-01 00:00:00`

## Ask systemd what it understood

The `calendar` verb parses an expression without creating any unit. It prints the normalized form and the next time it would fire. Add `--iterations=` to list several upcoming matches, which is the quickest way to spot a schedule that is too frequent or too rare.

```
$ systemd-analyze calendar --iterations=3 "Mon..Fri *-*-* 18:30"
$ systemd-analyze calendar "*:0/15"
$ systemd-analyze calendar "Sun *-*-1..7 02:00"
```

The third line is a useful idiom: a weekday combined with a day range of 1..7 selects the first Sunday of each month, because both conditions must hold at once.

Read the "Normalized form" line first. For the second command it shows `*-*-* *:00/15:00`, confirming that the job runs at minutes 0, 15, 30 and 45. Then compare the "Next elapse" line with your expectation, paying attention to the zone printed beside it.

## Put it in a unit

```
# backup.timer
[Unit]
Description=Nightly backup schedule

[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true
RandomizedDelaySec=10min

[Install]
WantedBy=timers.target
```

Enable the timer rather than the service with `systemctl enable --now backup.timer`. Afterwards, `systemctl list-timers` shows when it last ran and when it is due.

## Traps worth remembering

A timer may fire later than the written second because `AccuracySec=` defaults to one minute, letting systemd coalesce wakeups. Set `AccuracySec=1s` when the exact second matters.

`Persistent=true` runs a missed activation once after the machine comes back; it does not replay every skipped slot, and it only affects `OnCalendar=` timers.

Without a zone suffix, expressions follow the local time of the host. A job placed inside the hour that daylight saving skips or repeats can behave unexpectedly, so write `UTC` for schedules that must be evenly spaced.

Several `OnCalendar=` lines in one timer add up: the unit fires when any of them matches. Assigning an empty string resets the list, which matters when a drop-in file is meant to replace a vendor schedule instead of extending it.

## Checking a timer already installed

To review what a running machine actually loaded, print the merged unit with `systemctl cat backup.timer`, which includes every drop-in. After editing any of those files, run `systemctl daemon-reload` and restart the timer, then confirm the new due time in the timer list. The service that the timer triggers shares its base name unless `Unit=` points elsewhere, so read its output with `journalctl -u backup.service`.
