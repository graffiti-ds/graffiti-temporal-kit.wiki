Relative-time expressions and friendly timestamps depend on a reference instant. Unlike ordinary date and time representations, their displayed values may change over time even when the underlying timestamp remains unchanged.

For example, a notification timestamp may initially be displayed as `Just now`, then change to `30 seconds ago`, `1 minute ago` and eventually `2 hours ago`.

Applications can update these representations using a fixed timer interval. However, this approach may perform unnecessary formatting operations, especially when displaying large collections of timestamps.

Graffiti.TemporalKit provides a refresh scheduling function that estimates when a displayed representation may need to be updated.

## Calculating the next refresh

The `getNextRefreshAt()` function calculates the next potentially relevant formatting boundary for an absolute instant.

``` typescript
getNextRefreshAt(
  value: InstantInput,
  options?: RefreshOptions
): Date | null;
```

The function returns a JavaScript Date object representing the next suggested refresh instant.

It returns `null` when no suitable subsequent refresh instant can be determined.

The function does not create timers, update application state or modify the user interface. It only calculates a refresh hint that applications can use to schedule their own updates.

### Basic usage

``` typescript
import {
  formatRelativeTime,
  getNextRefreshAt
} from "@stuebersystems/graffiti-temporal-kit";

const target = "2026-12-03T09:55:00Z";

const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z",
  unit: "minute"
} as const;

const text = formatRelativeTime(target, options);
const next = getNextRefreshAt(target, options);

console.log(text);
// 5 minutes ago

console.log(next?.toISOString());
// 2026-12-03T10:00:30.000Z
```

With the default rounding strategy, the displayed value changes from `5 minutes ago` to `6 minutes ago` when the elapsed duration reaches five minutes and thirty seconds.

Until that boundary, repeatedly formatting the same timestamp would normally produce the same result.

## Refresh configuration

The `RefreshOptions` interface extends `RelativeTimeOptions` with additional refresh-specific configuration.

| Option              | Default            | Description                                                                |
| ------------------- | ------------------ | -------------------------------------------------------------------------- |
| `kind`              | `relative`         | Determines whether relative or friendly timestamp refreshes are calculated |
| `now`               | Current instant    | Reference instant used for the calculation                                 |
| `unit`              | `auto`             | Relative-time unit selection                                               |
| `largestUnit`       | `year`             | Largest automatically selected relative-time unit                           |
| `rounding`          | `round`            | Relative-time rounding strategy                                            |
| `numeric`           | `always`           | Numeric or natural-language relative expressions                           |
| `thresholds`        | Default thresholds | Automatic relative-time unit transitions                                   |
| `justNowThreshold`  | `0`                | Near-now expression window in seconds                                      |
| `weekdayWindowDays` | `7`                | Calendar-day window for friendly weekday representations                   |
| `timeZone`          | `UTC`              | Named or `local` time zone for relevant calendar boundaries                 |

Shared localization options are also supported through the inherited configuration.

The most important requirement is to use the same relevant configuration for formatting and refresh calculation.

For example, if the displayed value uses `rounding: "floor"` or `largestUnit: "day"`, the refresh calculation must use the same rounding strategy or automatic unit limit.

See Relative Time Formatting for detailed descriptions of relative and friendly formatting options.

## Refresh kinds

Two refresh calculation modes are available.

| Kind       | Corresponding formatting function | Calculation basis                      |
| ---------- | --------------------------------- | -------------------------------------- |
| `relative` | `formatRelativeTime()`            | Elapsed-time and formatting boundaries |
| `friendly` | `formatFriendlyTime()`            | Local calendar-day boundaries          |

The default mode is `relative`.

The selected mode must correspond to the formatting function used to generate the displayed value.

## Relative-time refreshes

Relative-time representations depend on the elapsed duration between the target and reference instants.

The next relevant refresh boundary can be influenced by several factors:

- The selected relative-time unit.
- The configured rounding strategy.
- Automatic unit thresholds and the largest permitted automatic unit.
- Transitions between future and past expressions.
- Near-now expression boundaries.
- Relevant local calendar-day boundaries.

The library considers these factors when calculating the next refresh hint.

