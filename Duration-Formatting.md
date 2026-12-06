Graffiti.TemporalKit provides functions for presenting durations, elapsed clock times and countdowns.

Unlike dates and timestamps, a duration represents an amount of time rather than a specific point on the timeline. For example, a video may have a duration of 2 hours and 15 minutes, an application may have been running for 34 hours, or an event may begin in 2 days.

The library provides three complementary formatting functions:

| Function              | Description                                     | Example output      |
| --------------------- | ----------------------------------------------- | ------------------- |
| `formatDuration()`    | Formats a duration using localized unit names   | 2 hours, 15 minutes |
| `formatElapsedTime()` | Formats a duration as a continuous clock value  | 2:15:00             |
| `formatCountdown()`   | Formats the remaining duration until a deadline | 2 days, 4 hours     |

All three functions return localized strings. They do not modify the original input values or maintain internal timers.

## Formatting durations

The `formatDuration()` function presents an amount of time using localized unit names.

``` typescript
formatDuration(
  value: DurationInput,
  options?: DurationFormatOptions
): string;
```

The function accepts numeric durations in milliseconds, structured duration records and compatible Temporal duration objects.

### Numeric durations

Numeric duration values represent whole milliseconds.

``` typescript
import { formatDuration } from "@stuebersystems/graffiti-temporal-kit";

const options = { locale: "en-GB" };

formatDuration(1_000, options);
// 1 second

formatDuration(90_000, options);
// 1 minute, 30 seconds

formatDuration(8_100_000, options);
// 2 hours, 15 minutes

formatDuration(86_400_000, options);
// 1 day
```

Numeric durations are useful when working with elapsed measurements, media playback positions, performance metrics and time differences between absolute timestamps.

For example, the difference between two JavaScript timestamps can be formatted directly:

``` typescript
const start = Date.parse("2026-12-03T08:00:00Z");
const end = Date.parse("2026-12-03T16:30:00Z");

formatDuration(end - start, { locale: "en-GB" });
// 8 hours, 30 minutes
```

### Structured durations

Structured durations allow applications to express amounts of time using individual units rather than calculating their equivalent in milliseconds.

``` typescript
import type { DurationFields } from "@stuebersystems/graffiti-temporal-kit";
import { formatDuration } from "@stuebersystems/graffiti-temporal-kit";

const duration: DurationFields = {
  hours: 2,
  minutes: 15
};

formatDuration(duration, { locale: "en-GB" });
// 2 hours, 15 minutes
```

The `DurationFields` type supports the following properties:

| Property       | Description             |
| -------------- | ----------------------- |
| `years`        | Calendar years          |
| `months`       | Calendar months         |
| `weeks`        | Weeks                   |
| `days`         | Days                    |
| `hours`        | Hours                   |
| `minutes`      | Minutes                 |
| `seconds`      | Seconds                 |
| `milliseconds` | Thousandths of a second |
| `microseconds` | Millionths of a second  |
| `nanoseconds`  | Billionths of a second  |

All fields are optional. Missing fields are interpreted as zero.

Duration components must contain safe integers with consistent signs. Unknown properties, explicit `null` values and mixed positive and negative components are rejected.

### Temporal durations

Applications using native Temporal or a Temporal polyfill can pass `Temporal.Duration` objects directly to the library.

``` typescript
import { Temporal } from "@js-temporal/polyfill";
import { formatDuration } from "@stuebersystems/graffiti-temporal-kit";

const duration = Temporal.Duration.from("PT2H15M");

formatDuration(duration, { locale: "en-GB" });
// 2 hours, 15 minutes
```

The Temporal polyfill is optional and must be installed separately by the application.

See Input Types for more information about Temporal interoperability.

## Duration normalization

Duration components do not have to remain within their conventional unit boundaries.

For example, a duration containing 90 minutes can be normalized into one hour and thirty minutes.

``` typescript
const options = { locale: "en-GB" };

formatDuration({ minutes: 90 }, options);
// 1 hour, 30 minutes

formatDuration({ hours: 1, minutes: 90 }, options);
// 2 hours, 30 minutes

formatDuration({ seconds: 125 }, options);
// 2 minutes, 5 seconds

formatDuration({ weeks: 1, days: 2 }, options);
// 1 week, 2 days
```

