Graffiti.TemporalKit combines native JavaScript internationalization APIs with built-in translation catalogs to provide localized date, time and duration representations.

Native Intl handles language-specific formatting conventions, including month names, weekday names, number formatting, pluralization and calendar representations. The library adds translations for specialized expressions and composition patterns that are not directly provided by native Intl.

Applications can customize both aspects through shared formatting options and application-specific translation catalogs.

## Shared formatting options

The `FormatOptions` interface defines localization settings shared across the library's formatting functions.

| Property          | Default               | Description                                            |
| ----------------- | --------------------- | ------------------------------------------------------ |
| `locale`          | `en-GB`               | Locale identifier or ordered list of preferred locales |
| `timeZone`        | `UTC`                 | Time-zone identifier or `local` for the runtime zone    |
| `hourCycle`       | `h23`                 | Explicit hour cycle or `locale` for the native convention |
| `calendar`        | Native locale default | Calendar system used for presentation                  |
| `numberingSystem` | Native locale default | Numbering system used for numeric values               |
| `translations`    | None                  | Application-provided translation overrides             |

The library uses explicit defaults for locale, time zone and hour cycle rather than automatically adopting the host environment's preferences.

This provides more predictable behavior across browsers, server environments and automated tests. Applications can opt into runtime-local time zones and locale-dependent clock conventions independently.

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

const formatter = createDateTimeFormatter({
  locale: "de-DE",
  timeZone: "Europe/Berlin",
  hourCycle: "h23"
});

formatter.date("2026-12-03");
// 3. Dezember 2026

formatter.time("2026-12-03T13:30:00Z");
// 14:30:00
```

Shared options can be passed directly to standalone functions or stored in a configured formatter.

See Configured Formatters for more information about reusable configurations.

## Locales

A locale describes the linguistic and regional conventions used when presenting information to users.

Locale identifiers follow [BCP 47](https://www.rfc-editor.org/info/bcp47), the international standard for identifying languages and related linguistic preferences.

### Locale identifiers

A locale identifier can contain several components, including a language, a script and a region.

| Identifier | Description                                  |
| ---------- | -------------------------------------------- |
| `en`       | English                                      |
| `en-GB`    | British English                              |
| `en-US`    | American English                             |
| `de-DE`    | German as used in Germany                    |
| `de-CH`    | German as used in Switzerland                |
| `pt-PT`    | Portuguese as used in Portugal               |
| `pt-BR`    | Portuguese as used in Brazil                 |
| `zh-Hans`  | Chinese using Simplified Chinese characters  |
| `zh-Hant`  | Chinese using Traditional Chinese characters |
| `ar-EG`    | Arabic as used in Egypt                      |

A language identifier alone may be sufficient for general language selection. Adding a region or script allows applications to express more specific presentation preferences.

### Locale-dependent formatting

The same input value can produce different representations depending on the selected locale.

``` typescript
import {
  formatDate,
  formatDuration,
  formatRelativeTime
} from "@stuebersystems/graffiti-temporal-kit";

formatDate("2026-12-03", { locale: "en-GB" });
// 3 December 2026

formatDate("2026-12-03", { locale: "en-US" });
// December 3, 2026

formatDate("2026-12-03", { locale: "de-DE" });
// 3. Dezember 2026

formatDate("2026-12-03", { locale: "fr-FR" });
// 3 décembre 2026
```

Localization affects more than translated words. It also determines field order, punctuation, abbreviations, plural forms and other presentation conventions.

Applications should avoid constructing localized dates by manually concatenating individual calendar fields.

### Locale preference lists

The `locale` option accepts either a single locale identifier or an ordered list of preferred locales.

``` typescript
const formatter = createDateTimeFormatter({
  locale: ["de-CH", "de-DE", "en-GB"]
});
```

The list expresses the application's locale preferences in descending order.

Native Intl performs locale negotiation and selects an appropriate supported locale from the supplied preferences.

If none of the requested locales can be matched, native Intl may fall back to the runtime's default locale.

### Using browser preferences

Browser applications can obtain the user's preferred languages from `navigator.languages`.

Use `timeZone: "local"` to follow the runtime time zone and `hourCycle: "locale"` to follow the effective locale's native clock convention.

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

const formatter = createDateTimeFormatter({
  locale: navigator.languages,
  timeZone: "local",
  hourCycle: "locale"
});
```