### Rounding boundaries

Different rounding strategies can produce different refresh instants for the same target value.

``` typescript
import { getNextRefreshAt } from "@stuebersystems/graffiti-temporal-kit";

const target = "2026-12-03T09:55:00Z";

const options = {
  now: "2026-12-03T10:00:00Z",
  unit: "minute"
} as const;

getNextRefreshAt(target, {
  ...options,
  rounding: "round"
})?.toISOString();
// 2026-12-03T10:00:30.000Z

getNextRefreshAt(target, {
  ...options,
  rounding: "floor"
})?.toISOString();
// 2026-12-03T10:01:00.000Z
```

With nearest-integer rounding, the displayed number changes when another half-minute has elapsed.

With floor rounding, the displayed number changes when another complete minute has elapsed.

This allows applications to schedule updates according to the actual presentation policy rather than using a generic interval.

### Automatic unit transitions

When automatic unit selection is enabled, the displayed representation can change both numerically and structurally.

For example, the default threshold for switching from seconds to minutes is 45 seconds.

| Elapsed duration | Relative representation |
| ---------------- | ----------------------- |
| 43 seconds       | 43 seconds ago          |
| 44 seconds       | 44 seconds ago          |
| 45 seconds       | 1 minute ago            |
| 90 seconds       | 2 minutes ago           |

The refresh calculation considers both rounding boundaries and automatic unit transitions.

Custom thresholds are also taken into account.

``` typescript
const options = {
  now: "2026-12-03T10:00:00Z",
  thresholds: {
    seconds: 40
  }
};

const next = getNextRefreshAt(
  "2026-12-03T09:59:25Z",
  options
);
```

Applications do not need to implement separate scheduling logic for each relative-time unit.

### Limiting automatic unit transitions

When `largestUnit` is specified, refresh scheduling ignores transitions to units above that limit, while retaining rounding boundaries, permitted unit transitions and near-now behavior.

``` typescript
const target = "2026-12-08T18:00:00Z";
const options = {
  locale: "en-GB",
  now: "2026-12-15T12:00:00Z"
};

formatRelativeTime(target, options);
// 7 days ago

getNextRefreshAt(target, options)?.toISOString();
// 2026-12-15T18:00:00.000Z

const cappedOptions = {
  ...options,
  largestUnit: "day"
} as const;

formatRelativeTime(target, cappedOptions);
// 7 days ago

getNextRefreshAt(target, cappedOptions)?.toISOString();
// 2026-12-16T06:00:00.000Z
```

Without a limit, the representation changes to weeks when seven days have elapsed. With the day limit, the representation remains in days and the next rounding boundary occurs after seven and a half days.

The same limit applies to future timestamps. An explicit `unit` overrides `largestUnit`, and the default `year` preserves automatic transitions up to years.

The option applies to relative refreshes only. It does not affect friendly refreshes, which use calendar-day boundaries.

### Near-now boundaries

When near-now expressions are enabled, refresh scheduling also considers the boundaries of the configured near-now window.

``` typescript
import {
  formatRelativeTime,
  getNextRefreshAt
} from "@stuebersystems/graffiti-temporal-kit";

const target = "2026-12-03T09:59:58Z";

const options = {
  locale: "en-GB",
  now: "2026-12-03T10:00:00Z",
  numeric: "auto",
  justNowThreshold: 5
} as const;

formatRelativeTime(target, options);
// Just now

getNextRefreshAt(target, options)?.toISOString();
// 2026-12-03T10:00:03.000Z
```

The target is initially two seconds in the past. Three seconds later, the elapsed duration reaches the five-second threshold and leaves the near-now window.

The application can therefore schedule a refresh at that boundary rather than repeatedly formatting the unchanged `Just now` expression.

### Future timestamps

Refresh scheduling also supports target instants in the future.

A future event may progress through several representations:

```
in 2 minutes
in 1 minute
in 30 seconds
In a moment
Just now
5 seconds ago
```

The refresh calculation considers decreasing remaining durations, the transition across the target instant and subsequent increasing elapsed durations.

Applications can use the same scheduling mechanism for past and future timestamps.

## Friendly timestamp refreshes

