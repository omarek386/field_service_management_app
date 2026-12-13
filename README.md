<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=210&section=header&text=Teyzix%20FSM&fontSize=52&fontColor=F4F8FA&fontAlignY=38&desc=Offline-First%20Field%20Service%20Management%20Application&descSize=18&descAlignY=58" alt="Teyzix FSM Banner" width="100%" />

<br />

![Flutter Material 3](https://img.shields.io/badge/Flutter-Material%203-396685?style=for-the-badge&logo=flutter&logoColor=79ADAD&labelColor=21384A)
![Dart SDK](https://img.shields.io/badge/Dart-%5E3.10.4-396685?style=for-the-badge&logo=dart&logoColor=79ADAD&labelColor=21384A)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-396685?style=for-the-badge&logo=firebase&logoColor=79ADAD&labelColor=21384A)
![BLoC](https://img.shields.io/badge/State-flutter__bloc-396685?style=for-the-badge&labelColor=21384A)
![Hive Offline-First](https://img.shields.io/badge/Cache-Hive%20Offline--First-396685?style=for-the-badge&labelColor=21384A)
![Clean Architecture](https://img.shields.io/badge/Architecture-Clean%20Architecture-21384A?style=for-the-badge&labelColor=396685)
![Version](https://img.shields.io/badge/Version-1.0.0%2B1-21384A?style=for-the-badge&labelColor=396685)

<p>
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#testing--verification">Testing &amp; Verification</a>
</p>

</div>

---

## Overview

**Teyzix FSM** (`field_service_management_app`) is an offline-first **Flutter** application built with **Feature-First Clean Architecture**, **BLoC** state management, **Firebase**, and **Hive**. It provides field service technicians with a Material 3 portal (supporting automatic light and dark system themes via `ThemeMode.system`) to manage assigned work orders, transition job statuses in the field, record service completion reports with simulated GPS and photo evidence metadata, inspect service history, and review local alerts — even when operating without network connectivity.

| Capability | Implementation | Feature Module |
| :--- | :--- | :--- |
| **Authentication & Sessions** | Firebase Auth + Firestore `users` profiles with Hive offline session persistence | `lib/features/auth` |
| **Technician Portal & Sync Monitor** | Job metrics, status filter tabs, connectivity banner, and automatic report sync | `lib/features/dashboard` |
| **Job Lifecycle Management** | Firestore `jobs` sync, Hive caching, optimistic status updates, and job details | `lib/features/jobs` |
| **Service Reports & History** | Validated report forms, simulated GPS/photo evidence, Hive sync queue, and local history log | `lib/features/service_reports` |
| **Notifications Inbox** | Local Hive-backed notification store with read/unread state tracking | `lib/features/notifications` |

---

## Features

All capabilities below correspond directly to the current implementation in `lib/`.

### Authentication & Persistent Sessions
* **Sign-In & Registration**: Email and password authentication (`LoginPage`, `RegisterPage`) backed by `FirebaseAuth` and persisted user profiles in Cloud Firestore (`users` collection).
* **Technician Profile Fields**: Registration collects **Full Name**, **Email Address**, **Password** (minimum 6 characters), **Contact Phone Number** (formatted with `+962-##-###-####` via `MaskTextInputFormatter`), and **System Role** (`Field Technician` or `Supervisor / Manager`).
* **Profile Fallback on Login**: If an authenticated Firebase user does not yet have a Firestore `users` document, `AuthRemoteDataSourceImpl` creates and persists a default technician profile automatically.
* **Offline Auto-Login**: Authenticated user sessions are cached in Hive (`user_box`). On launch, `AuthGate` dispatches `AuthCheckRequested` to restore the session locally without requiring internet access.
* **Sign-Out**: Clears the cached Hive user session and calls `FirebaseAuth.signOut()` when online.

### Technician Dashboard & Connectivity Sync
* **Status Metrics Grid**: Displays a 2×2 summary of **Total Jobs**, **Pending**, **Active** (`accepted` + `in_progress`), and **Completed** work orders.
* **Category Filter Tabs & Refresh**: Material 3 `TabBar` (`All`, `Pending`, `Active`, `Completed`) wrapped in a `RefreshIndicator` for pull-to-refresh reloading.
* **Live Offline Banner**: Subscribes to `InternetConnectionChecker().onStatusChange` and displays a red **`Offline Mode - Local cache active`** banner whenever connectivity drops.
* **Pending Queue & Auto-Sync**: Monitors unsynced service reports in Hive (`reports_box`), displays a **`<N> Service Report(s) pending sync`** bar with a manual **`Sync Now`** button when online, and automatically uploads queued reports to Firestore upon reconnecting.

### Job Management
* **Cloud Sync with Cache Fallback**: Queries Cloud Firestore (`jobs` collection filtered by `assignedTechnicianId`) and caches results as JSON in Hive (`jobs_box`), falling back to cached jobs when offline or when remote fetches fail.
* **Initial Sample Seeding**: If a technician has no documents in the Firestore `jobs` collection, `JobsRemoteDataSourceImpl` automatically seeds three sample jobs (`job_001`, `job_002`, `job_003`) to Firestore.
* **Job Status Workflow**: Supports status transitions across `pending` → `accepted` (or `rejected`) → `in_progress` → `completed`.
* **Optimistic Offline Updates**: `JobsBloc` updates UI state immediately while `JobsRepositoryImpl` persists status changes to Hive first before updating Firestore when online.
* **Job Details Screen**: Displays status badge, Service Information (type, scheduled date, description), Customer Details (name, phone, address), a simulated **`Call Customer`** action (`SnackBar`), and status-dependent controls (`Reject` / `Accept`, `Start Work (In Progress)`, `Complete Job & Create Report`, or completion state).

### Offline-First Service Reports & Service History
* **Validated Completion Form**: `CreateReportPage` requires **Service Findings & Issues** and **Actions Taken & Repairs**, with optional **Completion Remarks**.
* **Simulated Field Evidence**:
  * **Capture Location (GPS)**: Attaches simulated coordinates (`31.9539° N, 35.9106° E`) displayed as a removable `Chip`.
  * **Add Evidence Image**: Attaches simulated image metadata (`evidence_photo_capture_<timestamp>.jpg`) displayed as a removable `Chip`.
* **Local-First Queue & Atomic Batch Write**: Every submitted report is persisted to Hive (`cached_reports_list` and `unsynced_reports_list`) first. When online, `ReportsRemoteDataSourceImpl` executes a Firestore `WriteBatch` that writes the report to `service_reports` and sets the associated `jobs` document status to `completed`, then removes it from the unsynced queue. When offline, the report remains queued locally and the job updates to `completed` locally.
* **Service History Log**: `ServiceHistoryPage` lists locally cached reports from Hive sorted newest-first, showing Report ID, Job ID, `SUBMITTED` status badge, Findings, Actions Taken, Remarks (if provided), and formatted timestamp.

### Local Notifications Inbox
* **Local Persistence & Sample Seeding**: `NotificationsPage` stores alerts locally in Hive (`notifications_box`) and seeds three initial notifications (`New Job Assigned`, `Upcoming Job Reminder`, `Sync Completed`) if empty.
* **Read-State Controls**: Unread items are visually highlighted; technicians can tap individual notifications to mark them read or use the **Mark all as read** app bar action.

---

## Tech Stack

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-SDK-396685?style=flat-square&logo=flutter&logoColor=79ADAD&labelColor=21384A)
![Dart](https://img.shields.io/badge/Dart-%5E3.10.4-396685?style=flat-square&logo=dart&logoColor=79ADAD&labelColor=21384A)
![Firebase Core](https://img.shields.io/badge/firebase__core-%5E2.32.0-396685?style=flat-square&logo=firebase&logoColor=79ADAD&labelColor=21384A)
![Firebase Auth](https://img.shields.io/badge/firebase__auth-%5E4.19.6-396685?style=flat-square&logo=firebase&logoColor=79ADAD&labelColor=21384A)
![Cloud Firestore](https://img.shields.io/badge/cloud__firestore-%5E4.17.4-396685?style=flat-square&logo=firebase&logoColor=79ADAD&labelColor=21384A)
![flutter_bloc](https://img.shields.io/badge/flutter__bloc-%5E8.1.3-21384A?style=flat-square&labelColor=396685)
![Hive](https://img.shields.io/badge/hive__flutter-%5E1.1.0-21384A?style=flat-square&labelColor=396685)
![GetIt](https://img.shields.io/badge/get__it-%5E7.6.0-21384A?style=flat-square&labelColor=396685)
![fpdart](https://img.shields.io/badge/fpdart-%5E1.1.0-21384A?style=flat-square&labelColor=396685)

</div>

### Runtime Dependencies (`pubspec.yaml`)

| Category | Package | Version | Role in Application |
| :--- | :--- | :---: | :--- |
| **Framework & UI** | `flutter` / `cupertino_icons` | SDK / `^1.0.8` | Cross-platform Material 3 UI with `ThemeMode.system` light/dark theming |
| **State Management** | `flutter_bloc` | `^8.1.3` | Event-driven state management (`AuthBloc`, `JobsBloc`, `ReportBloc`) |
| **Dependency Injection** | `get_it` | `^7.6.0` | Service locator (`sl`) wiring BLoCs, use cases, repositories, and data sources |
| **Functional Error Handling** | `fpdart` | `^1.1.0` | `Either<Failure, T>` return types across domain contracts and repositories |
| **Value Equality** | `equatable` | `^2.0.5` | Structural equality for entities, BLoC events/states, params, and failures |
| **Cloud Backend** | `firebase_core`, `firebase_auth`, `cloud_firestore` | `^2.32.0`, `^4.19.6`, `^4.17.4` | Firebase initialization, email/password auth, and Firestore data persistence |
| **Offline Cache** | `hive`, `hive_flutter` | `^2.2.3`, `^1.1.0` | Local NoSQL boxes for sessions, jobs, report history/sync queue, and notifications |
| **Connectivity** | `internet_connection_checker` | `^1.0.0+1` | Active network checks in repositories and live status stream on the dashboard |
| **Formatting** | `intl`, `mask_text_input_formatter` | `^0.19.0`, `^2.8.0` | Date/time formatting (`DateFormat`) and `+962-##-###-####` phone input masking |
| **Declared Utility Packages** | `formz`, `path_provider` | `^0.6.1`, `^2.1.3` | Included in `pubspec.yaml` for form state and filesystem path support |

### Development Dependencies (`pubspec.yaml`)

| Package | Version | Purpose |
| :--- | :---: | :--- |
| `flutter_test` | SDK | Unit testing framework (`test/widget_test.dart`) |
| `flutter_lints` | `^6.0.0` | Static analysis lint rules configured in `analysis_options.yaml` |
| `build_runner` | `^2.4.9` | Dart code generation runner |
| `hive_generator` | `^2.0.1` | Hive TypeAdapter generator |

---

## Architecture

Teyzix FSM follows **Feature-First Clean Architecture**, isolating pure Dart domain models and contracts from Flutter UI widgets and concrete storage/network implementations. Dependency injection is centralized in `lib/injection_container.dart` using `GetIt`.

### Layered Dependency Overview

```mermaid
flowchart TB
    classDef navy fill:#21384A,stroke:#79ADAD,stroke-width:1.5px,color:#F0F6FC
    classDef blue fill:#396685,stroke:#79ADAD,stroke-width:1.5px,color:#F0F6FC
    classDef teal fill:#79ADAD,stroke:#21384A,stroke-width:1.5px,color:#0D1117

    subgraph Presentation["Presentation Layer (Flutter + BLoC)"]
        UI["Pages: AuthGate, LoginPage, RegisterPage,<br/>DashboardPage, JobDetailsPage,<br/>CreateReportPage, ServiceHistoryPage, NotificationsPage"]:::blue
        BLOC["BLoCs: AuthBloc • JobsBloc • ReportBloc"]:::navy
    end

    subgraph Domain["Domain Layer (Pure Dart)"]
        UC["Use Cases: CheckSession, LoginUser, LogoutUser,<br/>RegisterUser, GetJobs, UpdateJobStatus, SubmitReport"]:::teal
        ENT["Entities & Contracts:<br/>User, Job, ServiceReport • Repository Interfaces"]:::navy
    end

    subgraph Data["Data Layer (Implementations & Storage)"]
        REPO["Repositories: AuthRepositoryImpl,<br/>JobsRepositoryImpl, ServiceReportRepositoryImpl"]:::blue
        NET["NetworkInfoImpl<br/>(InternetConnectionChecker)"]:::navy
        REMOTE["Remote Data Sources:<br/>FirebaseAuth & Cloud Firestore"]:::blue
        LOCAL["Local Data Sources:<br/>Hive Boxes (JSON Cache & Sync Queue)"]:::teal
    end

    UI --> BLOC
    BLOC --> UC
    UC --> ENT
    REPO -. implements .-> ENT
    REPO --> NET
    REPO --> REMOTE
    REPO --> LOCAL
```

### Offline-First Service Report Sync Flow

```mermaid
flowchart LR
    classDef navy fill:#21384A,stroke:#79ADAD,stroke-width:1.5px,color:#F0F6FC
    classDef blue fill:#396685,stroke:#79ADAD,stroke-width:1.5px,color:#F0F6FC
    classDef teal fill:#79ADAD,stroke:#21384A,stroke-width:1.5px,color:#0D1117

    A["CreateReportPage<br/>SubmitReportEvent"]:::blue --> B["ServiceReportRepositoryImpl"]:::navy
    B --> C["Hive reports_box<br/>1. cached_reports_list<br/>2. unsynced_reports_list"]:::teal
    C --> D{"NetworkInfo<br/>isConnected?"}:::navy
    D -- Yes --> E["Firestore WriteBatch<br/>set service_reports +<br/>update jobs.status = completed"]:::blue
    E --> F["markAsSynced(id)<br/>Remove from queue"]:::teal
    D -- No / Error --> G["Remain in unsynced_reports_list<br/>Dashboard shows pending banner"]:::navy
    G --> H["Auto-sync on reconnect<br/>or manual Sync Now"]:::blue
    H --> E
```

### Module, Storage & Backend Mapping

| Feature Module | BLoC | Use Cases | Hive Local Box | Firestore Collection |
| :--- | :--- | :--- | :--- | :--- |
| `auth` | `AuthBloc` | `CheckSession`, `LoginUser`, `LogoutUser`, `RegisterUser` | `user_box` | `users` |
| `jobs` | `JobsBloc` | `GetJobs`, `UpdateJobStatus` | `jobs_box` | `jobs` |
| `service_reports` | `ReportBloc` | `SubmitReport` | `reports_box` | `service_reports` (+ updates `jobs`) |
| `dashboard` | Consumes `AuthBloc`, `JobsBloc` | Uses `ReportsLocalDataSourceImpl` & `ReportsRemoteDataSourceImpl` for sync | Reads `reports_box` | Syncs to `service_reports` / `jobs` |
| `notifications` | Stateful local widget | — | `notifications_box` | — (local only) |

---

## Getting Started

### Prerequisites

* **Flutter SDK** supporting **Dart SDK `^3.10.4`** (as specified in `pubspec.yaml`).
* **Firebase project** with **Email/Password Authentication** and **Cloud Firestore** enabled.
* **FlutterFire CLI** (required to generate `lib/firebase_options.dart`, which is imported by `lib/main.dart` and excluded via `.gitignore`).

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/omarek386/field_service_management_app.git
   cd field_service_management_app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Firebase (`lib/firebase_options.dart`)**

   > **Note:** `firebase.json` and `android/app/google-services.json` are tracked in the repository, while `/lib/firebase_options.dart` is listed in `.gitignore`. Generate it for your Firebase project before building:

   ```bash
   dart pub global activate flutterfire_cli
   flutterfire configure
   ```

   Ensure **Authentication (Email/Password)** and **Cloud Firestore** are enabled in your Firebase Console.

4. **Run static analysis**
   ```bash
   flutter analyze
   ```

5. **Run unit tests**
   ```bash
   flutter test
   ```

6. **Launch the application**
   ```bash
   flutter run
   ```

---

## Project Structure

```text
field_service_management_app/
├── lib/
│   ├── main.dart                                                # App entry point, Firebase & DI init, Material 3 themes, AuthGate
│   ├── injection_container.dart                                 # GetIt service locator & Hive initialization
│   ├── core/
│   │   ├── error/
│   │   │   ├── exceptions.dart                                  # ServerException, CacheException, NetworkException, AuthException
│   │   │   └── failures.dart                                    # Equatable Failure hierarchy (Server, Cache, Network, Auth)
│   │   ├── network/
│   │   │   └── network_info.dart                                # NetworkInfo contract & InternetConnectionChecker impl
│   │   └── usecases/
│   │       └── usecase.dart                                     # Generic UseCase<TypeParam, Params> & NoParams
│   └── features/
│       ├── auth/
│       │   ├── data/
│       │   │   ├── datasources/
│       │   │   │   ├── auth_local_data_source.dart              # Hive user_box session cache
│       │   │   │   └── auth_remote_data_source.dart             # FirebaseAuth & Firestore users collection
│       │   │   ├── models/user_model.dart                       # User JSON serialization model
│       │   │   └── repositories/auth_repository_impl.dart       # Online auth + local session caching
│       │   ├── domain/
│       │   │   ├── entities/user.dart                           # User entity
│       │   │   ├── repositories/auth_repository.dart            # AuthRepository contract
│       │   │   └── usecases/                                    # check_session, login_user, logout_user, register_user
│       │   └── presentation/
│       │       ├── bloc/                                        # auth_bloc, auth_event, auth_state
│       │       └── pages/                                       # login_page, register_page
│       ├── dashboard/
│       │   └── presentation/pages/dashboard_page.dart           # Stats grid, job filter tabs, offline banner, auto-sync
│       ├── jobs/
│       │   ├── data/
│       │   │   ├── datasources/
│       │   │   │   ├── jobs_local_data_source.dart              # Hive jobs_box JSON cache
│       │   │   │   └── jobs_remote_data_source.dart             # Firestore jobs queries, updates & mock seeding
│       │   │   ├── models/job_model.dart                        # Job JSON serialization model
│       │   │   └── repositories/jobs_repository_impl.dart       # Cache-first updates & offline fallback
│       │   ├── domain/
│       │   │   ├── entities/job.dart                            # Job entity with copyWith
│       │   │   ├── repositories/jobs_repository.dart            # JobsRepository contract
│       │   │   └── usecases/                                    # get_jobs, update_job_status
│       │   └── presentation/
│       │       ├── bloc/                                        # jobs_bloc, jobs_event, jobs_state
│       │       └── pages/job_details_page.dart                  # Job metadata, customer card & status action controls
│       ├── notifications/
│       │   └── presentation/pages/notifications_page.dart       # Hive notifications_box inbox & read-state controls
│       └── service_reports/
│           ├── data/
│           │   ├── datasources/
│           │   │   ├── reports_local_data_source.dart           # Hive reports_box history & unsynced queue
│           │   │   └── reports_remote_data_source.dart          # Firestore WriteBatch report submit + job completion
│           │   ├── models/service_report_model.dart             # ServiceReport JSON serialization model
│           │   └── repositories/service_report_repository_impl.dart
│           ├── domain/
│           │   ├── entities/service_report.dart                 # ServiceReport entity
│           │   ├── repositories/service_report_repository.dart  # ServiceReportRepository contract
│           │   └── usecases/submit_report.dart                  # SubmitReport use case
│           └── presentation/
│               ├── bloc/                                        # report_bloc, report_event, report_state
│               └── pages/
│                   ├── create_report_page.dart                  # Report form, simulated GPS & photo evidence capture
│                   └── service_history_page.dart                # Locally cached completed reports log
├── test/
│   └── widget_test.dart                                         # Domain use-case unit tests (LoginUser, GetJobs, SubmitReport)
├── android/ | ios/ | web/ | linux/ | macos/ | windows/          # Flutter multi-platform project scaffolds
├── analysis_options.yaml                                        # flutter_lints configuration
├── firebase.json                                                # FlutterFire platform configuration
└── pubspec.yaml                                                 # Package manifest & Dart SDK constraints
```

---

## Testing & Verification

### Automated Unit Tests

`test/widget_test.dart` verifies the Clean Architecture domain use cases against in-memory mock repositories (`MockAuthRepository`, `MockJobsRepository`, `MockServiceReportRepository`):

* **`LoginUser`**: Returns `Right(User)` for valid credentials and `Left(AuthFailure)` on mismatch.
* **`GetJobs`**: Filters and returns jobs assigned to a specific `technicianId`.
* **`SubmitReport`**: Submits a `ServiceReport` entity and returns the persisted result.

```bash
flutter test
```

### Offline-First Manual Walkthrough

<details>
<summary><strong>Step-by-step offline workflow verification checklist</strong></summary>

1. **Create Account**: Open `RegisterPage` and register a user (phone mask `+962-##-###-####`, role `Field Technician` or `Supervisor / Manager`).
2. **Verify Initial Jobs**: Confirm the dashboard loads jobs (3 sample jobs are automatically seeded to Firestore on first load if empty).
3. **Go Offline**: Disable Wi-Fi and cellular data; confirm the red **`Offline Mode - Local cache active`** banner appears at the top of `DashboardPage`.
4. **Transition Job Offline**: Open a `pending` job in `JobDetailsPage`, tap **`Accept`**, then tap **`Start Work (In Progress)`**. Verify the local status updates immediately.
5. **Submit Offline Service Report**: Tap **`Complete Job & Create Report`**, enter Findings and Actions Taken, optionally tap **`Capture Location (GPS)`** and **`Add Evidence Image`**, then tap **`Submit & Close Job`**.
6. **Verify Local Queue & History**: Confirm the dashboard displays **`1 Service Report(s) pending sync`** and that the report appears in **`Service History Records`**.
7. **Reconnect & Auto-Sync**: Re-enable network connectivity. Confirm the app automatically pushes queued reports to Firestore, clears the sync banner, and displays **`Offline reports successfully synced to Firestore!`**.

</details>

<br />

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=110&section=footer" alt="Teyzix FSM Footer" width="100%" />

</div>
