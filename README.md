# tcx-tools

CLI utilities for manipulating TCX (Training Center XML) files.

## add-distance

Injects a total distance into a TCX file, distributing it across trackpoints
proportionally by elapsed time. Useful for indoor cycling workouts (e.g. from
Xert/Sauce for Strava) that produce TCX files without distance data, which some
platforms reject on upload.

### Usage

```
# Overwrite in-place
add-distance ride.tcx 25.0

# Write to a new file
add-distance ride.tcx 25.0 --output ride-with-distance.tcx
```

The distance argument is in **kilometers**.

### Behavior

- Distributes distance across trackpoints proportionally by elapsed time within each lap
- For multi-lap files, allocates distance to laps proportional to their duration
- Adds or updates `<DistanceMeters>` on both `<Lap>` and `<Trackpoint>` elements
- Preserves all XML namespaces and prefixes (uses lxml)
- Prints a summary to stderr

### Requirements

- Python 3
- [lxml](https://lxml.de/) (`pip install lxml`)