This configuration explicitly adopts the browser's language preferences, current time zone and locale-dependent clock convention. The clock convention is selected by native Intl for the effective locale, not by reading a separate operating-system clock preference.

The `local` time-zone policy is resolved during formatting. On a server it follows the server environment, so applications that need matching server and client output should supply the same explicit time-zone identifier to both.

The library does not automatically access browser-specific APIs, which allows the same formatting functions to be used in browsers and Node.js environments.

Applications with their own language and regional settings should use those settings instead of automatically adopting browser preferences.

## Language and regional conventions

Language and regional formatting conventions are related but not identical.

For example, British and American English use the same language but commonly use different date representations.

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

formatDate("2026-12-03", {
  locale: "en-GB",
  style: "short"
});
// 03/12/2026

formatDate("2026-12-03", {
  locale: "en-US",
  style: "short"
});
// 12/3/26
```

The locale also does not determine the time zone.

An English-language application may display timestamps in Berlin, Tokyo or any other supported time zone.

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "Asia/Tokyo"
});
```

Language, time zone, calendar system, numbering system and hour cycle are independent configuration decisions.

This separation allows applications to support users whose preferences do not correspond to a single geographical region.

## Hour cycles

An hour cycle determines how clock hours are represented.

Graffiti.TemporalKit supports the four hour cycles defined by native Intl, plus a locale-dependent selection policy:

| Hour cycle | Description                              | Midnight | Afternoon example |
| ---------- | ---------------------------------------- | -------- | ----------------- |
| `h11`      | Twelve-hour clock, starting at zero      | 0:00 AM  | 2:30 PM           |
| `h12`      | Twelve-hour clock, starting at one       | 12:00 AM | 2:30 PM           |
| `h23`      | Twenty-four-hour clock, starting at zero | 00:00    | 14:30             |
| `h24`      | Twenty-four-hour clock, starting at one  | 24:00    | 14:30             |
| `locale`   | Native convention of the effective locale | Varies  | Varies            |

The library defaults to `h23`.

``` typescript
import { formatTime } from "@stuebersystems/graffiti-temporal-kit";

formatTime("14:30", {
  locale: "en-US",
  hourCycle: "h12",
  style: "short"
});
// 2:30 PM

formatTime("14:30", {
  locale: "en-US",
  hourCycle: "h23",
  style: "short"
});
// 14:30
```

The hour cycle can be selected independently of the display language.

To adopt the effective locale's clock convention, pass the `locale` hour-cycle policy:

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-US",
  hourCycle: "locale"
});

formatter.time("14:30", { style: "short" });
// 2:30 PM

formatter.time("14:30", { locale: "en-GB", style: "short" });
// 14:30
```

Native Intl selects the hour cycle for the effective locale, including locale negotiation for preference lists and Unicode hour-cycle extensions.

``` typescript
formatTime("14:30", {
  locale: "en-US-u-hc-h23",
  hourCycle: "locale",
  style: "short"
});
// 14:30
```

An explicit `h11`, `h12`, `h23` or `h24` overrides the locale convention. Omitting the option continues to use `h23`.

These options control times of day. Elapsed clocks, durations and countdowns do not depend on twelve-hour or twenty-four-hour clock conventions.

See Date and Time Formatting for more information about clock representations.

## Display calendars

The `calendar` option determines which calendar system is used for date presentation.

By default, native Intl selects the calendar associated with the configured locale.

Applications can explicitly select another calendar system.

| Identifier | Calendar system            |
| ---------- | -------------------------- |
| `gregory`  | Gregorian calendar         |
| `iso8601`  | ISO calendar               |
| `japanese` | Japanese imperial calendar |
| `buddhist` | Buddhist calendar          |
| `hebrew`   | Hebrew calendar            |
| `islamic`  | Islamic calendar           |
| `persian`  | Persian calendar           |
| `indian`   | Indian national calendar   |

For example:

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

formatDate("2026-12-03", {
  locale: "ja-JP",
  calendar: "japanese"
});
// Japanese imperial calendar representation

formatDate("2026-12-03", {
  locale: "th-TH",
  calendar: "buddhist"
});
// Thai Buddhist calendar representation
```

