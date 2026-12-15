Graffiti.TemporalKit provides three complementary functions for presenting dates and times in relation to a reference instant.

Rather than displaying an absolute timestamp such as `3 December 2026, 14:30`, relative formatting produces more context-sensitive representations such as `5 minutes ago`, `Yesterday` or `Tuesday, 14:30`.

| Function               | Description                                                   | Example output   |
| ---------------------- | ------------------------------------------------------------- | ---------------- |
| `formatRelativeTime()` | Describes the elapsed time between two instants               | 5 minutes ago    |
| `formatRelativeDate()` | Describes a date relative to the current calendar day         | Yesterday        |
| `formatFriendlyTime()` | Selects a compact, context-sensitive timestamp representation | Yesterday, 14:30 |

These functions address different requirements. Elapsed relative time measures a duration, calendar-relative formatting compares calendar dates, and friendly timestamps combine calendar context with a localized clock time.

## Reference instant

All three functions accept an optional `now` parameter that defines the reference instant.

If no reference instant is provided, the current system time is used.

``` typescript
import { formatRelativeTime } from "@stuebersystems/graffiti-temporal-kit";

const createdAt = "2026-12-03T09:55:00Z";

formatRelativeTime(createdAt, {
  locale: "en-GB"
});
```

The result depends on when the function is called.

Providing an explicit reference instant makes the result deterministic:

``` typescript
formatRelativeTime(createdAt, {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z"
});
// 5 minutes ago
```

Explicit reference instants are particularly useful for automated tests, historical reports and applications that need to format several timestamps against the same reference time.

The `now` option accepts any supported `InstantInput` representation, including JavaScript Date objects, absolute ISO timestamps, numeric timestamps and compatible Temporal objects.

See Input Types for supported representations.

## Elapsed relative time

The `formatRelativeTime()` function describes how much time has elapsed since a target instant or how much time remains until it.

``` typescript
formatRelativeTime(
  value: InstantInput,
  options?: RelativeTimeOptions
): string;
```

The function calculates the difference between the target and reference instants and selects an appropriate localized representation.

``` typescript
import { formatRelativeTime } from "@stuebersystems/graffiti-temporal-kit";

const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z"
};

formatRelativeTime("2026-12-03T09:55:00Z", options);
// 5 minutes ago

formatRelativeTime("2026-12-03T10:05:00Z", options);
// in 5 minutes

formatRelativeTime("2026-12-03T08:00:00Z", options);
// 2 hours ago

formatRelativeTime("2026-12-05T10:00:00Z", options);
// in 2 days
```

The library automatically handles past and future expressions using native `Intl.RelativeTimeFormat`.

### Formatting options

In addition to shared localization options, `RelativeTimeOptions` provides the following configuration:

| Option             | Default            | Description                                              |
| ------------------ | ------------------ | -------------------------------------------------------- |
| `now`              | Current instant    | Reference instant                                        |
| `unit`             | `auto`             | Automatically selected or explicitly specified time unit |
| `largestUnit`      | `year`             | Largest unit allowed during automatic unit selection      |
| `numeric`          | `always`           | Controls numeric or natural-language expressions         |
| `style`            | `long`             | Controls the verbosity of the representation             |
| `rounding`         | `round`            | Determines how fractional unit values are rounded        |
| `thresholds`       | Default thresholds | Customizes automatic unit selection                      |
| `justNowThreshold` | `0`                | Enables special expressions near the reference instant   |

Shared options such as `locale`, `timeZone`, `numberingSystem` and `translations` are described in Localization.

### Localization

Relative-time expressions follow the grammatical conventions of the selected locale.

``` typescript
const target = "2026-12-03T09:55:00Z";
const now = "2026-12-03T10:00:00Z";

formatRelativeTime(target, { locale: "en-GB", now });
// 5 minutes ago

formatRelativeTime(target, { locale: "de-DE", now });
// vor 5 Minuten

formatRelativeTime(target, { locale: "fr-FR", now });
// il y a 5 minutes

formatRelativeTime(target, { locale: "es-ES", now });
// hace 5 minutos
```

