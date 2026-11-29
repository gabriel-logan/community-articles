# Reproduce a repeated local hour with a tiny timezone fixture

A time shown as `01:30` can refer to two different instants when clocks move back. A useful regression test exposes both instants and compares the value your application actually needs, such as elapsed time or a local calendar date. It takes two fixtures and no production records.

## Start with two instants in UTC

In New York on November 1, 2026, `05:30 UTC` maps to the first `01:30` and `06:30 UTC` maps to the second. The example uses Python 3.9+ with IANA timezone data. Install the `tzdata` Python package if your system does not provide that data.

```python
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

new_york = ZoneInfo("America/New_York")
first_utc = datetime(2026, 11, 1, 5, 30, tzinfo=timezone.utc)
second_utc = datetime(2026, 11, 1, 6, 30, tzinfo=timezone.utc)

first_local = first_utc.astimezone(new_york)
second_local = second_utc.astimezone(new_york)

assert first_local.strftime("%H:%M") == second_local.strftime("%H:%M")
assert first_local.utcoffset() == timedelta(hours=-4)
assert second_local.utcoffset() == timedelta(hours=-5)
assert (first_local.fold, second_local.fold) == (0, 1)
assert second_utc - first_utc == timedelta(hours=1)
```

Save it as `repeated_hour.py` and run `python repeated_hour.py`. The two fixtures share a clock label and have different offsets. In Python, subtracting aware datetimes that share the same timezone object uses wall-clock arithmetic. For an elapsed duration, convert both inputs to UTC before subtraction.

## Turn the fixture into a product test

Pick one behavior to check. A timeline should show both events in timestamp order. A daily report should group both events under the New York calendar date of November 1. A reminder scheduled for `01:30` needs a documented choice of occurrence or an input that carries the offset. These expectations can coexist because ordering, grouping, and scheduling use different values.

Replace the final assertion with a call to your product function. Keep the input zone explicit, and include the original UTC values in the fixture. An assertion such as “event A precedes event B” gives a reviewer more context than a comparison against an arbitrary formatting string.

## Leave a short reproduction note

Include the zone, the UTC timestamps, the user-visible symptom, the expectation, and the one test command. If CI and a local run disagree, record the Python and timezone data versions alongside the output. Test inputs this small fit in the repository and can be checked by anyone with the local test environment. I work on [Orkas](https://github.com/Orkas-AI/Orkas), a desktop workspace for coordinating agents around project files. In that setting I put the same reproduction note beside the test so any reviewer, human or automated, starts with the same evidence.
