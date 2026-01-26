This application comes with a set of config files. See example configurations [here](https://github.com/EvenAR/aman-dman/tree/main/aman-dman-client/config). When downloading the release files you will find `*.schema.yaml`-files where all possible values are listed. 

💡 Tip: Install the [VSCode YAML extension from Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) to get help writing valid config files.

## `airports.yaml`

To be able to connect the AMAN to an airport, the airport location and all its runway thresholds must be defined in this file.


## `settings.yaml`

This defines general application settings, including available timeline configurations for each airport.


## `stars/<airport-icao>.yaml`

These files should define typical altitudes and airspeed along each STAR for an airport. This will make descent trajectories and estimated landing times more accurate.