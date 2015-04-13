```Yaml
settings:
  # Default group for players not in database
  default-group: Default
  # Should default group be applied for players that explicitly have other group?
  always-inherit-default-group: true
  # Should permission * be treated as server operator status.
  # Plugin will set and remove OPs automatically.
  treat-asterisk-as-op: true
  # How often should plugin reload database contents into local cache.
  auto-reload-delay-sec: 900
  # How ofter should plugin check if player have moved between different regions.
  region-finder-thread-granularity-msec: 1000
  integration:
    # Use WorldGuard (6+) as region provider?
    worldguard: true
    # Use Residence as region provider?
    residence: true
  use-metrics: true
  connection:
    database: localhost:3306/minecraft
    username: user1
    password: pass1
    prefixes: rscp_
  slot-limits:
    administrators: 5
    premium: 25
  maintenance-mode: ''
  # We have english and russian out of the box.
  language: russian
internal:
  version: 3
```