The input date retains its original Gregorian interpretation. Only the displayed representation changes.

Selecting an alternative display calendar does not change the calculation of ISO calendar weeks, Gregorian quarters or completed ages.

Available calendar systems depend on the native Intl implementation.

## Numbering systems

The `numberingSystem` option determines which numbering conventions are used when displaying numeric values.

Native Intl normally selects the numbering system associated with the configured locale.

Applications can override this selection independently of the display language.

| Identifier | Numbering system      | Digits     |
| ---------- | --------------------- | ---------- |
| `latn`     | Latin                 | 0123456789 |
| `arab`     | Arabic-Indic          | ٠١٢٣٤٥٦٧٨٩ |
| `arabext`  | Extended Arabic-Indic | ۰۱۲۳۴۵۶۷۸۹ |
| `deva`     | Devanagari            | ०१२३४५६७८९ |
| `thai`     | Thai                  | ๐๑๒๓๔๕๖๗๘๙ |

For example, an Arabic-language application can explicitly use Arabic-Indic or Latin digits.

``` typescript
import { formatTime } from "@stuebersystems/graffiti-temporal-kit";

formatTime("14:30", {
  locale: "ar-EG",
  numberingSystem: "arab",
  style: "short"
});
// ١٤:٣٠

formatTime("14:30", {
  locale: "ar-EG",
  numberingSystem: "latn",
  style: "short"
});
// 14:30
```

The numbering system also affects applicable duration, relative-time, calendar metadata and elapsed clock representations.

Technical UTC offsets produced by `formatUtcOffset()` are an exception. They consistently use Latin digits because they represent technical identifiers rather than ordinary localized numeric values.

## Native internationalization and library translations

Graffiti.TemporalKit uses two complementary localization mechanisms.

| Mechanism            | Responsibility                                                                                               |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| Native Intl          | Dates, times, month names, weekday names, relative-time grammar, numbers, duration units and time-zone names |
| Translation catalogs | Specialized labels, near-now expressions, calendar metadata labels and composition patterns                  |

For example, native Intl already knows how to express five elapsed minutes in different languages:

``` typescript
import { formatRelativeTime } from "@stuebersystems/graffiti-temporal-kit";

const target = "2026-12-03T09:55:00Z";
const now = "2026-12-03T10:00:00Z";

formatRelativeTime(target, {
  locale: "en-GB",
  now
});
// 5 minutes ago

formatRelativeTime(target, {
  locale: "de-DE",
  now
});
// vor 5 Minuten
```

Specialized expressions such as `Just now` and `In a moment` are supplied by the library's translation catalogs.

``` typescript
formatRelativeTime("2026-12-03T09:59:58Z", {
  locale: "en-GB",
  now,
  numeric: "auto",
  justNowThreshold: 5
});
// Just now
```

This architecture avoids duplicating the extensive localization data already available through native Intl while allowing the library to provide additional presentation features.

## Built-in translation catalogs

The library includes 21 built-in translation catalogs.

Each catalog contains language-specific labels and presentation conventions used by the library's specialized formatting functions.

### Inspecting available catalogs

The `supportedTranslationLocales` export provides the registered built-in locale identifiers.

