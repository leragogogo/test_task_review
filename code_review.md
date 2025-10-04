# Findings

## Wrong usage of global id

**Lines:** 28 (inside the `setWaitingInterval` function)

**Issue:** `waitingIntervalId` is a global mutable variable that is used in setTimeout's callback. If multiple intervals are started, they will share this variable and override each other's entries in the map.

**Fix:** Capture id locally.

## Handler arguments not spread

**Lines:** 31

**Issue:** This passes a single array instead of multiple arguments.

**Fix:** `handler(...argsInternal)`

## Timeout array mutates

**Lines:** 27 and 5 (mutating happens inside `getLastUntilOneLeft` function).

**Issue:** Array passed by user mutates. This can lead to unexpected side effects.

**Fix:** Copy the timeouts array at the start of the `setWaitingInterval` function.

## No cleanup of map entries

**Lines:** 50

**Issue:** Entry remains in map after `clearTimeout`.

**Fix:** Add `map.delete(intervalId)`.

## Naming

1. `map` => `intevals`: The `map` name is to generic. The name should describe what the map holds.

2. `getLastUntilOneLeft` => `nextDelayOrLast`: The initial name doesn't describe what the function actually does.