The library normalizes fixed-width duration components using exact integer arithmetic. This avoids floating-point precision errors when combining milliseconds, microseconds and nanoseconds.

### Fixed-width and calendar-dependent units

Not every duration unit represents a fixed amount of elapsed time.

| Unit        | Calculation basis         |
| ----------- | ------------------------- |
| Nanosecond  | One billionth of a second |
| Microsecond | 1,000 nanoseconds         |
| Millisecond | 1,000 microseconds        |
| Second      | 1,000 milliseconds        |
| Minute      | 60 seconds                |
| Hour        | 60 minutes                |
| Day         | 24 hours                  |
| Week        | 7 days                    |
| Month       | Calendar-dependent        |
| Year        | Calendar-dependent        |

Calendar months and years have variable lengths. For example, a calendar month may contain 28, 29, 30 or 31 days.

The library therefore does not convert calendar years and months into fixed elapsed durations.

A duration containing calendar units can still be presented using human-readable duration formatting:

``` typescript
formatDuration({
  years: 1,
  months: 6
}, {
  locale: "en-GB"
});
// 1 year, 6 months
```

However, converting such a duration into elapsed hours would require additional calendar information, such as a starting date.

Similarly, a fixed-width duration day represents 24 elapsed hours, which is not necessarily the length of a local calendar day during a daylight saving time transition.

## Formatting options

The `DurationFormatOptions` interface extends the shared localization configuration with duration-specific presentation options.

| Option         | Default         | Description                                    |
| -------------- | --------------- | ---------------------------------------------- |
| `style`        | `long`          | Controls the verbosity of localized unit names |
| `maxUnits`     | `2`             | Maximum number of nonzero units to display     |
| `smallestUnit` | No lower cutoff | Smallest duration unit permitted in the output |

Shared options such as `locale` and `numberingSystem` are described in Localization.

### Display styles

Three duration display styles are available:

| Style    | Illustrative result |
| -------- | ------------------- |
| `long`   | 2 hours, 15 minutes |
| `short`  | 2 hrs, 15 mins      |
| `narrow` | 2h 15m              |

``` typescript
const duration = {
  hours: 2,
  minutes: 15
};

formatDuration(duration, {
  locale: "en-GB",
  style: "long"
});

formatDuration(duration, {
  locale: "en-GB",
  style: "short"
});

formatDuration(duration, {
  locale: "en-GB",
  style: "narrow"
});
```

The exact abbreviations, punctuation and spacing depend on the selected locale, the runtime's internationalization data and whether native duration formatting is available.

Long formatting is suitable for general-purpose interfaces. Short and narrow formatting are useful in compact tables, status indicators and mobile interfaces.

### Maximum displayed units

The `maxUnits` option limits the number of nonzero duration components included in the formatted result.

``` typescript
const duration = {
  hours: 2,
  minutes: 15,
  seconds: 30
};

formatDuration(duration, {
  locale: "en-GB",
  maxUnits: 1
});
// 2 hours

formatDuration(duration, {
  locale: "en-GB",
  maxUnits: 2
});
// 2 hours, 15 minutes

formatDuration(duration, {
  locale: "en-GB",
  maxUnits: 3
});
// 2 hours, 15 minutes, 30 seconds
```

The default value is two units, providing a balance between precision and readability.

The supported range is 1 through 10. Values must be integers.

Smaller components are discarded rather than rounded into larger units. For example, limiting a duration of 2 hours and 45 minutes to one unit produces `2 hours`, not `3 hours`.

Zero-valued components do not count toward the maximum number of displayed units.

### Smallest displayed unit

The `smallestUnit` option defines the minimum unit of precision included in the output.

Unlike relative-time unit names, duration unit names use their plural forms.

``` typescript
const duration = {
  hours: 2,
  minutes: 15,
  seconds: 45
};

formatDuration(duration, {
  locale: "en-GB",
  smallestUnit: "minutes"
});
// 2 hours, 15 minutes

formatDuration(duration, {
  locale: "en-GB",
  smallestUnit: "hours"
});
// 2 hours
```

Units smaller than the selected unit are discarded.

For example:

``` typescript
formatDuration({
  minutes: 5,
  seconds: 45
}, {
  locale: "en-GB",
  smallestUnit: "minutes"
});
// 5 minutes
```

The result is truncated rather than rounded to six minutes.

