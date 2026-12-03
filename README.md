# SystemTwin — Digital Twin Simulation & Anomaly Detection Platform

[![Java 21](https://img.shields.io/badge/Java-21-orange.svg)](https://openjdk.org/projects/jdk/21/)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.1.21-blue.svg)](https://kotlinlang.org/)
[![JavaFX](https://img.shields.io/badge/JavaFX-21-green.svg)](https://openjfx.io/)
[![Spring](https://img.shields.io/badge/Spring%20Framework-6.2.8-brightgreen.svg)](https://spring.io/projects/spring-framework)
[![SQLite](https://img.shields.io/badge/SQLite-JDBC-lightgrey.svg)](https://github.com/xerial/sqlite-jdbc)

**SystemTwin** is a native desktop digital twin simulation, fault propagation, and monitoring platform. It combines graph-based topological dependency modeling, real-time stochastic telemetry generation, cascading failure simulation, statistical anomaly detection (rolling 3σ Z-score and static thresholds), topological root-cause analysis, deterministic replay, and embedded SQLite time-series persistence.

---

## 🚀 Key Features

1. **Digital Twin Modeling & Extensible Component Plugins**
   - Service Provider Interface (SPI) plugin architecture (`ComponentPlugin`, `PluginRegistry`) supporting industrial PLCs, hydraulic pumps, robotic arms, cloud servers, and relational databases.
   - Configurable component states (`ComponentState`) and multi-sensor telemetry streams with Gaussian noise and state-dependent degradation.

2. **Graph-Based Topological Dependency Engine**
   - Directed dependency modeling with 3-color DFS cycle detection and Kahn's topological sort (`DependencyGraph`).
   - Systemic criticality and blast-radius scoring to identify Single Points of Failure (`CriticalityAnalyzer`).
   - Level-order BFS cascading failure propagation and dependency recovery (`FailurePropagator`).

3. **Statistical Anomaly Detection & Root-Cause Diagnosis**
   - Rolling window (`W = 30`) Z-score outlier detection ($|Z| \ge 3.0$) via `ZScoreDetector`.
   - Static multi-tier warning and critical alarms via `ThresholdDetector`.
   - Topological root-cause localization correlating temporal anomaly bursts with upstream graph reachability (`RootCauseAnalyzer`), plus precision/recall/F1 metrics (`PerformanceAnalyzer`).

4. **Deterministic Simulation, Fault Injection & Replay**
   - Reproducible simulation runs powered by seeded pseudo-random number generators (`SimulationEngine`, `SimulationScheduler`).
   - Asynchronous publish/subscribe event bus (`EventBus`) and ordered event logging (`EventRecorder`).
   - Interactive fault injection (`FailureInjector`) and historical deterministic replay (`ReplayService`).

5. **Embedded Persistence, Validation & JavaFX Console**
   - High-throughput JDBC batch writes to a local SQLite database (`~/.systemtwin/systemtwin.db`).
   - Dark-themed JavaFX desktop UI featuring Dashboard, System Builder, Live Simulation, Anomaly Analysis, and Run History views.
   - Kotlin-based scenario and topology validation (`ScenarioValidator.kt`).
   - CSV telemetry export (`CsvReportExporter`) and structured report generation (`ReportGenerator`).

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Core Languages** | Java 21, Kotlin 2.1.21 |
| **Desktop UI** | JavaFX 21.0.8 (FXML + CSS) |
| **DI & Wiring** | Spring Context 6.2.8 (in-process, no web server) |
| **Database** | SQLite (`sqlite-jdbc` 3.49.1.0) |
| **Testing** | JUnit Jupiter 5.12.2, `kotlin-test-junit5` |
| **Build Tool** | Apache Maven |

---

## 📁 Project Structure

```text
src/
├── main/
│   ├── java/com/systemtwin/
│   │   ├── analysis/     # Anomaly detectors, root-cause & performance analyzers
│   │   ├── benchmark/    # Throughput & latency benchmarking service
│   │   ├── config/       # Spring DI configuration
│   │   ├── engine/       # Simulation ticker, sensor generation, fault injection
│   │   ├── events/       # Async EventBus, EventRecorder, EventConsumer
│   │   ├── graph/        # DependencyGraph, FailurePropagator, CriticalityAnalyzer
│   │   ├── model/        # Domain models (SystemModel, ComponentModel, Sensor, etc.)
│   │   ├── plugin/       # ComponentPlugin SPI and PluginRegistry
│   │   ├── report/       # CSV and structured report exporters
│   │   ├── repository/   # SQLite JDBC repositories
│   │   ├── service/      # Application services (Simulation, Monitoring, Replay, History, etc.)
│   │   └── ui/           # JavaFX application & view controllers
│   ├── kotlin/com/systemtwin/
│   │   └── analysis/     # ScenarioValidator.kt
│   └── resources/
│       ├── css/          # Dark-theme desktop styling
│       ├── database/     # SQLite schema.sql
│       └── fxml/         # JavaFX view layouts
└── test/                 # Unit and end-to-end integration test suites (Java & Kotlin)
```

---

## ▶️ Getting Started

### Prerequisites
- **JDK 21** or later (`java -version`)
- **Apache Maven 3.9+** (`mvn -version`)

### Launch the Desktop Application
```bash
mvn clean javafx:run
```

### Run Tests
```bash
mvn clean test
```
*Runs the unit and integration test suites across Graph, Simulation Engine, Plugins, Repositories, Anomaly Detection, End-to-End Integration, and Kotlin `ScenarioValidator`.*

---

## 📚 Documentation & System Templates

- 🏛️ [Architecture & Threading Model](docs/architecture.md)
- 🧮 [Algorithms & Mathematical Formulations](docs/algorithms.md)
- 🧪 [Test Results & Verification Report](docs/test-results.md)
- 🏭 [Industrial Manufacturing Template](examples/industrial-system/system.json)
- ☁️ [Cloud Data Center Template](examples/data-center/system.json)
- 🔬 [Biosafety Laboratory Template](examples/laboratory-system/system.json)
