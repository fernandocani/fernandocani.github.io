# Tickets worked on (remote commits)

## Refresh this file (for you)

Copy into Cursor chat when you want an incremental update:

```text
Update tmp/Jira/remote-tickets-fernando-cani.md using the "Agent refresh" section below: git fetch origin, only commits after last_scan_utc, add new tickets / extend changed ones, refresh the TL;DR, then bump last_scan_utc and stats.
```

## Agent refresh

**Do not** rebuild ticket sections that are already in this file unless new remote commits exist for that ticket after `last_scan_utc`. **Do** append new `## MNT-…` sections, merge extra commits into existing sections when needed, and refresh the TL;DR from the full picture.

| Field | Value |
| --- | --- |
| `last_scan_utc` | **2026-11-10** (end of day UTC; scans through commits on `origin` as of fetch on this date) |
| `authors` | `Fernando Cani` / `f.cani-dt@kaizengaming.com`, `fernandocani@outlook.com` |
| `git_log_author` | `git log --remotes --extended-regexp --author='^(Fernando Cani\|f\.cani-dt\|fernandocani) <'` |
| `tickets_documented` | **49** — see checklist below |
| `commits_in_scope` | **188** on `origin` at last scan |

**Incremental log (commits after last scan only):**

```bash
git fetch origin
git log --remotes --extended-regexp \
  --author='^(Fernando Cani|f\.cani-dt|fernandocani) <' \
  --since='2026-11-11' \
  --format='%h %ci %s'
```

Parse `MNT-\d+` (and merge-branch names like `internal/MNT-1234`) from subject/body. For merge commits you authored, include substantive commits from the merged branch (`git log <merge>^2 --not <merge>^1` with the same `--author` filter).

**Tickets already documented (do not duplicate from scratch):**

`MNT-1036` `MNT-1037` `MNT-1038` `MNT-1039` `MNT-1057` `MNT-1141` `MNT-1143` `MNT-1162` `MNT-1173` `MNT-1174` `MNT-1268` `MNT-1312` `MNT-1324` `MNT-1331` `MNT-1362` `MNT-1371` `MNT-1383` `MNT-1396` `MNT-1410` `MNT-1469` `MNT-1507` `MNT-1519` `MNT-1528` `MNT-1616` `MNT-1665` `MNT-1704` `MNT-1736` `MNT-1737` `MNT-1738` `MNT-1784` `MNT-1785` `MNT-1786` `MNT-1790` `MNT-1798` `MNT-1863` `MNT-1870` `MNT-1874` `MNT-1894` `MNT-1939` `MNT-1942` `MNT-1969` `MNT-2095` `MNT-2282` `MNT-2297` `MNT-2312` `MNT-2324` `MNT-2325` `MNT-2329` `MNT-2346`

**After each refresh:** set `last_scan_utc` to today (UTC), update `tickets_documented` / `commits_in_scope` if you recount, adjust TL;DR dates/counts, and change `--since` in the incremental command to **the day after** the new `last_scan_utc`.

---

## TL;DR

From **Jan 2025 → late 2026**, **49 MNT tickets** and **~188 pushed commits** on `iosnative` tell a clear arc: ramp-up on real features, then sustained ownership of **platform plumbing** (networking, session/user core, app composition) and **engineering systems** (CI, release automation, agents).

**Product & app architecture**

- Started with **coordinator/MVP onboarding** on Hub, Launch, Territory resolution, and Casino Free Spins (**MNT-1036–1039**).
- Shipped **HTTP-layer behavior** (VPN ban, maintenance mode) and a **dependency-injected HTTP client** (session, captcha, interceptors; clearer errors) — foundations for all brands (**MNT-1057**, **1268**, **1312**, **1331**, **1362–1383**, **1616**).
- Led a major **UserController decoupling**: slimmer user/session orchestration, bonus collection split, removal of Sportsbook UI coupling, CacheManager packaged in SPM (**MNT-1704**, **1736–1738**, **1939**).
- Drove the **AppCoordinator composition root**: `AppCoordinatorDependencies`, module factories, `AppDelegate` wiring, and published architecture docs (**MNT-1784–1798**).
- Targeted product fixes: **AppsFlyer first-time deposit**, **live streaming** without a singleton web-view manager, **OneTrust** consent wiring, **GeoShield** rename (**MNT-1469**, **1665**, **1894**, **1969**).

**Tooling, quality, and release**

- **Repo hygiene at scale**: Kaizen project rename, SortedImports across the monorepo, app size monitoring, Xcode pins (**MNT-1410**, **1324**, **1528**, **1141**, **1870**).
- **CI/CD and release**: Fastlane/ASC upload lanes, Bitrise workflows (Betano tests on MR, triage/Claude failure analysis), release MR automation, Slack/version bumps, GitLab token rotation (**MNT-1143**, **1396**, **1863–1874**, **1942**, **2297**, **2312**, **2325**).
- **Observability & tests**: `print()` → structured logs, **SportsLive** package back in test plans (**MNT-2095**, **2346**).

