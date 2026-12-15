Graffiti.TemporalKit provides functions for presenting dates, clock times, date-times and ranges in a localized and consistent way.

The library builds on the native JavaScript `Intl.DateTimeFormat` API and adds input normalization, predefined formatting styles, shared configuration, validation and localized fallback behavior.

All formatting functions return strings. The original input values remain unchanged.

## Formatting individual values

The library provides dedicated functions for different date and time representations.

| Function           | Description                      | Example output         |
| ------------------ | -------------------------------- | ---------------------- |
| `formatDate()`     | Formats a calendar date          | 3 December 2026        |
| `formatTime()`     | Formats a clock time             | 14:30:25               |
| `formatDateTime()` | Formats a combined date and time | 3 December 2026, 14:30 |
| `formatMonth()`    | Formats a month and year         | December 2026          |
| `formatWeekday()`  | Formats a weekday name           | Thursday               |

The following example formats the same absolute instant using different functions:

``` typescript
import {
  formatDate,
  formatTime,
  formatDateTime,
  formatMonth,
  formatWeekday
} from "@stuebersystems/graffiti-temporal-kit";

const value = "2026-12-03T14:30:25Z";

const options = {
  locale: "en-GB",
  timeZone: "UTC"
};

console.log(formatDate(value, options));
// 3 December 2026

console.log(formatTime(value, options));
// 14:30:25

console.log(formatDateTime(value, options));
// 3 December 2026, 14:30

console.log(formatMonth(value, options));
// December 2026

console.log(formatWeekday(value, options));
// Thursday
```

The exact punctuation and spacing may vary slightly depending on the runtime's internationalization data.

### Function signatures

``` typescript
formatDate(value: DateInput, options?: DateFormatOptions): string;

formatTime(value: TimeInput, options?: TimeFormatOptions): string;

formatDateTime(value: DateTimeInput, options?: DateTimeFormatOptions): string;

formatMonth(value: DateInput, options?: DateFormatOptions): string;

formatWeekday(value: DateInput, options?: DateFormatOptions): string;
```

Each function accepts an input value and an optional configuration object.

The input must contain the information required by the selected function. For example, a floating calendar date cannot be passed to `formatDateTime()` because it does not contain clock fields.

See Input Types for supported input representations.

## Localization and time zones

Date and time formatting depends on two independent settings:

- The locale determines how a value is presented, including language, field order, punctuation and numbering conventions.
- The time zone determines the local calendar and clock fields of an absolute instant.

### Selecting a locale

The same calendar date can be presented differently depending on the selected locale:

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

const date = "2026-12-03";

formatDate(date, { locale: "en-GB" });
// 3 December 2026

formatDate(date, { locale: "en-US" });
// December 3, 2026

formatDate(date, { locale: "de-DE" });
// 3. Dezember 2026

formatDate(date, { locale: "fr-FR" });
// 3 décembre 2026
```

The library delegates localized date presentation to native `Intl.DateTimeFormat`. Applications do not need to maintain their own month names, weekday names or date formatting patterns.

### Selecting a time zone

When formatting an absolute instant, the configured time zone determines its displayed local date and time.

``` typescript
import { formatTime } from "@stuebersystems/graffiti-temporal-kit";

const instant = "2026-12-03T14:30:00Z";

formatTime(instant, {
  locale: "en-GB",
  timeZone: "UTC"
});
// 14:30:00

formatTime(instant, {
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});
// 15:30:00

formatTime(instant, {
  locale: "en-GB",
  timeZone: "Asia/Tokyo"
});
// 23:30:00
```

The applicable UTC offset, including daylight saving time, is determined automatically.

UTC is used by default. To explicitly use the runtime's current time zone, set `timeZone: "local"`:

``` typescript
formatTime(instant, {
  locale: "en-GB",
  timeZone: "local"
});
// Depends on the executing environment's current time zone.
```

The local time zone is resolved when formatting, rather than captured when a reusable formatter is created. In a server-side environment, this is the server's time zone, not necessarily the user's time zone. Use an explicit time-zone identifier when a particular location must be represented consistently.

Floating dates, clock times and date-times are not converted between time zones. Their original calendar and clock fields are preserved.

## Display styles

Display styles provide predefined formatting configurations based on native Intl styles.

Four styles are available:

| Style    | Description                                         |
| -------- | --------------------------------------------------- |
| `full`   | The most detailed representation                    |
| `long`   | A descriptive representation                        |
| `medium` | A moderately compact representation                 |
| `short`  | A compact representation suitable for limited space |

The exact representation depends on the selected locale and whether a date or time is being formatted.

### Date styles

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

const date = "2026-12-03";

formatDate(date, { locale: "en-GB", style: "full" });
// Thursday, 3 December 2026

formatDate(date, { locale: "en-GB", style: "long" });
// 3 December 2026

formatDate(date, { locale: "en-GB", style: "medium" });
// 3 Dec 2026

formatDate(date, { locale: "en-GB", style: "short" });
// 03/12/2026
```