Friendly timestamps use calendar context rather than continuously changing elapsed durations.

For example, a message timestamp might initially be displayed as `14:30`. After local midnight, the same timestamp may become `Yesterday, 14:30`.

The friendly refresh mode uses the next local midnight as a potentially relevant formatting boundary.

### Basic usage

``` typescript
import {
  formatFriendlyTime,
  getNextRefreshAt
} from "@stuebersystems/graffiti-temporal-kit";

const target = "2026-12-03T09:55:00Z";

const options = {
  locale: "en-GB",
  timeZone: "Europe/Berlin",
  now: "2026-12-03T10:00:00Z"
};

formatFriendlyTime(target, options);
// 10:55

getNextRefreshAt(target, {
  ...options,
  kind: "friendly"
})?.toISOString();
// 2026-12-03T23:00:00.000Z
```

At the calculated refresh instant, the local time in Berlin is midnight at the beginning of December 4.

Reformatting the original timestamp after that boundary produces:

```
Yesterday, 10:55
```

There is no need to update the timestamp every second or minute during December 3.

### Calendar-day transitions

Friendly timestamps may change their representation as their calendar-day distance increases.

For a timestamp from December 3, 2026, the representation might evolve as follows:

| Reference calendar date | Illustrative representation |
| ----------------------- | --------------------------- |
| December 3              | 14:30                       |
| December 4              | Yesterday, 14:30            |
| December 5              | Thursday, 14:30             |
| December 9              | Thursday, 14:30             |
| December 10             | 3 Dec, 14:30                |
| January 1, 2027         | 3 Dec 2026, 14:30           |

These examples assume the default weekday window of seven days.

Not every local midnight changes the displayed representation. For example, a timestamp may retain its weekday-based representation for several consecutive days.

The refresh calculation deliberately uses a conservative calendar boundary rather than attempting to skip every midnight at which the representation would remain unchanged.

### Time-zone awareness

The next local midnight depends on the configured time zone.

``` typescript
const target = "2026-12-03T09:55:00Z";

const options = {
  now: "2026-12-03T10:00:00Z",
  kind: "friendly"
} as const;

getNextRefreshAt(target, {
  ...options,
  timeZone: "UTC"
})?.toISOString();
// 2026-12-04T00:00:00.000Z

getNextRefreshAt(target, {
  ...options,
  timeZone: "Europe/Berlin"
})?.toISOString();
// 2026-12-03T23:00:00.000Z

getNextRefreshAt(target, {
  ...options,
  timeZone: "Asia/Tokyo"
})?.toISOString();
// 2026-12-03T15:00:00.000Z
```

Each result identifies the next midnight in the selected time zone, expressed as an absolute UTC timestamp.

To follow the runtime's current time zone, use `timeZone: "local"` for both friendly timestamp formatting and refresh calculation:

``` typescript
getNextRefreshAt(target, {
  ...options,
  timeZone: "local"
})?.toISOString();
```

The result depends on the executing environment. If its time zone changes, previously calculated refresh hints must be recalculated by the application.

### Daylight saving time

Local calendar days do not always contain exactly 24 elapsed hours.

During daylight saving time transitions, local days may be shorter or longer than usual.

For example, in Berlin:

| Calendar date    | Elapsed length of local day |
| ---------------- | --------------------------- |
| March 29, 2026   | 23 hours                    |
| December 3, 2026 | 24 hours                    |
| October 25, 2026 | 25 hours                    |

The library calculates the next local midnight using the applicable time-zone rules rather than simply adding 24 hours to the current instant.

This ensures that friendly timestamp refreshes follow local calendar boundaries, including daylight saving time transitions.

See Time Zones and Calendar for more information about local calendar days and elapsed durations.

## Understanding refresh hints

A refresh hint identifies a potentially relevant future formatting boundary.

It is not a guarantee that the formatted string will change at exactly that instant.

For example, a friendly timestamp may be scheduled for a refresh at midnight even though its weekday-based representation remains unchanged.

This conservative behavior allows applications to use a consistent scheduling mechanism without depending on every detail of native Intl presentation.

Applications should treat a refresh hint as an instruction to recalculate the displayed representation and determine the next refresh boundary.