The library delegates ordinary relative-time expressions to native Intl. Applications do not need to implement their own pluralization, grammatical rules or language-specific word order.

## Relative-time units

Relative time can be expressed using the following units:

| Unit     | Interpretation              |
| -------- | --------------------------- |
| `second` | Seconds                     |
| `minute` | Minutes                     |
| `hour`   | Hours                       |
| `day`    | Fixed 24-hour periods       |
| `week`   | Fixed seven-day periods     |
| `month`  | Average Gregorian months    |
| `year`   | Average Gregorian years     |
| `auto`   | Automatically selected unit |

### Automatic unit selection

By default, the library selects a unit based on the magnitude of the elapsed duration.

``` typescript
const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z"
};

formatRelativeTime("2026-12-03T09:59:50Z", options);
// 10 seconds ago

formatRelativeTime("2026-12-03T09:55:00Z", options);
// 5 minutes ago

formatRelativeTime("2026-12-03T08:00:00Z", options);
// 2 hours ago

formatRelativeTime("2026-12-01T10:00:00Z", options);
// 2 days ago
```

Automatic unit selection is particularly useful in activity feeds, messaging interfaces, notifications and dashboards.

### Limiting automatic unit selection

The `largestUnit` option limits how far automatic selection can progress toward larger units. It is useful when an application should continue displaying elapsed days rather than switching to weeks, months or years.

``` typescript
const options = {
  locale: "en-GB",
  now: "2026-12-15T10:00:00Z",
  largestUnit: "day"
} as const;

formatRelativeTime("2026-12-15T09:59:50Z", options);
// 10 seconds ago

formatRelativeTime("2026-12-15T08:00:00Z", options);
// 2 hours ago

formatRelativeTime("2026-12-01T10:00:00Z", options);
// 14 days ago

formatRelativeTime("2026-12-29T10:00:00Z", options);
// in 14 days
```

The same thresholds and rounding strategy still apply to permitted units. Unlike a fixed `unit: "day"`, the cap does not force shorter differences to be expressed in days.

The supported values are `second`, `minute`, `hour`, `day`, `week`, `month` and `year`. They use singular names. The default `year` retains the ordinary uncapped behavior, and `second` prevents all transitions to larger units.

An invalid `largestUnit` is rejected with a `RangeError` during automatic unit selection. This option applies only to elapsed relative time, not to calendar-relative dates or friendly timestamps.

### Explicit unit selection

Applications can override automatic unit selection when a particular unit is required.

``` typescript
const target = "2026-12-03T08:00:00Z";

const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z"
};

formatRelativeTime(target, {
  ...options,
  unit: "hour"
});
// 2 hours ago

formatRelativeTime(target, {
  ...options,
  unit: "minute"
});
// 120 minutes ago

formatRelativeTime(target, {
  ...options,
  unit: "second"
});
// 7200 seconds ago (locale-specific number grouping may apply)
```

Explicit unit selection is useful when several values need to be displayed using a consistent unit, for example in monitoring dashboards or report columns.

An explicit unit always takes precedence over `largestUnit`:

``` typescript
formatRelativeTime("2026-12-01T10:00:00Z", {
  locale: "en-GB",
  now: "2026-12-15T10:00:00Z",
  unit: "week",
  largestUnit: "day"
});
// 2 weeks ago
```

### Elapsed time versus calendar arithmetic

Relative-time units are based on elapsed durations rather than calendar arithmetic.

A day represents exactly 24 hours, a week represents seven days, and months and years are calculated using average Gregorian lengths.

| Unit   | Calculation basis  |
| ------ | ------------------ |
| Second | 1,000 milliseconds |
| Minute | 60 seconds         |
| Hour   | 60 minutes         |
| Day    | 24 hours           |
| Week   | 7 days             |
| Month  | 30.436875 days     |
| Year   | 365.2425 days      |

