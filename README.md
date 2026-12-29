# Smart campus parking

[![Tests](https://github.com/MaorDalal/smart-campus-parking-ex6/actions/workflows/tests.yml/badge.svg)](https://github.com/MaorDalal/smart-campus-parking-ex6/actions/workflows/tests.yml)

Students book parking spots from a desktop app, and every open window updates live. If ten people go for the same spot at the same moment, one gets it and nine are told it is taken.

<picture><source media="(prefers-color-scheme: dark)" srcset="pictures/window-dark.webp"><img src="pictures/window-light.webp" width="100%" alt="The app of student S-2002. Spot A-01 has just been reserved by S-1001, and the line at the bottom says the change came from the server."></picture>

<p align="center"><sub>Another student has just taken A-01, and this window updated by itself.</sub></p>

Java 25, JavaFX, sockets and MySQL. Course project at Braude College of Engineering, built by Maor Dalal and Neta Baron.

## How it works

The desktop app talks to a Java server over a socket, and only the server talks to MySQL.

- **One winner.** A reservation is a single SQL `UPDATE` that works only while the spot is free and its `version` is still the one the student saw. The database lets one request through. The others get a conflict, and their table reloads.
- **Live updates.** Every window subscribes to a parking zone. When a spot changes, the server sends the new state to the windows of that zone.
- **A window that never freezes.** Requests run in the background, and only their results touch the screen.

## Tests

Every push runs all 13 tests, the server ones against a real MySQL. One of them connects ten clients and lets them all ask for the same spot at once: one reservation, nine conflicts, no errors.

## Run it

1. Run `sql/schema.sql` on MySQL 8. If the password of `root` is not `root`, put yours in the environment variable `DB_PASSWORD`.
2. Open the project in IntelliJ IDEA with a JDK 25 that includes JavaFX, such as BellSoft Liberica Full.
3. Start the run configurations `1. SmartCampusServer`, then `2. JavaFX Client - Student 1` and `3. JavaFX Client - Student 2`.

---

## Course submission (exercise 6)

### Team Details
* **Student 1:** Maor Dalal
* **Student 2:** Neta Baron
* **GitHub Repository:** [https://github.com/MaorDalal/smart-campus-parking-ex6](https://github.com/MaorDalal/smart-campus-parking-ex6)
* **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

### 4-Layer System Architecture
* **Layer 1 (`ocsf.*`) + Layer 2 (`braude-ocsf-plus`):** Standalone reusable communication framework (untouched from Ex5).
* **Layer 3 (`parking-common` + `parking-server`):** Immutable `Serializable` DTO records and solved MySQL Optimistic Locking server (untouched from Ex5).
* **Layer 3 (`parking-client` -> `ParkingClientService`):** Decoupled async client gateway exposing `CompletableFuture` methods (`subscribeZoneAsync`, `reserveSpotAsync`, `releaseSpotAsync`) with zero MySQL and zero JavaFX imports.
* **Layer 4 (`parking-client` -> `il.ac.braude.parking.client.ui`):** Modern JavaFX 25 GUI styled with AtlantaFX 3.0.0 (`PrimerLight` / `PrimerDark`), designed with Gluon Scene Builder 25 (`parking-board.fxml`), enforcing strict ECB separation and `Platform.runLater(...)` thread safety.

### Build & Run Instructions
1. Execute `ex6/sql/schema.sql` on MySQL 8.0+ (port `3306`) to initialize `smart_campus_parking.parking_spots`.
2. Open `ex6/pom.xml` in IntelliJ IDEA Ultimate (BellSoft Liberica Full JDK 25, Language level `SDK default` / `25`) and click **Sync All Maven Projects** (`Ctrl + Shift + O`).
3. Run JUnit 5 suites: `OcsfPlusFrameworkTest` (1/1), `ParkingServerIntegrationTest` (5/5), `ParkingClientServiceTest` (2/2), and `ParkingBoardControllerTest` (5/5).
4. Live multi-window demo (`Run -> Run...`): Start `1. SmartCampusServer (Port 5555)`, then launch `2. JavaFX Client - Student 1 (S-1001)` and `3. JavaFX Client - Student 2 (S-2002)` (plus optional `4. Legacy ConsoleClient` for CLI + GUI interoperability).

### Thread Safety & AI Verification Summary
* **Non-Blocking UI (`TODO 1 & 2`):** Replaced blocking network calls with `CompletableFuture` chains so the JavaFX Application Thread remains responsive.
* **Thread Confinement (`TODO 3`):** Wrapped `onSpotUpdated` live pushes in `Platform.runLater(...)`, verified empirically via `Platform.isFxApplicationThread()` in `test03`.
* **Conflict UX & Clean Shutdown (`TODO 4`):** Handled `ResponseStatus.CONFLICT` with user-visible feedback + quiet table reload, and wired `onWindowClose()` to `service.disconnect()`.
* **AI Workflows:** Used AI for JavaFX thread-safety review (`TODO 3`) and to generate the server-crash UI resilience test (`test05`).

### Verification Checklist
- [x] `OcsfPlusFrameworkTest` (1/1) - PASSED
- [x] `ParkingServerIntegrationTest` (5/5) - PASSED
- [x] `ParkingClientServiceTest` (2/2) - PASSED
- [x] `ParkingBoardControllerTest` (5/5, including AI-generated `test05`) - PASSED