The normal lifecycle is:

- Format the original timestamp.
- Calculate its next refresh hint.
- Schedule an update for the returned instant.
- Reformat the original timestamp when the timer executes.
- Calculate a new refresh hint.

If the refresh function returns `null`, no subsequent automatic refresh is scheduled.

The value can still be reformatted when application configuration or other relevant state changes.

## Using refresh hints in a browser

The browser's `setTimeout()` function can be used to schedule an update at the suggested refresh instant.

Unlike a fixed `setInterval()`, this approach allows every update to determine its own subsequent delay.

### Binding a relative timestamp

The following example binds an absolute timestamp to an HTML element and schedules subsequent updates automatically.

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

import type {
  InstantInput,
  RelativeTimeOptions
} from "@stuebersystems/graffiti-temporal-kit";

function bindRelativeTime(
  element: HTMLElement,
  target: InstantInput
): () => void {
  const formatter = createDateTimeFormatter({
    locale: "en-GB"
  });

  const policy: RelativeTimeOptions = {
    numeric: "auto",
    justNowThreshold: 5
  };

  let timer: ReturnType<typeof setTimeout> | undefined;

  function update(): void {
    const now = Date.now();
    const options = { ...policy, now };

    element.textContent = formatter.relative(target, options);

    const next = formatter.nextRefreshAt(target, options);

    if (next !== null) {
      const delay = Math.min(
        2_147_483_647,
        Math.max(1, next.getTime() - Date.now())
      );

      timer = setTimeout(update, delay);
    }
  }

  update();

  return () => {
    if (timer !== undefined) {
      clearTimeout(timer);
    }
  };
}
```

The function performs the initial formatting operation immediately and returns a cleanup callback.

For example:

```
<time id="created-at" datetime="2026-12-03T09:55:00Z"></time>
```

``` typescript
const element = document.querySelector<HTMLElement>("#created-at");

if (element) {
  const dispose = bindRelativeTime(
    element,
    "2026-12-03T09:55:00Z"
  );

  // Call dispose() when the element or component is removed.
}
```

The original timestamp remains available through the semantic HTML `datetime` attribute, while the visible text contains the localized relative-time representation.

### Binding a friendly timestamp

The same scheduling pattern can be used for friendly timestamps.

``` typescript
import { createDateTimeFormatter } from "@stuebersystems/graffiti-temporal-kit";

import type {
  InstantInput,
  FriendlyTimeOptions
} from "@stuebersystems/graffiti-temporal-kit";

function bindFriendlyTime(
  element: HTMLElement,
  target: InstantInput
): () => void {
  const formatter = createDateTimeFormatter({
    locale: "en-GB",
    timeZone: "Europe/Berlin"
  });

  const policy: FriendlyTimeOptions = {
    weekdayWindowDays: 7,
    timeStyle: "short"
  };

  let timer: ReturnType<typeof setTimeout> | undefined;

  function update(): void {
    const now = Date.now();

    element.textContent = formatter.friendly(target, {
      ...policy,
      now
    });

    const next = formatter.nextRefreshAt(target, {
      kind: "friendly",
      weekdayWindowDays: policy.weekdayWindowDays,
      now
    });

    if (next !== null) {
      const delay = Math.min(
        2_147_483_647,
        Math.max(1, next.getTime() - Date.now())
      );

      timer = setTimeout(update, delay);
    }
  }

  update();

  return () => {
    if (timer !== undefined) {
      clearTimeout(timer);
    }
  };
}
```

Because friendly timestamps depend on calendar context, their refresh intervals are generally much longer than those of recent relative timestamps.

## Working with timers

Refresh hints are absolute timestamps. JavaScript timers, however, accept relative delays expressed in milliseconds.

Applications must calculate the remaining delay before scheduling a timer.

``` typescript
const next = getNextRefreshAt(target);

if (next !== null) {
  const delay = next.getTime() - Date.now();

  // Schedule an update using the calculated delay.
}
```

Several practical considerations apply when working with timers.

### Consistent reference instants

Use the same reference instant for formatting and refresh calculation.

``` typescript
const now = Date.now();

