# Dependencies

This document records the rationale for each third-party dependency (see RULES.md §18).

## github.com/nlink-jp/toml

- **Purpose**: Parse the TOML system config file (`config.toml`) (strict: an unknown key is an error).
- **Why this library**: The organization's own TOML decoder (standard library only), so the tool carries no TOML code from outside the organization.
- **License**: MIT

## gopkg.in/yaml.v3

- **Purpose**: Parse the YAML switches definition file (`switches.yaml`).
- **Why YAML for switches**: The switches file is user-facing classification data (a list of tag/description pairs). YAML's list syntax (`- tag: foo`) is more readable and concise than TOML's array-of-tables (`[[switches]]`) for this use case.
- **Why not in-house**: YAML's grammar complexity warrants a library.
- **License**: MIT and Apache 2.0