### Combining display limits

The `maxUnits` and `smallestUnit` options can be combined.

``` typescript
formatDuration({
  days: 2,
  hours: 4,
  minutes: 30,
  seconds: 15
}, {
  locale: "en-GB",
  maxUnits: 2,
  smallestUnit: "minutes"
});
// 2 days, 4 hours
```

The smallest unit defines the permitted precision, while the maximum unit count limits the verbosity of the resulting representation.

### Zero durations

Zero durations produce a meaningful localized representation rather than an empty string.

``` typescript
formatDuration(0, { locale: "en-GB" });
// 0 seconds
```

When a smallest unit is explicitly configured, it determines the representation of zero.

``` typescript
formatDuration(0, {
  locale: "en-GB",
  smallestUnit: "minutes"
});
// 0 minutes

formatDuration(30_000, {
  locale: "en-GB",
  smallestUnit: "hours"
});
// 0 hours
```

This also applies when all nonzero components are discarded by the selected minimum precision.

## Negative durations

Negative durations represent amounts of time with a negative sign.

They are useful for time deficits, overdue deadlines and differences between timestamps where the end precedes the start.

``` typescript
formatDuration(-3_600_000, {
  locale: "en-GB"
});
// -1 hour
```

Structured negative durations must use consistent signs:

``` typescript
formatDuration({
  hours: -2,
  minutes: -15
}, {
  locale: "en-GB"
});
```

The precise sign placement and localized wording depend on the selected formatting implementation and locale.

Mixed-sign duration components are invalid:

``` typescript
formatDuration({
  hours: 2,
  minutes: -15
});
// Throws RangeError
```

If an application needs to subtract individual duration components, it must perform that calculation before passing the resulting duration to the formatter.

## Submillisecond precision

Structured durations support millisecond, microsecond and nanosecond precision.

``` typescript
formatDuration({
  milliseconds: 1,
  microseconds: 1,
  nanoseconds: 1
}, {
  locale: "en-GB",
  maxUnits: 3
});
```

An illustrative result is:

```
1 millisecond, 1 microsecond, 1 nanosecond
```

The library preserves these components during normalization using exact integer arithmetic.

Numeric duration inputs, however, must represent whole milliseconds. Fractional numeric inputs such as `0.1` are rejected.

Use structured duration fields when submillisecond precision is required.

## Localized duration formatting

Duration formatting follows the language and numbering conventions of the selected locale.

``` typescript
const duration = {
  hours: 2,
  minutes: 15
};

formatDuration(duration, { locale: "en-GB" });
// 2 hours, 15 minutes

formatDuration(duration, { locale: "de-DE" });
// 2 Stunden, 15 Minuten

formatDuration(duration, { locale: "fr-FR" });
// 2 heures, 15 minutes
```

Applications do not need to implement their own translated unit names, pluralization rules or locale-specific list separators.

### Native formatting and fallback

The library uses native `Intl.DurationFormat` when available.

When the runtime does not provide this API, the library combines two established Intl APIs:

- `Intl.NumberFormat` formats individual duration components using localized unit names.
- `Intl.ListFormat` combines the formatted components into a localized list.

Both paths respect the selected locale, numbering system and display style.

The native and fallback implementations may produce slightly different wording, abbreviations, sign placement or punctuation. Applications should not depend on identical output strings across different JavaScript environments.

No global polyfill is required for duration formatting.

See Runtime Compatibility for more information about native API detection and fallback behavior.

## Elapsed clock formatting

The `formatElapsedTime()` function presents a duration as a continuous clock value consisting of minutes and seconds, with hours displayed when needed by default.

``` typescript
formatElapsedTime(
  value: DurationInput,
  options?: ElapsedTimeOptions
): string;
```

Unlike ordinary clock-time formatting, elapsed clock formatting is not restricted to a 24-hour day.

Typical use cases include media players, stopwatches, working-time counters, recording durations and application uptime indicators.

### Basic usage

``` typescript
import { formatElapsedTime } from "@stuebersystems/graffiti-temporal-kit";

const options = { locale: "en-GB" };

formatElapsedTime(0, options);
// 0:00

formatElapsedTime(90_000, options);
// 1:30

formatElapsedTime(8_100_000, options);
// 2:15:00

formatElapsedTime(123_456_789, options);
// 34:17:36
```