Calendar months and years have variable lengths. Consequently, an elapsed relative-time expression such as `1 month ago` does not necessarily mean that the target belongs to the previous calendar month.

For calendar-day comparisons, use `formatRelativeDate()` instead.

## Automatic thresholds

Automatic unit selection uses configurable thresholds that determine when the formatter switches from one unit to the next.

The default thresholds are:

| Transition         | Threshold                   |
| ------------------ | --------------------------- |
| Seconds to minutes | 45 seconds                  |
| Minutes to hours   | 45 minutes                  |
| Hours to days      | 22 hours                    |
| Days to weeks      | 7 days                      |
| Weeks to months    | 4 weeks                     |
| Months to years    | 12 average Gregorian months |

The next unit is selected when the absolute elapsed duration reaches the corresponding threshold.

For example, an elapsed duration of 44 seconds is expressed in seconds, while an elapsed duration of 45 seconds is expressed in minutes.

``` typescript
const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z"
};

formatRelativeTime("2026-12-03T09:59:16Z", options);
// 44 seconds ago

formatRelativeTime("2026-12-03T09:59:15Z", options);
// 1 minute ago
```

These thresholds are presentation conventions. They make relative-time expressions more natural without changing the underlying elapsed duration.

### Custom thresholds

Applications can customize individual thresholds using the `thresholds` option.

``` typescript
formatRelativeTime("2026-12-03T09:59:16Z", {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z",
  thresholds: {
    seconds: 40
  }
});
// 1 minute ago
```

Only the specified thresholds are overridden. All remaining thresholds retain their default values.

The following configuration properties are available:

| Property  | Default | Unit                     |
| --------- | ------- | ------------------------ |
| `seconds` | `45`    | Seconds                  |
| `minutes` | `45`    | Minutes                  |
| `hours`   | `22`    | Hours                    |
| `days`    | `7`     | Days                     |
| `weeks`   | `4`     | Weeks                    |
| `months`  | `12`    | Average Gregorian months |

Threshold values must be positive and finite. After converting them into elapsed-time boundaries, each boundary must be greater than the preceding boundary.

Invalid threshold configurations are rejected with a `RangeError`.

Custom thresholds affect automatic unit selection only. They do not change the duration represented by individual units.

When `largestUnit` is configured, only transitions up to that unit are used. The complete automatic threshold configuration must still be valid, including thresholds above the selected limit.

## Rounding

When an elapsed duration does not correspond to a whole number of the selected unit, the library applies a rounding strategy.

Four strategies are supported:

| Strategy | Description                        |
| -------- | ---------------------------------- |
| `round`  | Rounds to the nearest integer      |
| `floor`  | Rounds the absolute magnitude down |
| `ceil`   | Rounds the absolute magnitude up   |
| `trunc`  | Removes the fractional portion     |

The default strategy is `round`.

Consider an elapsed duration of four minutes and thirty seconds:

``` typescript
const target = "2026-12-03T09:55:30Z";

const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z",
  unit: "minute"
} as const;

formatRelativeTime(target, {
  ...options,
  rounding: "round"
});
// 5 minutes ago

formatRelativeTime(target, {
  ...options,
  rounding: "floor"
});
// 4 minutes ago

formatRelativeTime(target, {
  ...options,
  rounding: "ceil"
});
// 5 minutes ago

formatRelativeTime(target, {
  ...options,
  rounding: "trunc"
});
// 4 minutes ago
```

### Symmetric rounding

Rounding operates on the absolute elapsed magnitude before restoring the past or future sign.

This ensures consistent behavior for equally distant past and future targets.

| Strategy | 4.5 minutes in the past | 4.5 minutes in the future |
| -------- | ----------------------- | ------------------------- |
| `round`  | 5 minutes ago           | in 5 minutes              |
| `floor`  | 4 minutes ago           | in 4 minutes              |
| `ceil`   | 5 minutes ago           | in 5 minutes              |
| `trunc`  | 4 minutes ago           | in 4 minutes              |

