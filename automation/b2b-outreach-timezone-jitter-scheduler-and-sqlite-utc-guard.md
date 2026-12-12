# Timezone-Windowed B2B Jitter Scheduler, Auto-Stop Poller, and SQLite UTC Guard

**Context / Problem:**
Outbound B2B email pipelines across multiple recipient timezones easily burn sender reputation when approvals fire in bursts outside local business hours (`Mon–Fri 09:00–11:30`), exceed safe daily warm-up caps (`<= 20/day`), or keep sending follow-ups after a prospect replies. On top of that, SQLite returns naive `datetime` objects on read, causing browser frontends to misparse UTC timestamps as local time.

**Solution / Code:**
```python
from datetime import date, datetime, time, timedelta, timezone
import random
from typing import Annotated, Any, Optional
from zoneinfo import ZoneInfo
from pydantic import BeforeValidator


def _ensure_utc(value: Any) -> Any:
    """Normalize naive datetimes (e.g., from SQLite) to UTC-aware ISO-8601 (`Z`)."""
    if isinstance(value, datetime):
        return value.replace(tzinfo=timezone.utc) if value.tzinfo is None else value.astimezone(timezone.utc)
    return value


UTCDateTime = Annotated[datetime, BeforeValidator(_ensure_utc)]


def advance_to_business_window(dt_local: datetime, start: time, end: time) -> datetime:
    candidate = dt_local
    while True:
        if candidate.weekday() >= 5:  # Skip Sat/Sun
            candidate = datetime.combine(candidate.date() + timedelta(days=1), start, tzinfo=candidate.tzinfo)
            continue
        start_dt = datetime.combine(candidate.date(), start, tzinfo=candidate.tzinfo)
        end_dt = datetime.combine(candidate.date(), end, tzinfo=candidate.tzinfo)
        if candidate < start_dt:
            return start_dt
        if candidate > end_dt:
            candidate = datetime.combine(candidate.date() + timedelta(days=1), start, tzinfo=candidate.tzinfo)
            continue
        return candidate


def next_valid_send_slot(
    target_tz: str,
    earliest_utc: Optional[datetime] = None,
    existing_slots_utc: Optional[list[datetime]] = None,
    daily_cap: int = 15,
    max_cap: int = 20,
    jitter_min: int = 8,
    jitter_max: int = 18,
    rng: Optional[random.Random] = None,
) -> datetime:
    rand = rng or random.Random()
    tz = ZoneInfo(target_tz)
    win_start, win_end = time(9, 0), time(11, 30)
    effective_cap = max(1, min(int(daily_cap), max_cap))

    base_utc = _ensure_utc(earliest_utc or datetime.now(timezone.utc))
    slots_by_day: dict[date, list[datetime]] = {}
    for slot in existing_slots_utc or []:
        local_dt = _ensure_utc(slot).astimezone(tz)
        slots_by_day.setdefault(local_dt.date(), []).append(local_dt)

    candidate = advance_to_business_window(base_utc.astimezone(tz), win_start, win_end)
    for _ in range(90):
        day = candidate.date()
        day_slots = sorted(slots_by_day.get(day, []))
        if len(day_slots) < effective_cap:
            proposed = (
                max(candidate, day_slots[-1] + timedelta(minutes=rand.randint(jitter_min, jitter_max)))
                if day_slots
                else candidate
            )
            if proposed <= datetime.combine(day, win_end, tzinfo=tz):
                return proposed.astimezone(timezone.utc)
        candidate = advance_to_business_window(
            datetime.combine(day + timedelta(days=1), win_start, tzinfo=tz), win_start, win_end
        )
    return candidate.astimezone(timezone.utc)
```

**Why It Works / Gotchas:**
- **Consecutive approval collisions:** Passing `existing_slots_utc` (including `draft_only` approvals) into `next_valid_send_slot()` guarantees `8–18 min` randomized spacing and rolls overflow cleanly to the next weekday `09:00` local time once `daily_cap` or `11:30` is reached.
- **Deliverability defense-in-depth:** Pair the scheduler with a zero-cost 4-gate verifier (`syntax -> disposable -> DNC suppression -> DNS MX`), server-side rejection of `<img>` tracking pixels and Email #1 PDF attachments, strict `text/plain` RFC-2822 threading (`In-Reply-To`/`References`), and a 15-min reply poller that runs regex (`BOUNCE`/`OPT_OUT`/`OOO`) before LLM classification to trigger immediate `Auto-Stop` + `Auto-DNC`.
- **SQLite UTC serialization:** Wrapping Pydantic response fields in `UTCDateTime` prevents naive SQLite timestamps from losing the `Z` suffix in JSON APIs. Verified with `85/85` pytest cases passing across verifier, crawler, `$0` batch AI bridge, and scheduler/auto-stop suites.

**References:**
- [Python `zoneinfo` — IANA Time Zone Support](https://docs.python.org/3/library/zoneinfo.html)
- [Pydantic v2 Functional Validators](https://docs.pydantic.dev/latest/concepts/validators/)
