# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

openCRX is an enterprise-level, open-source CRM (Customer Relationship Management) system built on the openMDX framework. It is a **model-driven application** where the core business objects are defined using UML models that generate Java code, database schemas, and API interfaces.

**Key Architecture Principle:** This is NOT a typical Java application. The data model is the source of truth, defined in UML files (`.uml`) located in `core/src/model/emf/`. These models are processed by openMDX code generators to produce Java classes, JPA mappings, and database schemas.

## KCX Customizations (fork branch `kcx-6.0.3`)

This fork adds **`channelIds` to `CrxObject`** (`core/src/model/emf/org.opencrx.kernel.generic.uml`) — a multivalued `String` for universal multi-tenant channel scoping. Since `CrxObject` is the root of (almost) every OpenCRX entity, all entities inherit it. That single model edit is the whole "Add kcx overrides" change.

### Two consumable artifacts — publish BOTH

Downstream KCX projects (e.g. `kcx-engine`) need two *different kinds* of output from patched OpenCRX (rebranded + published by **kcx-hub**, not this fork):

| Artifact | What it is | Used for |
|----------|-----------|----------|
| `de.keesolutions.lib:kcrx-core:6.0.3` | the **compiled** opencrx-core (`.class` + xmi1 runtime model + JPA maps); channelIds baked in | compile + runtime classpath |
| `de.keesolutions.lib:kcrx-core-models:6.0.3` | the **enhanced EMF `.uml` model source** (channelIds on CrxObject) | downstream **code generation** (`generate-model`) |

**Why both (the trap):** a downstream project that defines a *new native root entity* (one that `extends CrxObject`) generates its JPA code **locally, against the model**. If that model is stock `opencrx-core-models` (no channelIds), the generated entity won't implement `setChannelIds` — but the compiled `kcrx-core` `CrxObject` declares it abstract → `is not abstract and does not override setChannelIds`. **Shipping only the compiled `kcrx-core` is not enough**; the enhanced *model* must be published too, otherwise downstream new roots can't inherit channelIds (and would be forced to wrongly re-declare it). Existing kernel entities and subclasses of *concrete* roots (e.g. `product1.AbstractProduct`) are unaffected — they inherit the compiled impl. `kcrx-core` alone can't feed `generate-model` either: it's the compiled output and contains **zero `.uml`**.

### Publishing the enhanced model

This fork stays **vanilla-coordinated**: the `opencrxCoreModels` publication
(`publish/build.gradle.kts`) packages `core/build/generated/sources/model/opencrx-core.openmdx-emf.zip`
(produced by `generate-model`) as **`org.opencrx:opencrx-core-models:6.0.3-kcrx`** —
the same coordinates official OpenCRX + the kcx-hub patch produce in CI. Do **not**
rebrand here.

The `de.keesolutions.lib:kcrx-core-models` rebrand + GitHub Packages publish lives
in **kcx-hub** (`libs/kcrx-core-models`, a root subproject), exactly parallel to how
the compiled `kcrx-core` lib is rebranded there. That module resolves the `…-kcrx` ZIP
from mavenLocal and re-publishes it verbatim (`packaging=zip`).

```bash
# local proof only -> ~/.m2 as org.opencrx:opencrx-core-models:6.0.3-kcrx :
./gradlew :core:generate-model
./gradlew :publish:publishOpencrxCoreModelsPublicationToMavenLocal
# GitHub publish happens in kcx-hub: push tag `kcrx-core-models/v6.0.3`
# (.github/workflows/publish-opencrx-lib.yml), or:
#   cd <kcx-hub> && ./gradlew :kcrx-core-models:publish   (with a write:packages token)
```

## Build System

### Gradle Build Configuration

