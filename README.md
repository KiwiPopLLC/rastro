# Rastro

Rastro is a planned tracing library for [Rattle](https://github.com/anthropics/rattle). It will associate structured events with spans so a developer can follow one operation across asynchronous calls.

**Status** — Design stage. No implementation has been released.

## First milestone

Run two interleaved [Rokio](https://github.com/KiwiPopLLC/rokio) tasks, each with a distinct request span. Capture events in memory and check that each event keeps its original span after an await, even when the other task runs in between.