``` typescript
import {
  supportedTranslationLocales
} from "@stuebersystems/graffiti-temporal-kit";

console.log(supportedTranslationLocales);
```

Applications can use this export to inspect translation coverage without maintaining a separate hardcoded list.

For example:

``` typescript
for (const locale of supportedTranslationLocales) {
  console.log(locale);
}
```

The registered identifiers describe built-in translation availability, not the complete set of locales that the library can format.

### Native locale support versus translation availability

Native Intl generally supports more locales than the library's built-in translation catalogs.

A locale without a dedicated translation catalog can still be used for ordinary date, time, number and duration formatting.

``` typescript
import { formatDate } from "@stuebersystems/graffiti-temporal-kit";

formatDate("2026-12-03", {
  locale: "el-GR"
});
// Localized Greek date, if supported by native Intl
```

Where appropriate, the library uses native relative-day expressions and native date-time composition for locales without dedicated catalogs.

Other specialized labels that cannot be obtained through native Intl may fall back to English.

Applications can supply their own translation catalogs to extend this coverage.

See Runtime Compatibility for information about inspecting native locale support independently of built-in translation availability.

## Translation resolution

Translation resolution takes the effective locale, built-in catalogs and application-provided overrides into account.

Locale identifiers are canonicalized according to native Intl conventions.

For example, the identifiers `de-de` and `de-DE` refer to the same canonical locale.

### Language-level translations

Language-level translation overrides can be shared across regional variants of the same language.

``` typescript
import { formatRelativeDate } from "@stuebersystems/graffiti-temporal-kit";

const translations = {
  en: {
    yesterday: "Previous day"
  }
};

const now = "2026-12-03T10:00:00Z";

formatRelativeDate("2026-12-02", {
  locale: "en-GB",
  now,
  translations
});
// Previous day

formatRelativeDate("2026-12-02", {
  locale: "en-US",
  now,
  translations
});
// Previous day
```

This allows applications to define common terminology without duplicating translation entries for every regional locale.

### Regional overrides

More specific translation overrides take precedence over general language-level translations.

``` typescript
const translations = {
  en: {
    yesterday: "Previous day"
  },
  "en-GB": {
    yesterday: "Prior day"
  }
};

formatRelativeDate("2026-12-02", {
  locale: "en-GB",
  now,
  translations
});
// Prior day

formatRelativeDate("2026-12-02", {
  locale: "en-US",
  now,
  translations
});
// Previous day
```

Only the more specific translation fields are overridden. Other available fields continue to use their applicable translations or fallback behavior.

### Script-specific translations

Some languages use multiple writing systems.

Chinese, for example, can be represented using Simplified or Traditional Chinese characters.

| Locale    | Description                       |
| --------- | --------------------------------- |
| `zh-Hans` | Simplified Chinese                |
| `zh-Hant` | Traditional Chinese               |
| `zh-CN`   | Chinese as used in mainland China |
| `zh-TW`   | Chinese as used in Taiwan         |

The library recognizes applicable Chinese script defaults based on regional locale identifiers.

Explicit script identifiers take precedence over inferred regional script defaults.

This allows applications to configure a writing system explicitly instead of relying exclusively on geographical assumptions.

### Language aliases and regional distinctions

The library also handles selected language-specific locale relationships.

Norwegian Bokmål locale aliases are recognized, while regional Portuguese translation overrides remain isolated to their intended locale variants.

For example, an override specifically registered for `pt-PT` does not automatically become an override for `pt-BR`.

Applications should use the most appropriate language, region or script identifier when defining translation catalogs.

## Custom translations

Applications can override built-in translations or provide translations for additional locales.

A `TranslationCatalog` maps locale identifiers to partial `DateTimeTranslations` records.

