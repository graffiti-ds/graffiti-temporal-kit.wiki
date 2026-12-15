Graffiti.TemporalKit provides standalone formatting functions and reusable configured formatters.

Standalone functions are convenient for individual formatting operations. However, applications typically use the same locale, time zone and formatting conventions throughout their user interface.

A configured formatter allows these shared settings to be defined once and reused across multiple formatting operations.

## Creating a formatter

The `createDateTimeFormatter()` function creates an immutable formatter instance with a shared configuration.

``` typescript
createDateTimeFormatter(options?: FormatOptions): DateTimeFormatter;
```

The returned object exposes methods corresponding to the standalone formatting functions.

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

const formatter = createDateTimeFormatter({
  locale: "de-DE",
  timeZone: "Europe/Berlin",
  hourCycle: "h23"
});

formatter.date("2026-12-03");
// 3. Dezember 2026

formatter.time("14:30");
// 14:30:00

formatter.dateTime("2026-12-03T13:30:00Z");
// 3. Dezember 2026, 14:30

formatter.duration({ hours: 2, minutes: 15 });
// 2 Stunden, 15 Minuten
```

Every method automatically applies the stored formatting options.

The formatter does not maintain its own date and time calculation engine. It delegates to the same standalone functions that are available through the public API.

## Standalone functions versus configured formatters

Both approaches provide the same formatting functionality.

Using standalone functions:

``` typescript
import {
  formatDate,
  formatTime
} from "@stuebersystems/graffiti-temporal-kit";

const options = {
  locale: "de-DE",
  timeZone: "Europe/Berlin"
};

formatDate("2026-12-03", options);
formatTime("14:30", options);
```

Using a configured formatter:

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

const formatter = createDateTimeFormatter({
  locale: "de-DE",
  timeZone: "Europe/Berlin"
});

formatter.date("2026-12-03");
formatter.time("14:30");
```

Both examples produce equivalent results.

| Approach              | Typical use cases                                                                      |
| --------------------- | -------------------------------------------------------------------------------------- |
| Standalone functions  | Individual formatting operations, utility functions and independent calculations       |
| Configured formatters | Application-wide formatting conventions, reusable services and localized UI components |

Configured formatters primarily improve convenience and consistency. Creating a formatter is not required to benefit from the library's internal formatter caches.

## Shared configuration

The factory accepts a `FormatOptions` object containing settings shared across the formatting functions.

| Option            | Description                                                                   |
| ----------------- | ----------------------------------------------------------------------------- |
| `locale`          | A locale identifier or ordered list of preferred locales                      |
| `timeZone`        | Time-zone identifier or `local` for the runtime zone                             |
| `calendar`        | Calendar system used for presentation                                         |
| `numberingSystem` | Numbering system used for localized numeric values                            |
| `hourCycle`       | Explicit hour cycle or `locale` for the effective locale's convention           |
| `translations`    | Application-provided translation catalogs and composition patterns            |

For example, an international application might configure its formatter according to the user's language and regional preferences:

``` typescript
const formatter = createDateTimeFormatter({
  locale: ["de-DE", "en-GB"],
  timeZone: "Europe/Berlin",
  calendar: "gregory",
  numberingSystem: "latn",
  hourCycle: "h23"
});
```

A locale preference list allows native Intl to select the first suitable supported locale.

Shared options are applied wherever relevant. For example, `hourCycle` affects clock-time formatting but does not affect human-readable duration formatting.

See Localization for a detailed description of these settings.

### Runtime-local presentation

A formatter can explicitly follow the runtime's current time zone and effective locale's native clock convention:

``` typescript
const formatter = createDateTimeFormatter({
  locale: ["en-US", "en-GB"],
  timeZone: "local",
  hourCycle: "locale"
});

formatter.dateTime("2026-12-03T14:30:00Z");
```

The stored options retain these policies. The local time zone is resolved when formatting, and the hour cycle follows the effective locale for each operation. Overriding the locale can therefore also change the clock convention when `hourCycle` is set to `locale`.