Because rounding operates on a nonnegative magnitude, `floor` and `trunc` produce equivalent results.

Use the default rounding strategy for general-purpose relative-time presentation. Select another strategy when your application needs a particular interpretation of partially elapsed units.

## Display styles

Relative-time formatting supports three native Intl display styles.

| Style    | Illustrative result |
| -------- | ------------------- |
| `long`   | 5 minutes ago       |
| `short`  | 5 min. ago          |
| `narrow` | 5m ago              |

``` typescript
const target = "2026-12-03T09:55:00Z";

const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z"
};

formatRelativeTime(target, {
  ...options,
  style: "long"
});

formatRelativeTime(target, {
  ...options,
  style: "short"
});

formatRelativeTime(target, {
  ...options,
  style: "narrow"
});
```

The exact abbreviations, punctuation and spacing depend on the selected locale and the runtime's internationalization data.

Long formatting is suitable for general-purpose interfaces. Short and narrow formatting are useful in compact tables, activity timelines, notification lists and mobile interfaces.

## Numeric and natural-language expressions

The `numeric` option controls whether native Intl should prefer numeric expressions or natural-language alternatives.

| Mode     | Description                                           |
| -------- | ----------------------------------------------------- |
| `always` | Always uses numeric relative-time expressions         |
| `auto`   | Allows natural-language expressions where appropriate |

For example:

``` typescript
const options = {
  locale: "en-GB",
  timeZone: "UTC",
  now: "2026-12-03T10:00:00Z",
  unit: "day"
} as const;

formatRelativeTime("2026-12-02T10:00:00Z", {
  ...options,
  numeric: "always"
});
// 1 day ago

formatRelativeTime("2026-12-02T10:00:00Z", {
  ...options,
  numeric: "auto"
});
// yesterday
```

### Calendar-day safeguards

Elapsed time and calendar-day relationships are not always equivalent.

For example, two timestamps may be separated by 23 hours while still belonging to the same calendar day. Conversely, timestamps separated by only a few minutes may belong to different calendar days.

The library guards natural day expressions against misleading calendar relationships.

``` typescript
formatRelativeTime("2026-12-03T00:30:00+01:00", {
  locale: "en-GB",
  timeZone: "Europe/Berlin",
  now: "2026-12-03T23:30:00+01:00",
  unit: "day",
  numeric: "auto"
});
// 1 day ago
```

Although the elapsed duration rounds to one day, the target does not belong to yesterday.

When the calendar-day relationship does not match the natural-language expression, the library uses numeric wording instead.

Use `formatRelativeDate()` when the local calendar date itself is the relevant information.

## Near-now expressions

Applications frequently need special labels for events that have just occurred or are about to occur.

Graffiti.TemporalKit supports two additional expressions:

| Temporal relationship  | English label |
| ---------------------- | ------------- |
| Present or recent past | Just now      |
| Immediate future       | In a moment   |

These expressions are provided through the library's translation catalogs rather than through ordinary native relative-time formatting.

The feature is disabled by default.

### Enabling near-now formatting

Set `numeric` to `auto` and provide a positive `justNowThreshold`.

The threshold is expressed in seconds.

``` typescript
const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z",
  numeric: "auto",
  justNowThreshold: 5
} as const;

formatRelativeTime("2026-12-03T09:59:56Z", options);
// Just now

formatRelativeTime("2026-12-03T10:00:00Z", options);
// Just now

formatRelativeTime("2026-12-03T10:00:04Z", options);
// In a moment
```

Near-now formatting applies to automatic unit selection or explicit second-unit formatting.

### Near-now boundaries

The near-now window is symmetric around the reference instant and excludes its exact boundary.

For a threshold of five seconds:

| Difference from reference instant | Result        |
| --------------------------------- | ------------- |
| 6 seconds in the past             | 6 seconds ago |
| 5 seconds in the past             | 5 seconds ago |
| 4 seconds in the past             | Just now      |
| Exactly now                       | Just now      |
| 4 seconds in the future           | In a moment   |
| 5 seconds in the future           | in 5 seconds  |
| 6 seconds in the future           | in 6 seconds  |