The long style is suitable for general-purpose date presentation, while the short style is useful in tables, calendars and other compact interfaces.

### Time styles

``` typescript
import { formatTime } from "@stuebersystems/graffiti-temporal-kit";

const time = "14:30:25";

formatTime(time, { locale: "en-GB", style: "medium" });
// 14:30:25

formatTime(time, { locale: "en-GB", style: "short" });
// 14:30
```

The medium style includes seconds, while the short style normally displays only hours and minutes.

Long and full time styles may include additional time-zone information. They are particularly useful when presenting absolute instants.

### Combined date-time styles

Date and time styles can be configured independently when formatting a combined date-time.

``` typescript
import { formatDateTime } from "@stuebersystems/graffiti-temporal-kit";

const value = "2026-12-03T14:30:25";

formatDateTime(value, {
  locale: "en-GB",
  dateStyle: "long",
  timeStyle: "short"
});
// 3 December 2026, 14:30

formatDateTime(value, {
  locale: "en-GB",
  dateStyle: "medium",
  timeStyle: "medium"
});
// 3 Dec 2026, 14:30:25
```

The `dateStyle` option overrides the shared `style` option for the date portion. The `timeStyle` option controls the time portion independently.

### Default styles

The library provides defaults suitable for general-purpose application interfaces.

| Function                | Default style                |
| ----------------------- | ---------------------------- |
| `formatDate()`          | `long`                       |
| `formatTime()`          | `medium`                     |
| `formatDateTime()`      | `long` date and `short` time |
| `formatDateRange()`     | `long`                       |
| `formatTimeRange()`     | `short`                      |
| `formatDateTimeRange()` | `long` date and `short` time |

These defaults allow applications to format common date and time values without repeatedly specifying the same options.

## Formatting options

The formatting functions accept shared options that control localization and presentation.

| Option            | Description                                              |
| ----------------- | -------------------------------------------------------- |
| `locale`          | A locale identifier or ordered list of preferred locales |
| `timeZone`        | Time-zone identifier or `local` for the runtime zone      |
| `calendar`        | The calendar system used for presentation                |
| `numberingSystem` | The numbering system used for numeric fields             |
| `hourCycle`       | Explicit hour cycle or `locale` for the native convention |
| `style`           | A predefined formatting style                            |
| `dateStyle`       | An explicit date style for combined date-time formatting |
| `timeStyle`       | An explicit time style for combined date-time formatting |
| `intl`            | Granular native `Intl.DateTimeFormat` options            |

Not every option applies to every function. The corresponding TypeScript option interfaces describe the supported configuration.

See Localization for more information about shared localization options.

## Native Intl configuration

Predefined styles are sufficient for most application interfaces. However, some applications require more control over individual calendar or clock fields.

The `intl` option provides access to granular native `Intl.DateTimeFormat` configuration.

### Selecting calendar fields

The following example displays an abbreviated weekday, a numeric day and an abbreviated month without a year:

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

formatDate("2026-12-03", {
  locale: "en-GB",
  intl: {
    weekday: "short",
    day: "numeric",
    month: "short"
  }
});
// Thu, 3 Dec
```

Native Intl determines the appropriate order and punctuation for the selected locale.

Common calendar fields include:

| Field     | Supported values                                |
| --------- | ----------------------------------------------- |
| `weekday` | `long`, `short`, `narrow`                       |
| `era`     | `long`, `short`, `narrow`                       |
| `year`    | `numeric`, `2-digit`                            |
| `month`   | `numeric`, `2-digit`, `long`, `short`, `narrow` |
| `day`     | `numeric`, `2-digit`                            |

### Selecting clock fields

Clock fields can be configured in the same way.

``` typescript
import { formatTime } from "@stuebersystems/graffiti-temporal-kit";

