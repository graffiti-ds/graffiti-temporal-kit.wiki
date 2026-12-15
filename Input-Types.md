Graffiti.TemporalKit accepts several representations of dates, times and durations, including JavaScript Date objects, ISO strings, numeric timestamps, structural objects and Temporal objects.

Before choosing an input type, it is important to understand the difference between an absolute instant, a floating value and a duration.

| Category | Description | Typical use cases |
| --- | --- | --- |
| Absolute instant | A specific point on the timeline | Event timestamps, log entries, deadlines |
| Floating date | A calendar date without a time zone | Birthdays, holidays, school terms |
| Floating time | A clock time without a date or time zone | Opening hours, lesson times |
| Floating date-time | A combination of calendar and clock fields without a time zone | Local schedules, appointment definitions |
| Duration | An amount of elapsed time or calendar units | Working hours, playback times, countdowns |

All inputs are validated at runtime, regardless of whether the library is used from TypeScript or JavaScript.

## Absolute instants

An absolute instant identifies a specific point on the timeline. Its representation may change depending on the selected time zone, but the instant itself remains unchanged.

For example, the following timestamps represent the same instant:

| Time zone | Timestamp |
| --- | --- |
| UTC | `2026-12-03T13:30:00Z` |
| Europe/Berlin | `2026-12-03T14:30:00+01:00` |
| America/New_York | `2026-12-03T08:30:00-05:00` |
| Asia/Tokyo | `2026-12-03T22:30:00+09:00` |

The `InstantInput` type accepts several equivalent representations:

``` typescript
import type { InstantInput } from "@stuebersystems/graffiti-temporal-kit";

const a: InstantInput = new Date("2026-12-03T13:30:00Z");
const b: InstantInput = "2026-12-03T13:30:00Z";
const c: InstantInput = "2026-12-03T14:30:00+01:00";
const d: InstantInput = Date.parse("2026-12-03T13:30:00Z");
const e: InstantInput = { epochMilliseconds: d };
```

All five values represent the same instant.

### Time-zone conversion

When formatting an absolute instant, the configured time zone determines the displayed calendar and clock fields.

``` typescript
import { formatTime } from "@stuebersystems/graffiti-temporal-kit";

const instant = "2026-12-03T13:30:00Z";

formatTime(instant, {
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});
// 14:30:00

formatTime(instant, {
  locale: "en-GB",
  timeZone: "Asia/Tokyo"
});
// 22:30:00
```

The library automatically accounts for the UTC offset and daylight saving time applicable to the given instant.

If no time zone is configured, the library uses UTC. Set `timeZone: "local"` to explicitly use the executing environment's current time zone instead. This changes only the presentation of absolute instants, not their underlying timestamp. Floating calendar dates, clock times and date-times retain their original fields, including when the local time-zone policy is selected.

### Numeric timestamps

Numeric timestamps represent milliseconds since the Unix epoch (`1970-01-01T00:00:00Z`), following the conventions of JavaScript Date.

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

formatDate(0, { locale: "en-GB", timeZone: "UTC" });
// 1 January 1970

formatDate(86_400_000, { locale: "en-GB", timeZone: "UTC" });
// 2 January 1970
```

Negative timestamps represent instants before the Unix epoch.

Some external APIs return Unix timestamps in seconds rather than milliseconds. Convert these values before passing them to the library:

``` typescript
const unixSeconds = 1796304600;
const timestamp = unixSeconds * 1000;
```

Absolute instants are normalized to millisecond precision and must remain within the representable range of JavaScript Date.

## Floating values

Floating values represent calendar or clock fields without an associated time zone.

Unlike absolute instants, floating values are not converted between time zones. Their original fields are preserved during formatting.

This makes them suitable for values whose meaning is independent of a particular location.

### Floating dates

A floating date contains a year, month and day without a clock time.

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

formatDate("2026-12-03", {
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});
// 3 December 2026

formatDate("2026-12-03", {
  locale: "en-GB",
  timeZone: "Pacific/Kiritimati"
});
// 3 December 2026
```

Changing the time zone does not change the calendar date.

Floating dates can also be represented as structural objects:

``` typescript
const date = {
  year: 2026,
  month: 12,
  day: 3
};

formatDate(date, { locale: "en-GB" });
// 3 December 2026
```

For example, a student's date of birth should typically be represented as a floating date rather than an absolute instant. A time-zone conversion must not change the birthday.

### Floating clock times

A floating clock time contains clock fields without an associated calendar date.

``` typescript
import { formatTime } from "@stuebersystems/graffiti-temporal-kit";

formatTime("08:15", {
  locale: "en-GB",
  timeZone: "America/Los_Angeles"
});
// 08:15:00
```

The equivalent structural representation is:

```typescript
const time = {
  hour: 8,
  minute: 15
};

formatTime(time, { locale: "en-GB" });
// 08:15:00
```