The last example represents more than 24 elapsed hours. The hour component continues increasing rather than wrapping around at midnight.

### Clock time versus elapsed time

The functions `formatTime()` and `formatElapsedTime()` produce superficially similar representations but describe different concepts.

| Function              | Meaning                            | Example  |
| --------------------- | ---------------------------------- | -------- |
| `formatTime()`        | A clock time within a calendar day | 14:30:00 |
| `formatElapsedTime()` | An accumulated duration            | 34:17:36 |

For example, formatting a numeric value as a clock time treats it as an absolute Unix timestamp:

``` typescript
import {
  formatTime,
  formatElapsedTime
} from "@stuebersystems/graffiti-temporal-kit";

const value = 90_000_000;

formatTime(value, {
  locale: "en-GB",
  timeZone: "UTC"
});
// 01:00:00

formatElapsedTime(value, {
  locale: "en-GB"
});
// 25:00:00
```

Choose the function according to whether the numeric value represents a timestamp or a duration.

### Formatting options

The `ElapsedTimeOptions` interface provides the following configuration:

| Option             | Default  | Description                         |
| ------------------ | -------- | ----------------------------------- |
| `fractionalDigits` | `0`      | Number of fractional-second digits  |
| `hours`            | `"auto"` | Controls the hour display policy    |

Shared localization options control digits, decimal separators and sign conventions.

### Fractional seconds

The `fractionalDigits` option controls the precision of the displayed seconds.

The supported range is zero through three digits.

``` typescript
const value = 1_234;

formatElapsedTime(value, {
  locale: "en-GB",
  fractionalDigits: 0
});
// 0:01

formatElapsedTime(value, {
  locale: "en-GB",
  fractionalDigits: 1
});
// 0:01.2

formatElapsedTime(value, {
  locale: "en-GB",
  fractionalDigits: 2
});
// 0:01.23

formatElapsedTime(value, {
  locale: "en-GB",
  fractionalDigits: 3
});
// 0:01.234
```

Precision beyond the configured display width is truncated rather than rounded.

For example, a duration of 1,999 milliseconds displayed without fractional seconds produces `0:01`, not `0:02`.

Submillisecond components can be supplied through structured durations, but elapsed clock formatting displays at most millisecond precision.

### Hour display

The `hours` option controls whether hours are displayed and how they are padded.

| Value       | Below one hour | At or above one hour |
| ----------- | -------------- | -------------------- |
| `"auto"`    | `2:05`         | `1:02:05`            |
| `"numeric"` | `0:02:05`      | `1:02:05`            |
| `"2-digit"` | `00:02:05`     | `01:02:05`           |

By default, the `"auto"` policy omits hours when they are zero and does not pad the leading component. Minutes are padded to two digits when hours are displayed, and seconds are always padded to two digits.

``` typescript
const value = 125_000;

formatElapsedTime(value, {
  locale: "en-GB"
});
// 2:05

formatElapsedTime(value, {
  locale: "en-GB",
  hours: "numeric"
});
// 0:02:05

formatElapsedTime(value, {
  locale: "en-GB",
  hours: "2-digit"
});
// 00:02:05
```

Hours exceeding two digits are preserved.

``` typescript
formatElapsedTime({
  hours: 125,
  minutes: 30
}, {
  locale: "en-GB"
});
// 125:30:00
```

### Localized clock representation

Elapsed clock formatting uses the numbering system and decimal separator associated with the selected locale.

``` typescript
formatElapsedTime(1_234, {
  locale: "en-GB",
  fractionalDigits: 3
});
// 0:01.234

formatElapsedTime(1_234, {
  locale: "fr-FR",
  fractionalDigits: 3
});
// 0:01,234
```

Explicit numbering systems are also supported:

``` typescript
formatElapsedTime(1_234, {
  locale: "ar-EG",
  numberingSystem: "arab",
  fractionalDigits: 3
});
// Elapsed clock using Arabic-Indic digits
```

The sign representation of negative durations follows the selected locale's conventions.

### Negative elapsed clocks

Negative elapsed durations are supported:

``` typescript
formatElapsedTime(-90_000, {
  locale: "en-GB"
});
// -1:30
```

When truncation removes every nonzero component, the negative sign is suppressed.