**Agent & platform enablement**

- Documented agent bug/triage workflows, **guardrails** (restricted paths, CI/pre-commit gates), and related GitLab/agent config (**MNT-2324**, **2329**).

**In one line:** you moved from learning the app’s navigation patterns to **owning how the monorepo boots, talks to the network, represents the user, and ships safely**—with a growing slice of **AI-assisted CI and agent governance** on top.

---

Per-ticket summary from **your** commits on `origin` (authors in **Agent refresh** above). Evidence: commit messages plus changed paths. Counts match `last_scan_utc` in **Agent refresh**.

---

## MNT-1036

**Remote activity:** 2025-01-30 → 2025-01-30 · 2 commit(s) attributed

**What you did**  
Completed onboarding exercise 1: applied MVP-style structure to the Sportsbook Hub (coordinator wiring, presenter/view separation on hub cells and `HubViewController`).

**Parts of the app / repo**  
Sportsbook Hub UI (`SportsbookCommon/ViewControllers/Hub`, hub table/collection cells), `HubUIManager`, localization touch-up.
  
_Top-level touch points:_ Sportsbook app UI & controllers, Localizations, Swift packages (networking, session, features, KDS), Stoiximan.xcodeproj.

**What improved**  
Hub screen code follows the team coordinator/presenter pattern and is easier to extend and test.

**Commit subjects (non-merge):**
- MNT-1036: Finished exercise 1

---

## MNT-1037

**Remote activity:** 2025-02-11 → 2025-02-19 · 4 commit(s) attributed

**What you did**  
Exercise 2 on the app launch flow: introduced launch coordinator/presenter/view protocols and integrated with `AppCoordinator`.

**Parts of the app / repo**  
App startup (`iOSCommon/Launch/`, `AppCoordinator`).
  
_Top-level touch points:_ Shared iOS shell (launch, account, territory), Cross-brand core controllers/managers, Stoiximan.xcodeproj.

**What improved**  
Launch flow is structured with clear boundaries instead of ad hoc UIKit wiring.

**Commit subjects (non-merge):**
- MNT-1037: Round up the code
- MNT-1037: Finished Exercise 2
- MNT-1037: Temp Exercise 2. Needs confirmation

---

## MNT-1038

**Remote activity:** 2025-02-14 → 2025-03-04 · 12 commit(s) attributed

**What you did**  
Exercise 3 — territory resolution flow: coordinator + presenter, fixed protocol/view issues, expanded unit tests.

**Parts of the app / repo**  
Territory resolution (`iOSCommon/ViewControllers/TerritoryResolution/`), `AppCoordinator` tests.
  
_Top-level touch points:_ Shared iOS shell (launch, account, territory), Stoiximan.xcodeproj.

**What improved**  
Territory picker flow is testable and behaves correctly when the view is presented.

**Commit subjects (non-merge):**
- MNT-1038: Finished exercise
- MNT-1038: Fix view not appearing
- MNT-1038: Update tests
- MNT-1038: Update Tests
- MNT-1038: Remove unecessary comments.
- MNT-1038: Fix TerritoryResolutionCoordinatorProtocol
- MNT-1038: Fix typo
- MNT-1038: Finished Exercise 3
- _…and 1 more_

---

## MNT-1039

**Remote activity:** 2025-03-10 → 2025-03-10 · 2 commit(s) attributed

**What you did**  
Applied protocol + coordinator pattern to the Casino Free Spins reminder modal.

**Parts of the app / repo**  
Casino Free Spins (`CasinoCommon/FreeSpinsReminder*`), tab bar / app coordinator hooks.
  
_Top-level touch points:_ Casino app, Stoiximan.xcodeproj, Sportsbook app UI & controllers, Shared iOS shell (launch, account, territory).

**What improved**  
Free spins UX matches the same navigation architecture as the rest of the app.

**Commit subjects (non-merge):**
- MNT-1039: Applied Protocol + Coordinator to FreeSpins

---

## MNT-1057

**Remote activity:** 2025-05-05 → 2025-05-05 · 2 commit(s) attributed

**What you did**  
Added `VPNBanStatusCodeMonitor` and shared `VPNBanDTO` to react to VPN-ban HTTP status codes.

**Parts of the app / repo**  
Networking event monitors (`Shared/Networking`), KaizenCore DTOs, unit tests.
  
_Top-level touch points:_ Shared networking & managers, Cross-brand core controllers/managers, Swift packages (networking, session, features, KDS), Stoiximan.xcodeproj.

**What improved**  
VPN restrictions from the API are handled consistently at the HTTP client layer.

**Commit subjects (non-merge):**
- [MNT-1057]: Create VPNBanEventMonitor

---

## MNT-1141

**Remote activity:** 2025-03-24 → 2025-03-24 · 2 commit(s) attributed

**What you did**  
Bumped the pinned Xcode version for the repo.

**Parts of the app / repo**  
`.xcode-version`.
  
_Top-level touch points:_ Toolchain pinning.

**What improved**  
Local and CI builds align on the same Xcode toolchain.