Use an explicit time-zone identifier and hour cycle instead when those settings must be independent of runtime defaults and locale preferences.

### Default configuration

Creating a formatter without arguments is also supported:

``` typescript
const formatter = createDateTimeFormatter();

formatter.date("2026-12-03");
formatter.time("14:30");
```

When no explicit configuration is supplied, the underlying formatting functions use their ordinary defaults.

The factory does not introduce a separate set of formatting defaults.

## Overriding defaults

Every formatter method accepts an optional configuration object containing method-specific options and shared overrides.

Per-call options take precedence over the stored formatter configuration.

``` typescript
const formatter = createDateTimeFormatter({
  locale: "de-DE",
  timeZone: "Europe/Berlin"
});

formatter.date("2026-12-03");
// 3. Dezember 2026

formatter.date("2026-12-03", {
  locale: "en-GB"
});
// 3 December 2026

formatter.date("2026-12-03");
// 3. Dezember 2026
```

The locale override applies only to the individual formatting operation. It does not modify the stored configuration.

This allows applications to use a consistent default representation while supporting specialized presentation requirements.

### Overriding time zones

A formatter configured for one time zone can temporarily format an instant in another time zone.

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});

const instant = "2026-12-03T13:30:00Z";

formatter.time(instant);
// 14:30:00

formatter.time(instant, {
  timeZone: "Asia/Tokyo"
});
// 22:30:00

formatter.time(instant);
// 14:30:00
```

The original time-zone configuration remains unchanged.

A per-call override can also use `timeZone: "local"`. Conversely, a formatter configured with `local` can temporarily use a named time zone or UTC.

### Function-specific options

The factory stores shared `FormatOptions`, not the complete configuration of every individual formatting function.

Function-specific options belong in the corresponding method calls.

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "UTC"
});

formatter.date("2026-12-03", {
  style: "full"
});
// Thursday, 3 December 2026

formatter.relative("2026-12-03T09:55:00Z", {
  now: "2026-12-03T10:00:00Z",
  rounding: "floor"
});
// 5 minutes ago

formatter.duration({
  hours: 2,
  minutes: 15,
  seconds: 30
}, {
  maxUnits: 3
});
// 2 hours, 15 minutes, 30 seconds
```

Options such as `style`, `now`, `rounding`, `largestUnit`, `maxUnits`, `smallestUnit` and `weekdayWindowDays` are supplied to individual methods according to their respective option interfaces.

For example, to limit automatic relative-time unit selection and schedule the next refresh using the same policy:

``` typescript
const target = "2026-12-01T10:00:00Z";
const options = {
  now: "2026-12-15T10:00:00Z",
  largestUnit: "day"
} as const;

formatter.relative(target, options);
// 14 days ago

formatter.nextRefreshAt(target, options)?.toISOString();
// 2026-12-15T22:00:00.000Z
```

The `largestUnit` option belongs to relative-time and refresh method calls, not to the shared formatter configuration.

In particular, a configured formatter does not capture the current time when it is created. Methods that depend on a reference instant continue to use the current time unless an explicit `now` value is supplied.

## Configuration precedence

For ordinary formatting methods, the effective configuration is determined by combining three levels of settings:

| Priority | Configuration source             |
| -------- | -------------------------------- |
| Highest  | Per-call options                 |
|          | Stored formatter options         |
| Lowest   | Library and native Intl defaults |

For example:

``` typescript
const formatter = createDateTimeFormatter({
  locale: "de-DE",
  timeZone: "Europe/Berlin",
  hourCycle: "h23"
});

formatter.time("2026-12-03T13:30:00Z", {
  locale: "en-GB",
  timeZone: "UTC"
});
// 13:30:00
```

The per-call locale and time zone replace the stored values, while the stored hour cycle remains effective.

### Time-zone method precedence

The `timeZone()` and `utcOffset()` methods additionally accept an explicit time-zone argument.

For these methods, configuration precedence follows this order:

| Priority | Configuration source                  |
| -------- | ------------------------------------- |
| Highest  | Explicit time-zone or offset argument |
|          | Per-call `timeZone` option            |
|          | Stored formatter time zone            |
| Lowest   | UTC                                   |

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});

