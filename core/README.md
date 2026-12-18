# Shared Rust core

The shared Rust plugin compatibility core belongs here. It must implement Valenced's custom version ordering and repository/manifest validation before runtime integration.

Do not use standard SemVer as a drop-in replacement: upstream Valenced uses a custom numeric/dotted version scheme and custom range rules.