Setting `numeric` to `always` disables these special expressions, even when a positive threshold is configured.

### Customizing near-now labels

Applications can override the default labels through custom translations.

``` typescript
formatRelativeTime("2026-12-03T09:59:58Z", {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z",
  numeric: "auto",
  justNowThreshold: 5,
  translations: {
    en: {
      justNow: "A moment ago",
      inAMoment: "Very soon"
    }
  }
});
// A moment ago
```

See Localization for more information about translation catalogs and application-provided overrides.

## Calendar-relative dates

The `formatRelativeDate()` function describes a date in relation to the reference calendar day.

``` typescript
formatRelativeDate(
  value: DateInput,
  options?: RelativeDateOptions
): string;
```

Unlike elapsed relative-time formatting, this function compares local calendar dates rather than fixed 24-hour intervals.

Three special labels are available:

| Calendar relationship  | English label |
| ---------------------- | ------------- |
| Previous calendar day  | Yesterday     |
| Current calendar day   | Today         |
| Following calendar day | Tomorrow      |

Dates outside these three categories are formatted using ordinary localized date formatting.

### Basic usage

``` typescript
import { formatRelativeDate } from "@stuebersystems/graffiti-temporal-kit";

const options = {
  locale: "en-GB",
  timeZone: "Europe/Berlin",
  now: "2026-12-03T10:00:00+01:00"
};

formatRelativeDate("2026-12-02", options);
// Yesterday

formatRelativeDate("2026-12-03", options);
// Today

formatRelativeDate("2026-12-04", options);
// Tomorrow

formatRelativeDate("2026-12-10", options);
// 10 December 2026
```

The function accepts absolute instants, floating dates and floating date-times.

This makes it suitable for calendar views, appointment lists, due dates and other interfaces where the calendar-day relationship matters more than the elapsed duration.

### Calendar-day boundaries

Consider two absolute timestamps separated by only 15 minutes:

``` typescript
const options = {
  locale: "en-GB",
  timeZone: "Europe/Berlin",
  now: "2026-12-03T00:10:00+01:00"
};

formatRelativeTime("2026-12-02T23:55:00+01:00", options);
// 15 minutes ago

formatRelativeDate("2026-12-02T23:55:00+01:00", options);
// Yesterday
```

Both results are correct, but communicate different information.

The first describes the elapsed duration. The second describes the calendar-day relationship.

### Time-zone awareness

Calendar-day relationships depend on the configured time zone when absolute instants are used.

``` typescript
const target = "2026-12-02T23:30:00Z";
const now = "2026-12-03T01:00:00Z";

formatRelativeDate(target, {
  locale: "en-GB",
  timeZone: "UTC",
  now
});
// Yesterday

formatRelativeDate(target, {
  locale: "en-GB",
  timeZone: "Europe/Berlin",
  now
});
// Today
```

In Berlin, both absolute instants belong to December 3. In UTC, they belong to different calendar dates.

The library also accounts for daylight saving time transitions, during which a local calendar day may contain 23 or 25 elapsed hours. Use `timeZone: "local"` to compare calendar dates in the executing environment's current time zone.

### Formatting distant dates

`RelativeDateOptions` extends `DateFormatOptions` with the additional `now` option.

This allows applications to control the presentation of dates that do not receive a special relative-day label.

``` typescript
formatRelativeDate("2026-12-15", {
  locale: "en-GB",
  timeZone: "UTC",
  now: "2026-12-03T10:00:00Z",
  style: "medium"
});
// 15 Dec 2026
```

See Date and Time Formatting for available date styles and native Intl configuration.

## Friendly timestamps

The `formatFriendlyTime()` function selects a compact and context-sensitive representation of an absolute instant.

``` typescript
formatFriendlyTime(
  value: InstantInput,
  options?: FriendlyTimeOptions
): string;
```

