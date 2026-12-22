# App Shell Constitution

The **local** constitution of the App Shell, the host that puts every micro app together into the product. It adds to the [global constitution](https://github.com/EugenioTesio/modular-flutter-app-container/blob/main/.specify/memory/constitution.md) (`.specify/memory/constitution.md` in the container repository), and never relaxes it.

**Extends**: global constitution 1.x

The App Shell has no code yet. Most rules come from the approved specifications, and its first specification starts from them. The ones marked **Proposed** were drafted with this file, and no specification covers them yet. Merging this file accepts them.

## Core Principles

### I. A Thin Host

- The App Shell MUST only choose, configure, and compose: the micro apps and their order, the brand, the state adapter, the environment values, and the vendors.
- It MUST NOT hold a business feature, a business rule, or a screen that a micro app could own.
- It reaches micro apps through their public entry points, and only to list them.

**Rationale**: whatever lives in the shell can't be run, tested, or released by one team alone.

```mermaid
flowchart TD
    shell["App Shell"]
    shell --> kit["core_kit<br/>re-exports Core"]
    shell --> apps["Micro apps<br/>home, accounts, transfers"]
    shell --> vendors["Vendor SDKs"]
    shell --> adapter["State adapter"]
    kit --> core["Core"]
    kit --> auth["Auth micro app"]
    core --> foundations["Foundations"]
    apps --> foundations
    auth --> foundations
```

### II. Start Through `core_kit`, as the Product

- The App Shell MUST depend on `core_kit`, call `.withAuth()`, and start with `CoreBootstrap.run`. It never wires the auth micro app by hand.
- Its host type MUST be `CoreHostType.appShell`.
- It MUST NOT pass overrides, stub endpoints, or stand-ins. Those belong to examples and tests.

```mermaid
sequenceDiagram
    participant Main as main()
    participant Vendor as Vendor SDKs
    participant Kit as core_kit
    participant Core as CoreBootstrap
    participant Apps as Micro apps
    Main->>Vendor: Start, with collection off
    Main->>Kit: CoreConfiguration(...).withAuth()
    Kit-->>Main: Configuration with authentication
    Main->>Core: run(configuration)
    Core->>Apps: initialize, auth first
    alt Everything is wired
        Core-->>Main: First screen
    else A wiring mistake
        Core-->>Main: The shell's exception screen, with retry
    end
```

### III. The Only Home of Vendor SDKs

- Analytics, crash reporting, and remote configuration SDKs MUST be dependencies of the App Shell only.
- Each vendor is one class that implements the Foundations contract: `Analytics`, `CrashReporter`, `AppLogger`, or `FeatureFlags`. Core receives it as it is, with no adapter.
- The App Shell starts its implementations before Core and disposes them after Core. Starting one MUST tolerate a hot restart.
- A vendor's own console printing MUST be off, so each event is printed once.
- Each environment has its own vendor project. Test data MUST NOT reach the production project.

### IV. The User Decides What Is Collected

- The App Shell owns consent. Until the user has made a choice, analytics and crash reports MUST NOT be collected or sent, and the vendors' platform settings MUST be off by default.
- A choice applies to the vendor's automatic collection too. **Proposed**: it takes effect without a restart.
- Values that describe one report go with that report, never into state that later reports share.

```mermaid
stateDiagram-v2
    [*] --> Undecided: first start
    Undecided --> Collecting: accepted
    Undecided --> NotCollecting: declined
    Collecting --> NotCollecting: withdrawn
    NotCollecting --> Collecting: accepted
```

### V. Own What the User Sees Between Micro Apps

- The App Shell MUST supply the not-found screen, the startup exception screen, and their texts in every supported language. Core has no texts.
- **Proposed**: the startup exception screen tells the user what they can do. It MUST NOT show an exception's text, an address, or a stack trace in production.
- The top-level brand is chosen here. Micro apps read it from the tree.

### VI. Releases Are Reproducible

- A release MUST be built from exact versions of Core, `core_kit`, the micro apps, and the vendors, and it states them.
- All modules MUST resolve to one version of Foundations.
- Debug symbols are kept for each release, so crash reports stay readable.
- Link domains and schemes, signing, and store settings live here, and nowhere else.

## Checks Handed to This Repository

Core has no app of its own, so these checks from specification 003 wait for the first host that adopts it. If no micro app's example has recorded one by then, the App Shell's first feature MUST run it:

| Check | Passes when |
|-------|-------------|
| V4 | Core's own startup work adds at most 500 ms before the first frame, in a release build on a mid-range phone |
| V5 | A production release build prints no Core record |
| V7 | Every declared route opens from a deep link on iOS and Android |
| V9 | After a reinstall on iOS and Android, the app starts signed out, and no earlier secure value can be read |

V12, the time a developer needs to run a micro app's example, belongs to the micro apps' repositories.

## Open Decisions

These are undecided on purpose. The App Shell's first specification settles them, and this file is amended with the result:

1. **Starting a vendor that needs Flutter's binding before `CoreBootstrap.run`.** Core creates the binding inside its own guard zone, and a host never creates it first (research R29 of specification 003).
2. **Production.** The auth micro app refuses to start in production until it has a real backend.
3. **The route shown first**, and the navigation that holds the micro apps together.

## Governance

The global constitution's rules on precedence, amendments, versioning, and compliance apply. A change to this file goes through a pull request in this repository.

**Version**: 1.0.0 | **Ratified**: 2026-12-22 | **Last Amended**: 2026-12-22
