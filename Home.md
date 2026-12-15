# Introduction

**Graffiti.TemporalKit** is a lightweight, framework-independent [TypeScript](https://www.typescriptlang.org/) library for localized date, time, duration and relative time formatting in browser and [Node.js](https://nodejs.org/) applications.

+ Builds on native ECMAScript Intl APIs.
+ Provides localized date, time, date-time and range formatting.
+ Supports relative time, calendar-relative dates and friendly timestamps.
+ Provides duration, elapsed time and countdown formatting.
+ Supports named and runtime-local time zones, UTC offsets and daylight saving time.
+ Provides calendar week, quarter, month, weekday and age formatting.
+ Accepts JavaScript Date objects, ISO 8601 strings, Unix timestamps and native or polyfilled Temporal objects.
+ Includes 20+ built-in translation catalogs.
+ Supports additional locales through native Intl and application-provided translations.
+ Supports customizable translation labels and localized composition patterns.
+ Provides standalone formatting functions and reusable, immutable formatter configurations.
+ Supports configurable relative-time thresholds, automatic unit limits, rounding and display styles.
+ Supports alternative display calendars, numbering systems and explicit or locale-dependent hour cycles.
+ Provides refresh-time estimation for relative and friendly timestamps.
+ Includes runtime and locale compatibility diagnostics.
+ Uses bounded LRU caches for efficient reuse of native Intl formatters.
+ Provides localized fallbacks for unavailable native Intl formatting APIs.
+ Has no runtime dependencies and requires no global polyfills.
+ Ships tree-shakable ESM (ECMAScript Modules) and TypeScript declarations.

## Installation

Install the package from [npm](https://www.npmjs.com/package/@stuebersystems/graffiti-temporal-kit):

```
npm install @stuebersystems/graffiti-temporal-kit
```

Use named imports in a TypeScript or JavaScript ES module. For a Node.js JavaScript project, use `.mjs` files or set `"type": "module"` in `package.json`. Browser applications can use their existing bundler. No framework integration or global polyfill is required. 

The library targets ES2022 and modern browsers. The package manifest declares the supported Node.js versions as:

```
^22.22.3 || ^24.15.0 || >=26.0.0
```

## Getting started

The following examples introduce the most commonly used formatting functions. By default, the library uses British English (`en-GB`), UTC and a 24-hour clock (`h23`).

### Formatting dates and times

Format a calendar date and a clock time:

``` typescript
import {
  formatDate,
  formatTime
} from "@stuebersystems/graffiti-temporal-kit";

console.log(formatDate("2026-12-03"));
// 3 December 2026

console.log(formatTime("14:30"));
// 14:30:00
```

These inputs represent calendar and clock values without an associated time zone.

### Formatting absolute timestamps

Specify a locale and time zone to display an absolute timestamp:

``` typescript
import { formatDateTime } from "@stuebersystems/graffiti-temporal-kit";

console.log(formatDateTime("2026-12-03T13:30:00Z", {
  locale: "de-DE",
  timeZone: "Europe/Berlin"
}));
// 3. Dezember 2026, 14:30
```

The library converts the absolute instant into the configured time zone and formats the result according to the selected locale.

### Using local time and locale conventions

To display absolute timestamps in the executing environment's time zone and use the selected locale's clock convention, opt in explicitly:

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

const formatter = createDateTimeFormatter({
  locale: "en-US",
  timeZone: "local",
  hourCycle: "locale"
});

formatter.dateTime("2026-12-03T14:30:00Z");
```

The displayed date and time depend on the runtime time zone and effective locale. For example, an American English locale normally uses a twelve-hour clock. In a browser, the local time zone is the browser's runtime time zone; on a server, it is the server's runtime time zone.

Use a named time zone when consistent server and client output is required. Omitting these options continues to use UTC and `h23`.

### Formatting relative and friendly timestamps

Use relative formatting to describe a timestamp in relation to a reference instant:

``` typescript
import {
  formatRelativeTime,
  formatFriendlyTime
} from "@stuebersystems/graffiti-temporal-kit";

const now = "2026-12-03T10:00:00Z";

console.log(formatRelativeTime("2026-12-03T09:55:00Z", { now }));
// 5 minutes ago

console.log(formatFriendlyTime("2026-12-02T14:30:00Z", { now }));
// Yesterday, 14:30
```

If the `now` option is omitted, the current system time is used.

To keep longer elapsed durations in days rather than switching to weeks, months or years, specify the largest automatically selected unit:

``` typescript
formatRelativeTime("2026-12-01T10:00:00Z", {
  now: "2026-12-15T10:00:00Z",
  largestUnit: "day"
});
// 14 days ago
```

Shorter durations still use seconds, minutes or hours as appropriate. Pass the same `largestUnit` to refresh scheduling.

### Formatting durations

Format a duration using localized unit names or an elapsed clock representation:

``` typescript
import {
  formatDuration,
  formatElapsedTime
} from "@stuebersystems/graffiti-temporal-kit";

console.log(formatDuration({ hours: 2, minutes: 15 }));
// 2 hours, 15 minutes

console.log(formatElapsedTime(8_100_000));
// 2:15:00
```

Numeric durations are expressed in milliseconds. Structured durations allow individual units to be specified directly.

### Creating a reusable formatter

When multiple formatting operations share the same localization settings, create a configured formatter:

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

const formatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "Europe/Berlin"
});

console.log(formatter.date("2026-12-03"));
// 3 December 2026

console.log(formatter.time("14:30"));
// 14:30:00

console.log(formatter.duration({ hours: 2, minutes: 15 }));
// 2 hours, 15 minutes
```

The formatter automatically applies its shared configuration to each formatting operation. Individual calls can override these defaults without modifying the formatter itself.

All examples in this documentation use fixed reference instants where relevant to make their results reproducible. Exact localized punctuation, spacing and wording may vary depending on the runtime's internationalization data.

## Navigating this documentation

This wiki is organized by functional area, with explanations, API references and practical TypeScript examples.

+ [[Input Types]]: Understand supported input representations, temporal semantics, ISO string syntax, validation and Temporal interoperability.

+ [[Date and Time Formatting]]: Format dates, clock times, date-times and ranges using predefined styles or granular Intl options.

+ [[Relative Time Formatting]]: Display elapsed relative time, calendar-relative dates and context-sensitive timestamps.

+ [[Duration Formatting]]: Format human-readable durations, elapsed clocks, remaining time and countdowns.

+ [[Time Zones and Calendar]]: Work with localized time-zone names, UTC offsets, daylight saving time, ISO calendar weeks, quarters and completed ages.

+ [[Configured Formatters]]: Create reusable formatter instances, establish shared defaults and override individual formatting options.

+ [[Localization]]: Configure languages, regional conventions, calendars, numbering systems, custom translations and composition patterns.

+ [[Refresh Scheduling]]: Keep relative and friendly timestamps up to date without unnecessary polling.

+ [[Runtime Compatibility]]: Understand runtime requirements, native API availability, fallback implementations, locale diagnostics and performance considerations.

## Standards

Graffiti.TemporalKit builds on established international standards, specifications and localization data sources.

- [ECMA-402 — ECMAScript Internationalization API Specification](https://tc39.es/ecma402/)
- [ISO 8601 — Date and Time Representations](https://www.iso.org/iso-8601-date-and-time-format.html)
- [BCP 47 — Tags for Identifying Languages](https://www.rfc-editor.org/info/bcp47)
- [Unicode Technical Standard #35 — Unicode Locale Data Markup Language (LDML)](https://www.unicode.org/reports/tr35/)
- [Unicode Common Locale Data Repository (CLDR)](https://cldr.unicode.org/)
- [IANA Time Zone Database](https://www.iana.org/time-zones)

## Releases

- [Graffiti.TemporalKit on npm](https://www.npmjs.com/package/@stuebersystems/graffiti-temporal-kit)
- [Changelog](https://github.com/graffiti-ds/graffiti-temporal-kit/blob/main/CHANGELOG.md)