Friendly timestamps are particularly useful in applications that display many event timestamps, such as:

- Messaging applications.
- Notification lists.
- Activity feeds.
- Email applications.
- Document histories.
- Dashboard event timelines.

Recent timestamps require less calendar information because their context is already familiar to the user. More distant timestamps require additional information to remain understandable.

### Representation rules

The library selects a representation according to the difference between the target and reference calendar dates.

| Target calendar date                            | Representation                        | Example            |
| ----------------------------------------------- | ------------------------------------- | ------------------ |
| Today                                           | Clock time                            | 14:30              |
| Yesterday                                       | Translated day label and clock time   | Yesterday, 14:30   |
| Tomorrow                                        | Translated day label and clock time   | Tomorrow, 14:30    |
| Within the weekday window                       | Weekday name and clock time           | Tuesday, 09:15     |
| Outside the weekday window, same Gregorian year | Abbreviated month, day and clock time | 15 Nov, 09:15      |
| Another Gregorian year                          | Date including year and clock time    | 15 Dec 2025, 09:15 |

The exact presentation depends on the selected locale and translation configuration.

### Basic usage

``` typescript
import { formatFriendlyTime } from "@stuebersystems/graffiti-temporal-kit";

const options = {
  locale: "en-GB",
  timeZone: "UTC",
  now: "2026-12-03T10:00:00Z"
};

formatFriendlyTime("2026-12-03T14:30:00Z", options);
// 14:30

formatFriendlyTime("2026-12-02T14:30:00Z", options);
// Yesterday, 14:30

formatFriendlyTime("2026-12-04T14:30:00Z", options);
// Tomorrow, 14:30

formatFriendlyTime("2026-12-01T09:15:00Z", options);
// Tuesday, 09:15

formatFriendlyTime("2026-11-15T09:15:00Z", options);
// 15 Nov, 09:15

formatFriendlyTime("2025-12-15T09:15:00Z", options);
// 15 Dec 2025, 09:15
```

Applications do not need to implement separate presentation rules for recent and historical timestamps.

### Formatting options

In addition to shared localization options, `FriendlyTimeOptions` provides the following configuration:

| Option              | Default         | Description                                    |
| ------------------- | --------------- | ---------------------------------------------- |
| `now`               | Current instant | Reference instant                              |
| `weekdayWindowDays` | `7`             | Calendar-day window for weekday names          |
| `timeStyle`         | `short`         | Clock-time formatting style                    |
| `dateStyle`         | `medium`        | Date style for dates in another Gregorian year |

### Weekday window

The `weekdayWindowDays` option determines when nearby dates are presented using their weekday names.

The default value is seven calendar days.

After handling today, yesterday and tomorrow, weekday formatting is used when the absolute calendar-day difference is strictly smaller than the configured window.

For example, with a window of seven days:

| Calendar-day difference | Representation         |
| ----------------------- | ---------------------- |
| 0 days                  | Clock time only        |
| 1 day                   | Yesterday or Tomorrow  |
| 2–6 days                | Weekday and clock time |
| 7 or more days          | Date and clock time    |

The window can be customized:

``` typescript
formatFriendlyTime("2026-12-01T09:15:00Z", {
  locale: "en-GB",
  timeZone: "UTC",
  now: "2026-12-03T10:00:00Z",
  weekdayWindowDays: 3
});
// Tuesday, 09:15
```

Reducing the window to two days prevents ordinary weekday formatting because today and the adjacent days are already handled separately.

The supported range is 2 through 31 calendar days. Values must be integers.

### Clock-time style

Friendly timestamps use the short time style by default.

Applications can include seconds by selecting the medium style.

``` typescript
formatFriendlyTime("2026-12-02T14:30:25Z", {
  locale: "en-GB",
  timeZone: "UTC",
  now: "2026-12-03T10:00:00Z",
  timeStyle: "medium"
});
// Yesterday, 14:30:25
```

