Graffiti.TemporalKit is designed for modern browsers and Node.js applications. It uses native JavaScript internationalization APIs rather than introducing its own localization engine or external runtime dependencies.

The library provides fallback implementations for selected newer Intl features and exposes diagnostic functions that allow applications to inspect the capabilities of their current execution environment.

## Runtime requirements

The package has the following technical characteristics:

| Property               | Requirement                     |
| ---------------------- | ------------------------------- |
| JavaScript target      | ES2022                          |
| Module format          | ECMAScript Modules (ESM)        |
| TypeScript             | Type declarations included      |
| Execution environments | Modern browsers and Node.js 22+ |
| Runtime dependencies   | None                            |
| Global polyfills       | None                            |
| Temporal               | Optional                        |

The library does not depend on browser-specific APIs such as the DOM, `window` or `navigator`. The same formatting functions can therefore be used in client-side applications, server-side applications, Web Workers and Node.js services.

### Native Intl requirements

The library relies on the JavaScript `Intl` namespace for localized formatting.

The relevant native APIs are defined by the [ECMAScript Internationalization API Specification (ECMA-402)](https://tc39.es/ecma402/).

| Native API                                    | Purpose                                       | Availability                 |
| --------------------------------------------- | --------------------------------------------- | ---------------------------- |
| `Intl.DateTimeFormat`                         | Localized date, time and time-zone formatting | Baseline                     |
| `Intl.RelativeTimeFormat`                     | Localized relative-time expressions           | Baseline                     |
| `Intl.NumberFormat`                           | Localized numbers and duration units          | Baseline                     |
| `Intl.ListFormat`                             | Localized lists of duration components        | Baseline                     |
| `Intl.Locale`                                 | Locale identification and interpretation      | Inspectable capability       |
| `Intl.DateTimeFormat.prototype.formatRange()` | Localized date and time ranges                | Optional, fallback available |
| `Intl.DurationFormat`                         | Localized duration formatting                 | Optional, fallback available |
| `Temporal`                                    | Modern date, time and duration input objects  | Optional                     |

Baseline functionality depends on the availability of the established Intl formatting APIs and the corresponding locale data.

The library does not attempt to provide a complete replacement for missing baseline internationalization APIs.

## Progressive enhancement

Graffiti.TemporalKit uses newer native APIs when they are available and provides fallback implementations for selected features otherwise.

This approach allows applications to benefit from improvements in JavaScript runtimes without requiring separate application code for different environments.

### Date and time range formatting

When available, the library uses native `Intl.DateTimeFormat.formatRange()` to format date and time ranges.

Native range formatting can compress shared calendar and clock fields.

``` typescript
import { formatDateRange } from "@stuebersystems/graffiti-temporal-kit";

formatDateRange("2026-12-03", "2026-12-07", {
  locale: "en-GB"
});
```

Depending on the available native functionality, an illustrative result is:

| Implementation          | Example output                    |
| ----------------------- | --------------------------------- |
| Native range formatting | 3–7 December 2026                 |
| Fallback composition    | 3 December 2026 – 7 December 2026 |

Both representations communicate the same date range.

The fallback formats the endpoints independently and combines them using localized composition rules.

Applications do not need to detect native range support before calling the range formatting functions.

See Date and Time Formatting for more information.

### Duration formatting

When available, the library uses native `Intl.DurationFormat`.

Otherwise, it combines localized number formatting and list formatting to produce a human-readable duration representation.

``` typescript
import { formatDuration } from "@stuebersystems/graffiti-temporal-kit";

formatDuration({
  hours: 2,
  minutes: 15
}, {
  locale: "en-GB"
});
// 2 hours, 15 minutes
```

The fallback uses established Intl APIs to handle localized unit names, pluralization and list composition.

Applications can use the same duration formatting functions regardless of whether native `Intl.DurationFormat` is available.

Exact punctuation, abbreviations, sign placement and list composition may differ between the native and fallback implementations.

See Duration Formatting for more information.

## Temporal interoperability

[Temporal](https://tc39.es/proposal-temporal/) provides modern JavaScript types for representing dates, times, time zones, absolute instants and durations.

Graffiti.TemporalKit supports compatible Temporal objects without requiring Temporal to be globally available.

Applications can use:

- Native Temporal objects, when supported by the runtime.
- Temporal objects created by an independently installed polyfill.
- Traditional JavaScript Date objects and other supported input representations.

For example, an application can install the Temporal polyfill:

```
npm install @js-temporal/polyfill
```

The imported Temporal implementation can then be used directly:

``` typescript
import { Temporal } from "@js-temporal/polyfill";
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

const date = Temporal.PlainDate.from("2026-12-03");

formatDate(date, {
  locale: "en-GB"
});
// 3 December 2026
```

The library does not install a Temporal polyfill, modify `globalThis` or require applications to use a particular Temporal implementation.

Applications remain responsible for selecting and managing their preferred Temporal implementation.

See Input Types for supported Temporal representations.

## Runtime diagnostics

The `getRuntimeCapabilities()` function reports the availability of relevant native JavaScript APIs in the current execution environment.

``` typescript
getRuntimeCapabilities(): RuntimeCapabilities;
```

The returned object contains Boolean properties describing individual runtime capabilities.

### Basic usage

```
import { getRuntimeCapabilities } from "@stuebersystems/graffiti-temporal-kit";

const capabilities = getRuntimeCapabilities();

console.log(capabilities);
```

An illustrative result for a runtime with native duration formatting but without globally available Temporal is:

``` typescript
{
  "dateTimeFormat": true,
  "relativeTimeFormat": true,
  "numberFormat": true,
  "listFormat": true,
  "locale": true,
  "dateTimeRangeFormat": true,
  "durationFormat": true,
  "temporal": false
}
```

The actual result depends on the JavaScript environment in which the function is called.

### Capability reference

| Property              | Native capability                                           |
| --------------------- | ----------------------------------------------------------- |
| `dateTimeFormat`      | `Intl.DateTimeFormat` constructor                           |
| `relativeTimeFormat`  | `Intl.RelativeTimeFormat` constructor                       |
| `numberFormat`        | `Intl.NumberFormat` constructor                             |
| `listFormat`          | `Intl.ListFormat` constructor                               |
| `locale`              | `Intl.Locale` constructor                                   |
| `dateTimeRangeFormat` | Native `Intl.DateTimeFormat.prototype.formatRange()` method |
| `durationFormat`      | `Intl.DurationFormat` constructor                           |
| `temporal`            | Globally accessible `Temporal.Instant` constructor          |

These properties report API availability. They do not guarantee complete standards conformance, support for every formatting option or availability of every locale.

### Inspecting optional features

Applications can use runtime diagnostics to determine whether native or fallback formatting is available.

``` typescript
const capabilities = getRuntimeCapabilities();

if (capabilities.durationFormat) {
  console.log("Native duration formatting is available");
} else {
  console.log("Using localized duration fallback");
}

if (!capabilities.dateTimeRangeFormat) {
  console.log("Using date and time range fallback");
}
```

This can be useful in diagnostic interfaces, playgrounds, automated tests and application support tools.

Normal formatting operations do not require these checks because the library selects the appropriate implementation automatically.

### Inspecting baseline support

Applications that must operate in controlled or embedded JavaScript environments may want to inspect baseline Intl functionality before initializing their formatting services.

``` typescript
const capabilities = getRuntimeCapabilities();

const baselineAvailable =
  capabilities.dateTimeFormat &&
  capabilities.relativeTimeFormat &&
  capabilities.numberFormat &&
  capabilities.listFormat;

if (!baselineAvailable) {
  console.warn("Required internationalization APIs are missing");
}
```

This example checks the principal native formatting constructors. It does not establish that every requested locale, calendar or formatting option is supported.

Applications with specific compatibility requirements should also inspect locale support and test the formatting features they intend to use.

### Detecting Temporal support

The `temporal` property indicates whether a compatible `Temporal.Instant` constructor is globally accessible.

``` typescript
const capabilities = getRuntimeCapabilities();

console.log(capabilities.temporal);
```

A result of `false` does not mean that Temporal objects cannot be passed to Graffiti.TemporalKit.

For example, an application may import Temporal from a polyfill without installing it globally:

``` typescript
import { Temporal } from "@js-temporal/polyfill";

import {
  formatDate,
  getRuntimeCapabilities
} from "@stuebersystems/graffiti-temporal-kit";

const date = Temporal.PlainDate.from("2026-12-03");

console.log(getRuntimeCapabilities().temporal);
// May be false

console.log(formatDate(date));
// 3 December 2026
```

The diagnostic function reports global API availability, while the formatting functions support compatible input objects independently of that availability.

## Locale diagnostics

The `getLocaleCapabilities()` function reports native formatting support and built-in translation availability for requested locales.

``` typescript
getLocaleCapabilities(locale: LocaleInput): LocaleCapabilities;
```

A runtime may support an internationalization API without supporting every possible locale.

For example, the presence of `Intl.DateTimeFormat` does not establish that the runtime contains the locale data required for a particular language or region.

Locale diagnostics allow applications to inspect these capabilities more precisely.

### Basic usage

``` typescript
import { getLocaleCapabilities } from "@stuebersystems/graffiti-temporal-kit";

const result = getLocaleCapabilities(["de-DE", "en-GB"]);

console.log(result.requested);
console.log(result.baselineSupported);
console.log(result.resolvedLocale);
```

An illustrative result is:

``` 
["de-DE", "en-GB"]
true
de-DE
```

The result indicates that both requested locales are supported by the baseline native formatters and that native relative-time formatting resolves the preference list to German.

### Capability reference

| Property                    | Description                                                                  |
| --------------------------- | ---------------------------------------------------------------------------- |
| `requested`                 | Canonicalized and deduplicated requested locale identifiers                  |
| `dateTimeFormat`            | Requested locales supported by native date and time formatting               |
| `relativeTimeFormat`        | Requested locales supported by native relative-time formatting               |
| `numberFormat`              | Requested locales supported by native number formatting                      |
| `listFormat`                | Requested locales supported by native list formatting                        |
| `durationFormat`            | Requested locales supported by native duration formatting, or an empty array |
| `baselineSupported`         | Whether all requested locales are supported by all baseline formatters       |
| `resolvedLocale`            | Locale selected by native relative-time formatting, or `null`                |
| `builtInTranslationLocales` | Registered built-in library translation identifiers                          |

The locale-specific arrays describe support for the requested locale identifiers rather than providing a complete inventory of every locale supported by the runtime.

### Locale canonicalization

Locale identifiers are normalized according to native Intl canonicalization rules.

``` typescript
const result = getLocaleCapabilities([
  "de-de",
  "de-DE",
  "en-gb"
]);

console.log(result.requested);
// ["de-DE", "en-GB"]
```

Canonicalization normalizes differences in capitalization and applicable locale aliases.

Duplicate identifiers are removed while retaining the preference order.

This makes it easier for applications to compare locale configurations consistently.

### Inspecting individual formatting capabilities

Native Intl APIs can have different locale support depending on the runtime implementation and installed internationalization data.

The diagnostic result exposes support for each relevant formatting API separately.

``` typescript
const result = getLocaleCapabilities(["de-DE", "fr-FR"]);

console.log(result.dateTimeFormat);
console.log(result.relativeTimeFormat);
console.log(result.numberFormat);
console.log(result.listFormat);
console.log(result.durationFormat);
```

This can help identify environments where a locale is supported for ordinary date formatting but not by another formatting API.

If native `Intl.DurationFormat` is unavailable, the `durationFormat` array is empty.

This does not prevent the library from formatting durations through its fallback implementation.

## Understanding baseline locale support

The `baselineSupported` property indicates whether every requested locale is supported by all baseline native formatters.

The baseline formatters are:

- `Intl.DateTimeFormat`
- `Intl.RelativeTimeFormat`
- `Intl.NumberFormat`
- `Intl.ListFormat`

Optional native features such as `Intl.DurationFormat` do not determine baseline locale support.

### Checking a single locale

``` typescript
const result = getLocaleCapabilities("de-DE");

if (result.baselineSupported) {
  console.log("German locale is supported by all baseline formatters");
}
```

This is useful when an application allows users to select a language from a predefined set.

### Checking multiple locales

``` typescript
const result = getLocaleCapabilities([
  "en-GB",
  "de-DE",
  "fr-FR"
]);

console.log(result.baselineSupported);
```

The result is `true` only when all three requested locales are supported by every baseline formatter.

An empty preference list produces `false`.

``` typescript
const result = getLocaleCapabilities([]);

console.log(result.baselineSupported);
// false
```

### Locale support versus locale negotiation

Baseline support and successful locale negotiation are different concepts.

Consider a preference list containing an unsupported but structurally valid locale followed by a supported locale:

``` typescript
const result = getLocaleCapabilities([
  "zz-ZZ",
  "en-GB"
]);

console.log(result.baselineSupported);
// false

console.log(result.resolvedLocale);
// en-GB, assuming native English support
```

The baseline support flag is false because not every requested locale is supported.

However, native locale negotiation can still select a suitable fallback from the preference list.

Applications should therefore distinguish between two requirements:

| Requirement                                                      | Relevant diagnostic                |
| ---------------------------------------------------------------- | ---------------------------------- |
| Every requested locale must be supported by all baseline APIs    | `baselineSupported`                |
| Determine the locale selected by native relative-time formatting | `resolvedLocale`                   |
| Determine whether a particular formatting API supports a locale  | Corresponding locale support array |
| Inspect built-in specialized translations                        | `builtInTranslationLocales`        |

A false `baselineSupported` result does not necessarily mean that formatting will fail.

### Resolved locale

The `resolvedLocale` property reports the locale selected by native `Intl.RelativeTimeFormat`.

``` typescript
const result = getLocaleCapabilities([
  "de-CH",
  "de-DE",
  "en-GB"
]);

console.log(result.resolvedLocale);
```

The selected locale depends on the available runtime locale data and native locale negotiation.

If native relative-time formatting is unavailable, the property may be `null`.

The resolved locale describes the result of relative-time locale negotiation. It should not be interpreted as a guarantee that every other native formatter resolves the same locale.

## Built-in translation availability

Native locale support and Graffiti.TemporalKit translation availability are independent.

Native Intl provides localized representations for many languages. The library's built-in catalogs supply additional specialized labels and composition patterns.

``` typescript
import {
  getLocaleCapabilities,
  supportedTranslationLocales
} from "@stuebersystems/graffiti-temporal-kit";

const result = getLocaleCapabilities("de-DE");

console.log(result.builtInTranslationLocales);
console.log(supportedTranslationLocales);
```

Both expose the registered built-in translation identifiers.

The presence of a language in the built-in catalogs does not establish that the runtime supports all native formatting operations for that language.

Conversely, the absence of a built-in catalog does not prevent ordinary localized date, time, number or duration formatting.

| Native locale support | Built-in catalog | Expected behavior                                               |
| --------------------- | ---------------- | --------------------------------------------------------------- |
| Available             | Available        | Native formatting and built-in specialized translations         |
| Available             | Unavailable      | Native formatting with applicable library translation fallbacks |
| Unavailable           | Available        | Native locale negotiation may select another locale             |
| Unavailable           | Unavailable      | Native and library fallback behavior applies                    |

Application-provided translation catalogs can extend or customize specialized localization coverage, but they cannot supply missing native Intl locale data.

See Localization for more information about translation resolution and custom catalogs.

## Handling invalid locale identifiers

Locale identifiers must conform to the syntax accepted by native Intl.

A structurally valid locale identifier can be unsupported without being invalid.

For example:

``` typescript
getLocaleCapabilities("zz-ZZ");
```

This identifier may be unsupported, but its structure is valid.

Malformed identifiers are rejected:

``` typescript
getLocaleCapabilities("en_US");
// Throws RangeError
```

Locale identifiers use hyphens rather than underscores.

Applications accepting externally supplied locale identifiers should handle invalid values appropriately.

``` typescript
import { getLocaleCapabilities } from "@stuebersystems/graffiti-temporal-kit";

function inspectLocale(locale: string): void {
  try {
    const result = getLocaleCapabilities(locale);

    console.log("Requested:", result.requested);
    console.log("Supported:", result.baselineSupported);
    console.log("Resolved:", result.resolvedLocale);
  } catch (error) {
    if (error instanceof RangeError) {
      console.error("Invalid locale identifier:", locale);
    } else {
      throw error;
    }
  }
}
```

Missing native locale canonicalization functionality can also result in a `TypeError`.

The diagnostic functions are intended to inspect runtime capabilities, not to replace application-level validation of user preferences.

## Internationalization data

Native Intl implementations commonly rely on internationalization and time-zone data provided by several established projects and standards.

| Data source                                                                       | Responsibility                                                              |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [Unicode CLDR](https://cldr.unicode.org/)                  | Locale-specific formatting conventions, names, patterns and linguistic data |
| [Unicode ICU](https://icu.unicode.org/)                    | Internationalization algorithms and runtime libraries                       |
| [IANA Time Zone Database](https://www.iana.org/time-zones) | Historical and current time-zone rules                                      |
| [ECMA-402](https://tc39.es/ecma402/)                       | JavaScript internationalization API behavior                                |

Graffiti.TemporalKit does not bundle independent copies of these data sources.

Instead, it uses the internationalization facilities provided by the JavaScript runtime.

### Runtime differences

Different browsers and Node.js versions may use different versions of ICU, CLDR and time-zone data.

This can affect localized output in several ways:

- Date and time field order.
- Abbreviated month and weekday names.
- Relative-time wording.
- Duration unit abbreviations.
- Number grouping and decimal separators.
- Unicode whitespace.
- Bidirectional control characters.
- Time-zone names and historical UTC offsets.

For example, different runtime versions may use different whitespace characters between a clock time and its day-period indicator.

These differences do not necessarily indicate incorrect formatting.

### Node.js internationalization data

Node.js provides Intl functionality through ICU.

Depending on how a Node.js distribution was built or configured, its available locale data may differ from that of another installation.

Applications running in custom, embedded or minimal Node.js environments should not assume that every locale is available.

The locale diagnostic functions can help identify missing locale support:

``` typescript
import { getLocaleCapabilities } from "@stuebersystems/graffiti-temporal-kit";

const requiredLocales = ["en-GB", "de-DE", "fr-FR"];

const capabilities = getLocaleCapabilities(requiredLocales);

if (!capabilities.baselineSupported) {
  console.warn("Some required locale capabilities are missing");
  console.log(capabilities);
}
```

For details about Node.js internationalization configuration, see the [Node.js Internationalization documentation](https://nodejs.org/api/intl.html).

## Performance and caching

Creating native Intl formatter instances can involve processing locale preferences, formatting options and internationalization data.

Repeatedly constructing equivalent native formatters may therefore introduce unnecessary overhead.

Graffiti.TemporalKit internally reuses native formatter instances through bounded caches.

The caches cover the native formatting APIs used by the library:

| Cache                    | Native formatter                      |
| ------------------------ | ------------------------------------- |
| Date and time formatting | `Intl.DateTimeFormat`                 |
| Relative-time formatting | `Intl.RelativeTimeFormat`             |
| Number formatting        | `Intl.NumberFormat`                   |
| List formatting          | `Intl.ListFormat`                     |
| Duration formatting      | `Intl.DurationFormat`, when available |

Equivalent formatting configurations can reuse previously created native formatter instances.

The `local` time-zone policy is resolved to the current runtime zone before native date and time formatters are selected from the cache. A change to the runtime's default time zone therefore does not cause a stale formatter for the previous zone to be reused. Configured formatters retain the policy rather than storing a fixed resolved time zone.

### Bounded caches

The library uses a least recently used (LRU) eviction strategy.

An LRU cache retains recently accessed entries and removes the least recently used entries when its capacity is reached.

This prevents an application that uses many different combinations of locales, time zones and formatting options from accumulating an unlimited number of cached formatter instances.

Cache management is internal to the library. Applications do not need to configure cache sizes or explicitly clear caches during ordinary usage.

### Standalone functions and configured formatters

Both standalone formatting functions and configured formatters benefit from the same internal caching mechanisms.

For example:

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

const options = {
  locale: "en-GB",
  timeZone: "UTC"
};

for (const date of dates) {
  console.log(formatDate(date, options));
}
```

Applications do not need to create a configured formatter solely to benefit from native formatter reuse.

Configured formatters are primarily useful for maintaining consistent application-wide defaults.

See Configured Formatters for more information.

### Application-level optimization

Although native formatter instances are reused, every formatting operation still involves processing the input and generating an output string.

Applications displaying large collections can reduce unnecessary work by:

- Formatting only values that are currently visible.
- Reformatting values when their inputs or presentation preferences change.
- Using virtualized lists or tables for large collections.
- Using refresh hints for relative and friendly timestamps.
- Avoiding repeated formatting during unrelated application updates.

The library caches native formatter instances rather than maintaining an unbounded cache of formatted output strings.

This distinction is important because formatted results may depend on the input value, application preferences and the current reference instant.

See Refresh Scheduling for efficient updates of time-dependent representations.

## Output stability

Localized formatting is intended for human-readable presentation.

Even when applications supply identical input values and formatting options, minor differences in native Intl output can occur between runtime versions.

For example, a localized range might be represented using different dash characters or spacing conventions.

Applications should not depend on byte-for-byte identical localized output across unrelated execution environments.

### Presentation versus persistence

Formatted dates, times and durations should not be used as persistent data representations.

| Application requirement             | Recommended representation                           |
| ----------------------------------- | ---------------------------------------------------- |
| Store an absolute timestamp         | ISO timestamp with UTC designator or explicit offset |
| Store a calendar date               | ISO calendar date                                    |
| Store a clock time                  | ISO clock-time string                                |
| Store an elapsed duration           | Integer milliseconds                                 |
| Store a calendar-dependent duration | Structured duration fields                           |
| Store a time zone                   | IANA time-zone identifier                            |
| Display a localized value           | Graffiti.TemporalKit output                       |

For example, store the original timestamp:

``` typescript
const event = {
  createdAt: "2026-12-03T13:30:00Z"
};
```

Generate the localized representation when displaying it:

``` typescript
import { formatDateTime } from "@stuebersystems/graffiti-temporal-kit";

const label = formatDateTime(event.createdAt, {
  locale: "de-DE",
  timeZone: "Europe/Berlin"
});
// 3. Dezember 2026, 14:30
```

This allows the same original timestamp to be presented differently when localization preferences change.

Localized strings should not be parsed to reconstruct their original values.

### Server-side rendering

Applications using server-side rendering should ensure that their server and client use consistent formatting configurations.

In particular, both environments should use the same:

- Locale preferences.
- Time zone.
- Calendar.
- Numbering system.
- Hour cycle.
- Translation catalogs.
- Reference instant for relative and friendly timestamps.

The default locale, time zone and hour cycle remain `en-GB`, UTC and `h23`. When explicitly using `timeZone: "local"`, the effective zone is the server's or client's own current runtime zone. These zones may differ even when the configuration objects are identical. Use the same named time zone in both environments when matching output is required.

The `hourCycle: "locale"` policy follows native Intl's effective locale, including hour-cycle extensions. Locale negotiation and internationalization data should be consistent across environments if the same clock representation is required.

Even with identical configuration, differences between server-side and browser internationalization data may produce slightly different strings.

Frameworks that expect identical server-rendered and client-rendered content should account for these differences.

For time-dependent representations, an explicit shared reference instant can reduce differences during initial rendering.

## Testing runtime compatibility

Applications can use the diagnostic APIs to inspect the environments in which their tests are executed.

The following example uses the built-in Node.js test runner to verify baseline native formatting availability:

``` typescript
import { test } from "node:test";
import assert from "node:assert/strict";

import {
  getRuntimeCapabilities,
  getLocaleCapabilities
} from "@stuebersystems/graffiti-temporal-kit";

test("supports baseline internationalization APIs", () => {
  const capabilities = getRuntimeCapabilities();

  assert.equal(capabilities.dateTimeFormat, true);
  assert.equal(capabilities.relativeTimeFormat, true);
  assert.equal(capabilities.numberFormat, true);
  assert.equal(capabilities.listFormat, true);
});

test("supports required application locales", () => {
  const capabilities = getLocaleCapabilities([
    "en-GB",
    "de-DE"
  ]);

  assert.equal(capabilities.baselineSupported, true);
});
```

Optional native APIs should only be mandatory in application tests when the application explicitly requires those APIs rather than the library's fallback functionality.

### Testing localized output

For deterministic formatting tests, explicitly configure the locale, time zone and other relevant presentation settings.

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

test("formats a localized calendar date", () => {
  const value = formatDate("2026-12-03", {
    locale: "en-GB",
    timeZone: "UTC",
    calendar: "gregory",
    numberingSystem: "latn",
    style: "long"
  });

  assert.equal(value, "3 December 2026");
});
```

Tests with hardcoded expected strings are useful when a particular presentation is part of the application's requirements.

For tests that must remain portable across runtime versions, comparing native-backed formatting against the corresponding native Intl API may be more appropriate.

```
test("matches native localized date formatting", () => {
  const expected = new Intl.DateTimeFormat("en-GB", {
    dateStyle: "long",
    timeZone: "UTC",
    calendar: "gregory",
    numberingSystem: "latn"
  }).format(new Date("2026-12-03T00:00:00Z"));

  const actual = formatDate("2026-12-03", {
    locale: "en-GB",
    timeZone: "UTC",
    calendar: "gregory",
    numberingSystem: "latn",
    style: "long"
  });

  assert.equal(actual, expected);
});
```

This approach reduces dependencies on particular versions of native localization data.