const at = "2026-12-03T12:00:00Z";

formatter.utcOffset(undefined, { at });
// UTC+01:00

formatter.utcOffset(undefined, {
  at,
  timeZone: "Asia/Tokyo"
});
// UTC+09:00

formatter.utcOffset("UTC", {
  at,
  timeZone: "Asia/Tokyo"
});
// UTC+00:00
```

An explicit argument always takes precedence over the time zone supplied through configuration. Both the explicit zone argument and the shared `timeZone` option support the `local` policy. A numeric offset passed to `utcOffset()` takes precedence in the same way.

The factory's `timeZone()` method also permits an omitted time-zone argument:

``` typescript
formatter.timeZone(undefined, { at });
// Central European Standard Time
```

This allows applications to display information about the configured time zone without repeating its identifier.

See Time Zones and Calendar for more information.

## Translation overrides

Configured formatters can store application-specific translation catalogs.

This is useful when an application needs terminology that differs from the built-in translations.

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "UTC",
  translations: {
    en: {
      yesterday: "Previous day",
      today: "Current day",
      justNow: "A moment ago"
    }
  }
});

const now = "2026-12-03T10:00:00Z";

formatter.relativeDate("2026-12-02", { now });
// Previous day

formatter.relativeDate("2026-12-03", { now });
// Current day
```

Only explicitly supplied translation labels are overridden. Other labels continue to use the corresponding built-in translations or native fallback behavior.

### Merging translation overrides

Unlike ordinary shared options, translation catalogs are merged by canonical locale identifier and individual translation field.

This means that overriding one label does not replace the entire stored catalog.

``` typescript
formatter.relativeDate("2026-12-02", {
  now,
  translations: {
    en: {
      yesterday: "Prior day"
    }
  }
});
// Prior day
```

Other stored labels remain available:

```
formatter.relativeDate("2026-12-03", {
  now,
  translations: {
    en: {
      yesterday: "Prior day"
    }
  }
});
// Current day
```

The original formatter configuration is unaffected:

``` typescript
formatter.relativeDate("2026-12-02", { now });
// Previous day
```

Translation locale identifiers are canonicalized. For example, `de-de` and `de-DE` refer to the same canonical locale identifier.

See Localization for translation resolution, regional overrides and custom composition patterns.

## Immutability

Configured formatters are immutable objects.

The factory creates an independent snapshot of the supplied configuration. Both the formatter object and its stored options are frozen.

Nested mutable configuration values, including locale arrays and translation catalogs, are copied and frozen as well.

Consider the following example:

``` typescript
const locales = ["de-DE", "en-GB"];

const formatter = createDateTimeFormatter({
  locale: locales,
  timeZone: "Europe/Berlin"
});

locales[0] = "fr-FR";

formatter.date("2026-12-03");
// 3. Dezember 2026
```

Changing the original locale array does not affect the existing formatter.

The same applies to application-provided translation catalogs:

``` typescript
const translations = {
  en: {
    yesterday: "Previous day"
  }
};

const formatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "UTC",
  translations
});

translations.en.yesterday = "Changed";

formatter.relativeDate("2026-12-02", {
  now: "2026-12-03T10:00:00Z"
});
// Previous day
```

The factory does not freeze or modify caller-owned configuration objects.

This behavior ensures that formatter instances remain predictable even when the application changes its original configuration.

### Changing permanent defaults

To change the default configuration permanently, create a new formatter instance.

``` typescript
let formatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});

formatter.date("2026-12-03");
// 3 December 2026

formatter = createDateTimeFormatter({
  ...formatter.options,
  locale: "de-DE"
});

formatter.date("2026-12-03");
// 3. Dezember 2026
```

This approach is particularly useful when a user changes language, time zone or regional preferences in an application settings dialog.

### Inspecting stored options

The read-only `options` property exposes the formatter's stored configuration.

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});

console.log(formatter.options.locale);
// en-GB