Seconds and milliseconds can be omitted and default to zero.

Floating clock times are useful for recurring schedules, such as a lesson that starts at 08:15 or a shop that opens at 09:00.

### Floating date-times

A floating date-time combines calendar and clock fields without identifying an absolute instant.

```typescript
import { formatDateTime } from "@stuebersystems/graffiti-temporal-kit";

formatDateTime("2026-12-03T08:15", {
  locale: "en-GB"
});
```

The equivalent structural representation is:

```typescript
const dateTime = {
  year: 2026,
  month: 12,
  day: 3,
  hour: 8,
  minute: 15
};

formatDateTime(dateTime, { locale: "en-GB" });
```

Both inputs represent December 3, 2026, at 08:15 without specifying where this date and time occur.

A floating date-time is not interpreted as an instant in the configured time zone. The library preserves its calendar and clock fields instead of resolving them to an absolute timestamp.

If your application needs to convert a floating date-time into an absolute instant, this conversion must be performed separately, for example using Temporal.

### Absolute versus floating values

The presence of a UTC designator (`Z`) or an explicit UTC offset changes the meaning of an ISO date-time string.

| Input | Interpretation |
| --- | --- |
| `2026-12-03T08:15` | Floating date-time |
| `2026-12-03T08:15:00Z` | Absolute instant expressed in UTC |
| `2026-12-03T08:15:00+01:00` | Absolute instant expressed with a UTC offset |

Consider the following example:

```typescript
const options = {
  locale: "en-GB",
  timeZone: "Europe/Berlin"
};

formatTime("2026-12-03T08:15", options);
// 08:15:00

formatTime("2026-12-03T08:15:00Z", options);
// 09:15:00

formatTime("2026-12-03T08:15:00+01:00", options);
// 08:15:00
```

Although the first and third inputs produce the same formatted result, they have different semantics. Only the third input identifies a specific instant on the timeline.

## TypeScript input types

The library exposes dedicated TypeScript types to express which input categories are accepted by its formatting functions.

| Type | Accepted input categories |
| --- | --- |
| `InstantInput` | Absolute instants |
| `DateInput` | Absolute instants, floating dates and floating date-times |
| `TimeInput` | Absolute instants, floating clock times and floating date-times |
| `DateTimeInput` | Absolute instants and floating date-times |
| `DurationInput` | Numeric durations and structured duration fields |

These types can also be used in application code.

```typescript
import type {
  DateInput,
  TimeInput,
  InstantInput
} from "@stuebersystems/graffiti-temporal-kit";

interface Appointment {
  date: DateInput;
  startTime: TimeInput;
  endTime: TimeInput;
  createdAt: InstantInput;
}
```

The TypeScript types provide compile-time guidance. Runtime validation is still necessary because TypeScript cannot verify the contents of arbitrary date strings or the numeric ranges of individual calendar fields.

## Supported string syntax

The library accepts a strict subset of [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html).

| Representation | Example |
| --- | --- |
| Calendar date | `2026-12-03` |
| Clock time | `14:30` |
| Clock time with seconds | `14:30:25` |
| Clock time with fractional seconds | `14:30:25.123` |
| Floating date-time | `2026-12-03T14:30` |
| Floating date-time with seconds | `2026-12-03T14:30:25` |
| Absolute UTC timestamp | `2026-12-03T14:30:25Z` |
| Absolute timestamp with offset | `2026-12-03T14:30:25+01:00` |
| Absolute timestamp with fractional seconds | `2026-12-03T14:30:25.123Z` |

The following restrictions apply:

+ Calendar years in strings must contain four digits.
+ Calendar dates must exist in the Gregorian calendar.
+ Hours must be between 00 and 23.
+ Minutes and seconds must be between 00 and 59.
+ Fractional seconds may contain up to nine digits.
+ Precision beyond milliseconds is truncated for date and time inputs.
+ Absolute timestamps require `Z` or an explicit UTC offset.

Extended years can be supplied through JavaScript Date objects or compatible structural inputs within the supported date range.

Locale-dependent strings and invalid calendar or clock values are rejected.

| Invalid input | Reason |
| --- | --- |
| `03/12/2026` | Ambiguous, locale-dependent date |
| `December 3, 2026` | Unsupported localized representation |
| `2025-02-29` | Invalid leap-day date |
| `2026-13-01` | Invalid month |
| `24:00` | Hour outside the supported range |
| `14:60` | Invalid minute |
| `2026-12-03T14:30` as an `InstantInput` | Missing UTC offset or UTC designator |

The library formats structured date and time information. It is not intended to parse arbitrary human-readable date and time expressions.

## Temporal interoperability

