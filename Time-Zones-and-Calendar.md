Graffiti.TemporalKit provides functions for presenting time-zone information and calculating common calendar-related values.

These functions complement ordinary date and time formatting by providing localized time-zone names, UTC offsets, ISO calendar weeks, calendar quarters and completed ages.

| Function               | Description                                       | Example output                 |
| ---------------------- | ------------------------------------------------- | ------------------------------ |
| `formatTimeZone()`     | Formats a localized time-zone name                | Central European Standard Time |
| `formatUtcOffset()`    | Formats the difference between local time and UTC | UTC+01:00                      |
| `formatCalendarWeek()` | Formats an ISO calendar week and its week-year    | W49 2026                       |
| `formatQuarter()`      | Formats a Gregorian calendar quarter and year     | Q4 2026                        |
| `formatAge()`          | Formats a completed age in years                  | 26 years                       |

Time-zone calculations use native Intl functionality and the time-zone data provided by the JavaScript runtime. Calendar calculations are based on Gregorian calendar semantics.

## Understanding time zones

A time zone defines the relationship between local time and Coordinated Universal Time (UTC).

Time zones are typically identified using names from the [IANA Time Zone Database](https://www.iana.org/time-zones).

| Time-zone identifier | Location                   |
| -------------------- | -------------------------- |
| `UTC`                | Coordinated Universal Time |
| `Europe/Berlin`      | Germany                    |
| `Europe/London`      | United Kingdom             |
| `America/New_York`   | Eastern United States      |
| `Asia/Tokyo`         | Japan                      |
| `Asia/Kolkata`       | India                      |
| `Australia/Sydney`   | Eastern Australia          |

A named time zone represents more than a fixed UTC offset. It includes historical and seasonal rules that determine the applicable offset at a particular instant.

For example, `Europe/Berlin` observes UTC+01:00 during standard time and UTC+02:00 during daylight saving time.

### Runtime-local time zone

In addition to time-zone identifiers supported by native Intl, the library accepts the explicit `local` policy. It resolves the executing environment's current default time zone when formatting.

``` typescript
import {
  createDateTimeFormatter,
  formatTimeZone,
  formatUtcOffset
} from "@stuebersystems/graffiti-temporal-kit";

const at = "2026-12-03T12:00:00Z";

formatTimeZone("local", { at, locale: "en-GB" });
formatUtcOffset("local", { at });
formatUtcOffset(undefined, { at, timeZone: "local" });

const formatter = createDateTimeFormatter({ timeZone: "local" });

formatter.timeZone(undefined, { at });
formatter.utcOffset(undefined, { at });
```

If the runtime time zone is Europe/Berlin, the offset in these examples is `UTC+01:00`. Other runtime time zones may produce different results.

The local zone also applies to absolute-instant calendar calculations, such as calendar weeks, quarters, completed ages and calendar-relative day comparisons. Floating values retain their calendar and clock fields.

The policy does not refer to a fixed offset or automatically detect the time zone of a user on another machine. A server uses its own runtime zone. Omitting the zone continues to use UTC where a default is supported.

### Time zones versus UTC offsets

Time-zone identifiers and UTC offsets serve different purposes.

| Property                               | Time zone        | UTC offset |
| -------------------------------------- | ---------------- | ---------- |
| Example                                | `Europe/Berlin`  | `+01:00`   |
| Identifies a regional time convention  | Yes              | No         |
| Includes daylight saving time rules    | Where applicable | No         |
| Includes historical changes            | Yes              | No         |
| Represents a fixed difference from UTC | No               | Yes        |

Multiple time zones can share the same UTC offset at a particular instant while following different rules at other times.

Use named time zones when working with regional time conventions. Use UTC offsets when displaying the applicable difference from UTC at a particular instant.

## Time-zone names

The `formatTimeZone()` function returns a localized display name for a named time zone or the runtime-local time zone selected with `"local"`.

``` typescript
formatTimeZone(
  timeZone: string,
  options?: TimeZoneFormatOptions
): string;
```

The result depends on the selected locale, display style and reference instant.

### Basic usage

``` typescript
import { formatTimeZone } from "@stuebersystems/graffiti-temporal-kit";

formatTimeZone("Europe/Berlin", {
  locale: "en-GB",
  at: "2026-12-03T12:00:00Z"
});
// Central European Standard Time
```

The same time zone can be presented in another language:

``` typescript
formatTimeZone("Europe/Berlin", {
  locale: "de-DE",
  at: "2026-12-03T12:00:00Z"
});
// Mitteleuropäische Normalzeit
```

The library delegates localized time-zone names to native `Intl.DateTimeFormat`. Applications do not need to maintain their own translations of time-zone names.

### Formatting options

In addition to shared localization options, `TimeZoneFormatOptions` provides the following properties:

| Option  | Default         | Description                                                       |
| ------- | --------------- | ----------------------------------------------------------------- |
| `at`    | Current instant | Reference instant used to determine the applicable time-zone name |
| `style` | `long`          | Determines the representation of the time-zone name               |

The `at` option accepts any supported `InstantInput` representation.

Providing an explicit reference instant is particularly important when displaying information about past or future events.

### Display styles

Six time-zone display styles are available:

| Style          | Description                                      | Illustrative result            |
| -------------- | ------------------------------------------------ | ------------------------------ |
| `long`         | Full seasonal time-zone name                     | Central European Standard Time |
| `short`        | Abbreviated seasonal name                        | CET                            |
| `longGeneric`  | Full time-zone name without seasonal distinction | Central European Time          |
| `shortGeneric` | Abbreviated generic name                         | CET                            |
| `longOffset`   | Localized full UTC offset                        | GMT+01:00                      |
| `shortOffset`  | Compact localized UTC offset                     | GMT+1                          |

The exact names, abbreviations and fallback representations depend on the selected locale and the runtime's internationalization data.

``` typescript
const options = {
  locale: "en-GB",
  at: "2026-12-03T12:00:00Z"
};

formatTimeZone("Europe/Berlin", {
  ...options,
  style: "long"
});

formatTimeZone("Europe/Berlin", {
  ...options,
  style: "short"
});

formatTimeZone("Europe/Berlin", {
  ...options,
  style: "longOffset"
});
```

Use full names when clarity is important and shorter representations when display space is limited.

### Seasonal and generic names

Seasonal time-zone names distinguish between standard time and daylight saving time.

``` typescript
formatTimeZone("Europe/Berlin", {
  locale: "en-GB",
  at: "2026-01-15T12:00:00Z",
  style: "long"
});
// Central European Standard Time

formatTimeZone("Europe/Berlin", {
  locale: "en-GB",
  at: "2026-07-15T12:00:00Z",
  style: "long"
});
// Central European Summer Time
```

Generic names are useful when describing a time zone without referring to a particular seasonal offset.

``` typescript
formatTimeZone("Europe/Berlin", {
  locale: "en-GB",
  style: "longGeneric"
});
// Central European Time
```

Generic names are particularly suitable for time-zone selectors and application preferences.

Seasonal names are more appropriate when displaying the time zone associated with a specific event.

## UTC offsets

The `formatUtcOffset()` function returns a technical representation of the difference between a local time and UTC.

``` typescript
formatUtcOffset(
  zoneOrMinutes?: string | number,
  options?: UtcOffsetFormatOptions
): string;
```

Unlike localized time-zone names, UTC offsets use a consistent technical representation with Latin digits.

### Formatting named time zones

When a named time zone or `"local"` is supplied, the library determines its applicable offset at the reference instant.

``` typescript
import { formatUtcOffset } from "@stuebersystems/graffiti-temporal-kit";

formatUtcOffset("Europe/Berlin", {
  at: "2026-01-15T12:00:00Z"
});
// UTC+01:00

formatUtcOffset("Europe/Berlin", {
  at: "2026-07-15T12:00:00Z"
});
// UTC+02:00
```

The offset changes because Berlin observes daylight saving time.

Not all time zones use whole-hour offsets:

``` typescript
const at = "2026-12-03T12:00:00Z";

formatUtcOffset("Asia/Kolkata", { at });
// UTC+05:30

formatUtcOffset("Asia/Kathmandu", { at });
// UTC+05:45

formatUtcOffset("America/New_York", { at });
// UTC-05:00
```

Applications must not assume that time-zone offsets are multiples of one hour.

### Formatting numeric offsets

Numeric inputs represent signed UTC offsets in minutes.

``` typescript
formatUtcOffset(0);
// UTC+00:00

formatUtcOffset(60);
// UTC+01:00

formatUtcOffset(330);
// UTC+05:30

formatUtcOffset(345);
// UTC+05:45

formatUtcOffset(-270);
// UTC-04:30
```

Positive values represent local times ahead of UTC. Negative values represent local times behind UTC.

Numeric offsets must be integers within the supported range of ±24 hours.

A numeric offset is already a fixed difference from UTC. It does not depend on daylight saving time or a reference instant.

### Formatting options

The `UtcOffsetFormatOptions` interface provides the following configuration:

| Option     | Default         | Description                                          |
| ---------- | --------------- | ---------------------------------------------------- |
| `at`       | Current instant | Reference instant for named time-zone offsets        |
| `timeZone` | `UTC`           | Time zone used when no explicit argument is supplied |

The effective time zone is determined in the following order:

- Explicit time-zone or numeric offset argument.
- The `timeZone` option.
- UTC.

For example:

``` typescript
formatUtcOffset();
// UTC+00:00

formatUtcOffset(undefined, {
  timeZone: "Europe/Berlin",
  at: "2026-12-03T12:00:00Z"
});
// UTC+01:00

formatUtcOffset("Asia/Tokyo", {
  timeZone: "Europe/Berlin",
  at: "2026-12-03T12:00:00Z"
});
// UTC+09:00
```

An explicit time-zone or numeric offset argument takes precedence over the time zone supplied through the options. The `local` policy is supported both as an explicit zone argument and as the `timeZone` option.

### Historical offsets

Historical time-zone offsets were not always expressed in whole minutes. Some regions used local time conventions that included additional seconds.

The library preserves this second-level precision when the runtime's time-zone data provides it.

``` typescript
formatUtcOffset("Europe/Paris", {
  at: "1900-01-01T00:00:00Z"
});
```

A possible result is:

```
UTC+00:09:21
```

Historical results depend on the time-zone data available in the JavaScript runtime.

Applications processing historical timestamps should not assume that every UTC offset consists exclusively of hours and minutes.

### Localized versus technical offsets

Both `formatTimeZone()` and `formatUtcOffset()` can display offset information, but they serve different presentation requirements.

``` typescript
formatTimeZone("Europe/Berlin", {
  locale: "en-GB",
  at: "2026-12-03T12:00:00Z",
  style: "longOffset"
});
// GMT+01:00

formatUtcOffset("Europe/Berlin", {
  at: "2026-12-03T12:00:00Z"
});
// UTC+01:00
```

Use `formatTimeZone()` when the representation should follow localized Intl conventions.

Use `formatUtcOffset()` when a consistent technical representation is required, for example in timestamp details, diagnostic interfaces or time-zone selection lists.

## Daylight saving time

Daylight saving time changes the applicable UTC offset of a time zone during certain periods of the year.

When formatting absolute instants, the library automatically applies the time-zone rules valid at each instant.

Applications do not need to implement daylight saving time calculations manually.

### Spring transition

During the spring transition, the local clock advances and skips a range of clock times.

In Berlin, on March 29, 2026, the clock advances from 02:00 to 03:00.

``` typescript
import {
  formatTime,
  formatUtcOffset
} from "@stuebersystems/graffiti-temporal-kit";

const options = {
  locale: "en-GB",
  timeZone: "Europe/Berlin"
};

formatTime("2026-03-29T00:30:00Z", options);
// 01:30:00

formatTime("2026-03-29T01:30:00Z", options);
// 03:30:00
```

Although the two absolute instants are separated by exactly one elapsed hour, their displayed local clock times differ by two hours.

| UTC instant | Berlin local time | UTC offset |
| ----------- | ----------------- | ---------- |
| 00:30 UTC   | 01:30             | UTC+01:00  |
| 01:30 UTC   | 03:30             | UTC+02:00  |

No absolute instant corresponds to a local clock time within the skipped interval.

### Autumn transition

During the autumn transition, the local clock moves backward and repeats a range of clock times.

In Berlin, on October 25, 2026, the clock moves from 03:00 back to 02:00.

``` typescript
formatTime("2026-10-25T00:30:00Z", options);
// 02:30:00

formatTime("2026-10-25T01:30:00Z", options);
// 02:30:00
```

The two absolute instants represent different moments on the timeline, even though their formatted local clock times are identical.

| UTC instant | Berlin local time | UTC offset |
| ----------- | ----------------- | ---------- |
| 00:30 UTC   | 02:30             | UTC+02:00  |
| 01:30 UTC   | 02:30             | UTC+01:00  |

The UTC offset can be displayed to distinguish these values:

``` typescript
formatUtcOffset("Europe/Berlin", {
  at: "2026-10-25T00:30:00Z"
});
// UTC+02:00

formatUtcOffset("Europe/Berlin", {
  at: "2026-10-25T01:30:00Z"
});
// UTC+01:00
```

This is particularly important when displaying audit records, monitoring events or other timestamps for which ambiguity must be avoided.

### Calendar days and elapsed durations

A local calendar day does not always contain exactly 24 elapsed hours.

During daylight saving time transitions, a calendar day may contain 23 or 25 hours. Other time zones may use different transition lengths.

The library distinguishes between calendar calculations and elapsed-time calculations.

| Operation               | Calculation basis                    |
| ----------------------- | ------------------------------------ |
| Calendar-relative dates | Local calendar days                  |
| Friendly timestamps     | Local calendar-day relationships     |
| Elapsed relative time   | Fixed elapsed durations              |
| Countdown formatting    | Difference between absolute instants |
| Completed age           | Gregorian calendar dates             |

For example, a calendar-relative expression such as `Yesterday` is based on the previous local calendar day, regardless of how many elapsed hours that day contained.

See Relative Time Formatting and Duration Formatting for more information.

### Floating values and daylight saving time

Floating dates and times do not identify absolute instants. Their calendar and clock fields are preserved independently of the configured time zone.

``` typescript
formatTime("02:30", {
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});
// 02:30:00
```

Even a floating date-time that falls within a skipped daylight saving time interval retains its original fields:

``` typescript
formatTime("2026-03-29T02:30", {
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});
// 02:30:00
```

The library does not attempt to resolve this value to an absolute instant.

Converting a floating date-time into an instant requires additional decisions about how to handle nonexistent or ambiguous local times.

Such decisions belong to the application or a dedicated date and time calculation API such as Temporal.

Graffiti.TemporalKit is a formatting library, not a local-time scheduling or disambiguation engine.

## ISO calendar weeks

The `formatCalendarWeek()` function calculates and formats an ISO calendar week together with its associated week-year.

``` typescript
formatCalendarWeek(
  value: DateInput,
  options?: CalendarWeekOptions
): string;
```

ISO calendar weeks follow the rules defined by [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html).

The most important rules are:

- A week begins on Monday and ends on Sunday.
- Week 1 is the week containing January 4.
- Equivalently, week 1 is the week containing the first Thursday of the year.
- An ISO week-year contains either 52 or 53 weeks.

### Basic usage

``` typescript
import { formatCalendarWeek } from "@stuebersystems/graffiti-temporal-kit";

formatCalendarWeek("2026-12-03", {
  locale: "en-GB"
});
// W49 2026
```

Calendar week formatting is useful for timetables, weekly reports, project planning, resource scheduling and school administration.

### Calendar year versus week-year

The ISO week-year does not necessarily match the Gregorian calendar year.

Dates at the beginning of January may belong to the final ISO week of the preceding year. Dates at the end of December may belong to the first ISO week of the following year.

``` typescript
const options = { locale: "en-GB" };

formatCalendarWeek("2021-01-01", options);
// W53 2020

formatCalendarWeek("2021-01-04", options);
// W1 2021

formatCalendarWeek("2024-12-30", options);
// W1 2025
```

Additional examples illustrate the relationship:

| Calendar date | Weekday  | ISO week | ISO week-year |
| ------------- | -------- | -------- | ------------- |
| 2020-12-31    | Thursday | 53       | 2020          |
| 2021-01-01    | Friday   | 53       | 2020          |
| 2021-01-03    | Sunday   | 53       | 2020          |
| 2021-01-04    | Monday   | 1        | 2021          |
| 2024-12-29    | Sunday   | 52       | 2024          |
| 2024-12-30    | Monday   | 1        | 2025          |
| 2026-12-31    | Thursday | 53       | 2026          |

Applications should not combine an ISO week number with the ordinary calendar year. Both values must come from the same ISO week calculation.

### Time-zone awareness

When the input is an absolute instant, the configured time zone determines the local calendar date used for calculating the ISO week.

``` typescript
const instant = "2026-12-06T23:30:00Z";

formatCalendarWeek(instant, {
  locale: "en-GB",
  timeZone: "UTC"
});
// W49 2026

formatCalendarWeek(instant, {
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});
// W50 2026
```

In UTC, the instant belongs to Sunday evening. In Berlin, it already belongs to Monday of the following ISO week.

Floating dates retain their original calendar fields.

### Localized calendar week labels

ISO week numbering remains the same across locales, but the displayed label can be localized.

``` typescript
formatCalendarWeek("2026-12-03", {
  locale: "en-GB"
});
// W49 2026
```

Applications can customize the label and field order using translation composition patterns.

``` typescript
formatCalendarWeek("2026-12-03", {
  locale: "en-GB",
  translations: {
    en: {
      calendarWeekPattern: "{year}, week {week}"
    }
  }
});
// 2026, week 49
```

The supported placeholders are:

| Placeholder | Description              |
| ----------- | ------------------------ |
| `{week}`    | ISO calendar week number |
| `{year}`    | ISO week-year            |

Custom composition patterns affect presentation only. They do not change the underlying ISO week calculation.

See Localization for more information about translation overrides.

## Calendar quarters

The `formatQuarter()` function calculates and formats the Gregorian calendar quarter and its associated year.

``` typescript
formatQuarter(
  value: DateInput,
  options?: QuarterFormatOptions
): string;
```

A Gregorian calendar year is divided into four quarters, each containing three calendar months.

| Quarter | Months                      |
| ------- | --------------------------- |
| Q1      | January, February, March    |
| Q2      | April, May, June            |
| Q3      | July, August, September     |
| Q4      | October, November, December |

### Basic usage

``` typescript
import { formatQuarter } from "@stuebersystems/graffiti-temporal-kit";

const options = { locale: "en-GB" };

formatQuarter("2026-01-15", options);
// Q1 2026

formatQuarter("2026-04-15", options);
// Q2 2026

formatQuarter("2026-07-15", options);
// Q3 2026

formatQuarter("2026-12-03", options);
// Q4 2026
```

Calendar quarters are commonly used in financial reports, business dashboards, statistical summaries and administrative reporting.

### Quarter boundaries

Quarter calculations follow Gregorian calendar-month boundaries rather than fixed elapsed durations.

``` typescript
formatQuarter("2026-03-31", options);
// Q1 2026

formatQuarter("2026-04-01", options);
// Q2 2026

formatQuarter("2026-09-30", options);
// Q3 2026

formatQuarter("2026-10-01", options);
// Q4 2026
```

When an absolute instant is supplied, the configured time zone determines its local calendar date and therefore its quarter.

### Calendar quarters versus fiscal quarters

Some organizations define financial years that do not begin on January 1.

For example, an organization may use a financial year beginning in April.

| Period           | Gregorian quarter | Fiscal quarter starting in April |
| ---------------- | ----------------- | -------------------------------- |
| January–March    | Q1                | Q4                               |
| April–June       | Q2                | Q1                               |
| July–September   | Q3                | Q2                               |
| October–December | Q4                | Q3                               |

The library calculates standard Gregorian calendar quarters. It does not provide configurable fiscal-year boundaries.

Applications requiring fiscal quarters must perform the corresponding calculation separately.

### Localized quarter labels

Quarter labels and their field order can be customized through translation patterns.

``` typescript
formatQuarter("2026-12-03", {
  locale: "en-GB",
  translations: {
    en: {
      quarterPattern: "{year}, quarter {quarter}"
    }
  }
});
// 2026, quarter 4
```

The supported placeholders are:

| Placeholder | Description                |
| ----------- | -------------------------- |
| `{quarter}` | Gregorian calendar quarter |
| `{year}`    | Gregorian calendar year    |

Custom patterns change the presentation but not the quarter calculation.

## Completed age

The `formatAge()` function calculates and formats the number of completed calendar years since a birth date.

``` typescript
formatAge(
  birthDate: DateInput,
  options?: AgeFormatOptions
): string;
```

Age is calculated using Gregorian calendar dates rather than dividing an elapsed duration by an average year length.

This ensures that the age increases on the applicable birthday rather than after a fixed number of elapsed milliseconds.

### Basic usage

``` typescript
import { formatAge } from "@stuebersystems/graffiti-temporal-kit";

const options = {
  locale: "en-GB",
  timeZone: "Europe/Berlin",
  now: "2026-12-03T12:00:00Z"
};

formatAge("2000-12-03", options);
// 26 years

formatAge("2000-12-04", options);
// 25 years

formatAge("2026-12-03", options);
// 0 years
```

The first person has already reached their birthday in the reference year. The second person has not yet reached it.

For birth dates, floating calendar dates are generally the most appropriate input representation.

### Reference instant

The `now` option determines the reference instant used for calculating the age.

If omitted, the current system time is used.

``` typescript
formatAge("2000-12-03", {
  locale: "en-GB"
});
```

Providing an explicit reference instant is useful when calculating ages for a specific reporting date.

For example, a school application may need to display a student's age at the beginning of an academic year:

``` typescript
formatAge("2016-10-15", {
  locale: "en-GB",
  timeZone: "Europe/Berlin",
  now: "2026-09-01T00:00:00+02:00"
});
// 9 years
```

### Formatting options

In addition to shared localization options, `AgeFormatOptions` provides the following configuration:

| Option  | Default         | Description                                    |
| ------- | --------------- | ---------------------------------------------- |
| `now`   | Current instant | Reference instant used for the age calculation |
| `style` | `long`          | Localized display style for the year unit      |

Three display styles are available:

| Style    | Illustrative result |
| -------- | ------------------- |
| `long`   | 26 years            |
| `short`  | 26 yrs              |
| `narrow` | 26y                 |

The precise wording and abbreviations depend on the selected locale and native Intl data.

``` typescript
const options = {
  locale: "en-GB",
  now: "2026-12-03T12:00:00Z"
};

formatAge("2000-12-03", {
  ...options,
  style: "long"
});

formatAge("2000-12-03", {
  ...options,
  style: "short"
});

formatAge("2000-12-03", {
  ...options,
  style: "narrow"
});
```

### Localized age formatting

Age formatting uses native localized unit formatting.

``` typescript
const now = "2026-12-03T12:00:00Z";

formatAge("2000-12-03", {
  locale: "en-GB",
  now
});
// 26 years

formatAge("2000-12-03", {
  locale: "de-DE",
  now
});
// 26 Jahre

formatAge("2000-12-03", {
  locale: "fr-FR",
  now
});
// 26 ans

formatAge("2000-12-03", {
  locale: "es-ES",
  now
});
// 26 años
```

Singular and plural unit forms are handled automatically.

### Leap-day birthdays

Birth dates on February 29 require a convention for years in which February 29 does not exist.

Graffiti.TemporalKit treats March 1 as the anniversary of February 29 in non-leap years.

``` typescript
formatAge("2000-02-29", {
  locale: "en-GB",
  timeZone: "UTC",
  now: "2025-02-28T12:00:00Z"
});
// 24 years

formatAge("2000-02-29", {
  locale: "en-GB",
  timeZone: "UTC",
  now: "2025-03-01T12:00:00Z"
});
// 25 years
```

In leap years, the age increases on February 29 itself.

| Birth date | Reference date | Completed age |
| ---------- | -------------- | ------------- |
| 2000-02-29 | 2024-02-28     | 23 years      |
| 2000-02-29 | 2024-02-29     | 24 years      |
| 2000-02-29 | 2025-02-28     | 24 years      |
| 2000-02-29 | 2025-03-01     | 25 years      |

This convention is an explicit library calculation policy. It is not intended to establish legal age according to the laws of a particular jurisdiction.

Applications dealing with legal eligibility, contractual requirements or statutory age limits should implement their applicable business and legal rules separately.

### Future birth dates

A birth date later than the reference calendar date is invalid.

``` typescript
formatAge("2099-01-01", {
  locale: "en-GB",
  now: "2026-12-03T12:00:00Z"
});
// Throws RangeError
```

The library rejects future birth dates rather than returning negative ages.

## Gregorian calendar calculations and display calendars

Native Intl supports alternative calendar systems for date presentation, including Japanese, Buddhist, Hebrew and Islamic calendars.

However, selecting an alternative display calendar does not change the Gregorian calculation rules used by the library.

The following operations retain their original calendar semantics:

| Operation                         | Calendar basis                                |
| --------------------------------- | --------------------------------------------- |
| ISO calendar weeks                | ISO 8601 week calendar                        |
| Calendar quarters                 | Gregorian calendar months                     |
| Completed age                     | Gregorian calendar dates                      |
| Calendar-relative dates           | Gregorian calendar-day relationships          |
| Friendly timestamp classification | Gregorian calendar-day and year relationships |

This distinction ensures that changing the application's display calendar does not unexpectedly change week numbers, quarter assignments or calculated ages.

See Date and Time Formatting for more information about alternative display calendars.

## Combining time-zone and calendar information

The formatting functions can be combined to provide additional context when presenting dates and times.

For example, an event details view might include its local timestamp, time-zone name and applicable UTC offset.

``` typescript
import {
  formatDateTime,
  formatTimeZone,
  formatUtcOffset,
  formatCalendarWeek
} from "@stuebersystems/graffiti-temporal-kit";

const instant = "2026-12-03T13:30:00Z";
const timeZone = "Europe/Berlin";

const options = {
  locale: "en-GB",
  timeZone
};

const details = {
  dateTime: formatDateTime(instant, options),

  timeZone: formatTimeZone(timeZone, {
    locale: options.locale,
    at: instant
  }),

  utcOffset: formatUtcOffset(timeZone, {
    at: instant
  }),

  calendarWeek: formatCalendarWeek(instant, options)
};
```

An illustrative result is:

| Property       | Value                          |
| -------------- | ------------------------------ |
| `dateTime`     | 3 December 2026, 14:30         |
| `timeZone`     | Central European Standard Time |
| `utcOffset`    | UTC+01:00                      |
| `calendarWeek` | W49 2026                       |

Using the same instant throughout ensures that the displayed time-zone name, UTC offset and calendar information remain consistent.

For applications that repeatedly use the same localization and time-zone configuration, consider creating a reusable configured formatter.

See Configured Formatters.

## Choosing the right formatting function

| Application scenario                      | Recommended function                             |
| ----------------------------------------- | ------------------------------------------------ |
| Time-zone selection list                  | `formatTimeZone()`                               |
| Localized seasonal time-zone name         | `formatTimeZone()` with `style: "long"`          |
| Generic regional time-zone name           | `formatTimeZone()` with `style: "longGeneric"`   |
| Technical UTC offset indicator            | `formatUtcOffset()`                              |
| Distinguishing repeated local clock times | `formatUtcOffset()`                              |
| Weekly timetable heading                  | `formatCalendarWeek()`                           |
| Weekly reporting period                   | `formatCalendarWeek()`                           |
| Quarterly business report                 | `formatQuarter()`                                |
| Statistical reporting period              | `formatQuarter()`                                |
| Student age                               | `formatAge()`                                    |
| Age at a particular reporting date        | `formatAge()` with an explicit reference instant |

Keep original timestamps, time-zone identifiers and calendar dates separately from their formatted representations.

Use the formatting functions to present information to users, while keeping scheduling rules, fiscal calendar definitions, legal eligibility calculations and other application-specific business logic in the application itself.