**Commit subjects (non-merge):**
- MNT-1141: Upgrade Xcode version

---

## MNT-1143

**Remote activity:** 2026-01-22 → 2026-03-17 · 6 commit(s) attributed

**What you did**  
Reworked Fastlane App Store Connect upload: new `app_store_connect_upload` lane, env files per brand, deprecated legacy Bitrise metadata upload.

**Parts of the app / repo**  
`fastlane/` (Fastfile, release lanes, per-brand `.env`).
  
_Top-level touch points:_ Release automation.

**What improved**  
Store uploads are more reliable and easier to maintain across Stoiximan/Betano variants.

**Commit subjects (non-merge):**
- MNT-1143: Update Fastfile
- MNT-1143: Update Fastfile
- MNT-1143: Update app_store_connect_upload lane
- MNT-1143: Mark bitrise_upload_metadata_appstore for deprecation.
- MNT-1143: New app_store_connect_upload lane

---

## MNT-1162

**Remote activity:** 2025-03-18 → 2025-03-18 · 2 commit(s) attributed

**What you did**  
Fixed Firebase Analytics on Sauce Labs builds by adjusting `FirebaseManager` and related UserDefaults persistence.

**Parts of the app / repo**  
`Common/Managers/FirebaseManager`, `UserDefaultsManager`.
  
_Top-level touch points:_ Cross-brand core controllers/managers, Swift packages (networking, session, features, KDS).

**What improved**  
Automated UI test builds report analytics correctly for debugging and validation.

**Commit subjects (non-merge):**
- MNT-1162: Firebase Analytics not working on Saucelabs builds

---

## MNT-1173

**Remote activity:** 2025-04-03 → 2025-04-03 · 2 commit(s) attributed

**What you did**  
Removed references to a dedicated localizations Git branch from Transifex and MR scripts.

**Parts of the app / repo**  
`Scripts/transifex/`, `Scripts/ci/gitlab_create_mr.sh`.
  
_Top-level touch points:_ CI/CD & developer scripts.

**What improved**  
Localization import/sync matches the current branching model (no stale branch dependency).

**Commit subjects (non-merge):**
- MNT-1173: Remove references to localizations branch

---

## MNT-1174

**Remote activity:** 2025-04-30 → 2025-04-30 · 1 commit(s) attributed

**What you did**  
Removed the obsolete `lint_git_diff_files.sh` CI helper.

**Parts of the app / repo**  
`Scripts/ci/`.

**What improved**  
Less dead CI tooling; lint strategy defers to the supported SwiftLint workflow.


---

## MNT-1268

**Remote activity:** 2025-05-22 → 2025-05-22 · 2 commit(s) attributed

**What you did**  
Created `MaintenanceStatusCodeMonitor` with tests to detect maintenance-mode HTTP responses.

**Parts of the app / repo**  
`Shared/Networking/EventMonitor/`, HTTP client test mocks.
  
_Top-level touch points:_ Shared networking & managers, Stoiximan.xcodeproj.

**What improved**  
Users can be routed to maintenance UX when the backend signals downtime.

**Commit subjects (non-merge):**
- [MNT-1268]: Created MaintenanceStatusCodeMonitor

---

## MNT-1312

**Remote activity:** 2025-06-30 → 2025-07-14 · 3 commit(s) attributed

**What you did**  
Integration branch: merged HTTP client DI work (`MNT-1362`, `MNT-1371`, `MNT-1383`) toward a single networking dependencies effort.

**Parts of the app / repo**  
Branch merges only (parent of networking injection tickets).

**What improved**  
Session, captcha, and interceptor injection landed as one coordinated change set.


---

## MNT-1324

**Remote activity:** 2025-09-19 → 2025-10-03 · 7 commit(s) attributed

**What you did**  
Introduced SwiftLint `SortedImports` rule, batched autocorrect across the monorepo, tuned exclusions for `*.Generated` / Sourcery outputs.

**Parts of the app / repo**  
Repo-wide Swift imports (Sportsbook, Casino, Packages, UITests), `.swiftlint.yml`.
  
_Top-level touch points:_ Sportsbook app UI & controllers, Swift packages (networking, session, features, KDS), Shared iOS shell (launch, account, territory), Casino app, UI tests, Demo.

**What improved**  
Consistent import ordering and fewer style nitpicks in review.

**Commit subjects (non-merge):**
- [MNT-1324] Autocorrect Develop with SortedImports
- MNT-1324: Upgrate to lint on batch.
- MNT-1324: Excluded *.Generable files from the SortedImports
- MNT-1324: Commented rule while try to check for a fix.
- [MNT-1324]: Add SortedImports lint

---

## MNT-1331

**Remote activity:** 2025-06-18 → 2025-06-18 · 2 commit(s) attributed

**What you did**  
Fixed duplicate URLSession usage by aligning `AuthNetworkSessionManager` with shared `HTTPClient` session lifecycle.

**Parts of the app / repo**  
`Packages/Authentication`, `Packages/HTTPWSNetworking`.
  