const text = formatter.relative(target, { now });
const next = formatter.nextRefreshAt(target, { now });
```

Avoid obtaining separate reference instants for these two operations when consistency matters.

Using a shared reference instant prevents subtle differences when a formatting boundary is crossed between the two function calls.

It also makes application behavior easier to reproduce in automated tests.

### Maximum timer delays

JavaScript timers commonly support delays up to the maximum signed 32-bit integer value:

``` typescript
const MAX_TIMER_DELAY = 2_147_483_647;
```

This corresponds to approximately 24.9 days.

A refresh hint may be further in the future, particularly when relative timestamps are displayed using large units.

Applications should cap the requested delay:

``` typescript
const delay = Math.min(
  MAX_TIMER_DELAY,
  Math.max(1, next.getTime() - Date.now())
);
```

If the maximum timer delay is reached before the actual refresh boundary, the application simply recalculates the display and schedules another update.

### Delayed timer execution

Browser timers do not guarantee exact execution times.

Timer callbacks may be delayed because of:

- Background tab throttling.
- Browser energy-saving policies.
- Long-running JavaScript operations.
- System sleep or suspension.
- Device resource constraints.

When a timer executes, the application should calculate a new reference instant using `Date.now()`.

Do not assume that the timer executed at the originally scheduled instant.

``` typescript
function update(): void {
  const now = Date.now();

  element.textContent = formatter.relative(target, { now });

  // Calculate the next refresh using the actual current time.
}
```

This approach prevents accumulated timing errors and automatically accounts for missed formatting boundaries.

### Timer cleanup

Applications must cancel pending timers when their associated UI components are removed.

``` typescript
const dispose = bindRelativeTime(element, target);

// Later, when the component is destroyed:
dispose();
```

In component-based frameworks, cleanup should be integrated into the corresponding component destruction or unmount lifecycle.

Failing to cancel timers can retain references to removed elements and cause unnecessary background processing.

## Handling application state changes

Refresh hints are calculated from the current formatting configuration and reference instant.

Previously calculated hints may become outdated when relevant application or system state changes.

| Event                           | Recommended action                                 |
| ------------------------------- | -------------------------------------------------- |
| Application language changes    | Reformat and recalculate the refresh hint          |
| Time zone changes               | Reformat and recalculate calendar boundaries       |
| Relative-time thresholds change | Reformat and recalculate the refresh hint          |
| Largest relative-time unit changes | Reformat and recalculate the refresh hint       |
| Rounding strategy changes       | Reformat and recalculate the refresh hint          |
| Original timestamp changes      | Cancel the previous timer and calculate a new hint |
| System clock changes            | Reformat and recalculate the refresh hint          |
| Suspended application resumes   | Reformat using the current instant                 |
| Component is destroyed          | Cancel pending timers                              |

The library does not automatically observe these events.

Applications remain responsible for connecting refresh scheduling to their own configuration and lifecycle management.

### Resuming a background page

Web applications can use the `visibilitychange` event to detect when a previously hidden document becomes visible again.

``` typescript
function handleVisibilityChange(): void {
  if (document.visibilityState === "visible") {
    refreshVisibleTimestamps();
  }
}