formatTime("14:30:25.123", {
  locale: "en-GB",
  hourCycle: "h23",
  intl: {
    hour: "2-digit",
    minute: "2-digit",
    second: "2-digit",
    fractionalSecondDigits: 3
  }
});
// 14:30:25.123
```

Common clock fields include:

| Field                    | Supported values          |
| ------------------------ | ------------------------- |
| `hour`                   | `numeric`, `2-digit`      |
| `minute`                 | `numeric`, `2-digit`      |
| `second`                 | `numeric`, `2-digit`      |
| `fractionalSecondDigits` | `1`, `2`, `3`             |
| `dayPeriod`              | `long`, `short`, `narrow` |

### Formatting styles versus granular fields

Native Intl distinguishes between predefined styles and explicit field selection.

Use a predefined style when the locale's standard representation is appropriate:

``` typescript
formatDate("2026-12-03", {
  locale: "en-GB",
  style: "long"
});
```

Use granular options when specific calendar or clock fields are required:

``` typescript
formatDate("2026-12-03", {
  locale: "en-GB",
  intl: {
    month: "long",
    day: "numeric"
  }
});
```

Do not combine native date or time styles with incompatible granular field options.

### Reserved configuration properties

Some native Intl properties are controlled through the library's shared formatting options.

The following properties must not be specified inside the `intl` object:

| Property          | Use instead                     |
| ----------------- | ------------------------------- |
| `timeZone`        | Shared `timeZone` option        |
| `calendar`        | Shared `calendar` option        |
| `numberingSystem` | Shared `numberingSystem` option |
| `hourCycle`       | Shared `hourCycle` option       |
| `hour12`          | Shared `hourCycle` option       |

For example, the following configuration is invalid:

``` typescript
formatTime("14:30", {
  intl: {
    hour12: true
  }
});
```

Use the shared `hourCycle` option instead:

``` typescript
formatTime("14:30", {
  locale: "en-US",
  hourCycle: "h12"
});
// 2:30:00 PM
```

This separation ensures that localization conventions remain consistent across the library's formatting functions.

For a complete reference to native formatting fields, see the [Intl.DateTimeFormat documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat).

## Hour cycles

An hour cycle determines how clock hours are represented.

JavaScript Intl supports four hour cycles. The library also supports a `locale` policy that delegates hour-cycle selection to native Intl:

| Hour cycle | Hour range | Midnight | Noon     |
| ---------- | ---------- | -------- | -------- |
| `h11`      | 0–11       | 0:00 AM  | 0:00 PM  |
| `h12`      | 1–12       | 12:00 AM | 12:00 PM |
| `h23`      | 0–23       | 00:00    | 12:00    |
| `h24`      | 1–24       | 24:00    | 12:00    |
| `locale`   | Locale-dependent | Varies | Varies |

The `h12` and `h23` conventions are the most common choices for application interfaces. The library defaults to `h23` even when the locale commonly uses a twelve-hour clock.

``` typescript
import { formatTime } from "@stuebersystems/graffiti-temporal-kit";

formatTime("14:30", {
  locale: "en-GB",
  hourCycle: "h23",
  style: "short"
});
// 14:30

formatTime("14:30", {
  locale: "en-GB",
  hourCycle: "h12",
  style: "short"
});
// 2:30 pm
```

To use the clock convention of the effective locale instead, set `hourCycle: "locale"`:

``` typescript
formatTime("14:30", {
  locale: "en-US",
  hourCycle: "locale",
  style: "short"
});
// 2:30 PM