_Top-level touch points:_ Swift packages (networking, session, features, KDS).

**What improved**  
Fewer stray sessions, more predictable auth networking and cookie handling.

**Commit subjects (non-merge):**
- [MNT-1331] Solved multiple Sessions issue

---

## MNT-1362

**Remote activity:** 2025-06-30 → 2025-06-30 · 2 commit(s) attributed

**What you did**  
Injected `SessionManager` into `HTTPClient` via `Dependencies` / `BaseController` wiring; updated tests and mocks.

**Parts of the app / repo**  
HTTPWSNetworking package, `SportsbookCommon/AppDelegate/Dependencies`, session mocks.
  
_Top-level touch points:_ Swift packages (networking, session, features, KDS), Cross-brand core controllers/managers, Shared networking & managers, Sportsbook app UI & controllers.

**What improved**  
HTTP stack respects app session state instead of owning session logic internally.

**Commit subjects (non-merge):**
- [MNT-1362] - Inject SessionManager into HTTPClient instance in Dependencies

---

## MNT-1371

**Remote activity:** 2025-07-14 → 2025-07-14 · 2 commit(s) attributed

**What you did**  
Registered `CaptchaInterceptor` in `InterceptorFactory` with factory tests.

**Parts of the app / repo**  
`Shared/Networking/Interceptor/`.
  
_Top-level touch points:_ Shared networking & managers.

**What improved**  
Captcha challenges are applied consistently on outgoing requests when required.

**Commit subjects (non-merge):**
- [MNT-1371] Inject CaptchaInterceptor on InterceptorFactory

---

## MNT-1383

**Remote activity:** 2025-07-04 → 2025-07-04 · 2 commit(s) attributed

**What you did**  
Injected the full interceptor chain into `HTTPClient` from app `Dependencies`.

**Parts of the app / repo**  
Same networking DI surface as MNT-1362 (`Dependencies`, `SessionManager`, sportsbook composition).
  
_Top-level touch points:_ Cross-brand core controllers/managers, Shared networking & managers, Sportsbook app UI & controllers.

**What improved**  
Per-app interceptor configuration without mutating the HTTP client singleton.

**Commit subjects (non-merge):**
- [MNT-1383] Inject Interceptors into HTTPClient Instance in Dependencies

---

## MNT-1396

**Remote activity:** 2025-07-30 → 2025-07-30 · 2 commit(s) attributed

**What you did**  
Removed hotfix-specific Fastlane lanes and references from Bitrise release automation.

**Parts of the app / repo**  
`fastlane/Fastfile_Bitrise`.
  
_Top-level touch points:_ Release automation.

**What improved**  
Release automation reflects the current hotfix process (less confusion and dead code).

**Commit subjects (non-merge):**
- [MNT-1396]: Removed hotfix lane and Hotfix references from release lane

---

## MNT-1410

**Remote activity:** 2025-08-13 → 2025-08-14 · 4 commit(s) attributed

**What you did**  
Renamed Xcode project from `Stoiximan.xcodeproj` to `Kaizen.xcodeproj`; updated schemes, SPM refs, slather, CODEOWNERS, UITests, and CI paths.

**Parts of the app / repo**  
Monorepo root project, test plans, GitLab/Bitrise config, all brand schemes.
  
_Top-level touch points:_ Swift packages (networking, session, features, KDS), TestPlans, Xcode project & schemes, CI/CD & developer scripts, Release automation, .gitlab.

**What improved**  
Project name matches the multi-brand Kaizen monorepo; tooling paths stay consistent.

**Commit subjects (non-merge):**
- [MNT-1410] Fix UITests after renaming
- [MNT-1410] Rename project

---

## MNT-1469

**Remote activity:** 2025-09-26 → 2025-09-26 · 2 commit(s) attributed

**What you did**  
Added AppsFlyer event for first-time deposit and hooked it from My Account.

**Parts of the app / repo**  
Sportsbook analytics (`FirstTimeDepositAppsFlyerEvent`), `MyAccountViewController`.
  
_Top-level touch points:_ Xcode project & schemes, Shared iOS shell (launch, account, territory), Sportsbook app UI & controllers.

**What improved**  
Marketing attribution captures first deposit conversion.

**Commit subjects (non-merge):**
- [MNT-1469] Implement FirstTimeDeposit AppsFlyer

---

## MNT-1507

**Remote activity:** 2025-09-04 → 2025-09-04 · 2 commit(s) attributed

**What you did**  
Stopped `SupportController` from subclassing legacy `BaseController`; introduced a slim protocol-based controller.

**Parts of the app / repo**  
`iOSCommon/Controllers/Support/`.
  
_Top-level touch points:_ Shared iOS shell (launch, account, territory).

**What improved**  
Support/help flows no longer depend on deprecated HTTP `BaseController` inheritance.

**Commit subjects (non-merge):**
- [MNT-1507] Remove BaseController subclass of SupportController

---

## MNT-1519

**Remote activity:** 2025-09-12 → 2025-09-12 · 2 commit(s) attributed