### Date style

The `dateStyle` option controls the presentation of dates belonging to another Gregorian year.

``` typescript
formatFriendlyTime("2025-12-15T09:15:00Z", {
  locale: "en-GB",
  timeZone: "UTC",
  now: "2026-12-03T10:00:00Z",
  dateStyle: "long"
});
// 15 December 2025, 09:15
```

More distant dates within the current Gregorian year use an abbreviated month and numeric day without displaying the year.

### Localized composition

Friendly timestamps combine translated calendar labels with native localized date and time representations.

``` typescript
const target = "2026-12-02T14:30:00Z";

const options = {
  timeZone: "UTC",
  now: "2026-12-03T10:00:00Z"
};

formatFriendlyTime(target, {
  ...options,
  locale: "en-GB"
});
// Yesterday, 14:30

formatFriendlyTime(target, {
  ...options,
  locale: "de-DE"
});
// Gestern, 14:30

formatFriendlyTime(target, {
  ...options,
  locale: "fr-FR"
});
// Hier, 14:30
```

Date labels, separators and composition patterns can be customized through application-provided translations.

``` typescript
formatFriendlyTime(target, {
  ...options,
  locale: "en-GB",
  translations: {
    en: {
      dateTimePattern: "{date} at {time}"
    }
  }
});
// Yesterday at 14:30
```

Composition patterns allow applications to control not only the connecting text but also the order of the date and time components.

See Localization for more information.

## Updating relative timestamps

Unlike ordinary date and time representations, relative and friendly timestamps may change even when their underlying input value remains unchanged.

For example, a notification may initially display:

```
Just now
```

Later, the same notification may display:

```
5 minutes ago
```

A friendly timestamp may display only its clock time during the current calendar day and change to a representation containing `Yesterday` after local midnight.

Applications are responsible for updating these representations.

Instead of repeatedly formatting every timestamp at fixed intervals, applications can use `getNextRefreshAt()` to determine the next relevant refresh instant.

``` typescript
import {
  formatRelativeTime,
  getNextRefreshAt
} from "@stuebersystems/graffiti-temporal-kit";

const target = "2026-12-03T09:55:00Z";

const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z"
};

const label = formatRelativeTime(target, options);
const refreshAt = getNextRefreshAt(target, options);

console.log(label);
// 5 minutes ago

console.log(refreshAt?.toISOString());
// 2026-12-03T10:00:30.000Z
```

The refresh function performs a calculation. It does not create timers, modify application state or update the user interface. Pass the same relative-time configuration, including `largestUnit`, thresholds and rounding, to both formatting and refresh calculation.

See Refresh Scheduling for more information about scheduling efficient timestamp updates.

## Choosing the right formatting function

The appropriate function depends on the temporal information that the application needs to communicate.

| Application scenario                   | Recommended function   |
| -------------------------------------- | ---------------------- |
| Time since a notification arrived      | `formatRelativeTime()` |
| Time remaining until an event          | `formatRelativeTime()` |
| Last successful server synchronization | `formatRelativeTime()` |
| Recent activity with a near-now label  | `formatRelativeTime()` |
| Assignment due date                    | `formatRelativeDate()` |
| Student attendance date                | `formatRelativeDate()` |
| Upcoming appointment date              | `formatRelativeDate()` |
| Chat message timestamp                 | `formatFriendlyTime()` |
| Email message timestamp                | `formatFriendlyTime()` |
| Document modification timestamp        | `formatFriendlyTime()` |
| Exact deadline or audit timestamp      | `formatDateTime()`     |
| Remaining time displayed as a duration | `formatCountdown()`    |

Relative and friendly timestamps are intended for convenient presentation rather than precise timestamp exchange.

For important deadlines, audit records or other situations where precision matters, consider displaying a friendly representation together with an accessible absolute timestamp, for example in a tooltip or details view.

Always retain the original date or timestamp in the application data model. Generate relative and friendly representations when displaying the value rather than storing them as persistent data.