``` typescript
import type {
  TranslationCatalog
} from "@stuebersystems/graffiti-temporal-kit";

const translations: TranslationCatalog = {
  en: {
    yesterday: "Prior day",
    justNow: "A moment ago"
  },
  de: {
    yesterday: "Vortag"
  }
};
```

Translation records are partial. Applications only need to provide the fields they want to override.

### Using custom translations

Custom translations can be supplied directly to a formatting function.

``` typescript
import { formatRelativeDate } from "@stuebersystems/graffiti-temporal-kit";

formatRelativeDate("2026-12-02", {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z",
  translations: {
    en: {
      yesterday: "Prior day"
    }
  }
});
// Prior day
```

Alternatively, translations can be stored in a reusable configured formatter.

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

const formatter = createDateTimeFormatter({
  locale: "en-GB",
  translations: {
    en: {
      yesterday: "Prior day",
      today: "Current day",
      tomorrow: "Following day"
    }
  }
});

const now = "2026-12-03T10:00:00Z";

formatter.relativeDate("2026-12-02", { now });
// Prior day

formatter.relativeDate("2026-12-03", { now });
// Current day

formatter.relativeDate("2026-12-04", { now });
// Following day
```

Using a configured formatter is convenient when application-specific terminology should be applied consistently throughout the user interface.

### Translation reference

The `DateTimeTranslations` type defines the available translation fields.

| Property              | Description                                                           |
| --------------------- | --------------------------------------------------------------------- |
| `today`               | Standalone label for the current calendar day                         |
| `yesterday`           | Standalone label for the previous calendar day                        |
| `tomorrow`            | Standalone label for the following calendar day                       |
| `justNow`             | Label for the present or immediate past                               |
| `inAMoment`           | Label for the immediate future                                        |
| `dateTimeSeparator`   | Separator between separately formatted date and time components       |
| `calendarWeek`        | Calendar week label or prefix                                         |
| `quarter`             | Calendar quarter label or prefix                                      |
| `dateTimePattern`     | Composition pattern for separately formatted date and time components |
| `rangePattern`        | Composition pattern for fallback range formatting                     |
| `calendarWeekPattern` | Composition pattern for ISO calendar weeks                            |
| `quarterPattern`      | Composition pattern for Gregorian calendar quarters                   |

Custom translations affect library-specific presentation. They do not replace native Intl localization data.

For example, translation catalogs cannot override native month names, native weekday names or the grammatical rules used by `Intl.RelativeTimeFormat`.

### Adding translations for additional languages

Applications can provide a translation catalog for a locale that is not included in the library's built-in catalogs.

For example, a Greek-language application could provide its own specialized labels:

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

const formatter = createDateTimeFormatter({
  locale: "el-GR",
  translations: {
    el: {
      today: "Σήμερα",
      yesterday: "Χθες",
      tomorrow: "Αύριο",
      justNow: "Μόλις τώρα",
      inAMoment: "Σε λίγο"
    }
  }
});
```

Native Intl continues to handle ordinary Greek date, time and number formatting, provided that the locale is supported by the runtime.

The application-provided catalog supplies the additional specialized expressions.

This approach allows applications to extend the library's translation coverage without modifying or rebuilding the package.

## Composition patterns

A composition pattern is a string template that defines how separately formatted values are combined.

Simple separators are sufficient for many languages, but they cannot express every linguistic convention.

Some languages may require connecting words, a different field order or additional punctuation.

Composition patterns allow applications to control these details using named placeholders.

### Pattern reference

| Pattern               | Available placeholders           |
| --------------------- | -------------------------------- |
| `dateTimePattern`     | `{date}`, `{time}`               |
| `rangePattern`        | `{start}`, `{end}`               |
| `calendarWeekPattern` | `{week}`, `{year}`, `{label}`    |
| `quarterPattern`      | `{quarter}`, `{year}`, `{label}` |

Placeholders are replaced with their corresponding formatted values.

Composition patterns control presentation only. They do not change the underlying date, time, range or calendar calculations.