**What you did**  
Renamed Watch `BaseController` to `WatchKitBaseController` across watch controllers.

**Parts of the app / repo**  
`SportsbookWatchAppExtensionCommon/Controllers/`.
  
_Top-level touch points:_ SportsbookWatchAppExtensionCommon, Xcode project & schemes.

**What improved**  
Watch code is not confused with phone `BaseController`; naming matches watchOS context.

**Commit subjects (non-merge):**
- [MNT-1519] Renamed Watch `BaseController` to `WatchKitBaseController`

---

## MNT-1528

**Remote activity:** 2025-10-15 → 2025-10-15 · 2 commit(s) attributed

**What you did**  
Added app size monitoring: JSON thresholds, CI scripts, Slack deploy message integration.

**Parts of the app / repo**  
`.app_size.json`, `Scripts/ci/monitoring_app_sizes.sh`, Slack prepare scripts.
  
_Top-level touch points:_ CI/CD & developer scripts, .app_size.json.

**What improved**  
Team gets early warning when IPA size regresses across releases.

**Commit subjects (non-merge):**
- [MNT-1528] App Size Monitoring

---

## MNT-1616

**Remote activity:** 2025-11-20 → 2025-11-20 · 1 commit(s) attributed

**What you did**  
Renamed `BaseControllerErrors` to `HTTPClientError` across networking, session, and sportsbook controllers.

**Parts of the app / repo**  
HTTPWSNetworking, KaizenSession, sportsbook controllers (preevent, stream, home network), mocks.
  
_Top-level touch points:_ Swift packages (networking, session, features, KDS), Sportsbook app UI & controllers, Shared networking & managers, Shared iOS shell (launch, account, territory), AutoGenerated.

**What improved**  
Error types reflect HTTP client semantics, not legacy controller naming.

**Commit subjects (non-merge):**
- [MNT-1616] Renamed "BaseControllerErrors" to "HTTPClientError"

---

## MNT-1665

**Remote activity:** 2026-01-29 → 2026-02-12 · 4 commit(s) attributed

**What you did**  
OneTrust consent SDK integration (`KaizenOneTrust`), vendor/SDK identifier workarounds, updates to Firebase/Facebook/Kameleoon managers.

**Parts of the app / repo**  
New `Packages/KaizenOneTrust`, marketing SDK managers in Sportsbook/Common.
  
_Top-level touch points:_ Swift packages (networking, session, features, KDS), Sportsbook app UI & controllers, Cross-brand core controllers/managers, Xcode project & schemes.

**What improved**  
Privacy/consent gates third-party SDKs correctly per vendor configuration.

**Commit subjects (non-merge):**
- MNT-1665: Created workaround for SDKIdentifiers.
- MNT-1665: OneTrust Vendor implementation

---

## MNT-1704

**Remote activity:** 2026-03-03 → 2026-03-03 · 2 commit(s) attributed

**What you did**  
Large `UserController` revamp: slimmer responsibilities, factory pattern, ripple updates across casino lobby, sportsbook UI, and tests.

**Parts of the app / repo**  
`Common/Controllers/UserController*`, widespread Sportsbook/Casino call sites, `UserController` tests.
  
_Top-level touch points:_ Sportsbook app UI & controllers, Shared iOS shell (launch, account, territory), Casino app, Cross-brand core controllers/managers, Swift packages (networking, session, features, KDS), App composition root (`Sources/`).

**What improved**  
User/session orchestration is maintainable and no longer a god-object for the whole app.

**Commit subjects (non-merge):**
- [MNT-1704] UserController revamp

---

## MNT-1736

**Remote activity:** 2026-01-29 → 2026-01-29 · 2 commit(s) attributed

**What you did**  
Moved Objective-C `CacheManager` into `Packages/ObjectiveCUtilities` and updated bridging headers / dependents.

**Parts of the app / repo**  
ObjectiveCUtilities SPM package, bets/cashout controllers, app dependencies, watch bridging.
  
_Top-level touch points:_ Sportsbook app UI & controllers, Cross-brand core controllers/managers, Swift packages (networking, session, features, KDS), App composition root (`Sources/`), SportsbookTests, Shared iOS shell (launch, account, territory).

**What improved**  
Disk cache lives in a reusable package with clearer ownership and linking.

**Commit subjects (non-merge):**
- MNT-1736: Moved CacheManager to ObjecticeCUtilities

---

## MNT-1737

**Remote activity:** 2026-02-02 → 2026-02-03 · 2 commit(s) attributed

**What you did**  
Decoupled bonus collection logic from `UserController` (factory + slimmer user controller API).

**Parts of the app / repo**  
`UserController`, `UserControllerFactory`, unit tests.
  
_Top-level touch points:_ Cross-brand core controllers/managers.

**What improved**  
Bonus collection can evolve without further bloating user session code.

**Commit subjects (non-merge):**
- MNT-1737: Decouple BonusCollection

---

## MNT-1738

**Remote activity:** 2026-02-05 → 2026-02-05 · 2 commit(s) attributed