``` typescript
formatElapsedTime(-1, {
  locale: "en-GB"
});
// 0:00

formatElapsedTime(-1, {
  locale: "en-GB",
  fractionalDigits: 3
});
// -0:00.001
```

This prevents misleading negative-zero representations.

### Calendar unit restrictions

Elapsed clock formatting requires duration components that can be converted into fixed amounts of time.

Weeks and days can be converted into accumulated hours:

``` typescript
formatElapsedTime({
  days: 2,
  hours: 4
}, {
  locale: "en-GB"
});
// 52:00:00
```

Calendar years and months cannot be converted without additional calendar information.

``` typescript
formatElapsedTime({
  months: 1
});
// Throws RangeError
```

Use `formatDuration()` when the original duration contains calendar-dependent units.

## Countdown formatting

The `formatCountdown()` function calculates and formats the remaining duration between a reference instant and a deadline.

``` typescript
formatCountdown(
  target: InstantInput,
  options?: CountdownOptions
): string;
```

Unlike `formatDuration()`, which accepts an existing duration, `formatCountdown()` accepts an absolute target instant and calculates the duration automatically.

### Basic usage

``` typescript
import { formatCountdown } from "@stuebersystems/graffiti-temporal-kit";

const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z"
};

formatCountdown("2026-12-03T10:15:00Z", options);
// 15 minutes

formatCountdown("2026-12-03T14:30:00Z", options);
// 4 hours, 30 minutes

formatCountdown("2026-12-05T14:00:00Z", options);
// 2 days, 4 hours
```

Countdowns measure elapsed time rather than calendar-day relationships.

The deadline must be an absolute instant. Floating dates and floating date-times are not valid countdown targets because they do not identify a specific point on the timeline.

### Reference instant

The `now` option defines the reference instant from which the remaining duration is calculated.

If omitted, the current system time is used.

``` typescript
formatCountdown("2026-12-05T14:00:00Z", {
  locale: "en-GB"
});
```

The result depends on when the function is called.

Providing an explicit reference instant is useful for automated tests, historical calculations and interfaces displaying several countdowns against a shared clock.

### Formatting options

The `CountdownOptions` interface extends `DurationFormatOptions` with two additional properties:

| Option    | Default         | Description                                      |
| --------- | --------------- | ------------------------------------------------ |
| `now`     | Current instant | Reference instant                                |
| `expired` | `zero`          | Determines how expired deadlines are represented |

All duration presentation options, including `style`, `maxUnits` and `smallestUnit`, are also supported.

``` typescript
formatCountdown("2026-12-05T14:30:00Z", {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z",
  style: "long",
  maxUnits: 3
});
// 2 days, 4 hours, 30 minutes
```

### Expired deadlines

The `expired` option determines how deadlines in the past are handled.

| Mode     | Description                                        |
| -------- | -------------------------------------------------- |
| `zero`   | Clamps expired durations to zero                   |
| `signed` | Preserves negative durations for expired deadlines |

The default mode is `zero`.

``` typescript
const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z"
};

formatCountdown("2026-12-02T10:00:00Z", options);
// 0 seconds
```

Use signed mode when overdue time is relevant to the application:

``` typescript
formatCountdown("2026-12-02T10:00:00Z", {
  ...options,
  expired: "signed"
});
// -1 day
```

A deadline equal to the reference instant produces a zero duration.

### Countdown versus relative time

Both countdown and relative-time formatting calculate the difference between two absolute instants, but their presentation differs.

``` typescript
import {
  formatCountdown,
  formatRelativeTime
} from "@stuebersystems/graffiti-temporal-kit";

const target = "2026-12-03T14:30:00Z";

const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z"
};

formatCountdown(target, options);
// 4 hours, 30 minutes

formatRelativeTime(target, options);
// in 5 hours
```

Relative-time formatting normally selects and rounds a single unit. Countdown formatting can retain multiple duration components.

| Requirement                                       | Recommended function                                |
| ------------------------------------------------- | --------------------------------------------------- |
| Natural-language description of an upcoming event | `formatRelativeTime()`                              |
| Compact remaining-time indicator                  | `formatCountdown()`                                 |
| Detailed remaining duration                       | `formatCountdown()` with additional displayed units |
| Natural-language description of an overdue event  | `formatRelativeTime()`                              |
| Signed overdue duration                           | `formatCountdown()` with `expired: "signed"`        |