formatTime("14:30", {
  locale: "de-DE",
  hourCycle: "locale",
  style: "short"
});
// 14:30
```

Native Intl also respects a Unicode hour-cycle extension such as `en-US-u-hc-h23` when this policy is selected. An explicitly configured hour cycle takes precedence over that extension.

The hour cycle changes the displayed representation, not the underlying clock value. It applies to clock-time presentation in date-times, ranges and friendly timestamps as well.

Although `h24` may produce `24:00` as a formatted result, the library does not accept `24:00` as an input clock value.

## Formatting ranges

Date and time ranges are commonly used to present event periods, school terms, working hours, reservations and appointments.

The library provides three dedicated range functions:

| Function                | Description                         | Example output               |
| ----------------------- | ----------------------------------- | ---------------------------- |
| `formatDateRange()`     | A range of calendar dates           | 3–7 December 2026            |
| `formatTimeRange()`     | A range of clock times              | 08:00–16:30                  |
| `formatDateTimeRange()` | A range of combined dates and times | 3 December 2026, 08:00–16:30 |

Range functions accept two input values and an optional formatting configuration.

### Function signatures

``` typescript
formatDateRange(
  start: DateInput,
  end: DateInput,
  options?: DateFormatOptions
): string;

formatTimeRange(
  start: TimeInput,
  end: TimeInput,
  options?: TimeFormatOptions
): string;

formatDateTimeRange(
  start: DateTimeInput,
  end: DateTimeInput,
  options?: DateTimeFormatOptions
): string;
```

Each range function supports the same formatting options as its single-value counterpart.

### Date ranges

``` typescript
import { formatDateRange } from "@stuebersystems/graffiti-temporal-kit";

formatDateRange("2026-12-03", "2026-12-07", {
  locale: "en-GB"
});
// 3–7 December 2026
```

When both endpoints belong to the same month and year, native Intl can omit repeated calendar fields.

Ranges spanning different months or years include the additional information necessary to distinguish their endpoints.

``` typescript
formatDateRange("2026-12-28", "2027-01-03", {
  locale: "en-GB"
});
// 28 December 2026 – 3 January 2027
```

### Clock ranges

``` typescript
import { formatTimeRange } from "@stuebersystems/graffiti-temporal-kit";

formatTimeRange("08:00", "16:30", {
  locale: "en-GB"
});
// 08:00–16:30
```

Clock ranges default to the short time style, making them suitable for schedules, timetables and opening hours.

To include seconds, select the medium style:

``` typescript
formatTimeRange("08:00:15", "16:30:45", {
  locale: "en-GB",
  style: "medium"
});
// 08:00:15–16:30:45
```

### Date-time ranges

``` typescript
import { formatDateTimeRange } from "@stuebersystems/graffiti-temporal-kit";

formatDateTimeRange(
  "2026-12-03T08:00",
  "2026-12-03T16:30",
  { locale: "en-GB" }
);
// 3 December 2026, 08:00–16:30
```

When both endpoints belong to the same calendar date, native Intl can display the date only once.

A range spanning multiple calendar dates includes both dates:

``` typescript
formatDateTimeRange(
  "2026-12-03T08:00",
  "2026-12-04T16:30",
  { locale: "en-GB" }
);
```

The exact range compression, spacing and punctuation are determined by the runtime's internationalization data.

### Overnight ranges

Standalone clock ranges support intervals that cross midnight.

``` typescript
formatTimeRange("22:00", "02:00", {
  locale: "en-GB"
});
// 22:00–02:00
```

Because the endpoints contain no calendar dates, an end clock earlier than the start clock is interpreted as belonging to the following day.

This convention is useful for opening hours, night shifts and recurring schedules.

When calendar dates are present, the endpoints must explicitly describe the chronological interval:

``` typescript
formatDateTimeRange(
  "2026-12-03T22:00",
  "2026-12-04T02:00",
  { locale: "en-GB" }
);
```

An explicitly dated range ending before its start is invalid.

### Range validation

Range endpoints must belong to compatible input categories.

| Start value         | End value           | Valid |
| ------------------- | ------------------- | ----- |
| Floating date       | Floating date       | Yes   |
| Floating clock time | Floating clock time | Yes   |
| Floating date-time  | Floating date-time  | Yes   |
| Absolute instant    | Absolute instant    | Yes   |
| Floating date       | Absolute instant    | No    |
| Floating date-time  | Absolute instant    | No    |

Absolute and floating values must not be mixed because they describe different temporal concepts.

For example, the following range is invalid:

``` typescript
formatDateRange(
  "2026-12-03",
  "2026-12-07T12:00:00Z"
);
```

The first endpoint represents a floating calendar date, while the second represents an absolute instant.

Except for standalone overnight clock ranges, the end value must not precede the start value.

### Native range formatting and fallback

When available, the library uses `Intl.DateTimeFormat.formatRange()` to produce localized ranges.

Native range formatting can compress shared calendar and clock fields. For example:

``` 
3–7 December 2026
```

If native range formatting is unavailable, the library formats both endpoints independently and combines them using a localized separator or composition pattern:

```
3 December 2026 – 7 December 2026
```

Applications can customize the fallback representation through the `rangePattern` translation option:

``` typescript
formatDateRange("2026-12-03", "2026-12-07", {
  locale: "en-GB",
  translations: {
    en: {
      rangePattern: "{start} to {end}"
    }
  }
});
```

When the fallback is used, the result is:

```
3 December 2026 to 7 December 2026
```

The custom pattern controls fallback composition. It does not replace native Intl range compression when that functionality is available.

See Runtime Compatibility for more information about native API availability and fallbacks.

## Display calendars

A calendar system defines how calendar dates are represented, including years, months, days and eras.

The library uses Gregorian or ISO calendar fields for input interpretation and internal calendar calculations. However, native Intl supports alternative calendar systems for presentation.

Common examples include:

| Calendar identifier | Calendar system            |
| ------------------- | -------------------------- |
| `gregory`           | Gregorian calendar         |
| `iso8601`           | ISO calendar               |
| `japanese`          | Japanese imperial calendar |
| `buddhist`          | Buddhist calendar          |
| `hebrew`            | Hebrew calendar            |
| `islamic`           | Islamic calendar           |
| `persian`           | Persian calendar           |
| `indian`            | Indian national calendar   |

For example, December 3, 2026 belongs to year 8 of the Japanese Reiwa era:

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

formatDate("2026-12-03", {
  locale: "ja-JP",
  calendar: "japanese"
});
// Japanese calendar representation
```

