Example configs are available [here](https://github.com/EvenAR/aman-dman/tree/main/aman-dman-client/config). The release also includes `*.schema.yaml` files listing all available options.

> [!TIP]
> Install the [YAML extension by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) for VS Code to get autocompletion and validation while editing config files.

## `airports/<icao>.yaml`

One file per airport. At minimum you need the airport location and runway threshold locations. These are used for wind fetching and trajectory calculations.

```yaml
# ENGM.yaml
location:
  latitude: 60.19250943987119
  longitude: 11.096549971455543

runwayThresholds:
  19L:
    location:
      latitude: 60.20116653568569
      longitude: 11.12244616482607
    elevation: 681
    trueHeading: 196
```

### Sequencing horizons

> [!TIP]
> For more flexibility, use areas (described below). When areas are defined, these time horizons are not used.

Controls how far out aircraft enter the active sequence and the locked window. Uses [ISO 8601 duration format](https://en.wikipedia.org/wiki/ISO_8601#Durations).

```yaml
# ENGM.yaml
sequencingHorizon: PT60M
lockedHorizon: PT10M
```

### Areas

Named polygons used for `sequencingArea` and `frozenSequenceArea`. Boundary points use EuroScope coordinate format and must form a closed polygon (last point = first point).

- **Sequencing area = where order is built.**
  This should cover feeder routes and inbound flows where aircraft are still being arranged and can be resequenced. This is where AMAN starts giving TTL/TTG advisories.
- **Frozen area = where order is fixed.**
  Typically starts at the point where sequencing is physically executed (e.g. Point Merge arcs or final vectoring area).

> [!TIP]
> Use the dot-command `.sline2` in EuroScope ([see docs](https://www.euroscope.hu/wp/command-line-reference/)) do generate the coordinates. After pasting it into the `yaml` file, make sure you manually "close" the polygon by creating a line from the last coordinate to the first coordinate (see example below) 

```yaml
# ENGM.yaml
areas:
  commonFrozenArea:
    ceilingFt: 13000  # Optional: don't include aircraft above this altitude
    boundary:
      - N062.10.29.357 E006.13.22.264 N062.08.59.956 E015.50.34.198  # .sline2 output
      - N062.08.59.956 E015.50.34.198 N056.33.44.708 E016.01.03.869  # .sline2 output
      - N056.33.44.708 E016.01.03.869 N056.37.28.211 E005.45.38.132  # .sline2 output
      - N056.37.28.211 E005.45.38.132 N062.10.29.357 E006.13.22.264  # last coordinate -> first coordinate
```

### Arrival profiles

Defines expected speeds and altitudes along each STAR, used to improve trajectory accuracy. Runway patterns and arrival names support multiple wildcards (`*`). Profiles are evaluated in order, top to bottom. For a given aircraft, all profiles whose `arrivalName` pattern matches are applied, with later entries overriding earlier ones fix by fix.

```yaml
# ENGM.yaml
arrivalProfiles:
  19*:
    - arrivalName: "*"                       # applies to all arrivals — sets the baseline
      sequencingArea: commonSequencingArea   # AMAN will be working on the arrival sequence for aircraft inside this area
      frozenSequenceArea: commonFrozenArea   # When aircraft enters this area, the arrival order is locked
      fixes:
        - { fix: TITLA, speed: 200, altitude: 5000 }
        - { fix: OSPAD, speed: 180, altitude: 4000 }
    - arrivalName: "RIPAM*"                  # also matches RIPAM arrivals — overrides/adds fixes
      fixes:
        - { fix: GM451, speed: 250, altitude: 12000 }
```

### Independent runway systems

Aircraft approaching runways in different runway systems will be treated as independent for the sequencing logic.
For example, aircraft approaching 07L and 07R are independent while 07C and 07R are treated as dependent.

For runways that are part of the same system (dependent), arrivals will be scheduled using a staggered/segregated pattern based on the configured minimum separation.

By default all runways of an airport are considered to be a single system where all runways are dependent.

```yaml
# EDDF.yaml
independentRunwaySystems:
  - ["07L"]
  - ["07C", "07R"]
  - ["25R"]
  - ["25C", "25L"]
```

### Feeder fixes

Feeder fixes can be used to group and display aircraft by arrival entry fix rather than by runway. This is useful for modeling upstream arrival streams, showing where traffic enters the system, and building timelines around flow-in points instead of touchdown time.

```yaml
# ENGM.yaml
feederFixes: ["LUNIP", "ADOPI", "ESEBA", "BELGU", "INREX", "RIPAM", "VALPU", "INSUV", "TITLA", "BAVAD"]
feederFixTimelineArrivalLabelLayoutId: "osloArr"
```


> [!NOTE]
> TTL/TTG advisories are still based on landing time, not feeder fix time.

## `settings.yaml`

General app settings, label layouts, and the connection config.

```yaml
connectionConfig:
  atcClient:
    host: "localhost"
    port: 12345
  masterSlaveApi:
    host: "https://aman-dman-api.fly.dev"

arrivalLabelLayouts:
  osloArr:
    - { src: assignedRunway, w: 4 }
    - { src: callSign, w: 8 }
    - { src: distanceBehindPreceding, w: 5, align: right }
```

## `timelines.yaml`

Defines the timeline views shown in the app. Timelines can be runway-based or feeder-fix-based.

```yaml
timelines:
  ENGM:
    defaults:
      defaultArrivalLabelLayoutId: "osloArr"
      defaultDepartureLabelLayoutId: "osloDep"
    runwayBased:
      - timelineTitle: "19R/19L"
        left: ["19R"]
        right: ["19L"]
    feederFixBased:
      - timelineTitle: "VALPU / INSUV"
        left: ["VALPU"]
        right: ["INSUV"]
```