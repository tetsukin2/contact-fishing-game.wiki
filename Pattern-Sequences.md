# How Pattern Sequences Are Played
## Pattern Sequence Selection
When you call `PlayPatternSequence`, you specify the name of the pattern sequence, which finger(s) (`THUMB`, `INDEX`, or `BOTH`) should play it, and whether it should loop.

## Pattern Lookup and Encoding
The class looks up the requested sequence from preloaded and encoded pattern lists for the thumb and index. Each sequence consists of a list of encoded Braille patterns, which are converted from the raw data at startup.

## Coroutine Playback
If a valid sequence is found, a coroutine (`RunSequence`) is started (if not already running). This coroutine is responsible for sending the encoded Braille patterns to the hardware at regular intervals, defined by `PatternDelay`.

## Pattern Advancement
On each interval:
- The next pattern in the sequence is selected for each active finger.
- The encoded values are sent to the Braille device
- If looping is enabled, the sequence wraps around; otherwise, it stops when the end is reached.

## Stopping and Events
You can stop playback for a specific finger or both. When a sequence finishes (and is not looping), an event (`PatternEnded`) is triggered for that finger. When no sequence is active for either the thumb or index finger, the coroutine is stopped.
