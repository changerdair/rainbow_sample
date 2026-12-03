# Selecting tests from observed dependencies

Rainbow's script tests can depend on files outside the Python import graph. The recorder observes opens, executions, metadata reads, directory listings, and paths that were absent at recording time. The selector compares the map's recorded revision with the proposed change. New and partially observed modules receive conservative treatment.

In the selector PR's development checks, four single-file diffs selected **95, 68, 61, and 198 modules out of 418**. The PR's own broader diff, which added files to the test directory, selected all 421 modules. These are selection counts reported in the PR and show how the choice varies with the diff.

The selector landed in shadow mode. Its output could be inspected before it controlled local runs. The push-mode design falls back to the full suite when inputs are unreliable, such as a dirty tree, an unusable map revision, or the wrong interpreter. The full CI suite supplies comparison evidence for detecting misses.

See [ADR-0053](../adrs-full/ADR-0053-test-impact-selection.md) and the [recorder case](agent-led-recorder.md).
