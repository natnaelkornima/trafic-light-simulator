# Traffic Light Sequencer

A JavaScript project that simulates a traffic light system using configurable phases, cycle repetition, fault detection, and elapsed-time tracking.

## Features

- **Run Traffic Light Sequence:** Executes traffic light phases for a specified number of cycles.
- **Fault Detection:** Stops the sequence if a traffic light configuration has a fault.
- **Phase Validation:** Detects phases with invalid durations (zero or negative) and skips them.
- **Timeline Generation:** Calculates and records cumulative elapsed time for every phase.
- **Multiple Cycles:** Supports repeating traffic light sequences.

## Functions

### `runSequence(config, cycles)`

Runs the traffic light sequence using the provided configuration.

- Checks whether phases exist.
- Checks for system faults.
- Skips phases with invalid durations.
- Displays the active traffic light color and its duration.
- Repeats the sequence for the requested number of cycles.

### `generateTimeline(config, cycles)`

Generates an array containing the cumulative elapsed time after each phase.

- Processes every phase across the requested cycles.
- Adds each phase duration to the elapsed time.
- Stores each cumulative time in an array.
- Returns the completed timeline.

## Technologies Used

- JavaScript

## Example

```javascript
console.log(generateTimeline(config1, 1));
// [5, 7, 11]

console.log(generateTimeline(config1, 2));
// [5, 7, 11, 16, 18, 22]
```

## What I Learned

- Working with JavaScript objects and arrays.
- Using nested `for` loops.
- Implementing conditional statements.
- Using `return` to stop function execution.
- Using `continue` to skip loop iterations.
- Managing cumulative values with an accumulator.
- Adding elements to arrays using `push()`.
- Separating simulation logic from timeline calculations.

## Author

Natnael Kornima