### Date-time composition

The `dateTimePattern` property controls how separately formatted date and time components are combined.

For example, an application may prefer the connecting word `at` instead of a comma.

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

const formatter = createDateTimeFormatter({
  locale: "en-GB",
  timeZone: "UTC",
  translations: {
    en: {
      dateTimePattern: "{date} at {time}"
    }
  }
});

formatter.friendly("2026-12-02T14:30:00Z", {
  now: "2026-12-03T10:00:00Z"
});
// Yesterday at 14:30
```

The order of the components can also be changed:

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  translations: {
    en: {
      dateTimePattern: "{time} ({date})"
    }
  }
});

formatter.friendly("2026-12-02T14:30:00Z", {
  now: "2026-12-03T10:00:00Z"
});
// 14:30 (Yesterday)
```

A date-time composition pattern takes precedence over `dateTimeSeparator` whenever separately formatted components are combined.

It does not replace every native `Intl.DateTimeFormat` pattern. Ordinary combined date-time formatting can still use native Intl composition.

### Date-time separators

When only the connecting punctuation needs to change, the `dateTimeSeparator` property provides a simpler alternative.

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  translations: {
    en: {
      dateTimeSeparator: " · "
    }
  }
});

formatter.friendly("2026-12-02T14:30:00Z", {
  now: "2026-12-03T10:00:00Z"
});
// Yesterday · 14:30
```

Use a separator when the existing component order is appropriate.

Use a composition pattern when connecting words or a different component order are required.

### Range composition

The `rangePattern` property defines how independently formatted range endpoints are combined when fallback composition is used.

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  translations: {
    en: {
      rangePattern: "{start} to {end}"
    }
  }
});

formatter.dateRange("2026-12-03", "2026-12-07");
```

When fallback formatting is used, an illustrative result is:

```
3 December 2026 to 7 December 2026
```

Native range formatting may instead produce a compressed representation:

```
3–7 December 2026
```

A custom range pattern does not disable or replace native range compression.

See Date and Time Formatting for more information about range formatting and fallback behavior.

### Calendar week composition

The `calendarWeekPattern` property controls the presentation of ISO calendar weeks and their associated week-years.

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  translations: {
    en: {
      calendarWeekPattern: "{year}/W{week}"
    }
  }
});

formatter.calendarWeek("2026-12-03");
// 2026/W49
```

A more descriptive representation can be configured as follows:

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  translations: {
    en: {
      calendarWeek: "Week",
      calendarWeekPattern: "{label} {week}, {year}"
    }
  }
});

formatter.calendarWeek("2026-12-03");
// Week 49, 2026
```

The `{label}` placeholder refers to the effective `calendarWeek` translation.

The `{year}` placeholder represents the ISO week-year, which may differ from the ordinary Gregorian calendar year near year boundaries.

### Quarter composition

The `quarterPattern` property controls the presentation of Gregorian calendar quarters.

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  translations: {
    en: {
      quarterPattern: "{year}/Q{quarter}"
    }
  }
});

formatter.quarter("2026-12-03");
// 2026/Q4
```

A more descriptive representation can be configured as follows:

``` typescript
const formatter = createDateTimeFormatter({
  locale: "en-GB",
  translations: {
    en: {
      quarter: "Quarter",
      quarterPattern: "{label} {quarter}, {year}"
    }
  }
});