- **Build Tool:** Gradle with Kotlin DSL (`.gradle.kts` files)
- **Java Version:** Java 21 (configured in `build.properties` as `target.platform=VERSION_21`)
- **Current Version:** 6.0.3-kcrx (customized fork indicated by `-kcrx` suffix)
- **Projects:**
  - `buildSrc`: Custom Gradle plugin for openCRX-specific build tasks (written in Kotlin)
  - `core`: Main application code, models, and web resources
  - `publish`: Maven publication configuration for releases

### Essential Build Commands

```bash
# Build the entire project (includes model generation, compilation, WAR/EAR packaging)
./gradlew build

# Clean build artifacts
./gradlew clean

# Generate models from UML definitions (critical step before compilation)
./gradlew generate-model

# Build specific artifacts
./gradlew core:deliverables          # Core JARs only
./gradlew core:opencrx.ear          # Complete EAR file

# Run tests
./gradlew test                       # All tests
./gradlew core:test                  # Core module tests only

# View all available tasks
./gradlew tasks --all
```

### Key Dependencies

Core dependencies are defined in `build.properties` and managed by the custom openCRX Gradle plugin:
- **openMDX:** 4.21.0 (framework foundation)
- **OpenJPA:** 4.0.+ (JPA implementation)
- **Jakarta EE:** 10.0.+
- **Apache POI:** 5.4.+ (Office document handling)
- **iText PDF:** 5.5.+
- **HSQLDB:** 2.7.4 (embedded database)

## Project Structure

### Source Organization

```
opencrx/
├── buildSrc/                          # Custom Gradle plugin (25 Kotlin files)
│   └── src/main/kotlin/org/opencrx/gradle/
│       ├── OpencrxPlugin.kt           # Main plugin defining build tasks
│       ├── GenerateModelsTask.kt      # Model generation from UML
│       ├── CoreJarTask.kt, ClientJarTask.kt, etc.
│       └── [Various WAR/EAR packaging tasks]
├── core/
│   ├── src/
│   │   ├── model/emf/                 # UML MODEL FILES (source of truth!)
│   │   │   ├── models.uml             # Root model
│   │   │   ├── org.opencrx.kernel.*.uml  # Domain models (account, activity, etc.)
│   │   │   └── org.opencrx.application.*.uml
│   │   ├── main/java/org/opencrx/     # Business logic and backend code
│   │   │   ├── application/           # Application layer (CalDAV, CardDAV, REST, etc.)
│   │   │   ├── kernel/                # Core business modules
│   │   │   │   ├── account1/          # Account management
│   │   │   │   ├── activity1/         # Activities/tasks
│   │   │   │   ├── contract1/         # Contracts
│   │   │   │   ├── product1/          # Products/inventory
│   │   │   │   ├── backend/           # Backend implementations
│   │   │   │   └── utils/             # Utility classes
│   │   │   ├── generic/               # Generic/shared functionality
│   │   │   ├── mail/                  # Email integration
│   │   │   └── security/              # Security layer
│   │   ├── data/                      # Deployment resources
│   │   │   ├── org.opencrx/           # Main portal web application resources
│   │   │   │   ├── WEB-INF/           # Web app config
│   │   │   │   ├── wizards/           # UI wizards
│   │   │   │   └── [JSP pages, JS, CSS, images]
│   │   │   ├── org.opencrx.caldav/    # CalDAV module
│   │   │   ├── org.opencrx.rest/      # REST API module
│   │   │   └── [other web modules]
│   │   │   └── opencrx-core-CRX.ear/  # EAR deployment descriptor
│   │   ├── test/java/org/opencrx/     # Unit and integration tests
│   │   │   ├── kernel/api/TestApi.java
│   │   │   └── kernel/utils/TestUtils.java
│   │   ├── sql/                       # SQL schemas for different databases
│   │   └── sample/                    # Sample applications/code
│   └── build/generated/sources/       # GENERATED CODE (do not edit directly!)
│       ├── java/main/                 # Generated Java classes from UML
│       └── model/                     # Generated model artifacts
├── publish/                           # Maven publication configuration
├── installer/                         # Installation resources
└── build.properties                   # Dependency versions
```