document.addEventListener(
  "visibilitychange",
  handleVisibilityChange
);
```

The application-defined `refreshVisibleTimestamps()` function should reformat the relevant values, cancel or replace their existing timers and calculate new refresh hints.

Remove the event listener when the corresponding application service is destroyed.

This is particularly useful for applications that remain open for extended periods, such as dashboards, messaging applications and monitoring interfaces.

## Scheduling large collections

The previous examples use one timer per displayed timestamp.

This approach is straightforward and appropriate for smaller collections. However, applications such as activity feeds, notification centers and messaging timelines may display hundreds or thousands of timestamps.

For larger collections, a shared scheduler can reduce the number of active timers.

### Shared scheduling strategy

A shared scheduler maintains the original timestamps and their calculated refresh hints.

For example:

| Entry          | Current representation | Next refresh        |
| -------------- | ---------------------- | ------------------- |
| Notification A | Just now               | 10:00:03            |
| Notification B | 5 minutes ago          | 10:00:30            |
| Notification C | 2 hours ago            | 10:25:00            |
| Message D      | Yesterday, 14:30       | Next local midnight |

Instead of creating four independent timers, the application creates a single timer for the earliest pending refresh.

When that timer executes, the scheduler updates all entries whose refresh hints are due and calculates their subsequent refresh hints.

The process is then repeated using the earliest remaining refresh instant.

### Scheduler architecture

A shared scheduler typically maintains the following information for each registered entry:

``` typescript
interface ScheduledTimestamp {
  target: InstantInput;
  nextRefreshAt: Date | null;
  update(): void;
}
```

The scheduler is responsible for:

- Registering and unregistering entries.
- Calculating the earliest pending refresh instant.
- Maintaining a single active timer.
- Updating entries whose refresh hints are due.
- Recalculating refresh hints after each update.
- Rescheduling when entries or formatting preferences change.

A simple collection may use an array and scan for the earliest refresh instant. Larger collections may benefit from a priority queue ordered by refresh timestamp.

The library deliberately does not prescribe a particular scheduling architecture. Applications can choose an implementation appropriate to their framework, collection size and performance requirements.

### Virtualized collections

Applications using virtualized lists or tables can further reduce formatting operations by scheduling updates only for currently rendered entries.

When an entry becomes visible, format it using the current reference instant and calculate a new refresh hint.

When an entry leaves the rendered collection, unregister it from the scheduler.

This avoids maintaining timers for timestamps that are not currently presented to the user.

## Refresh scheduling and countdowns

The refresh API is designed specifically for relative and friendly timestamp representations.

It does not calculate refresh hints for `formatCountdown()` or `formatElapsedTime()`.

Live countdowns, stopwatches and elapsed-time displays have different scheduling requirements. Their update frequency typically depends on the displayed precision and the application's interaction requirements.

| Display type                         | Recommended scheduling strategy                     |
| ------------------------------------ | --------------------------------------------------- |
| Relative timestamp                   | `getNextRefreshAt()` with `kind: "relative"`        |
| Friendly timestamp                   | `getNextRefreshAt()` with `kind: "friendly"`        |
| Countdown with second precision      | Application-managed timer                           |
| Stopwatch with millisecond precision | Application-managed high-frequency updates          |
| Media playback position              | Media playback events or animation frames           |
| Calendar-relative date               | Application-managed local calendar boundary updates |

For countdowns, calculate the remaining duration from the original absolute deadline on every update.

Do not decrement a stored counter based solely on the number of timer callbacks, because callbacks may be delayed.

See Duration Formatting for examples of application-managed countdown clocks.

## Testing refresh calculations

Refresh calculations can be tested independently of browser timers or the current system clock.

Supply an explicit reference instant to obtain deterministic results.

The following example uses the built-in Node.js test runner:

``` typescript
import { test } from "node:test";
import assert from "node:assert/strict";

import { getNextRefreshAt } from "@stuebersystems/graffiti-temporal-kit";

test("refreshes at the next minute rounding boundary", () => {
  const next = getNextRefreshAt("2026-12-03T09:55:00Z", {
    now: "2026-12-03T10:00:00Z",
    unit: "minute",
    rounding: "round"
  });

  assert.equal(
    next?.toISOString(),
    "2026-12-03T10:00:30.000Z"
  );
});
```

Calendar-based refresh calculations can be tested in the same way:

``` typescript
test("refreshes friendly timestamps at local midnight", () => {
  const next = getNextRefreshAt("2026-12-03T09:55:00Z", {
    now: "2026-12-03T10:00:00Z",
    timeZone: "Europe/Berlin",
    kind: "friendly"
  });

  assert.equal(
    next?.toISOString(),
    "2026-12-03T23:00:00.000Z"
  );
});
```

Relevant test scenarios include rounding boundaries, automatic unit transitions, capped automatic unit selection, explicit-unit precedence, near-now thresholds, future targets, local midnight and daylight saving time transitions. When testing the local time-zone policy, account for the executing environment's current time zone.

Because refresh calculation does not create timers or modify external state, these tests do not require waiting for actual time to pass.

Application-level timer behavior can be tested separately using the testing framework's simulated timer facilities.