**What you did**  
Removed `SportsbookUIManager` dependency from `UserController`; rewired casino/sportsbook features to injected UI boundaries.

**Parts of the app / repo**  
UserController plus Casino V2 lobby/search/virtuals and many sportsbook presenters.
  
_Top-level touch points:_ Sportsbook app UI & controllers, Casino app, Cross-brand core controllers/managers, Shared iOS shell (launch, account, territory), Swift packages (networking, session, features, KDS), SportsbookTests.

**What improved**  
Core user logic is brand-agnostic; sportsbook UI concerns stay in sportsbook modules.

**Commit subjects (non-merge):**
- MNT-1738: Decouple UserController from SportsbookUIManager

---

## MNT-1784

**Remote activity:** 2026-03-16 → 2026-03-16 · 2 commit(s) attributed

**What you did**  
Introduced `AppCoordinatorDependencies` as the composition container for root navigation.

**Parts of the app / repo**  
`Sources/Shared/Dependencies/AppCoordinatorDependencies.swift`, unit tests.
  
_Top-level touch points:_ App composition root (`Sources/`), Unit test targets & plans.

**What improved**  
Foundation for modular factory-based app startup (documented architecture direction).

**Commit subjects (non-merge):**
- [MNT-1784] Creation of AppCoordinatorDependencies

---

## MNT-1785

**Remote activity:** 2026-03-27 → 2026-03-27 · 2 commit(s) attributed

**What you did**  
Added module factories on `AppCoordinatorDependencies`; fixed `LaunchPresenter` → view retention (weak view).

**Parts of the app / repo**  
App coordinator dependencies, `LaunchPresenter`.
  
_Top-level touch points:_ App composition root (`Sources/`), Unit test targets & plans, Shared iOS shell (launch, account, territory).

**What improved**  
Launch screen avoids retain cycles; coordinators get typed module factories.

**Commit subjects (non-merge):**
- [MNT-1785]: AppCoordinator module factories, weak LaunchPresenter view

---

## MNT-1786

**Remote activity:** 2026-05-07 → 2026-05-07 · 2 commit(s) attributed

**What you did**  
Registered territory and bonus stack coordinator factories on the app coordinator dependency graph.

**Parts of the app / repo**  
`AppCoordinator`, `AppCoordinatorDependencies` protocols, automocks.
  
_Top-level touch points:_ App composition root (`Sources/`), Swift packages (networking, session, features, KDS), Unit test targets & plans.

**What improved**  
Territory and bonus flows plug into the composition root like other features.

**Commit subjects (non-merge):**
- chore: [MNT-1786]: Territory and bonus coordinator factories

---

## MNT-1790

**Remote activity:** 2026-05-28 → 2026-05-28 · 2 commit(s) attributed

**What you did**  
Refactored `AppCoordinator` to consume factory-based DI from `AppCoordinatorDependencies`.

**Parts of the app / repo**  
App coordinator + dependencies, coordinator unit tests.
  
_Top-level touch points:_ App composition root (`Sources/`), Unit test targets & plans, Swift packages (networking, session, features, KDS).

**What improved**  
Root coordinator is thinner and testable with injected module makers.

**Commit subjects (non-merge):**
- chore: [MNT-1790]: AppCoordinator factory DI refactor

---

## MNT-1798

**Remote activity:** 2026-05-28 → 2026-05-28 · 2 commit(s) attributed

**What you did**  
Finalized composition root: `AppDelegate` builds dependencies, architecture docs (`AppCoordinator-Architecture.md`, `Adding-New-Modules.md`), README note.

**Parts of the app / repo**  
`Sources/App/AppDelegate`, shared coordinators, `docs/`.
  
_Top-level touch points:_ App composition root (`Sources/`), Repository documentation, README.md, Unit test targets & plans.

**What improved**  
Documented, consistent pattern for adding modules and starting the app across brands.

**Commit subjects (non-merge):**
- chore:[MNT-1798]: Finalize AppCoordinator DI and composition root

---

## MNT-1863

**Remote activity:** 2026-03-30 → 2026-03-30 · 2 commit(s) attributed

**What you did**  
Updated Bitrise MR workflow to run `BetanoTests` scheme.

**Parts of the app / repo**  
`bitrise.yml`, `BetanoTests.xcscheme`.
  
_Top-level touch points:_ Xcode project & schemes, Bitrise CI.

**What improved**  
Merge requests get Betano-target unit test signal, not only Stoiximan.

**Commit subjects (non-merge):**
- MNT-1863: Update merge-request workflow to run BetanoTest

---

## MNT-1870

**Remote activity:** 2026-04-27 → 2026-04-27 · 2 commit(s) attributed

**What you did**  
Pinned Xcode to 26.3 for CI and developers.

**Parts of the app / repo**  
`.xcode-version`.
  
_Top-level touch points:_ Toolchain pinning.

**What improved**  
Build reproducibility on latest agreed Apple toolchain.

**Commit subjects (non-merge):**
- chore: [MNT-1870]: Update Xcode version to 26.3

---