## Model-Driven Development Workflow

**CRITICAL:** When modifying the data model or adding new business objects:

1. **Edit UML models** in `core/src/model/emf/*.uml` using a UML editor (e.g., Papyrus)
2. **Regenerate code:** `./gradlew generate-model`
   - This invokes openMDX XMIExternalizer to process UML and generate:
     - Java entity classes (JPA annotated)
     - JMI interfaces
     - CCI2 interfaces
     - Database schemas
3. **Implement business logic** in `core/src/main/java/org/opencrx/` (never edit generated code)
4. **Build and test:** `./gradlew build test`

**Never directly edit generated Java classes** in `build/generated/sources/` - changes will be overwritten on next model generation.

## Module Architecture

The application is packaged as a Java EE EAR with multiple WARs:

- **opencrx-portal.war**: Main web UI
- **opencrx-rest.war**: REST API
- **opencrx-caldav.war**: CalDAV server
- **opencrx-carddav.war**: CardDAV server
- **opencrx-webdav.war**: WebDAV server
- **opencrx-imap.war**: IMAP server
- **opencrx-ical.war**: iCal support
- **opencrx-vcard.war**: vCard support
- **opencrx-bpi.war**: Business Process Integration
- **opencrx-calendar.war**: Calendar application
- **opencrx-contacts.war**: Contacts application
- **opencrx-documents.war**: Document management

## Testing

Tests use JUnit 5 and are located in `core/src/test/java/org/opencrx/`.

```bash
# Run all tests (requires 4GB heap configured in gradle.properties)
./gradlew test

# Run specific test class
./gradlew test --tests TestApi

# Debug with verbose output
./gradlew test --info
```

Test runtime configuration supports multiple databases:
- SQLite (for fast unit tests)
- HSQLDB (embedded)
- PostgreSQL

## Version Management

- **Main version:** Defined in `build.gradle.kts` line 59: `version = "6.0.3-kcrx"`
- **Branch:** Current working branch is `kcx-6.0.3` (KCX customizations)
- **Main branch:** `master` (for pull requests)
- **Dependencies:** Managed in `build.properties`

## Custom Gradle Plugin

The `buildSrc` module contains a sophisticated custom Gradle plugin (`org.opencrx.gradle.OpencrxPlugin`) that:
- Defines all packaging tasks (JARs, WARs, EAR)
- Manages model generation pipeline
- Handles dependency resolution for openMDX artifacts
- Configures 25+ specialized build tasks

When modifying the build, look in `buildSrc/src/main/kotlin/org/opencrx/gradle/`.

## Important Build Artifacts

Generated in `core/build/`:
- `lib/opencrx-core.jar` - Core business logic
- `lib/opencrx-client.jar` - Client API
- `lib/opencrx-core-config.jar` - Configuration
- `opencrx.ear` - Complete deployment archive

## Development Notes

- **Heap Size:** Build requires 4GB JVM heap (`org.gradle.jvmargs=-Xmx4g` in `gradle.properties`)
- **Eclipse Integration:** Eclipse project files can be generated with `./gradlew eclipse`
- **Model Editing:** Use Eclipse Papyrus or similar UML 2.x tool for `.uml` files
- **Code Style:** Follow existing patterns in the codebase, especially for AOP2 (Aspect-Oriented Programming) backend implementations in `kernel/aop2/` and `kernel/backend/`

## Publishing

The `publish` module handles Maven artifact publication. Artifacts are published to:
- `build/repos/releases` (for release versions)
- `build/repos/snapshots` (for SNAPSHOT versions)

GPG signing is optional for local builds (controlled by `signing.keyId` property check).

## External Documentation

For comprehensive user and developer documentation, see:
- https://github.com/opencrx/opencrx-documentation
- http://www.opencrx.org

## Security

Report security issues to: security@opencrx.org (see SECURITY.md for details)