[Temporal](https://tc39.es/proposal-temporal/) provides modern JavaScript types for working with dates, times, time zones and durations.

Graffiti.TemporalKit accepts native Temporal objects as well as compatible objects provided by a Temporal polyfill.

| Temporal type | Interpretation |
| --- | --- |
| `Temporal.Instant` | Absolute instant |
| `Temporal.ZonedDateTime` | Absolute instant |
| `Temporal.PlainDate` | Floating date |
| `Temporal.PlainTime` | Floating clock time |
| `Temporal.PlainDateTime` | Floating date-time |
| `Temporal.Duration` | Duration |

For environments without native Temporal support, applications can optionally install the Temporal polyfill:

```bash
npm install @js-temporal/polyfill
```

The imported Temporal implementation can be used directly with Graffiti.TemporalKit:

```typescript
import { Temporal } from "@js-temporal/polyfill";
import {
  formatDate,
  formatTime,
  formatDuration
} from "@stuebersystems/graffiti-temporal-kit";

const date = Temporal.PlainDate.from("2026-12-03");
const instant = Temporal.Instant.from("2026-12-03T13:30:00Z");
const duration = Temporal.Duration.from("PT2H15M");

formatDate(date, { locale: "en-GB" });
// 3 December 2026

formatTime(instant, {
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});
// 14:30:00

formatDuration(duration, { locale: "en-GB" });
// 2 hours, 15 minutes
```

A `Temporal.ZonedDateTime` is treated as an absolute instant. Its displayed calendar and clock fields are determined by the formatter's time zone rather than necessarily by the object's associated time zone.

Temporal plain dates and plain date-times must use ISO or Gregorian calendar fields. Alternative display calendars can still be selected through the formatting options.

Temporal is entirely optional. Graffiti.TemporalKit does not depend on a Temporal polyfill and does not install or modify global APIs.

## Duration inputs

A duration represents an amount of time rather than a specific point on the timeline.

Durations can be supplied as whole milliseconds, structured duration records or compatible Temporal duration objects.

### Numeric durations

Numeric duration inputs represent milliseconds.

```typescript
import {
  formatDuration,
  formatElapsedTime
} from "@stuebersystems/graffiti-temporal-kit";

formatDuration(8_100_000, { locale: "en-GB" });
// 2 hours, 15 minutes

formatElapsedTime(8_100_000, { locale: "en-GB" });
// 2:15:00
```

Note that numeric instants and numeric durations both use milliseconds, but their meaning depends on the formatting function.

### Structured durations

The `DurationFields` type represents a duration using named units.

```typescript
import type { DurationFields } from "@stuebersystems/graffiti-temporal-kit";
import { formatDuration } from "@stuebersystems/graffiti-temporal-kit";

const duration: DurationFields = {
  hours: 2,
  minutes: 15
};

formatDuration(duration, { locale: "en-GB" });
// 2 hours, 15 minutes
```

The supported fields are:

| Field | Description |
| --- | --- |
| `years` | Calendar years |
| `months` | Calendar months |
| `weeks` | Weeks |
| `days` | Days |
| `hours` | Hours |
| `minutes` | Minutes |
| `seconds` | Seconds |
| `milliseconds` | Thousandths of a second |
| `microseconds` | Millionths of a second |
| `nanoseconds` | Billionths of a second |

All fields are optional and must contain safe integers. Missing fields are treated as zero. Explicit `null` values, unknown fields and mixed positive and negative components are rejected.

Calendar years and months do not have a fixed elapsed duration. They can be used for human-readable duration formatting, but cannot be converted into elapsed clock values without additional calendar information.

See [Duration Formatting](Duration-Formatting) for more information about normalization, unit selection and countdowns.

## Handling invalid input

Formatting functions reject invalid or incompatible inputs by throwing a `TypeError` or `RangeError`.

In general, a `TypeError` indicates an unsupported input representation, while a `RangeError` indicates an invalid value or configuration.

For example, an invalid leap-day date is rejected:

```typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

try {
  formatDate("2025-02-29", { locale: "en-GB" });
} catch (error) {
  if (error instanceof RangeError || error instanceof TypeError) {
    console.error("Invalid date input");
  } else {
    throw error;
  }
}
```

The library does not expose a separate parsing or validation API.

When working with user input, validate and normalize values at the application boundary before passing them to formatting functions.

## Choosing the right representation

Choosing an appropriate input representation is more important than choosing a particular formatting function.

| Application data | Recommended representation |
| --- | --- |
| Student's date of birth | Floating date |
| Beginning of a school term | Floating date |
| Daily lesson start time | Floating clock time |
| Local appointment definition | Floating date-time |
| Creation timestamp of a record | Absolute instant |
| Scheduled notification deadline | Absolute instant |
| Audio or video playback position | Duration in milliseconds |
| Working hours | Structured duration |

Store and exchange original date and time values separately from their localized representations.

Formatted strings are intended for presentation. They should not be used as persistent values, identifiers or inputs for subsequent date and time calculations.