formatter.quarter("2026-12-03");
// Quarter 4, 2026
```

The `{label}` placeholder refers to the effective `quarter` translation.

See Time Zones and Calendar for more information about ISO calendar weeks and Gregorian quarters.

## Right-to-left applications

Some languages, including Arabic and Hebrew, use right-to-left writing systems.

Native Intl may produce localized strings containing right-to-left text, localized digits, punctuation and Unicode bidirectional control characters.

Graffiti.TemporalKit preserves these characters and returns the resulting strings without attempting to modify their text direction.

### Configuring the document

Web applications should configure their document language and base text direction using the standard HTML `lang` and `dir` attributes.

For an English-language application:

``` html
<html lang="en" dir="ltr">
```

For an Arabic-language application:

``` html
<html lang="ar" dir="rtl">
```

For applications that dynamically switch languages, these attributes can be updated when the active application language changes.

``` html
document.documentElement.lang = "ar";
document.documentElement.dir = "rtl";
```

The document's base direction is inherited by its descendants. Individual elements only need additional direction settings when their content requires a different direction.

### Formatting right-to-left content

The formatter is configured independently of the document layout:

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

const formatter = createDateTimeFormatter({
  locale: "ar-EG",
  timeZone: "Africa/Cairo",
  numberingSystem: "arab",
  hourCycle: "h23"
});

const value = formatter.dateTime("2026-12-03T13:30:00Z");
```

The library returns a localized string. The browser handles its visual presentation according to the surrounding document's text direction and Unicode bidirectional rules.

No dedicated right-to-left formatting API is required.

### Mixed-direction content

An otherwise right-to-left application may contain values that follow left-to-right technical conventions, such as:

- ISO timestamps.
- UTC offsets.
- Technical identifiers.
- File names.
- Values using Latin digits.

When an embedded value requires independent bidirectional handling, standard HTML elements such as `bdi` can isolate its direction from the surrounding text.

``` html
<span>
  المنطقة الزمنية:
  <bdi>UTC+02:00</bdi>
</span>
```

Preserve bidirectional control characters returned by native Intl. Removing them indiscriminately can cause incorrect sign placement, punctuation order or numeric presentation.

The library does not manage HTML attributes, CSS layout or document direction. These remain application responsibilities.

## Runtime-dependent localization

Native Intl implementations obtain their localization data from the internationalization facilities available in the JavaScript runtime.

These facilities commonly use data from the [Unicode Common Locale Data Repository (CLDR)](https://cldr.unicode.org/) and the [IANA Time Zone Database](https://www.iana.org/time-zones).

Different runtime versions may contain different versions of these data sources.

Consequently, localized results may vary in details such as punctuation, abbreviations, whitespace, time-zone names and grammatical conventions.

For example, a runtime may use a regular space, a nonbreaking space or a narrow nonbreaking space between a clock time and its day-period indicator.

These differences are normal and do not necessarily indicate incorrect formatting.

Applications should avoid treating localized strings as stable identifiers or expecting byte-for-byte identical output across unrelated runtime versions.

For automated tests, use explicit localization options and reference instants. Where appropriate, compare native formatting results against the corresponding native Intl API rather than hardcoding runtime-dependent punctuation.

See Runtime Compatibility for more information.

## Using localization in applications

A common application architecture is to maintain a shared localization configuration based on the user's language and regional preferences.

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

import type {
  FormatOptions,
  TranslationCatalog
} from "@stuebersystems/graffiti-temporal-kit";

const translations: TranslationCatalog = {
  en: {
    dateTimePattern: "{date} at {time}"
  },
  de: {
    dateTimePattern: "{date} um {time}"
  }
};

const preferences: FormatOptions = {
  locale: "en-GB",
  timeZone: "Europe/Berlin",
  hourCycle: "h23",
  calendar: "gregory",
  numberingSystem: "latn",
  translations
};

let formatter = createDateTimeFormatter(preferences);
```

When the user changes the application language, create a new formatter with the updated locale.

``` typescript
formatter = createDateTimeFormatter({
  ...formatter.options,
  locale: "de-DE"
});
```

Existing values can then be formatted again using the new configuration.

``` typescript
formatter.date("2026-12-03");
// 3. Dezember 2026

formatter.friendly("2026-12-02T13:30:00Z", {
  now: "2026-12-03T10:00:00Z"
});
// Gestern um 14:30
```

The original timestamps, calendar dates and durations remain unchanged.
