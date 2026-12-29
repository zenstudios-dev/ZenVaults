# ZenVaults

[![Build](https://github.com/zenstudios-dev/ZenVaults/actions/workflows/build.yml/badge.svg)](https://github.com/zenstudios-dev/ZenVaults/actions/workflows/build.yml) [![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE) [![Java](https://img.shields.io/badge/Java-21%2B-orange.svg)](https://adoptium.net/)

A customizable, persistent personal inventory vault system for **Paper, Purpur, and Folia** Minecraft servers.

> **Status:** Phase 0 — Project Foundation (`0.1.0-SNAPSHOT`). Only the Gradle project scaffold, `ZenLib` runtime verification, and plugin lifecycle shell are implemented. Vault storage, locking, GUIs, and commands are planned.

---

## Project Overview

ZenVaults provides players with persistent, customizable personal (and optionally shared) inventory vaults with permission-based limits, economy upgrades, administrative inspection, and offline access. Transactional persistence, version-safe item serialization, and strict concurrency/locking controls are treated as first-class architectural requirements to prevent inventory duplication, race conditions, and item loss—including under simultaneous access or server restarts.

---

## Feature Overview: Implemented vs. Planned

### Implemented (Phase 0 Foundation)

- Gradle 9.9.4 Kotlin DSL project targeting Java 21 bytecode and Paper 1.21 API (`paper-plugin.yml`).
- Required runtime dependency declaration on `ZenLib` (`load: BEFORE`, `required: true`, `join-classpath: true`) with startup API compatibility verification (`ZenVaultsPlugin`).
- JUnit 5 test harness, Spotless formatting, `-Xlint:all -Werror`, and GitHub Actions CI workflow.

### Planned Functionality (Not Yet Implemented)

- **Personal Vaults:** Multiple personal vaults per player, configurable vault sizes (9–54 slots), permission-based vault limits, rank-based features, custom vault names and icons, and configurable item restrictions (whitelists/blacklists).
- **Economy & Progression:** Optional economy-based vault purchases and size upgrades.
- **Management & Access:** Interactive vault selection GUI, administrative live and offline vault inspection/editing, optional shared vaults, and configurable vault access restrictions.
- **Data Integrity & Concurrency:** Persistent async SQLite storage (extensible to MySQL/PostgreSQL for future networks), explicit vault session ownership/locking for simultaneous access safety, and duplication/data-loss protections.

---

## Compatibility

### Minecraft & Server Platform Compatibility Matrix

ZenVaults targets **Minecraft 1.21 through 26.4.1** on **Paper, Purpur, and Folia** (wherever published server builds exist). Spigot and CraftBukkit are unsupported.

| Minecraft Version | Required Server Java | Paper | Purpur | Folia | Testing Status |
|---|---|---|---|---|---|
| 1.21 – 26.3 | Java 21 (1.21.x) / Java 25 (26.x) | Intended | Intended | Intended (where Folia builds exist) | Unverified on live servers |
| 26.4 | Java 25 | Experimental (alpha) | Experimental | Unavailable | Unverified on live servers |
| 26.4.1 (Primary Target) | Java 25 | Experimental (`26.4.1.build.93-beta`) | Experimental | Unavailable (latest Folia is `26.3`) | Unverified on live servers |

- `folia-supported: true` is **intentionally omitted** from `paper-plugin.yml` until cross-region vault session locking and entity-scheduled inventory synchronization are implemented and verified on live Folia servers.
- Single-JAR builds emit Java 21 bytecode (`--release 21`) compiled against `paper-api:1.21-R0.1-SNAPSHOT`.

### Java Requirements

- **Runtime:** Java 21 (Minecraft 1.21.x) or Java 25 (Minecraft 26.x)
- **Build Toolchain:** JDK 21 (default) or JDK 25 (`-PbuildJava=25`)

---

## Dependencies & Optional Integrations

- **Required Runtime Dependency:** **ZenLib** (`>= 0.1.0`, installed separately in `plugins/`).
- **Planned Optional Integrations (Not Yet Implemented):**
  - Economy providers (Vault / VaultUnlocked via ZenLib for vault purchases and upgrades)
  - LuckPerms (rank/permission-based vault counts and row limits)
  - PlaceholderAPI (vault counts, unlocked slots)
  - Custom item plugins (Nexo, ItemsAdder — safe item serialization and icon customization)

---

## Installation

> No releases have been published yet. To run the Phase 0 foundation snapshot:

1. Build `ZenLib` and `ZenVaults` from source.
2. Place both `ZenLib-0.1.0-SNAPSHOT.jar` and `ZenVaults-0.1.0-SNAPSHOT.jar` in your server's `plugins/` folder.
3. Start the server; ZenVaults will verify `ZenLib` availability and log startup.

---

## Configuration

No configuration files are generated in Phase 0. Future phases will introduce validated YAML configuration for default vault counts/sizes, item restrictions, economy pricing, autosave/flush intervals, and localized MiniMessage templates.

---

## Commands and Permissions

No commands or permissions are implemented in Phase 0.

---

## Building from Source & Development Setup

ZenVaults resolves `ZenLib` automatically via a Gradle composite build when `ZenLib` is located at `../ZenLib`:

```bash
./gradlew clean check build --no-daemon
./gradlew clean check build --no-daemon -PbuildJava=25
```

Override the ZenLib path with `-PzenLibDir=/path/to/ZenLib`, or run `./gradlew publishToMavenLocal` in `ZenLib`.

Output artifact: `build/libs/ZenVaults-0.1.0-SNAPSHOT.jar`.

---

## Developer API

A public developer API (`com.zenstudios.zenvaults.api`) for querying vault metadata and integrating with vault open/save events is **planned** for future phases. None is published in Phase 0.

---

## Development Roadmap

- **Phase 0 — Project Foundation & Documentation (Current):** Gradle Kotlin DSL scaffold, `ZenLib` dependency wiring, unit tests, CI workflow, and documentation.
- **Phase 1 — Storage Engine, Serialization & Session Locking:** Versioned item serialization, transactional async SQLite repository via ZenLib (abstracted for future MySQL/PostgreSQL), explicit session locking to prevent concurrent duplication, and pure-Java concurrency tests.
- **Phase 2 — Core Personal Vaults & Restrictions:** Opening/saving personal vaults, permission-based vault limits and sizes, item blacklists/whitelists, and clean disconnect/shutdown flushes.
- **Phase 3 — Selection GUI, Customization & Admin Tools:** Interactive vault picker GUI, custom vault names/icons, and live/offline administrative inspection.
- **Phase 4 — Economy Upgrades, Shared Vaults & Integrations:** Vault purchasing/upgrading via ZenLib economy, optional shared vaults with safe multi-viewer coordination, and PlaceholderAPI/custom-item support.
- **Phase 5 — Duplication Auditing, Multi-Version & Folia Verification:** Concurrent access & crash-recovery testing on Paper/Purpur/Folia across 1.21–26.4.1 and `1.0.0` release preparation.

---

## Known Limitations

- Phase 0 contains only the plugin foundation and `ZenLib` verification; no vault storage, GUIs, or commands exist yet.
- Not yet tested on live Paper, Purpur, or Folia servers.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and pull request guidelines.

---

## License

ZenVaults is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE).
