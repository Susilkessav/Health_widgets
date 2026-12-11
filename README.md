# Homeostat · Health_widgets

An iPhone app and Home Screen widget that turn Apple Health readings into explainable daily observations. Homeostat compares sleep, recovery-related measurements and movement with your own history, then shows the result alongside an expressive avatar.

**Results are calculated on the iPhone.** A server is optional; the Python backend remains the reference calculation engine and can receive uploaded history when sync is enabled.

## What it does

- Reads sleep, heart rate variability (SDNN), resting heart rate, steps and completed workouts from HealthKit.
- Uses deterministic rules and personal baselines to describe sleep, recovery, movement and workout recency.
- Keeps a durable local event store, including corrections, deletions and import coverage.
- Shows small and medium Home Screen widgets with freshness handling and links to supporting explanations.
- Includes an avatar with customizable appearance and health-derived visual traits.
- Provides synthetic scenarios and shared Python/Swift fixtures for calculation checks and replay.

This is a development project. The app currently opens a diagnostic screen; physical-device acceptance and background reliability checks remain open. Trends, workout logging, additional providers and broader platform support are future work. See the [current implementation notes](Plan/Next_steps.md) and [project plan](Plan/Master_implementation_plan.md).

## How it works

```text
Apple Health → HealthKit import → local SQLite store
                                      ↓
                               Swift calculation
                                      ↓
                             shared widget cache → Home Screen widget

Optional: local events → sync API → PostgreSQL / Python reference engine
```

`HomeostatCore` owns normalization, persistence, import, sync and the on-device engine. `HomeostatShared` provides widget models, shared storage, display policy and avatar rendering. The app and widget exchange data through an Apple App Group.

Re-reading or retrying an observation must not give it extra weight. Results retain their evidence and freshness; an earlier day's result is not presented as today's. Background delivery and widget refresh timing are controlled by iOS.

## Run the iPhone app

Requirements: macOS, Xcode with the iOS 27 SDK, and an iPhone for real HealthKit and background testing. The checked-in app targets **iOS 27.0**; the Swift package's lower platform minimums do not change the app's deployment target.

1. Clone the repository and open the Xcode project:

   ```bash
   git clone https://github.com/Susilkessav/Health_widgets.git
   cd Health_widgets
   open ios/Homeostat/Homeostat.xcodeproj
   ```

2. Select the `Homeostat` scheme. Configure your signing team and matching app/widget bundle identifiers and App Group entitlements for your account.
3. Build and run on the iPhone. Request Health access, choose the data to share, and use **Sync now** to import and calculate locally.
4. Add the Homeostat widget to the Home Screen. Leave server uploads disabled to use the app without a backend.

The [on-device design](Plan/On_device_plan.md) explains the local calculation path. The [implementation checklist](Plan/Implementation_2026_09_30.md) covers device setup and acceptance checks.

## Run the reference engine

Requirements: Python 3.12+ and [uv](https://docs.astral.sh/uv/). From the repository root:

```bash
cd backend
uv sync --locked
uv run python -m app.pipeline run \
  --dataset ../data/synthetic/scenarios/short_sleep --checkpoint evaluation
```

Explore the demo timeline:

```bash
uv run python -m app.pipeline timeline --dataset ../data/synthetic/demo
```

The checked-in datasets are fictional. Each isolated scenario is an alternative history; do not combine scenarios into a single person's record. See the [synthetic data guide](data/synthetic/README.md).

## Optional backend

Docker Compose supplies PostgreSQL on host port **5433**. From the repository root:

```bash
docker compose up -d db
cd backend
uv sync --locked
uv run alembic upgrade head
HOMEOSTAT_API_KEY=replace-with-a-local-development-key \
  HOMEOSTAT_ENV=development uv run uvicorn app.main:app
```

The development API listens on port **8000**. For phone-to-Mac testing, use the Mac's reachable LAN address in the app's server settings; `localhost` on the phone refers to the phone itself. The enrollment key creates accounts; registered devices use their own credentials.

See the [backend README](backend/README.md) for authentication, environment variables, API endpoints, container setup and replay commands.

## Validation

Run Swift package tests from the repository root:

```bash
cd ios/HomeostatCore
swift test
```

Build the app and widget for a simulator:

```bash
cd ios/Homeostat
xcodebuild -project Homeostat.xcodeproj -scheme Homeostat \
  -destination 'generic/platform=iOS Simulator' \
  -configuration Debug CODE_SIGNING_ALLOWED=NO build
```

Run backend tests from the repository root:

```bash
cd backend
uv run pytest -m 'not db' -q  # no PostgreSQL required
uv run pytest -q             # full suite; start the Compose database first
```

[CI](.github/workflows/ci.yml) runs backend tests with PostgreSQL and configures native tests/builds. The native job skips those checks with a warning if the required iOS 27 SDK is unavailable; a green workflow alone does not establish that native validation ran. Simulator builds also do not establish physical-device background reliability.

## Repository map

| Path | Contents |
|---|---|
| [`ios/Homeostat/`](ios/Homeostat/) | SwiftUI app, HealthKit adapter and WidgetKit extension |
| [`ios/HomeostatCore/`](ios/HomeostatCore/) | Swift libraries and unit/parity/rendering tests |
| [`backend/`](backend/) | Python reference engine, FastAPI service, migrations and tests |
| [`data/synthetic/`](data/synthetic/) | Fictional demo, isolated scenarios and reference fixtures |
| [`Plan/`](Plan/) | Implementation plans, product designs and acceptance evidence |

Start with the [implementation notes](Plan/Next_steps.md), [on-device architecture](Plan/On_device_plan.md), [avatar plan](Plan/G2_plan.md) or [backend documentation](backend/README.md), depending on the area you want to explore.