The same Gregorian input date can also be presented using the Buddhist calendar:

``` typescript
formatDate("2026-12-03", {
  locale: "th-TH",
  calendar: "buddhist"
});
// Thai Buddhist calendar representation
```

Selecting a display calendar does not change the original input value or the Gregorian semantics of internal ISO week, quarter and age calculations.

Available calendar systems depend on the runtime's Intl implementation.

## Numbering systems

A numbering system determines which digits are used to represent numeric values.

By default, native Intl selects the numbering system associated with the configured locale.

Applications can override this selection independently of the display language.

| Numbering system | Example digits |
| ---------------- | -------------- |
| `latn`           | 0123456789     |
| `arab`           | ٠١٢٣٤٥٦٧٨٩     |
| `arabext`        | ۰۱۲۳۴۵۶۷۸۹     |
| `deva`           | ०१२३४५६७८९     |
| `thai`           | ๐๑๒๓๔๕๖๗๘๙     |

For example, an Arabic-language interface may use either Arabic-Indic or Latin digits:

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

formatDate("2026-12-03", {
  locale: "ar-EG",
  numberingSystem: "arab"
});
// Arabic date with Arabic-Indic digits

formatDate("2026-12-03", {
  locale: "ar-EG",
  numberingSystem: "latn"
});
// Arabic date with Latin digits
```

The numbering system changes numeric presentation without changing the language, calendar date or underlying numeric values.

Applications remain responsible for configuring the appropriate text direction through HTML `lang` and `dir` attributes.

## Choosing the right formatting function

The appropriate formatting function depends on the information that the application needs to communicate.

| Application scenario       | Recommended function    |
| -------------------------- | ----------------------- |
| Student's date of birth    | `formatDate()`          |
| Beginning of a school term | `formatDate()`          |
| Lesson start time          | `formatTime()`          |
| Record creation timestamp  | `formatDateTime()`      |
| Monthly report heading     | `formatMonth()`         |
| Timetable column heading   | `formatWeekday()`       |
| School holiday period      | `formatDateRange()`     |
| Daily opening hours        | `formatTimeRange()`     |
| Overnight working hours    | `formatTimeRange()`     |
| Multi-day appointment      | `formatDateTimeRange()` |

Use predefined styles for ordinary application interfaces and granular Intl options when particular fields are required.

For applications that repeatedly use the same locale, time zone and formatting conventions, consider creating a reusable configured formatter instead of passing the same options to every function.

See Configured Formatters for more information.