## MNT-1874

**Remote activity:** 2026-04-17 → 2026-04-22 · 4 commit(s) attributed

**What you did**  
Synced `bitrise.yml` and deprecated automatic Jira “mark done” Fastlane helper.

**Parts of the app / repo**  
Bitrise, `fastlane/Fastfile`.
  
_Top-level touch points:_ Bitrise CI, Release automation.

**What improved**  
CI config matches repo; ticket lifecycle is explicit instead of silently auto-closed.

**Commit subjects (non-merge):**
- chore: [MNT-1874]: Sync bitrise.yml
- feat: MNT-1874: Deprecate markJiraTicketDoneIfNecessary

---

## MNT-1894

**Remote activity:** 2026-06-25 → 2026-06-25 · 2 commit(s) attributed

**What you did**  
Removed `LiveStreamingWebViewManager` singleton; inject/stream via `SportsbookUIManager`, live event/chat/My Bets UI.

**Parts of the app / repo**  
Live streaming web views (`SportsbookCommon`), multimedia factory, sportsbook tests.
  
_Top-level touch points:_ Sportsbook app UI & controllers, SportsbookTests, Shared iOS shell (launch, account, territory).

**What improved**  
Live stream web UI is testable and lifecycle-safe without a global singleton.

**Commit subjects (non-merge):**
- refactor:[MNT-1894]: Remove LiveStreamingWebViewManager singleton

---

## MNT-1939

**Remote activity:** 2026-04-27 → 2026-04-27 · 2 commit(s) attributed

**What you did**  
Decoupled bonus collection login/logout callbacks from `UserManager` construction.

**Parts of the app / repo**  
`UserManager`, `UserManagerFactory`, KaizenSession tests.
  
_Top-level touch points:_ Swift packages (networking, session, features, KDS), Cross-brand core controllers/managers.

**What improved**  
Session login/logout no longer tightly couples to bonus UI side effects (fewer subtle bugs).

**Commit subjects (non-merge):**
- fix:[MNT-1939]: decouple bonus collection callbacks from login/logout

---

## MNT-1942

**Remote activity:** 2026-05-04 → 2026-05-04 · 2 commit(s) attributed

**What you did**  
Rotated GitLab personal access token usage across CI scripts, Fastlane GitLab helpers, Bitrise, Transifex import, Astraea review scripts.

**Parts of the app / repo**  
`Scripts/ci/`, `Scripts/gitlab/`, `fastlane/`, `bitrise.yml`.
  
_Top-level touch points:_ CI/CD & developer scripts, Release automation, Swift packages (networking, session, features, KDS), Bitrise CI.

**What improved**  
Pipelines keep working after token expiry with centralized credential update.

**Commit subjects (non-merge):**
- chore: [MNT-1942] Update Gitlab PAT 2026

---

## MNT-1969

**Remote activity:** 2026-05-28 → 2026-05-28 · 2 commit(s) attributed

**What you did**  
Renamed internal Sentinel SDK package and symbols to **GeoShield** (GeoComply-related collectors and managers).

**Parts of the app / repo**  
`Packages/GeoShieldSDK` (formerly Sentinel), `GeoComplyManager`, project references.
  
_Top-level touch points:_ Swift packages (networking, session, features, KDS), Cross-brand core controllers/managers, Xcode project & schemes, Unit test targets & plans, .gitlab, App composition root (`Sources/`).

**What improved**  
Naming matches product/legal branding; geolocation shield code is easier to discover.

**Commit subjects (non-merge):**
- chore: [MNT-1969]: Rename Sentinel SDK to GeoShield

---

## MNT-2095

**Remote activity:** 2026-07-28 → 2026-08-03 · 4 commit(s) attributed

**What you did**  
Replaced stray `print()` with structured `Logs` API; made logger `disabledLevels` type-safe.

**Parts of the app / repo**  
Shared packages (Features, KaizenUI, HTTPWSNetworking, OTel), common controllers, trivia/casino utilities.
  
_Top-level touch points:_ Swift packages (networking, session, features, KDS), Sportsbook app UI & controllers, Shared iOS shell (launch, account, territory), Cross-brand core controllers/managers, App composition root (`Sources/`), Casino app.

**What improved**  
Production logging is filterable and consistent; less console noise in release builds.

**Commit subjects (non-merge):**
- chore: MNT-2095: Migrate print() to Logs; type-safe disabledLevels
- chore: [MNT-2095]: Make logger disabledLevels type-safe

---

## MNT-2282

**Remote activity:** 2026-09-17 → 2026-09-30 · 5 commit(s) attributed

**What you did**  
Migrated territory configuration to a **Codable `TerritoryStore`** observable model; updated `TerritoryManager`, session, system variables, and broad test suite (included a temporary revert/re-land).

**Parts of the app / repo**  
KaizenCore territory models, territory HTTP monitor, welcome offer tests, environment configurator tests.
  
_Top-level touch points:_ Swift packages (networking, session, features, KDS), Cross-brand core controllers/managers, Shared iOS shell (launch, account, territory), Unit test targets & plans, App composition root (`Sources/`), Sportsbook app UI & controllers.