See Relative Time Formatting for relative-time unit selection and rounding behavior.

## Countdown clocks

Some applications need to present remaining time as a continuous clock rather than as localized duration units.

For example, a countdown timer might display `4:59` instead of `4 minutes, 59 seconds`.

Combine timestamp subtraction with `formatElapsedTime()`:

``` typescript
import { formatElapsedTime } from "@stuebersystems/graffiti-temporal-kit";

const deadline = Date.parse("2026-12-03T10:05:00Z");
const now = Date.parse("2026-12-03T10:00:01Z");

const remaining = Math.max(0, deadline - now);

formatElapsedTime(remaining, {
  locale: "en-GB"
});
// 4:59
```

This gives the application direct control over countdown precision, expiration behavior and clock presentation.

## Updating live displays

Duration formatting functions perform calculations and return strings. They do not create timers, update application state or modify the user interface.

Applications displaying live countdowns, stopwatches or elapsed-time counters must schedule their own updates.

The following browser example implements a simple countdown clock:

``` typescript
import { formatElapsedTime } from "@stuebersystems/graffiti-temporal-kit";

const deadline = Date.now() + 5 * 60_000;

const output = document.querySelector<HTMLElement>("#countdown");

if (output) {
  const update = () => {
    const remaining = Math.max(0, deadline - Date.now());

    output.textContent = formatElapsedTime(remaining, {
      locale: "en-GB"
    });

    if (remaining === 0) {
      clearInterval(timer);
    }
  };

  const timer = setInterval(update, 1000);

  update();
}
```

The remaining duration is recalculated from the absolute deadline on every update.

This is preferable to subtracting one second from a stored counter on each timer callback because browser timers may be delayed or throttled.

The displayed clock is based on the actual remaining duration rather than the number of timer callbacks that have occurred.

Applications should also stop their timers when the corresponding UI component is destroyed.

For relative and friendly timestamp updates, the library provides a dedicated refresh estimation function. See Refresh Scheduling.

## Handling invalid input

Duration formatting functions validate their input values and configuration at runtime.

Typical invalid inputs include:

| Input or configuration                          | Reason                                      |
| ----------------------------------------------- | ------------------------------------------- |
| `Infinity`                                      | Nonfinite numeric duration                  |
| `0.1`                                           | Numeric duration is not a whole millisecond |
| `{ hours: 1.5 }`                                | Structured components must be integers      |
| `{ hours: 2, minutes: -15 }`                    | Mixed positive and negative components      |
| `{ seconds: null }`                             | Explicit null component                     |
| `{ foo: 1 }`                                    | Unknown duration field                      |
| `{ maxUnits: 0 }`                               | Invalid maximum unit count                  |
| `{ fractionalDigits: 4 }`                       | Unsupported elapsed clock precision         |
| `{ hours: "invalid" }` as an elapsed-time option | Unsupported hour display policy             |
| `{ months: 1 }` passed to `formatElapsedTime()` | Calendar-dependent unit                     |

Invalid values or incompatible configurations may throw a `TypeError` or `RangeError`.

When working with externally supplied duration records, validate them at the application boundary before formatting.

## Choosing the right formatting function

The appropriate function depends on the information that the application needs to communicate.

| Application scenario       | Recommended function                                         |
| -------------------------- | ------------------------------------------------------------ |
| Video playback duration    | `formatElapsedTime()`                                        |
| Audio playback position    | `formatElapsedTime()`                                        |
| Stopwatch display          | `formatElapsedTime()`                                        |
| Application uptime         | `formatDuration()` or `formatElapsedTime()`                  |
| Working-time summary       | `formatDuration()`                                           |
| Lesson duration            | `formatDuration()`                                           |
| Processing duration        | `formatDuration()`                                           |
| Subscription period        | `formatDuration()`                                           |
| Remaining examination time | `formatCountdown()`                                          |
| Time until an event starts | `formatCountdown()`                                          |
| Overdue deadline duration  | `formatCountdown()` with signed expiration                   |
| Digital countdown clock    | `formatElapsedTime()` with calculated remaining milliseconds |

Keep original durations and deadlines separately from their localized representations.

Formatted duration strings are intended for presentation. They should not be used as persistent values or as inputs for subsequent time calculations.