console.log(formatter.options.timeZone);
// Europe/Berlin
```

The property contains explicitly configured defaults. It is not equivalent to the `resolvedOptions()` method of a native Intl formatter and does not report every effective runtime default. For example, a formatter configured with `timeZone: "local"` and `hourCycle: "locale"` continues to expose those policy strings rather than the resolved zone or hour cycle.

Use the stored options when inspecting application configuration or creating a new formatter with modified settings.

## Method reference

The `DateTimeFormatter` interface exposes 20 methods corresponding to the standalone public functions.

### Date and time formatting

| Method            | Standalone equivalent   | Description                      |
| ----------------- | ----------------------- | -------------------------------- |
| `date()`          | `formatDate()`          | Formats a calendar date          |
| `time()`          | `formatTime()`          | Formats a clock time             |
| `dateTime()`      | `formatDateTime()`      | Formats a combined date and time |
| `dateRange()`     | `formatDateRange()`     | Formats a date range             |
| `timeRange()`     | `formatTimeRange()`     | Formats a clock range            |
| `dateTimeRange()` | `formatDateTimeRange()` | Formats a date-time range        |
| `month()`         | `formatMonth()`         | Formats a month and year         |
| `weekday()`       | `formatWeekday()`       | Formats a weekday name           |

See Date and Time Formatting.

### Time zones and calendar

| Method           | Standalone equivalent  | Description                          |
| ---------------- | ---------------------- | ------------------------------------ |
| `timeZone()`     | `formatTimeZone()`     | Formats a localized time-zone name   |
| `utcOffset()`    | `formatUtcOffset()`    | Formats a technical UTC offset       |
| `calendarWeek()` | `formatCalendarWeek()` | Formats an ISO calendar week         |
| `quarter()`      | `formatQuarter()`      | Formats a Gregorian calendar quarter |
| `age()`          | `formatAge()`          | Formats a completed age in years     |

See Time Zones and Calendar.

### Relative time formatting

| Method           | Standalone equivalent  | Description                           |
| ---------------- | ---------------------- | ------------------------------------- |
| `relative()`     | `formatRelativeTime()` | Formats elapsed relative time         |
| `relativeDate()` | `formatRelativeDate()` | Formats a calendar-relative date      |
| `friendly()`     | `formatFriendlyTime()` | Formats a context-sensitive timestamp |

See Relative Time Formatting.

### Duration formatting

| Method          | Standalone equivalent | Description                                     |
| --------------- | --------------------- | ----------------------------------------------- |
| `duration()`    | `formatDuration()`    | Formats a localized duration                    |
| `elapsedTime()` | `formatElapsedTime()` | Formats a continuous elapsed clock              |
| `countdown()`   | `formatCountdown()`   | Formats the remaining duration until a deadline |

See Duration Formatting.

### Refresh scheduling

| Method            | Standalone equivalent | Description                                    |
| ----------------- | --------------------- | ---------------------------------------------- |
| `nextRefreshAt()` | `getNextRefreshAt()`  | Calculates the next relevant timestamp refresh |

See Refresh Scheduling.

All formatting methods return strings. The `nextRefreshAt()` method returns a `Date` object or `null` when no later refresh instant can be represented.

The methods accept the corresponding standalone input and option types, with the additional convenience of an optional zone argument for the factory's `timeZone()` method.

## TypeScript integration

The library exports the `FormatOptions` and `DateTimeFormatter` types for use in application code.

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

import type {
  FormatOptions,
  DateTimeFormatter
} from "@stuebersystems/graffiti-temporal-kit";

const options: FormatOptions = {
  locale: ["de-DE", "en-GB"],
  timeZone: "Europe/Berlin",
  hourCycle: "h23"
};

const formatter: DateTimeFormatter =
  createDateTimeFormatter(options);
```

Explicitly typing the formatter variable is optional because TypeScript can infer the return type of `createDateTimeFormatter()`.

Using the exported interfaces is particularly useful when defining application services, configuration objects or reusable functions that accept an existing formatter.

For example:

``` typescript
import type {
  DateTimeFormatter,
  InstantInput
} from "@stuebersystems/graffiti-temporal-kit";

function formatEventTimestamp(
  formatter: DateTimeFormatter,
  timestamp: InstantInput
): string {
  return formatter.friendly(timestamp);
}
```

The function does not need to know which locale or time zone is configured. These decisions are encapsulated in the supplied formatter.

## Performance and caching

Creating a configured formatter does not create an independent collection of native Intl formatter instances.

The library maintains shared, bounded caches for frequently used native formatters, including:

- `Intl.DateTimeFormat`
- `Intl.RelativeTimeFormat`
- `Intl.NumberFormat`
- `Intl.ListFormat`
- `Intl.DurationFormat`, when available

Equivalent formatting configurations can reuse existing native formatter instances.

The caches use a least recently used (LRU) eviction strategy to prevent the number of retained formatter instances from growing indefinitely.

Both standalone functions and configured formatters benefit from these caches.

Consequently, applications should choose configured formatters primarily for convenience, configuration consistency and maintainability rather than assuming that standalone formatting functions are inherently less efficient.

## Using configured formatters in applications

A common application architecture is to maintain a shared formatter based on the user's language and regional preferences.

For example, an application could provide a small formatting service:

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

import type {
  FormatOptions,
  DateTimeFormatter
} from "@stuebersystems/graffiti-temporal-kit";

export class DateTimeService {

  private formatter: DateTimeFormatter;

  constructor(options: FormatOptions = {}) {
    this.formatter = createDateTimeFormatter(options);
  }

  get current(): DateTimeFormatter {
    return this.formatter;
  }

  configure(options: FormatOptions): void {
    this.formatter = createDateTimeFormatter({
      ...this.formatter.options,
      ...options
    });
  }
}
```

The service can be initialized with the application's default settings:

``` typescript
const dateTimeService = new DateTimeService({
  locale: "en-GB",
  timeZone: "Europe/Berlin",
  hourCycle: "h23"
});

dateTimeService.current.date("2026-12-03");
// 3 December 2026
```

When the user changes the application language, the service replaces its formatter instance:

``` typescript
dateTimeService.configure({
  locale: "de-DE"
});

dateTimeService.current.date("2026-12-03");
// 3. Dezember 2026
```

This example uses shallow configuration merging. Supplying a new `translations` object replaces the previous translation configuration at the service level. The factory's per-call translation merging is a separate mechanism.

The service is responsible for configuration changes, while Graffiti.TemporalKit remains responsible for formatting.

In a reactive application, the application must also notify affected UI components when the formatter is replaced so that existing values can be formatted again.

## Using multiple formatters

An application is not restricted to a single configured formatter.

Multiple independent formatters can be useful when different parts of an application require different presentation conventions.

``` typescript
const germanFormatter = createDateTimeFormatter({
  locale: "de-DE",
  timeZone: "Europe/Berlin"
});

const englishFormatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "Europe/London"
});

const utcFormatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "UTC",
  hourCycle: "h23"
});
```

For example, a monitoring application might display localized timestamps in its user interface while providing UTC timestamps in a technical diagnostics view.

``` typescript
const timestamp = "2026-12-03T13:30:00Z";

germanFormatter.dateTime(timestamp);
// 3. Dezember 2026, 14:30

englishFormatter.dateTime(timestamp);
// 3 December 2026, 13:30

utcFormatter.dateTime(timestamp);
// 3 December 2026, 13:30
```

Each formatter maintains its own immutable configuration. Creating or replacing one formatter does not modify any other formatter instance.

## Recommended usage

Configured formatters are particularly useful when an application needs:

- Consistent date and time presentation across multiple UI components.
- Centralized language and regional preferences.
- Application-specific translation terminology.
- Reusable formatting services.
- Independent formatting conventions for different application areas.
- Temporary overrides without modifying global configuration.

Use standalone functions for isolated formatting operations and configured formatters when shared defaults improve the application's architecture.

Keep original dates, timestamps and durations in the application data model. Generate localized strings at the presentation boundary using the formatter appropriate for the current application context.