**What improved**  
Territory/market config is serializable, observable, and easier to reason about across app restarts.

**Commit subjects (non-merge):**
- refactor:[MNT-2282]: Migrate Territory to Codable observable store
- Revert "Merge branch 'internal/MNT-2282' into 'develop'"
- refactor:[MNT-2282]: Migrate Territory to Codable observable store

---

## MNT-2297

**Remote activity:** 2026-08-13 → 2026-08-13 · 4 commit(s) attributed

**What you did**  
Improved release MR automation: better defaults/naming, milestone assignment, fixed Astraea reviewer appointments; documented capabilities.

**Parts of the app / repo**  
`Scripts/ci/create_release_mr.sh`, `gitlab_create_mr.sh`, `bitrise.yml`, `docs/Capabilities.md`.
  
_Top-level touch points:_ CI/CD & developer scripts, Bitrise CI, Repository documentation.

**What improved**  
Post-release GitLab MRs are created with correct metadata and reviewers more reliably.

**Commit subjects (non-merge):**
- MNT-2297: Add milestone to the MR.
- MNT-2297: Fix astrea review appointments
- MNT-2297: Fix astrea review appointments
- MNT-2297: Improve after-release MR creation defaults and naming

---

## MNT-2312

**Remote activity:** 2026-09-29 → 2026-09-29 · 2 commit(s) attributed

**What you did**  
Fixed Slack notification content when bumping develop version after a release.

**Parts of the app / repo**  
`prepare_slack_message_content_for_bump_develop_version.sh`, Bitrise.
  
_Top-level touch points:_ Bitrise CI, CI/CD & developer scripts.

**What improved**  
Release channel messages show correct version/build info for develop bumps.

**Commit subjects (non-merge):**
- fix: MNT-2312: Fix bump develop version Slack notification

---

## MNT-2324

**Remote activity:** 2026-10-06 → 2026-10-06 · 2 commit(s) attributed

**What you did**  
Documented agent bug workflow and triage label conventions for automation.

**Parts of the app / repo**  
`docs/agents/agent-bug-workflow.md`, `docs/agents/triage-labels.md`.
  
_Top-level touch points:_ Repository documentation.

**What improved**  
Agents and humans share the same vocabulary for bug-fix PRs and triage.

**Commit subjects (non-merge):**
- docs: [MNT-2324]: Document agent bug workflow labels

---

## MNT-2325

**Remote activity:** 2026-11-02 → 2026-11-02 · 2 commit(s) attributed

**What you did**  
Built Bitrise CI failure triage: xcresult reporting, Claude analysis scripts, taxonomy/governance docs, wiring in Bitrise.

**Parts of the app / repo**  
`Scripts/ci/triage/`, `Scripts/ci/xcresult-report/`, `bitrise.yml`.
  
_Top-level touch points:_ CI/CD & developer scripts, Bitrise CI.

**What improved**  
Failed pipelines get structured diagnosis and safer automation for investigating test/build failures.

**Commit subjects (non-merge):**
- chore:[MNT-2325]: Bitrise Claude failure classification

---

## MNT-2329

**Remote activity:** 2026-10-16 → 2026-10-16 · 1 commit(s) attributed

**What you did**  
Agent guardrails: restricted path deny list, pre-commit/CI gate, GitLab MR checks, agent docs and Claude command updates.

**Parts of the app / repo**  
`Configs/agent-restricted-paths.yml`, `Scripts/agents/`, `.gitlab-ci.yml`, `docs/agents/`.
  
_Top-level touch points:_ CI/CD & developer scripts, .claude, Repository documentation, .gitlab-ci.yml, .gitlab, Configs.

**What improved**  
Coding agents cannot silently edit protected areas without CI/human oversight.

**Commit subjects (non-merge):**
- feat: [MNT-2329]: Agent guardrails deny list and CI gate

---

## MNT-2346

**Remote activity:** 2026-09-07 → 2026-09-07 · 2 commit(s) attributed

**What you did**  
Fixed `SportsLive` SPM test compile issues and registered the package tests in shared XCTest plans.

**Parts of the app / repo**  
`Packages/SportsLive/Tests`, `Tests/TestPlans/*.xctestplan`.
  
_Top-level touch points:_ Swift packages (networking, session, features, KDS), Unit test targets & plans, .gitignore.

**What improved**  
Live sports networking package is covered in CI again, catching regressions in live event/overview APIs.

**Commit subjects (non-merge):**
- fix: MNT-2346: Fix SportsLive test compile errors and add to CI test plans

---

## Notes

- Tickets **MNT-1036–MNT-1039** are onboarding/coordinator exercises; they touched real features (Hub, Launch, Territory, Free Spins) but were learning milestones.
- **MNT-1312** is mostly merge/integration work for the HTTP client dependency injection series (**MNT-1362**, **MNT-1371**, **MNT-1383**).
- **MNT-2438** and other unpushed work are not listed here (not on `origin` under your author).
