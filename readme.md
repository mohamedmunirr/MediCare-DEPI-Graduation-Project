# MediCare Website Documentation

This is the complete handbook for the MediCare clinic website. It explains what the site does, who uses it, how each
feature behaves, every URL the application serves, how the code is organised, how to configure and run it, and what is
still limited. It describes the **current code**, not a planned design.

Related documents are linked at the end; where a detailed document exists (schema, endpoint tables, QA, UI kit) this
handbook summarises it and points to it.

---

## Contents

1. [Overview](#1-overview)
2. [Technology stack and solution layout](#2-technology-stack-and-solution-layout)
3. [Getting started](#3-getting-started)
4. [Roles, navigation and access map](#4-roles-navigation-and-access-map)
5. [End-to-end workflows](#5-end-to-end-workflows)
6. [Route and endpoint reference](#6-route-and-endpoint-reference)
7. [Configuration reference](#7-configuration-reference)
8. [Data model and database](#8-data-model-and-database)
9. [Architecture and implementation notes](#9-architecture-and-implementation-notes)
10. [Security and privacy](#10-security-and-privacy)
11. [UI, theming and accessibility](#11-ui-theming-and-accessibility)
12. [Testing and QA](#12-testing-and-qa)
13. [CI/CD and deployment](#13-cicd-and-deployment)
14. [Troubleshooting and known limitations](#14-troubleshooting-and-known-limitations)
15. [Documentation map](#15-documentation-map)

---

## 1. Overview

MediCare is a single ASP.NET Core 8 MVC web application for a clinic. It has three signed-in roles and a public
visitor area:

| Role | What they do | Home after sign-in |
|---|---|---|
| **Patient** | Find approved doctors, book/reschedule/cancel visits, pay consultation fees (demo checkout), join online video consultations, read their medical records, download documents, print prescriptions, manage profile and notification preferences | `/` (Find a doctor) |
| **Doctor** | Work the day from a dashboard, confirm/reject pending requests, complete visits, run the weekly schedule and vacations, upload patient documents, issue prescriptions (with or without a visit record), edit their profile, host video consultations | `/Dashboard/Doctor` |
| **Admin** | Watch clinic KPIs and charts, export reports (PDF/Excel), approve/reject/suspend/reinstate doctors, suspend/restore patient access, view and cancel appointments, manage specializations and clinic settings | `/Admin/Overview` |
| **Visitor** | Browse and search approved doctors, view public doctor profiles | `/` |

Main capabilities:

- **Doctor discovery** — search approved doctors by name, specialty, city and a date they are free; public profiles show
  fee, hospital, bio, experience, working hours and the next seven days of open slots.
- **Scheduling and booking** — working hours in clinic time, vacations, generated slots, double-booking protection in
  both the service and a filtered unique database index, confirmation, cancellation, rescheduling and completion.
- **Consultation modes** — in-clinic (`InPerson`) or online video (`Online`). Video visits use a browser-to-browser
  WebRTC call with SignalR signaling and an in-memory waiting room hosted by the doctor.
- **Payments (simulated)** — every booking creates one consultation-fee payment. Cash is paid at the clinic; Card and
  Wallet go through a clearly labelled demo checkout. No real gateway, card or wallet data is collected.
- **Clinical records and documents** — doctors see the patients who booked with them, read the patient's medical
  records and medical background, and upload PDF/JPEG/PNG documents (10 MB max) to a visit record. Patients read
  records and download their own documents.
- **Prescriptions** — doctors create prescriptions attached to a visit record (at most one per record) or standalone
  for a patient they have seen. Patients view history and print an HTML prescription sheet.
- **Notifications and reminders** — in-app inbox via the header bell, live SignalR toasts, per-user channel
  preferences, global SMS/email switches, optional SendGrid/Twilio adapters, and a background reminder worker for
  confirmed appointments.
- **Admin console and reports** — Cairo-time KPIs, charts, PDF/Excel yearly exports, doctor review with admin-only
  contact/licence details, patient access control, appointment oversight, specializations, and clinic settings that
  take effect immediately.

Cross-cutting rules:

- **Time:** all instants are stored in UTC. Only `IClinicClock` converts to/from clinic time (`Africa/Cairo`); every
  screen, notification, report year/month bucket, demographic age and export timestamp uses Cairo time. Doctor
  working hours are stored as clinic local times.
- **Data access:** controllers call service interfaces only; they never inject `ApplicationDbContext`. Services return
  DTOs and `ServiceResult` objects.
- **Switchable implementations:** every feature service has an EF Core "real" implementation and an in-memory Fake
  backed by one shared `FakeStore`, chosen by `Features:UseFakeXxx` flags.
- **No build toolchain on the client:** CSS and JavaScript are committed static files; there is no Node.js step.

---

## 2. Technology stack and solution layout

- **Web:** ASP.NET Core 8 MVC, Razor views, Bootstrap-style UI kit (`wwwroot/css/ui-kit.css`), vanilla JS, FullCalendar
  (booking calendar), Chart.js (admin charts), SignalR JavaScript client.
- **Data:** EF Core 8, SQL Server (LocalDB locally, SQL Server 2022 in Docker, Azure SQL in production), ASP.NET Core
  Identity with cookie authentication and EF stores.
- **Business services:** hand-written service classes and in-memory Fakes, QuestPDF (PDF report export), ClosedXML
  (Excel export), Serilog (console + rolling file), `HttpClient`-based Twilio/SendGrid adapters.
- **Tests:** xUnit, in-memory SQLite for EF service tests, `WebApplicationFactory<Program>` integration host with
  Fakes and a test authentication handler.

```text
MediCare.sln
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
│       ├── ci.yml                      # restore, build, test on develop/main
│       └── deploy.yml                  # publish Web and deploy to Azure App Service on main
├── Design/                             # HTML prototype used as visual reference
├── docs/                               # technical, QA, UI and CI/CD documentation (this handbook is docs/Website-Documentation.md)
├── src/
│   ├── MediCare.Data/
│   │   ├── Entities/                   # EF entities (ApplicationUser, profiles, Appointment, ...)
│   │   ├── Configurations/             # Fluent API: lengths, indexes, delete behaviour
│   │   ├── Enums/                      # AppointmentStatus, DoctorStatus, PaymentStatus, ...
│   │   ├── Repositories/ + UnitOfWork  # generic + specific repositories, IUnitOfWork
│   │   ├── Seed/                       # DemoData.cs, DbSeeder.cs
│   │   ├── Migrations/                 # six EF Core migrations + model snapshot
│   │   └── ApplicationDbContext.cs
│   ├── MediCare.Services/
│   │   ├── Contracts/                  # service interfaces, DTOs, error codes, IClinicClock
│   │   ├── Accounts/                   # IdentityAccountService, EfPatientService, EfNotificationService, ReminderWorker, SendGrid/Twilio senders, ...
│   │   ├── Discovery/                  # DoctorDiscoveryService
│   │   ├── Implementations/Booking/    # AppointmentService, AvailabilityService, AppointmentFactory
│   │   ├── Implementations/Doctors/    # DoctorProfileService, WorkingHoursService, MedicalRecordService, PrescriptionService
│   │   ├── Implementations/Payments/   # PaymentService (demo checkout rules)
│   │   ├── Admin/                      # AdminService, ReportService, ReportMath, ReportExporter, SpecializationService, ClinicSettingsService
│   │   ├── AdminManagement/            # AdminDoctorService, AdminPatientService, AdminAppointmentService, status rules
│   │   ├── Fakes/                      # FakeStore + one fake per service + LocalFileStorage
│   │   ├── Infrastructure/             # ClinicClock
│   │   └── Registration/               # FeatureFlags + AddXFfeature registration methods
│   └── MediCare.Web/
│       ├── Controllers/                # MVC controllers, JSON API controllers (Controllers/Api), Hubs/
│       ├── Hubs/                       # NotificationHub, VideoHub, VideoRoomRegistry
│       ├── Infrastructure/             # LocalImageStorage, VideoRoomPolicy, claims factory, error handler, helpers
│       ├── ViewModels/                 # form models and view models
│       ├── Views/                      # Razor views per controller + Shared layout/partials
│       ├── wwwroot/                    # CSS, JS (book.js, notifications.js, video-call.js, admin-overview.js, ...)
│       ├── App_Data/uploads/           # default local image upload folder (git-ignored)
│       ├── appsettings.json            # tracked: real services, LocalDB, migrate + seed on start
│       ├── appsettings.Development.template.json
│       └── Program.cs                  # DI, Identity, pipeline, hubs, health, optional migrate + seed
└── tests/MediCare.Tests/               # unit, EF/SQLite service tests, integration host tests, schema freeze tests
```

Dependency direction is one way: `MediCare.Web` → `MediCare.Services` → `MediCare.Data`.

---

## 3. Getting started

### 3.1 Prerequisites

- .NET 8 SDK (`dotnet --version` shows `8.0.x`).
- For the real database: SQL Server LocalDB on Windows (comes with Visual Studio) **or** Docker with SQL Server 2022
  on any OS.
- Optional: `dotnet-ef` is declared as a local tool; restore it with `dotnet tool restore`.

```bash
git clone https://github.com/DEPI-grad-project/medcare.git
cd medcare
dotnet restore
dotnet tool restore
```

### 3.2 Full database mode (the default)

The tracked `src/MediCare.Web/appsettings.json` selects the real EF Core services for every feature
(`Features:UseFake* = false`), uses LocalDB (`Server=(localdb)\MSSQLLocalDB;Database=MediCare;Trusted_Connection=True`),
and sets `Database:MigrateOnStart = true` and `Database:SeedDemoData = true`.

1. Copy the environment template (the copy is git-ignored):
   ```bash
   cp src/MediCare.Web/appsettings.Development.template.json src/MediCare.Web/appsettings.Development.json
   ```
   On PowerShell: `Copy-Item src/MediCare.Web/appsettings.Development.template.json src/MediCare.Web/appsettings.Development.json`.
   The template also selects all real services and enables migrate + seed.
2. If you are not using LocalDB, override the connection string with User Secrets, never in tracked JSON:
   ```bash
   dotnet user-secrets set "ConnectionStrings:Default" "Server=localhost,1433;Database=MediCare;User Id=sa;Password=<YOUR_LOCAL_PASSWORD>;TrustServerCertificate=True" --project src/MediCare.Web
   ```
3. Run:
   ```bash
   dotnet run --project src/MediCare.Web
   ```
   The launch profile `MediCare.Web` sets `ASPNETCORE_ENVIRONMENT=Development` and listens on
   `https://localhost:7100;http://localhost:5100`. On start, with `MigrateOnStart=true`, EF Core applies all six
   migrations and `DbSeeder` seeds roles, specializations, the `ClinicSettings` row, and (when `SeedDemoData=true` and
   the database is empty) the demo data set.
4. Sign in with a seeded account. Every seeded account uses the password **`Demo@12345`** (development only):

   | Role | Email | Notes |
   |---|---|---|
   | Admin | `admin@medicare.local` | Lands on `/Admin/Overview` |
   | Doctor (Approved) | `salma.hassan@medicare.local` | Doctor id 1, full demo schedule/patients |
   | Doctor (Pending) | `karim.zaki@medicare.local` | Sign-in is refused until approved |
   | Patient | `ahmed@example.com` | Patient id 1 |

   If you want a clean database, drop it and run the app again:
   `dotnet ef database drop --project src/MediCare.Data --startup-project src/MediCare.Web --force`.
   Seeding only fills an empty database, so an existing database keeps its old rows.

### 3.3 In-memory Fake demo mode (no database required)

To run without SQL Server, set **every** `Features:UseFake*` flag (including `UseFakePayment`) to `true` in a local,
untracked `src/MediCare.Web/appsettings.Development.json` (or via User Secrets). `FeatureFlags.UseFake` also defaults
to `true` when a flag key is absent, so an environment with no `Features` section at all is entirely fake.

- All state lives in the singleton `FakeStore` and resets when the process restarts.
- The Fake account credentials are:

  | Role | Email | Password |
  |---|---|---|
  | Patient | `ahmed@example.com` | `Patient123!` |
  | Doctor (Approved) | `salma@example.com` | `Doctor123!` |
  | Admin | `admin@medicare.test` | `Admin123!` |
  | Doctor (Pending) | `karim@example.com` | `Karim123!` |

- **Important current limitation:** the Fake account mode is only served in the `Development` environment
  (`AccountController.FakeModeAllowed = !UsesFakeAccounts || env.IsDevelopment()`; outside Development the sign-in and
  sign-up pages return 404). In addition, the middleware that would turn the `dev_role` / `dev_user` cookies into an
  authenticated principal (`DevRoleMiddleware`) is commented out in `Program.cs`, and `_DevRoleSwitcher.cshtml` is empty.
  As a result, signing in through the Fake account pages does not establish a browser session in the current code.
  `/Dev/Role?role=Patient|Doctor|Admin` still exists (404 outside Development) and writes the `dev_role` cookie, but
  nothing consumes it until the middleware is enabled. Integration tests do not depend on these cookies: they sign in
  with the `TestAuthHandler` headers (see [Testing and QA](#12-testing-and-qa)). Use the real Identity demo accounts in
  section 3.2 for browser-based testing.

### 3.4 Tests

```bash
dotnet restore
dotnet build --no-restore -c Release
dotnet test --no-build -c Release
```

- Service/repository tests run on in-memory SQLite and need no external services.
- Optional real SQL Server coverage for the admin query tests: set `MEDICARE_TEST_SQLSERVER` to a connection string
  without a database name (each test creates and drops its own database built by the migrations).
- See [Testing and QA](#12-testing-and-qa) for the test layout and the one known pre-existing failing assertion.

---

## 4. Roles, navigation and access map

The top navigation (`Views/Shared/_Nav.cshtml`) shows different tabs per role:

- **Visitor:** Home, Sign in, Sign up.
- **Patient:** Home, Appointments (`/Appointments`), My care (`/MyCare`), Prescriptions (`/Prescriptions`), My Profile
  (`/PatientProfile`).
- **Doctor:** Home, Doctor dashboard (`/Dashboard/Doctor`), Schedule (`/Schedule`), Patients (`/MyPatients`).
- **Admin:** Home, Overview (`/Admin/Overview`), Doctors (`/Admin/Doctors`), Patients (`/Admin/Patients`),
  Appointments (`/Admin/Appointments`), Settings (`/Admin/Settings`).

The top bar also contains the clinic brand (driven by `ClinicSettings.ClinicName`), the theme toggle (only when
`AllowDarkMode` is on), and, for signed-in users, the notification bell. The admin role is only created by the database
seed; there is no public admin registration.

`/Dashboard` is a role-aware redirect:

- Patient → `/`
- Doctor → `/Dashboard/Doctor`
- Admin → `/Admin/Overview`
- unauthenticated or unknown → `/Account/Login`

`/Dashboard/Patient` exists as a compatibility redirect to `/`. The legacy `/Dashboard/Admin` page and the legacy
`/Dashboard/ApproveDoctor/{id}` / `/Dashboard/RejectDoctor/{id}` actions were removed and return 404; admin doctor
review lives at `/Admin/Doctors`.

---

## 5. End-to-end workflows

### 5.1 Public discovery and doctor profile

`GET /` (Home) lists only **Approved** doctors. Search filters are bound from the query string so a search URL is
shareable:

| Query key | Meaning |
|---|---|
| `Name` | Case-insensitive match on the doctor's name; SQL wildcard characters are treated literally |
| `SpecializationId` | Filter to doctors who have that specialization (any of their specializations; the doctor card shows the primary one) |
| `City` | Case-insensitive city match |
| `Date` | `yyyy-MM-dd` clinic date: keeps only doctors who have at least one open slot that Cairo day |
| `Page` / `PageSize` | Pagination; `PageSize` defaults to 12 |

The page also shows the admin-configured hero and secondary images if present, and renders an empty state or an error
state with retry when discovery fails.

`GET /DoctorProfiles/Profile/{id}` is the public profile. It returns 404 for a missing or non-approved doctor, shows
specialty, city, hospital, bio, consultation fee, slot length, years of experience, weekly working hours, and the open
slots for the next 7 clinic days (each slot links to `/Book/{id}?startUtc=...`). It does **not** show email, phone or
licence number.

Slots come from `IAvailabilityService`: generated from the doctor's weekly working hours in clinic time at the doctor's
`SlotMinutes` interval, excluding off days, vacation ranges, already-booked active appointments and slots in the past.

### 5.2 Registration and sign-in

**Sign-up** (`GET/POST /Account/SignUp?accountType=Patient|Doctor`):

- Common fields: full name, email, phone (E.164, e.g. `+201001234567`; normalised before saving), password and
  confirmation. Passwords must be 8+ characters with upper-case, lower-case, digit and non-alphanumeric characters;
  email must be unique.
- **Patient:** optional date of birth, gender (`Female`/`Male`/`Other`), blood type (`A+`, `A-`, `B+`, `B-`, `AB+`,
  `AB-`, `O+`, `O-`), allergies (≤ 500 chars). Creates the Identity user, assigns the `Patient` role, creates a
  `PatientProfile` and default notification preferences (all four channels on), signs the patient in and redirects to
  `/`.
- **Doctor:** specialization, city, consultation fee (> 0) and licence number are required. Creates the Identity user
  with the `Doctor` role and a `DoctorProfile` whose initial schedule uses the clinic's `DefaultSlotMinutes`. If
  Admin Settings → **Approve new doctors manually** is on (the default, and also the fallback when settings cannot be
  read), the profile stays `Pending`, the doctor is not signed in, and a Pending confirmation page is shown. If the
  setting is off, the profile is approved immediately, the doctor is signed in and redirected to `/Dashboard/Doctor`.

**Sign-in** (`GET/POST /Account/Login`):

- Calls `IAccountService.SignInAsync`. Only `Approved` doctors and active patients may sign in; `Pending`,
  `Rejected` and `Suspended` doctors and deactivated patients are refused. The Identity cookie uses
  `/Account/Login` as the login path and `/Home/AccessDenied` as the access-denied path.
- After 5 failed attempts the account is locked for 10 minutes (Identity lockout).
- On success, the service returns a role-based redirect path: Patient → `/`, Doctor → `/Dashboard/Doctor`,
  Admin → `/Admin/Overview`. A local `ReturnUrl` takes precedence.
- `POST /Account/Logout` signs out and redirects to `/`.

Claims: `MediCareClaimsPrincipalFactory` adds `patient_id` and `doctor_id` claims to the principal when the user has a
profile, so controllers can resolve the signed-in patient or doctor without trusting form input.

### 5.3 Booking and appointment lifecycle

**Statuses** (`AppointmentStatus`): `Pending (0)`, `Confirmed (1)`, `Rejected (2)`, `Cancelled (3)`, `Completed (4)`.

```text
Booking ──► Pending ──► Confirmed ──► Completed
               │             │
               ├─► Rejected  └─► Cancelled
               └─► Cancelled
Reschedule (Pending or Confirmed) ──► Pending
```

- **Book:** Patients only. `GET /Book/{doctorId}` renders the FullCalendar picker, fed by
  `GET /api/doctors/{doctorId}/slots?start=...&end=...` (Patient role). The JSON feed returns clinic-local `start`/`end`
  strings for display plus `extendedProps.startUtc` for posting, and `slot-free` / `slot-booked` classes.
  `POST /Book/Create` accepts `DoctorId`, `Start` (UTC ISO), `Type` (`Consultation`, `FollowUp`, `Emergency`),
  `Reason` (≤ 500), `Mode` (`InPerson`, `Online`) and `PaymentMethod` (`Cash`, `Card`, `Wallet`).
  - The service verifies the slot is inside working hours, not on vacation, in the future, and free.
  - The database backs this up with the filtered unique index `IX_Appointments_DoctorId_StartUtc` over statuses
    Pending, Confirmed and Completed, so double booking is blocked even under a race.
  - The appointment fee is copied from the doctor's current fee and the appointment starts as `Pending`.
  - One consultation-fee payment row is created as `Pending` with the chosen method.
  - Cash bookings redirect to `/Book/Confirmation/{id}`; Card/Wallet bookings redirect to `/Payments/Checkout/{id}`.
  - AJAX requests (`X-Requested-With: XMLHttpRequest`) receive JSON instead: `{ success, reference, message, redirectUrl }`
    on success or `400 { success:false, message }` on failure.
- **Confirm / Reject:** Only the appointment's doctor for a `Pending` appointment. Exposed on the doctor dashboard
  (`POST /Dashboard/ConfirmAppointment`, `POST /Dashboard/RejectAppointment`) and the schedule page
  (`POST /Schedule/Confirm`, `POST /Schedule/Reject`). The patient is notified; rejection optionally takes a reason.
- **Complete:** Only the appointment's doctor for a `Confirmed` appointment, through
  `POST /Dashboard/StartVisit` (also redirects to the standalone prescription form for that patient) or
  `POST /Schedule/Complete`. Completing a visit marks any still-`Pending` consultation-fee payment for that
  appointment as `Paid` (cash collected at reception, or an online payment that was never paid).
- **Cancel (patient):** `POST /Appointments/Cancel/{id}` for own `Pending` or `Confirmed` appointments. Cancelling a
  paid appointment sets its payment to `Refunded`. The doctor is notified.
- **Reschedule (patient):** `GET /Appointments/Reschedule/{id}` opens the booking picker in reschedule mode;
  `POST /Appointments/Reschedule` with `AppointmentId` and `Start` (UTC). The appointment returns to `Pending`, the
  doctor must confirm again, and the pending payment's due date moves with the appointment.
- **Cancel (admin):** `POST /Admin/Appointments/{id}/cancel` requires a reason (≤ 500) and only applies to `Pending` or
  `Confirmed` visits; patient and doctor each get a notification. Paid appointments are refunded the same way.
- **Appointment details link:** `GET /Appointments/Details/{id}` is the destination used in appointment notifications.
  Only the appointment's own patient or doctor may open it (anyone else is forbidden). If the visit is joinable in the video room it redirects to
  `/Consultations/Room/{id}`; otherwise the doctor goes to `/Dashboard/Doctor` and the patient to the matching
  `/Appointments?tab=upcoming|past|cancelled` list.

### 5.4 Payments (simulated checkout)

- Every new appointment generates exactly one `ConsultationFee` payment (`PaymentType 0`) with the appointment's fee.
- **Cash (0):** shown as "Cash at clinic"; no online payment screen. The payment stays `Pending` and is settled
  when the doctor completes the visit (completion marks any still-pending payment `Paid`).
- **Card (1) and Wallet (2):** the patient can pay at `/Payments/Checkout/{id}` (reachable right after booking, from
  the confirmation page, or via **Pay now** in My Appointments). The page is ownership-checked and clearly labelled as a
  simulated demo checkout: it collects no card or wallet details, has a single "Pay … EGP now (demo)" button, and
  `POST /Payments/Pay/{id}` (anti-forgery) marks the pending online payment `Paid` and redirects to
  `/Book/Confirmation/{id}`.
- `IPaymentService.PayAsync` rejects: payments that are already paid, cancelled/rejected/closed appointments, cash
  appointments, non-pending payments and non-owners. The EF `PaymentService` and `FakePaymentService` follow the same
  rules. There is no live payment gateway in this release.
- Cancelling or rejecting a paid appointment changes the payment to `Refunded`; payment statuses are `Pending (0)`,
  `Paid (1)`, `Refunded (2)`, `Failed (3)`.

### 5.5 Online video consultations

- An appointment is joinable online when its `Mode` is `Online`, its status is `Pending` or `Confirmed`, and the caller
  is the appointment's own patient or doctor. `VideoRoomPolicy` is shared by the MVC room action and the SignalR hub.
- A **doctor** can join only after confirming the appointment (`Confirmed`). A **patient** may enter the room while
  the request is still `Pending` and will wait in the waiting room; the doctor must confirm first and then admit them.
- `GET /Consultations/Room/{id}` renders the room. It shows the waiting-room state to a patient until admitted; the
  doctor sees the list of connected waiting patients and an **Admit** button per connection.
- **Signaling hub:** `/hubs/video` (`VideoHub`, authenticated). Server methods invoked by clients:
  - `JoinRoom(appointmentId)` → returns a `RoomSnapshot(admitted, doctorInRoom, peers, waiting)`. The doctor is
    admitted immediately as host; a patient joins unadmitted.
  - `AdmitParticipant(appointmentId, connectionId)` → doctor-only; admits a waiting patient in the same appointment.
  - `SendOffer`, `SendAnswer`, `SendIceCandidate` → relayed only between two **admitted** members of the same
    appointment (`RoomRegistry.CanSignal` checks appointment, admission and distinct connections); payloads are capped
    at 200,000 characters.
- **Media path:** browser-to-browser WebRTC audio/video with a public STUN server. The server only relays session
  descriptions and ICE candidates; audio/video does not pass through the server. The room UI includes mute, camera
  toggle, full screen (with CSS fallback and Escape to exit) and leave controls. If camera/microphone permission is
  denied, the participant can still join to watch and listen.
- **Waiting-room state** lives in the singleton in-memory `VideoRoomRegistry` (keyed by SignalR connection id, no
  database table, no migration). It is single-server state: a restart clears it, and multiple app instances would not
  share it.
- **Join notifications:** when a participant joins within 15 minutes before the appointment start through 15 minutes
  after the visit ends, the other participant receives a "waiting in the video room" notification linking to the room
  (patient joining notifies the doctor; doctor joining notifies the patient), unless the other participant is already
  in the room. Repeated joins/reconnects by the same participant are collapsed for 5 minutes.
- **In-call prescription:** doctors get a **Write prescription** panel inside the room. It posts to
  `/DoctorPrescriptions/Create` with `X-Requested-With: XMLHttpRequest`, so the save is asynchronous and the call stays
  connected. The panel creates a standalone prescription (no visit record) for that patient.

### 5.6 Doctor workspace

**Doctor dashboard** (`GET /Dashboard/Doctor`):

- Greeting with doctor name/surname, specialty and city; four KPI cards (pending requests, total patients, average
  visit time, visits this week).
- **Up next** card: next active appointment with patient initials, demographics, blood type, allergies, phone, reason,
  last visit, **Start visit** / **Open record**, and **Join video call** only when the visit is a confirmed online
  appointment.
- Today's schedule, **Appointment requests** with Confirm/Reject actions, and a Sunday–Saturday "Visits by day" chart
  that marks today and off days.
- **Edit profile** opens `GET/POST /Dashboard/EditDoctorProfile` (city, hospital, bio, fee, years of experience,
  optional profile photo). Photos use `IImageStorage` (`LocalImageStorage`): JPG/JPEG/PNG/WEBP up to 5 MB, validated by
  extension, content type and file signature, stored under `uploads/doctors/`; the new file is deleted if the profile
  save fails, and the old file is deleted only after a successful save.

**Schedule** (`GET /Schedule?week=yyyy-MM-dd`, Doctor role):

- Shows the week's working hours, vacations and appointments in clinic time.
- Working hours: `POST /Schedule/SaveHours` requires all seven days, a slot duration in `{15, 20, 30, 45, 60}`, valid
  start/end times with end after start, and a working window at least as long as one slot. `POST /Schedule/ToggleDay`
  flips a day off/on.
- Vacations: `POST /Schedule/AddVacation` (`from`, `to`) and `POST /Schedule/RemoveVacation` (`id`).
- Visit actions: `POST /Schedule/Confirm`, `/Reject`, `/Complete` (all anti-forgery, doctor owns the appointment).

**Patients** (`GET /MyPatients`): lists patients who have at least one appointment with the doctor, with links to
their records and a **New prescription** standalone form.

**Medical records and documents:**

- `GET /MedicalRecords?patientId={id}` (route `/MedicalRecords/Index`) is doctor-only and requires an existing
  appointment relationship with that patient (`Forbid` otherwise). It shows the patient's profile summary (blood type,
  gender, date of birth, allergies, medical history), each visit record (diagnosis, symptoms, treatment notes,
  documents), links to create a prescription from a record or standalone, and an upload form per record.
- `POST /MedicalDocuments/Upload` (doctor-only, anti-forgery, multipart `recordId` + `file`) calls
  `IMedicalRecordService.AddDocumentAsync`:
  - allowed content types: `application/pdf`, `image/jpeg`, `image/png`;
  - maximum size: 10 MB (enforced while streaming, not via `Content-Length`);
  - the record must belong to the calling doctor;
  - the stored file name is a GUID + original extension (the original name is kept only in the database);
  - the file is saved through `IFileStorage` (`LocalFileStorage`), then the `MedicalDocuments` row is created; if the
    database write fails, the stored file is deleted.
  - The action redirects to `/MyPatients` and reports success/failure through `TempData["DashboardMessage"]`.
- There is no create/edit medical record screen; `IMedicalRecordService.CreateAsync` exists (completed appointment,
  one per appointment, diagnosis required) but the UI treats visit history as read-only for doctors as well as
  patients.

**Prescriptions:**

- `GET /DoctorPrescriptions/Create?patientId={id}` creates a standalone prescription (no visit record). The doctor
  must already know the patient through at least one appointment, otherwise 403/refused; a missing patient shows 404.
- `GET /DoctorPrescriptions/Create?medicalRecordId={recordId}&patientId={id}` creates a prescription tied to one of the
  doctor's records; the diagnosis is copied from the record.
- `POST /DoctorPrescriptions/Create?patientId={id}` fields: optional `MedicalRecordId`, optional `Diagnosis` (≤ 500),
  `Notes` (UI limit 1000 characters), `ValidDays` (1–365), and one or more items with required `Medication`, `Dosage`,
  `Frequency` and `DurationDays` (1–365). The service additionally requires at least one item, non-empty item fields,
  `ValidDays > 0`, diagnosis ≤ 500 chars, an owned record when linked, and at most one prescription per visit record
  (`InvalidState` on a duplicate). Empty diagnosis becomes the record diagnosis, or `"General prescription"` for a
  standalone prescription. Prescription numbers have the form `RX-` + 16 upper-case hex characters.
- Normal posts redirect to `/DoctorPrescriptions/Details/{id}?patientId={id}`. AJAX posts return
  `{ success, id, number, message, detailsUrl }` or `400 { success:false, message, errors }`.
- `GET /DoctorPrescriptions/Details/{id}?patientId={id}` is a printable details page; only the issuing doctor can open
  it (404 for anyone else).

### 5.7 Patient care portal

- **Appointments** (`GET /Appointments?tab=upcoming|past|cancelled`): upcoming (active, `EndUtc > now`), past
  (completed or active visits whose end time has passed), cancelled (cancelled/rejected). Shows consultation mode,
  payment state with **Pay now** for payable Card/Wallet payments, **Join now** for active online visits, cancel and
  reschedule actions.
- **My Care** (`GET /MyCare?scope=all|upcoming|past&status={AppointmentStatus}`): read-only portal. The default scope
  is `all`. KPI tiles count all visits regardless of the filter; Upcoming/Past tables filter by `scope` and optional
  `status`. It also lists medical records (diagnosis, symptoms, treatment notes, Read-only badge), documents, and
  prescriptions. A failure in records or prescriptions renders an isolated error card while appointments and KPIs
  still render.
- **Document download** (`GET /MyCare/Documents/{documentId}`): the controller resolves the signed-in patient's
  profile, loads that patient's records, and requires the document id to appear in one of them. Missing documents,
  documents belonging to another patient, and missing stored files all return 404 (so ids cannot be probed). The
  response sets `X-Content-Type-Options: nosniff` and streams the file with its stored content type and file name.
  `IMedicalRecordService.GetDocumentAsync(documentId)` itself still has no caller-identity parameters, so any future
  caller must repeat this ownership check (tracked as `BUG-003` in `docs/QA/Bug-Reports.md`).
- **Prescriptions** (`GET /Prescriptions`): history ordered newest first in Cairo time.
  `GET /Prescriptions/Print/{id}` and its alias `GET /Prescriptions/{id}` render the printable HTML sheet
  (`@media print`, `data-ui-print`, no "Download PDF" option). A sidebar history load failure is non-fatal; `NotFound`
  returns 404, `NotAllowed` 403, other failures a friendly state.
- **My Profile** (`GET /PatientProfile`, `POST /PatientProfile/Update`): update full name, phone, date of birth,
  gender, blood type, allergies (≤ 500) and medical history (≤ 4000), validated server-side. The same page contains
  the notification preferences form, which posts to `POST /Notifications/Preferences`.
- **My Profile is the only place to edit notification preferences**; there is no standalone notifications page.

### 5.8 Notifications and reminders

**Inbox and bell:**

- Every signed-in page has a bell with an unread count (`99+` above 99). `GET /Notifications/Recent` returns
  `{ count, items }` where `items` is the latest 8 notifications (`id`, `type`, `title`, `body`, `link`, `isRead`,
  `createdAtUtc`); `GET /Notifications/UnreadCount` returns `{ "count": n }`.
- `POST /Notifications/MarkRead` (`id`, anti-forgery) marks one read; `POST /Notifications/MarkAllRead` marks all
  read. Both return the updated unread count.
- `/Notifications` (legacy) redirects to the role home (`/MyCare` for patients, `/Dashboard/Doctor` for doctors,
  `/Admin/Overview` for admins). `GET /Notifications/Preferences` redirects to `/PatientProfile` (or the role home).
- **Live delivery:** `/hubs/notifications` is an authenticated SignalR hub. `SignalRRealtimeNotifier` sends a `notify`
  message `{ title, body, link }` to the target user through their `NameIdentifier` claim. When a new notification
  arrives and the user's **In-app** preference is on, the client shows a toast (clickable to the link when present)
  and increments the bell. The count is also refreshed on page load, every minute, on tab focus and after reconnects,
  so the bell still works if the SignalR script cannot load.

**Preferences and gates:**

- Per-user preferences (`NotificationPreferences`): `InAppEnabled`, `EmailEnabled`, `SmsEnabled`, `ReminderEnabled` —
  all on by default. If **Appointment reminders** is off, `AppointmentReminder` notifications are skipped completely
  (no inbox item, push, SMS or email).
- Global clinic gates (`ClinicSettings.SmsEnabled`, `EmailEnabled`): when off, no SMS or email is sent to any user,
  regardless of personal preferences; in-app inbox and SignalR push are unaffected.
- Notification PublishAsync saves the inbox row first, then attempts external channels. Delivery failures are logged
  and never fail the operation that raised the notification. SMS and email bodies do not contain medical details.
- **Adapters:** SendGrid is used when `Notifications:SendGrid:ApiKey` and `FromEmail` are set, otherwise a log-only
  sender; Twilio is used when `AccountSid`, `AuthToken` and `FromNumber` are set, otherwise a log-only sender. Set these
  through User Secrets only.
- **Links:** appointment notifications link to `/Appointments/Details/{id}`; waiting-room notifications link directly
  to `/Consultations/Room/{id}`; prescription notifications link to `/Prescriptions/Print/{id}`. Clicking a bell item
  marks it read and opens its link (if marking read fails, the link still opens).

**Notification types** (`NotificationType`, stored as int): `0 AppointmentBooked`, `1 AppointmentConfirmed`,
`2 AppointmentRejected`, `3 AppointmentCancelled`, `4 AppointmentReminder`, `5 PrescriptionReady`, `6 RecordAdded`,
`7 DoctorApproved`, `8 DoctorRejected`, `9 System`, `10 DoctorSuspended`, `11 AppointmentRescheduled`,
`12 ConsultationPatientWaiting`, `13 ConsultationDoctorWaiting`.

**Reminders (`ReminderWorker`):**

- A hosted background service wakes every `Reminders:IntervalMinutes` (default 10) after
  `Reminders:InitialDelaySeconds` (default 30); disable it with `Reminders:Enabled=false`.
- Each pass finds **Confirmed** appointments starting inside the clinic's `ReminderHours` window (default 24; 1–168
  range) whose `ReminderSentAtUtc` is empty, publishes one reminder for the patient, then marks `ReminderSentAtUtc` so
  the patient is never reminded twice. Whether the patient actually receives it depends on their preferences; a
  patient with reminders off gets nothing.
- The worker runs inside the web process; on multi-instance deployments each instance could run its own pass (the
  `ReminderSentAtUtc` check makes duplicates unlikely but is not a distributed lock).

### 5.9 Admin console

All admin pages require the `Admin` role and log admin actions with the admin's user id.

**Overview** (`GET /Admin/Overview?year=`):

- KPI tiles (appointments, active doctors, patients, paid revenue, pending doctors) and Chart.js charts fed by the
  JSON report endpoints under `/api/admin/reports/*`.
- The year selector on the page offers the current Cairo clinic year and the two previous years; any other `year`
  query value falls back to the current year. Charts and report endpoints follow Cairo time:
  - **Monthly:** 12 points; `count` includes **all** appointments whose start falls in that Cairo month/year (every
    status); `revenue` sums **Paid** consultation-fee payments for appointments that month, excluding payment rows
    for appointments in `Cancelled` or `Rejected` status. `ReportMath.Monthly` buckets the clinic-local `DateTime`
    rows; visit counts include every status; payment rows for cancelled/rejected appointments are excluded from
    revenue.
  - **Top doctors / top specializations:** all-time appointment counts, `take` 1–20 (default 5), grouped by the
    doctor's primary specialization (fallback first specialization, then `"Unassigned"`).
  - **Demographics:** all patients, by gender (blank → `"Not set"`) and age band (`Under 18`, `18-29`, `30-44`,
    `45-59`, `60+`, plus `"Not set"` for missing date of birth). Ages are calculated on the current Cairo clinic date.
  - **Revenue:** for the chosen Cairo year, `paid`, `pending` (pending consultation-fee payments for non-cancelled/
    non-rejected appointments) and `bySpecialization` paid amounts; cancelled/rejected visits are excluded from
    payment rows.
- **Exports:** `GET /Admin/Reports/export?format=pdf|xlsx&year=` (also accepts `format=excel`; `year` defaults to the
  current Cairo year and must be 2000–2100). The file is downloaded as `medicare-report-{year}.pdf` or
  `medicare-report-{year}.xlsx`. The PDF (QuestPDF) and Excel (ClosedXML) files use the same report data as the
  Overview; both are stamped with the generated time in Cairo time (for example `Generated 01 Jan 2027 00:30 Cairo
  time`). The PDF header is `MediCare clinic report {year}`; the Excel workbook contains sheets `About`, `Monthly`,
  `Top specializations`, `Top doctors`, `Demographics` and `Revenue`; top lists and demographics cover all time while
  monthly and revenue cover the chosen year. An invalid format or out-of-range year sets a friendly validation error
  and redirects back to `/Admin/Overview?year=`.
- Report JSON contracts are documented in [API/admin-reports.md](API/admin-reports.md). For `monthly` and `revenue`, an
  omitted `year` defaults to the current Cairo year; a year outside 2000–2100 returns `400` (Problem details,
  `Invalid year`). `take` on the top lists is clamped to 1–20 (default 5).

**Doctors** (`GET /Admin/Doctors?status=&q=&selected=`):

- Filters by status (`Pending`, `Approved`, `Rejected`, `Suspended`; empty = all) and search text; selecting a row
  loads an admin-only detail panel.
- The detail panel uses `AdminDoctorDetailDto(Profile, Email, Phone, LicenseNumber)` from
  `IDoctorProfileService.GetForAdminAsync`, showing email, phone, licence, hospital, experience, slot length and bio.
  The public profile DTO (`DoctorProfileDto`) and public profile page do not carry email, phone or licence.
- State transitions through `POST /Admin/Doctors/{id}/{doctorAction}` (`doctorAction` = `Approve`, `Reject`,
  `Suspend`, `Reinstate`): `Pending → Approved | Rejected`, `Approved → Suspended`, `Suspended → Approved`. Any other
  transition returns `InvalidState` and changes nothing. The doctor is notified of the change.

**Patients** (`GET /Admin/Patients?q=&active=&page=`):

- Search by name, id, "MC number" or phone; filter by active state; 10 rows per page.
- `POST /Admin/Patients/{id}/access` with `grant=true|false` restores or suspends access. Suspending rotates the
  Identity security stamp, so an already signed-in patient session is rejected within about one minute (security stamp
  validation interval is one minute), and an inactive patient cannot sign in or book.

**Appointments** (`GET /Admin/Appointments?status=&from=&to=&q=&page=`):

- Lists all appointments with 15 rows per page. `from` and `to` are Cairo calendar days and `to` includes the whole
  day. A page number past the end shows the last page.
- `POST /Admin/Appointments/{id}/cancel` requires `reason` (≤ 500) and applies only to `Pending` or `Confirmed`
  visits. It cancels through `AdminAppointmentService` (which delegates to the appointment service), and the patient
  and doctor each receive one notification with the reason and Cairo time.

**Settings** (`GET /Admin/Settings`, `POST /Admin/Settings`):

- Specializations: `POST /Admin/Settings/specializations` adds a name (unique, case-insensitive, ≤ 100 chars);
  `POST /Admin/Settings/specializations/{id}/remove` removes one only when no doctor uses it.
- Clinic settings form (`ClinicName` required ≤ 150; `DefaultSlotMinutes` 5–240; `ReminderHours` 1–168;
  `SmsEnabled`, `EmailEnabled`, `ApproveDoctorsManually`, `AllowDarkMode`; optional `HeroImageFile` and
  `SecondaryImageFile`). All settings apply immediately:
  - `ClinicName` → browser title and header brand;
  - `DefaultSlotMinutes` → copied into new doctor profiles and their initial schedules;
  - `ReminderHours` → reminder window used by `ReminderWorker`;
  - `SmsEnabled` / `EmailEnabled` → global outbound gates;
  - `ApproveDoctorsManually` → doctor sign-up approval behaviour;
  - `AllowDarkMode` → when false, every page renders `data-theme="light"` with a light `color-scheme`, the toggle is
    hidden and `mc.theme` is ignored;
  - hero/secondary images → stored through `LocalImageStorage` in the `home` subfolder (`/uploads/home/...`). Only
    JPG, JPEG, PNG and WEBP up to 5 MB are accepted, checked by extension, content type and magic bytes. Paths stored in
    the database always come from the saved row, never from the posted form. If an upload or save fails, newly stored
    files are deleted and typed values are preserved via `TempData`; old image files are deleted only after the
    database save succeeds.

---

## 6. Route and endpoint reference

Most endpoints are MVC actions returning HTML or a redirect (Post/Redirect/Get with a success/error message). JSON is
returned by the report API, the slots feed, some notification endpoints and AJAX booking/prescription posts. Every
non-GET MVC post validates the anti-forgery token from the form (`__RequestVerificationToken`).

Business errors use `ServiceResult` codes rendered as friendly messages: `NotFound`, `Invalid`, `NotAllowed`,
`InvalidState`, `SlotTaken`, `OutsideWorkingHours`, `DoctorOnVacation`, `InvalidFile`. JSON APIs return
`400 { "errorCode", "message" }`. Unexpected exceptions are logged with a trace id and shown on `/Error`; status codes
are re-executed as `/Error/{statusCode}`. A signed-in user with the wrong role is redirected to `/Home/AccessDenied`
(302); an anonymous request to a protected page is redirected to `/Account/Login?ReturnUrl=...`.

### 6.1 Public, account and errors

| Method | Path | Role | Notes |
|---|---|---|---|
| GET | `/` | Any | Find a doctor. Query: `Name`, `SpecializationId`, `City`, `Date` (yyyy-MM-dd), `Page`, `PageSize` (default 12) |
| GET | `/DoctorProfiles/Profile/{id}` | Any | Public doctor profile; 404 for missing/non-approved doctor |
| GET | `/Account/Login` | Any | Sign-in form (query `returnUrl`). Returns 404 outside Development when Fake accounts are on |
| POST | `/Account/Login` | Any | `Email`, `Password`, `RememberMe`, `ReturnUrl` |
| GET | `/Account/SignUp` | Any | Registration form (query `accountType=Patient\|Doctor`) |
| POST | `/Account/SignUp` | Any | Registration fields; redirects/signs in as described in 5.2 |
| POST | `/Account/Logout` | Any (anti-forgery token) | Signs out (no-op for anonymous callers) and redirects to `/` |
| GET | `/Home/AccessDenied` | Any | Access-denied page |
| GET | `/Error`, `/Error/{statusCode}` | Any | Friendly error page with status code and trace id (also `/Home/Error`) |
| GET | `/health` | Any | Plain text `Healthy` / `Unhealthy` for deploy checks |

### 6.2 Dashboards and notifications

| Method | Path | Role | Notes |
|---|---|---|---|
| GET | `/Dashboard` | Signed in | Redirect: Patient → `/`, Doctor → `/Dashboard/Doctor`, Admin → `/Admin/Overview` |
| GET | `/Dashboard/Patient` | Patient | Redirect to `/` (legacy) |
| GET | `/Dashboard/Doctor` | Doctor | Doctor dashboard |
| POST | `/Dashboard/ConfirmAppointment` | Doctor | Form `id`; confirms own Pending appointment |
| POST | `/Dashboard/RejectAppointment` | Doctor | Form `id`, optional `reason` |
| POST | `/Dashboard/StartVisit` | Doctor | Form `id`; completes own Confirmed appointment and redirects to `/DoctorPrescriptions/Create?patientId={patientId}` |
| GET | `/Dashboard/EditDoctorProfile` | Doctor | Edit doctor profile form |
| POST | `/Dashboard/EditDoctorProfile` | Doctor | Update city, hospital, bio, fee, years of experience, optional photo |
| GET | `/Notifications/Recent` | Signed in | Latest 8 notifications + unread count for the bell |
| GET | `/Notifications/UnreadCount` | Signed in | JSON `{ "count": n }` |
| POST | `/Notifications/MarkRead` | Signed in | `id` + anti-forgery; returns updated unread count |
| POST | `/Notifications/MarkAllRead` | Signed in | Marks all read; returns `0` |
| GET | `/Notifications` | Signed in | Legacy redirect to the role home; no inbox page |
| GET | `/Notifications/Preferences` | Signed in | Legacy redirect to `/PatientProfile` (or role home) |
| POST | `/Notifications/Preferences` | Signed in | Saves `InApp`, `Email`, `Sms`, `Reminder`, `ReturnUrl` |
| WS | `/hubs/notifications` | Signed in | SignalR hub; server → client `notify` |

### 6.3 Doctor

| Method | Path | Notes |
|---|---|---|
| GET | `/MyPatients` | Patients with at least one appointment with this doctor |
| GET | `/MedicalRecords?patientId={id}` | Patient's records, background and upload forms (requires doctor–patient relationship; 403 otherwise) |
| POST | `/MedicalDocuments/Upload` | Anti-forgery multipart (`recordId`, `file`) upload of PDF/JPEG/PNG ≤ 10 MB; redirects to `/MyPatients` |
| GET | `/Schedule?week=yyyy-MM-dd` | Weekly schedule and visit list |
| POST | `/Schedule/Confirm`, `/Schedule/Reject`, `/Schedule/Complete` | Form `id`, optional `reason`, optional `week` |
| POST | `/Schedule/ToggleDay` | Form `day` (DayOfWeek), optional `week` |
| POST | `/Schedule/SaveHours` | `SlotMinutes` (15/20/30/45/60) and all 7 days |
| POST | `/Schedule/AddVacation`, `/Schedule/RemoveVacation` | `from`/`to` or `id` |
| GET | `/DoctorPrescriptions/Create?patientId={id}` | Standalone prescription form; requires existing doctor–patient relationship |
| GET | `/DoctorPrescriptions/Create?medicalRecordId={recordId}&patientId={id}` | Prescription tied to one of the doctor's records |
| POST | `/DoctorPrescriptions/Create?patientId={id}` | Anti-forgery form: `MedicalRecordId?`, `Diagnosis` (≤ 500), `Notes` (UI max 1000), `ValidDays` (1–365), `Items[i].Medication/Dosage/Frequency/DurationDays`. AJAX returns JSON |
| GET | `/DoctorPrescriptions/Details/{id}?patientId={id}` | Printable prescription details; issuing doctor only |

### 6.4 Patient and shared patient/doctor

| Method | Path | Role | Notes |
|---|---|---|---|
| GET | `/Book/{doctorId}?startUtc=` | Patient | Booking calendar page; optional prefill |
| POST | `/Book/Create` | Patient | `DoctorId`, `Start` (UTC ISO), `Type`, `Reason` (≤ 500), `Mode`, `PaymentMethod` |
| GET | `/Book/Confirmation/{id}` | Patient | Booking reference, Cairo time, payment state |
| GET | `/api/doctors/{doctorId}/slots?start=…&end=…` | Patient | FullCalendar JSON event feed (see below) |
| GET | `/Appointments?tab=upcoming\|past\|cancelled` | Patient | Own appointments and payments |
| POST | `/Appointments/Cancel/{id}` | Patient | Cancels own Pending/Confirmed appointment |
| GET | `/Appointments/Reschedule/{id}` | Patient | Booking picker in reschedule mode |
| POST | `/Appointments/Reschedule` | Patient | `AppointmentId`, `Start` (UTC ISO); returns appointment to Pending |
| GET | `/Appointments/Details/{id}` | Patient or Doctor (owner) | Notification link; owner-only |
| GET | `/MyCare?scope=all\|upcoming\|past&status=` | Patient | Read-only care portal |
| GET | `/MyCare/Documents/{documentId}` | Patient | Secure download of own document (404 for anything else; `nosniff`) |
| GET | `/Prescriptions` | Patient | Prescription history, newest first |
| GET | `/Prescriptions/Print/{id}` and `/Prescriptions/{id}` | Patient | Printable HTML prescription sheet |
| GET | `/PatientProfile` | Patient | Profile and notification preferences form |
| POST | `/PatientProfile/Update` | Patient | Name, phone, DOB, gender, blood type, allergies, medical history |
| GET | `/Payments/Checkout/{id}` | Patient (owner) | Simulated Card/Wallet checkout |
| POST | `/Payments/Pay/{id}` | Patient (owner) | Anti-forgery; pays pending Card/Wallet payment, redirects to `/Book/Confirmation/{id}` |
| GET | `/Consultations/Room/{id}` | Patient or Doctor (owner) | Online video room with waiting room |
| WS | `/hubs/video` | Signed in (policy-checked per call) | SignalR signaling hub for the video room |

**Slots JSON** — `GET /api/doctors/1/slots?start=2026-12-07T00:00:00Z&end=2026-12-14T00:00:00Z` returns:

```json
[
  {
    "id": "2026-12-07T07:00:00.0000000Z",
    "title": "Available",
    "start": "2026-12-07T09:00:00",
    "end": "2026-12-07T09:30:00",
    "classNames": ["slot-free"],
    "extendedProps": { "available": true, "startUtc": "2026-12-07T07:00:00.0000000Z" }
  }
]
```

`start`/`end` are clinic (Cairo) wall-clock times without an offset so the calendar shows clinic hours in any browser
time zone; `extendedProps.startUtc` is what the booking form posts. Booked slots have `"title": "Booked"` and
`slot-booked`. Bad `start`/`end` → `400 { "errorCode": "Invalid", "message": "Invalid start or end." }`.

### 6.5 Admin

| Method | Path | Notes |
|---|---|---|
| GET | `/Admin/Overview?year=` | KPI tiles and charts; `year` offers the current Cairo year and the two previous years (others fall back to the current year) |
| GET | `/Admin/Reports/export?format=pdf\|xlsx&year=` | Download yearly report as PDF or Excel (`excel` accepted as alias for `xlsx`) |
| GET | `/api/admin/reports/summary` | JSON summary tiles |
| GET | `/api/admin/reports/monthly?year=` | JSON 12 months: visit count + paid revenue |
| GET | `/api/admin/reports/top-doctors?take=5` | JSON most-booked doctors (`take` 1–20) |
| GET | `/api/admin/reports/top-specializations?take=5` | JSON most-booked specializations |
| GET | `/api/admin/reports/demographics` | JSON patients by gender and age band |
| GET | `/api/admin/reports/revenue?year=` | JSON paid, pending and paid by specialization |
| GET | `/Admin/Doctors?status=&q=&selected=` | Doctor list, filters and selected doctor detail panel |
| POST | `/Admin/Doctors/{id}/{doctorAction}` | `Approve`, `Reject`, `Suspend`, `Reinstate` |
| GET | `/Admin/Patients?q=&active=&page=` | Patient search (10 per page) |
| POST | `/Admin/Patients/{id}/access` | `grant=true\|false` |
| GET | `/Admin/Appointments?status=&from=&to=&q=&page=` | All appointments (15 per page) |
| POST | `/Admin/Appointments/{id}/cancel` | `reason` required (≤ 500); Pending/Confirmed only |
| GET | `/Admin/Settings` | Specializations and clinic settings |
| POST | `/Admin/Settings/specializations` | `name` (unique, case-insensitive, ≤ 100) |
| POST | `/Admin/Settings/specializations/{id}/remove` | Refused while a doctor uses it |
| POST | `/Admin/Settings` | Multipart clinic settings + optional `HeroImageFile`, `SecondaryImageFile` |

Example `GET /api/admin/reports/summary`:

```json
{ "appointments": 427, "activeDoctors": 6, "patients": 14, "revenue": 129370.00, "pendingDoctors": 1 }
```

### 6.6 Development-only and removed routes

| Method | Path | Notes |
|---|---|---|
| GET | `/dev/ui-kit` | UI kit gallery; returns 404 outside `Development` |
| GET | `/Dev/Role?role=Patient\|Doctor\|Admin\|None&returnUrl=` | Writes/deletes the `dev_role` cookie (Development only; 404 outside Development). No middleware currently consumes it — see 3.3 |
| Any | `/Dashboard/Admin`, `/Dashboard/ApproveDoctor/{id}`, `/Dashboard/RejectDoctor/{id}` | Removed; return 404 |

For the JSON field definitions of the report endpoints see [API/admin-reports.md](API/admin-reports.md).

---

## 7. Configuration reference

Settings come from `appsettings.json`, then `appsettings.{Environment}.json`, User Secrets (Development), and
environment variables (for example `Storage__UploadsRoot`). Never commit real credentials.

| Key | Default / tracked value | Meaning |
|---|---|---|
| `ConnectionStrings:Default` | LocalDB `MediCare` | SQL Server connection used by EF Core and Identity |
| `Database:MigrateOnStart` | `true` | On startup run `Database.MigrateAsync()` then `DbSeeder.SeedAsync` |
| `Database:SeedDemoData` | `true` | When the database is empty, also seed the demo data set (`DemoData`) |
| `Clinic:TimeZone` | `Africa/Cairo` | IANA zone id used by `IClinicClock`; falls back to `Africa/Cairo`, Windows id `Egypt Standard Time`, then UTC |
| `Storage:UploadsRoot` | absent → `{ContentRoot}/App_Data/uploads` | Root for uploaded images (doctor photos, home banners), served at `/uploads`. Set to a persistent path in production |
| `Storage:UploadsPath` | `""` → `{AppContext.BaseDirectory}/uploads` | Root for medical documents stored through `IFileStorage` (`LocalFileStorage`). Not publicly served; downloads go through `/MyCare/Documents/{id}`. Set to a persistent path in production |
| `Features:UseFakeDoctorDiscovery`, `...Availability`, `...Appointment`, `...Payment`, `...DoctorProfile`, `...WorkingHours`, `...MedicalRecord`, `...Prescription`, `...Account`, `...Patient`, `...Notification`, `...Specialization`, `...ClinicSettings`, `...Admin`, `...Report` | all `false` in tracked config and the Development template | `false` = real EF Core service, `true` = in-memory Fake. An absent key defaults to `true` (Fake) via `FeatureFlags.UseFake` |
| `Serilog:*` | Information; console + rolling daily file `logs/medicare-.log`, 14 files | Logging |
| `Reminders:Enabled` | `true` | Enables the reminder background worker |
| `Reminders:IntervalMinutes` | `10` | Worker sleep interval |
| `Reminders:InitialDelaySeconds` | `30` | Worker first-run delay |
| `Notifications:SendGrid:ApiKey`, `...:FromEmail` | unset | When both set, `SendGridEmailSender` is registered; otherwise log-only email |
| `Notifications:Twilio:AccountSid`, `...:AuthToken`, `...:FromNumber` | unset | When all three set, `TwilioSmsSender` is registered; otherwise log-only SMS |
| `Errors:FriendlyInDevelopment` | unset (`false`) | When `true`, the friendly `/Error` exception handler is also used in Development |

Notes:

- Environment name is set by the launch profile (`Development`). `UseExceptionHandler("/Error")` is registered when
  not Development, or when `Errors:FriendlyInDevelopment=true`. `UseHsts()` is added outside Development.
  `UseStatusCodePagesWithReExecute("/Error/{0}")` is always on.
- The tracked `appsettings.json` and `appsettings.Development.template.json` both select real services. To run a
  database-free demo, set every `UseFake*` flag to `true` in `appsettings.Development.json` (git-ignored) or User
  Secrets.
- User Secrets commands for optional providers and Docker SQL Server are in [Setup.md](Setup.md).

---

## 8. Data model and database

The detailed logical and physical schema is in [Database/Schema.md](Database/Schema.md); the entity relationship
diagram is in [Database/ERD.md](Database/ERD.md). Summary:

### 8.1 Entities

- **Identity:** `AspNetUsers` (`ApplicationUser`) adds `FullName nvarchar(150)` and `CreatedAtUtc`; role tables use the
  three roles Patient, Doctor, Admin. One profile per user: `PatientProfiles` or `DoctorProfiles`.
- **PatientProfiles:** date of birth, gender (`nvarchar(20)`), blood type (`nvarchar(5)`), allergies (`nvarchar(500)`),
  medical history (`nvarchar(4000)`), `IsActive`, `CreatedAtUtc`. Deleting a user cascades to the profile.
- **DoctorProfiles:** city, hospital, bio, consultation fee, slot minutes, years of experience, profile image path,
  licence number (`nvarchar(50)`), `Status` (`Pending`, `Approved`, `Rejected`, `Suspended`), `CreatedAtUtc`.
- **Specializations:** unique name (`nvarchar(100)`), `IsActive`; linked to doctors through `DoctorSpecializations`
  (composite key, `IsPrimary`).
- **WorkingHourEntries:** one row per `(DoctorId, Day)` (`Day` = .NET `DayOfWeek` 0 Sunday … 6 Saturday) with
  clinic-local start/end times and `IsOff`.
- **DoctorVacations:** date ranges (`FromDate`, `ToDate`).
- **Appointments:** booking reference (unique, `nvarchar(20)`), doctor, patient, `StartUtc`/`EndUtc`, `Status`, `Type`
  (Consultation/FollowUp/Emergency), `Reason` (≤ 500), `Fee decimal(18,2)`, `Mode` (`InPerson`/`Online`, default 0),
  `ReminderSentAtUtc`, `CancelReason` (≤ 500), `CreatedAtUtc`.
  - Unique filtered index `IX_Appointments_DoctorId_StartUtc` on `(DoctorId, StartUtc)` where `Status IN (0,1,4)`.
- **Payments:** appointment, `Amount decimal(18,2)`, `DueDateUtc`, `PaidAtUtc`, `Method` (Cash/Card/Wallet),
  `Status` (Pending/Paid/Refunded/Failed), `Type` (ConsultationFee/Refund). Appointments, records and payments use
  restrict deletes so history is not removed by deleting a user.
- **MedicalRecords:** appointment (unique), doctor, patient, symptoms, diagnosis (`nvarchar(500)` required),
  treatment notes, `CreatedAtUtc`.
- **MedicalDocuments:** record, file name (`nvarchar(260)`), storage key (`nvarchar(100)`), content type, size bytes,
  upload time. Files are stored outside the database.
- **Prescriptions:** number (unique `nvarchar(20)`), nullable `MedicalRecordId` (unique filtered index where not null),
  issuing `DoctorId`, receiving `PatientId`, diagnosis (`nvarchar(500)` nullable), issue time, valid days, notes
  (`nvarchar(2000)`).
- **PrescriptionItems:** prescription, medication, dosage, frequency, duration days.
- **Notifications:** user, type, title (`nvarchar(200)`), body (`nvarchar(1000)`), link (`nvarchar(300)`), read flag,
  created time.
- **NotificationPreferences:** one row per user with four switches.
- **ClinicSettings:** single row — clinic name (`nvarchar(150)`), default slot minutes, reminder hours, SMS gate,
  email gate, manual doctor approval, dark-mode allowance, `HeroImagePath nvarchar(300)`, `SecondaryImagePath
  nvarchar(300)`.

### 8.2 Enum values (int columns, existing numbers never change, new values append only)

| Enum | Values |
|---|---|
| `AppointmentStatus` | 0 Pending, 1 Confirmed, 2 Rejected, 3 Cancelled, 4 Completed |
| `AppointmentType` | 0 Consultation, 1 FollowUp, 2 Emergency |
| `ConsultationMode` | 0 InPerson, 1 Online |
| `DoctorStatus` | 0 Pending, 1 Approved, 2 Rejected, 3 Suspended |
| `NotificationType` | 0 AppointmentBooked, 1 AppointmentConfirmed, 2 AppointmentRejected, 3 AppointmentCancelled, 4 AppointmentReminder, 5 PrescriptionReady, 6 RecordAdded, 7 DoctorApproved, 8 DoctorRejected, 9 System, 10 DoctorSuspended, 11 AppointmentRescheduled, 12 ConsultationPatientWaiting, 13 ConsultationDoctorWaiting |
| `PaymentStatus` | 0 Pending, 1 Paid, 2 Refunded, 3 Failed |
| `PaymentMethod` | 0 Cash, 1 Card, 2 Wallet |
| `PaymentType` | 0 ConsultationFee, 1 Refund |

### 8.3 Migrations

Migrations live in `src/MediCare.Data/Migrations`:

1. `20261201204735_InitialCreate` — initial schema (Identity tables plus all application tables above except later
   additions).
2. `20261208182936_Day9ColumnLengths` — established maximum lengths: `PatientProfiles.Gender` `nvarchar(20)`,
   `PatientProfiles.MedicalHistory` `nvarchar(4000)`, `DoctorProfiles.LicenseNumber` `nvarchar(50)`,
   `Notifications.Link` `nvarchar(300)`, `Prescriptions.Notes` `nvarchar(2000)`.
3. `20261213081954_AddClinicSettingsImagePaths` — added nullable `ClinicSettings.HeroImagePath` and
   `SecondaryImagePath` as `nvarchar(max)`.
4. `20261213082607_LimitClinicSettingsImagePaths` — tightened both image path columns to `nvarchar(300)`.
5. `20261216234655_AddConsultationMode` — added `Appointments.Mode int NOT NULL DEFAULT 0` (`InPerson`).
6. `20261218011640_AllowStandalonePrescriptions` — made `Prescriptions.MedicalRecordId` nullable, added `DoctorId`,
   `PatientId`, `Diagnosis`, backfilled existing rows from their visit record, and replaced the one-per-record index
   with a unique filtered index where `MedicalRecordId IS NOT NULL`.

Schema rules and verification:

- Treat the enum numbers as append-only.
- `MigrationFreezeTests` (SQL Server design-time model, no database needed) enforces that the EF model matches the
  latest migration snapshot (so a model change without a migration fails tests) and that every text column on
  application tables has a maximum length. Identity's own unbounded columns (password hash, stamps, claims, phone
  number) are exempt.
- Schema changes must be delivered as a new EF migration plus snapshot update; coordinate with the migration owner
  (see `CONTRIBUTING.md`). The database is not literally frozen at Day 9 — the later migrations above were added
  after Day 9 under these rules.
- Default database maintenance: run `dotnet ef database update --project src/MediCare.Data --startup-project
  src/MediCare.Web`, or let the app migrate on start.

### 8.4 Seeding

`DbSeeder.SeedAsync(db, seedDemo)`:

- Ensures roles `Patient`, `Doctor`, `Admin`, the four specializations (`Cardiology`, `Dermatology`, `Pediatrics`,
  `Orthopedics` in `DemoData`) and one `ClinicSettings` row exist.
- When `seedDemo` is true and the database has no users yet, applies `DemoData.Create(utcNow)` (shared with
  `FakeStore` so IDs match):
  - 1 admin (`admin@medicare.local`), 9 doctors (ids 1–6 Approved, 7 Pending, 8 Rejected, 9 Suspended), 14 patients
    (only patient id 6 is inactive/suspended; the other 13 are active);
  - working hours for the doctors, vacations where defined in `DemoData`;
  - 8 appointments: #1–#5 future, #6–#8 past; #1 confirmed online, #2 pending in-person with Wallet payment, #3
    pending online, #4 pending, #5 confirmed, #6 completed online, #7 cancelled, #8 completed past;
  - payments derived from `DemoData.PaymentFor`: Completed → Paid, Pending/Confirmed → Pending, Cancelled/Rejected →
    no payment row; method Card every third id, #2 Wallet, otherwise Cash.
- Every seeded account uses the development-only password `Demo@12345`. Seeding never touches an existing non-empty
  database; drop the database to reseed.

---

## 9. Architecture and implementation notes

### 9.1 Layers

- **`MediCare.Data`** has no project references. Entities, configurations, `ApplicationDbContext`, generic and
  specific repositories, `IUnitOfWork`, migrations, seed.
- **`MediCare.Services`** references Data. Contracts (interfaces, DTOs, `ServiceResult`/`ErrorCodes`, `IClinicClock`),
  real services, Fakes, DTO mapping, validation rules, report math/export, registration extension methods.
- **`MediCare.Web`** references Services (Data only in `Program.cs` for DI wiring). Controllers call interfaces,
  build view models, return views/redirects/JSON. No LINQ-to-Entities queries in controllers.
- **`MediCare.Tests`** references everything.

### 9.2 Feature registration and Fakes

`Program.cs` calls `AddFakeStore()`, `AddSharedServices()`, `AddBookingFeature(config)`, `AddDoctorsFeature(config)`,
`AddAccountsFeature(config)`, `AddAdminFeature(config)`, `AddAdminManagement()`. Each feature method checks
`FeatureFlags.UseFake(config, "Name")` (missing key → `true`) and registers either the Fake or the real service:

| Feature flag suffix | Real service | Fake |
|---|---|---|
| `DoctorDiscovery` | `DoctorDiscoveryService` | `FakeDoctorDiscoveryService` |
| `Availability` | `AvailabilityService` | `FakeAvailabilityService` |
| `Appointment` | `AppointmentService` | `FakeAppointmentService` |
| `Payment` | `PaymentService` | `FakePaymentService` |
| `DoctorProfile` | `DoctorProfileService` | `FakeDoctorProfileService` |
| `WorkingHours` | `WorkingHoursService` | `FakeWorkingHoursService` |
| `MedicalRecord` | `MedicalRecordService` | `FakeMedicalRecordService` |
| `Prescription` | `PrescriptionService` | `FakePrescriptionService` |
| `Account` | `IdentityAccountService` | `FakeAccountService` |
| `Patient` | `EfPatientService` | `FakePatientService` |
| `Notification` | `EfNotificationService` | `FakeNotificationService` |
| `Specialization` | `SpecializationService` | `FakeSpecializationService` |
| `ClinicSettings` | `ClinicSettingsService` | `FakeClinicSettingsService` |
| `Admin` | `AdminService` | `FakeAdminService` |
| `Report` | `ReportService` | `FakeReportService` |

Admin management services (`AdminDoctorService`, `AdminPatientService`, `AdminAppointmentService`) have no switch:
they compose the other feature interfaces, so they work with whichever implementations are registered.

`FakeStore` is a singleton seeded from the same `DemoData`, so IDs and names line up between the in-memory demo and
the database seed. Fake and real implementations share validation rules (`AdminRules`, `ProfileValidation`,
`PrescriptionService` rules, payment rules) and report arithmetic (`ReportMath`), which lets service tests assert parity.

### 9.3 Key implementation details

- **Appointments:** `AppointmentService` is the only service that changes appointment status. It validates working
  hours, vacations, conflicts and fee using the doctor's current fee, creates the linked consultation-fee payment, and
  publishes notifications via `INotificationService` and `NotificationFactory`. `AppointmentFactory` computes the fee
  policy.
- **Reports:** `ReportService` reads the database read-only and projects rows for the year, converting appointment
  starts to Cairo local time before calling `ReportMath` (so SQLite cannot break on decimal aggregation and both
  providers match the Fake). `ReportExporter` builds PDF with QuestPDF (Community licence set at static init) and
  XLSX with ClosedXML from any `IReportService`.
- **Storage:** `IImageStorage` (`LocalImageStorage`) handles images with a 5 MB limit, JPG/PNG/WEBP allow-list,
  extension/content-type/signature checks, GUID file names, subfolder allow-list (`doctors`, `home`) and path-confined
  delete. `IFileStorage` (`LocalFileStorage`) handles medical documents under `Storage:UploadsPath` (default
  `AppContext.BaseDirectory/uploads`) using `Path.GetFileName` on the key to block traversal.
- **Notifications:** `NotificationFactory` builds payloads; `EfNotificationService` persists the inbox row first, then
  sends SMS/email/push according to preferences and global gates; `ReminderWorker` and `ConsultationJoinNotifier`
  compose the contracts. `SignalRRealtimeNotifier` replaces the log-only notifier registered by the accounts feature.
- **Real-time:** `NotificationHub` (`/hubs/notifications`) is a thin authenticated hub; `VideoHub` (`/hubs/video`)
  uses `VideoRoomRegistry` for waiting-room and signaling authorization. Both hubs are mapped in `Program.cs`.
- **Errors:** `GlobalExceptionHandler` logs with the trace id and re-executes `/Error`; controllers map
  `ServiceResult` codes through `ErrorMessages`/`BookingMessages` and show them via `TempData` alerts. JSON endpoints
  answer `400 { errorCode, message }`.
- **Time:** `ClinicClock` resolves the configured zone (`Africa/Cairo`, then Windows fallback, then UTC), exposes
  `ToClinicTime`, `ToUtc`, `ClinicDate` and injectable `TimeProvider`/zone for tests. Services and views use it rather
  than `DateTime.Now`.
- **Admin settings:** `ClinicSettingsService` validates via `AdminRules.ValidateSettings` (clinic name required ≤ 150,
  slot 5–240, reminders 1–168) and upserts the single settings row. `AdminSettingsController` keeps typed values on
  failure through `TempData["Settings.Form"]`.

---

## 10. Security and privacy

- **Authentication:** ASP.NET Core Identity cookies; login path `/Account/Login`, access denied `/Home/AccessDenied`,
  `HttpOnly`, `SameSite=Lax`, sliding expiration. Password policy: 8+ chars, upper, lower, digit, non-alphanumeric;
  unique email. Lockout: 5 failed attempts → 10 minutes. `SecurityStampValidatorOptions.ValidationInterval = 1 minute`
  so deactivation (patient access revoked) invalidates existing sessions quickly.
- **Authorisation:** `[Authorize(Roles = …)]` on controllers/actions; `Admin*` controllers are `Roles.Admin` only;
  Patient/Doctor actions resolve `patient_id` / `doctor_id` from the signed-in principal's claims (or the user id via
  profile lookup as fallback), never from posted IDs. The legacy admin dashboard and legacy approval routes were
  removed; doctor approval/rejection goes through `AdminDoctorService` and `/Admin/Doctors`.
- **Admin doctor data:** admin review details come only from `IDoctorProfileService.GetForAdminAsync` returning
  `AdminDoctorDetailDto(Profile, Email, Phone, LicenseNumber)`. The public profile DTO/page never includes email,
  phone or licence number.
- **Anti-forgery:** every state-changing MVC POST carries `[ValidateAntiForgeryToken]` or is an AJAX post to such an
  action (`Book/Create`, `DoctorPrescriptions/Create`); the token is rendered by the Razor forms. Integration tests
  verify a missing token is rejected with 400.
- **Patient document privacy:** `/MyCare/Documents/{id}` verifies the signed-in patient's own records contain the
  document, returns 404 for others/missing (no existence leak), and sets `X-Content-Type-Options: nosniff`. The
  underlying `IMedicalRecordService.GetDocumentAsync` does not itself accept caller identity, so controllers must do
  this check.
- **Uploads:** images validated by allow-listed extension, content type and file header signature, 5 MB max, random
  names, saved under an allow-listed subfolder, deletes confined to the uploads root. Medical documents: PDF/JPEG/PNG
  only, 10 MB streamed limit, stored under a GUID key with `Path.GetFileName` on the key, not served via static file
  middleware.
- **Payments:** no live gateway; no card/wallet data collected or stored. Checkout and pay actions check ownership
  and payment state.
- **Errors and logging:** production exception handler hides stack traces; error page shows a trace id that matches
  the log entry. Serilog writes to console and `logs/medicare-.log` (14 rolling days). Admin POST actions log the
  admin user id and action.
- **Secrets:** connection strings with passwords, SendGrid and Twilio keys belong in User Secrets (Development) or
  environment/Key Vault; tracked JSON contains no secrets. `/dev/ui-kit` and `/Dev/Role` return 404 outside Development.
- **Development/Fake caveats:** when `UseFakeAccount=true`, sign-in/sign-up pages return 404 outside Development, and
  in the current code the Fake browser session middleware (`DevRoleMiddleware`) is disabled (see 3.3). Fake demo
  credentials and cookies must never be treated as production authentication.
- **Video room:** page and hub share `VideoRoomPolicy` (owner, online, active, doctor must be confirmed); signaling
  only between admitted participants of the same appointment; signal size capped.

---

## 11. UI, theming and accessibility

- **Layout:** `Views/Shared/_Layout.cshtml` loads the clinic name from `IClinicSettingsService`, renders header brand
  (`ClinicName`, fallback `MediCare`), primary nav, theme toggle (only when `AllowDarkMode`), notification bell for
  authenticated users, and per-page scripts with `asp-append-version="true"`.
- **UI kit:** `wwwroot/css/ui-kit.css` and `wwwroot/js/ui-kit.js` implement the prototype tokens, components and
  interactions (tabs, pickers, modals, toasts). `docs/UI-KIT.md` is the component reference and
  `docs/UI-UX-Guidelines.md` the design rules; `Design/medicare-final-prototype.html` is the visual baseline.
- **Theme:** when `AllowDarkMode` is on, the layout reads `mc.theme` from `localStorage` before paint and the top-bar
  toggle switches `data-theme="light|dark"`; the key is the only `localStorage` item (`mc.tab` in `sessionStorage` is
  the only other browser storage). When `AllowDarkMode` is off, the layout hard-codes `data-theme="light"`,
  `color-scheme: light`, omits the toggle and does not read/write `mc.theme`.
- **Client scripts:** `book.js` (FullCalendar booking, live ticket preview, mode/payment selection, AJAX or normal
  submit), `notifications.js` (SignalR bell, unread refresh, toast), `video-call.js` (WebRTC + SignalR signaling,
  waiting room, admit), `consultation-prescription.js` (in-call AJAX prescription panel), `doctor-dashboard.js`,
  `admin-overview.js` (Chart.js).
- **Responsive/accessibility:** layouts are designed for 375 px, 768 px and 1280 px; tables scroll inside `.tw`
  containers; touch targets are at least 44 px; forms have labels/`aria-label`s; empty, loading and error states use
  shared partials (`_UiState`, `_UiKpi`, etc.); `prefers-reduced-motion` disables hover transitions. Manual checks are
  listed in `docs/Responsive-Review-Checklist.md`; print styles apply to `/Prescriptions/Print/{id}`.
- **Prescription print:** the print page shows a clean sheet under `@media print` and hides `.noprint` chrome; there is
  deliberately no "Download PDF" button.

---

## 12. Testing and QA

### 12.1 Test projects and categories

All tests are in `tests/MediCare.Tests`:

- **Service tests (real services on in-memory SQLite):** `DoctorDiscoveryServiceTests`, `IdentityAccountServiceTests`,
  `IdentitySignInRulesTests`, `EfPatientServiceTests`, `EfNotificationServiceTests`, `ReminderWorkerTests`,
  `ConsultationJoinNotifierTests`, `PrescriptionServiceTests`, `AdminQueryTests`, `ReportTests`, `ExportTests`,
  `AdminDoctorServiceTests`, `AdminDoctorDetailTests`, `AdminPeopleServiceTests`,
  `ConsultationPaymentServiceTests`, `VideoRoomPolicyTests`, `VideoWaitingRoomTests`, `NotificationFactoryTests`,
  `NotificationSenderAdapterTests`, `PhoneNumberNormalizerTests`, `ProfileValidationTests`, `ClinicTimeTests`,
  `ClinicClockTests`.
- **Fake/store and seed tests:** `FakeAccountServiceTests`, `FakeStoreTests`, `DemoDataTests`, `DbSeederTests`.
- **Controller unit tests with stubs:** `DoctorProfilesAndMyCareTests`, `PrescriptionsControllerTests`.
- **Schema tests:** `MigrationFreezeTests` (model matches snapshot; all custom string columns have max lengths).
- **Integration tests** (`tests/MediCare.Tests/Integration`): host `MediCareWebFactory` (`WebApplicationFactory<Program>`)
  runs with `Database:MigrateOnStart=false`, `SeedDemoData=false`, all `Features:UseFake* = true`, and replaces
  authentication with `TestAuthHandler` (`X-Test-Role`, `X-Test-User` headers) plus `TestDomainClaimsTransformation`
  that adds `patient_id`/`doctor_id` from `FakeStore`. Suites include `SmokeTests` (public, patient, doctor, admin,
  API, error, dev-guard routes), `AuthorizationTests`, `MalakAuthorizationTests`, `AdminSettingsUiTests`,
  `AdminDoctorReviewUiTests`, `DoctorDashboardTests`, `DoctorPrescriptionsTests`, `BookingPaymentVideoTests`.
- **Optional real SQL Server admin query suite:** set `MEDICARE_TEST_SQLSERVER` to a server-level connection string
  (no database name); `AdminQueryTests` creates a fresh database from migrations per run and drops it.

### 12.2 Commands

```bash
dotnet restore MediCare.sln
dotnet build MediCare.sln --no-restore -c Release
dotnet test MediCare.sln --no-build -c Release
```

Run a single test class:

```bash
dotnet test MediCare.sln --no-build -c Release --filter "FullyQualifiedName~ReportTests"
```

### 12.3 Current status caveat

At the time of writing, the full test suite has one pre-existing failure unrelated to this documentation (all other tests pass):
`MediCare.Tests.Integration.SmokeTests.Removed_patient_dashboard_returns_404_and_dashboard_root_redirects_to_my_care`
(`tests/MediCare.Tests/Integration/SmokeTests.cs:100`). That test still expects `/Dashboard/Patient` to return 404,
but the controller currently keeps `/Dashboard/Patient` as a redirect to `/`. The behaviour of `/Dashboard`,
`/Dashboard/Doctor`, `/Admin/Overview`, the removed `/Dashboard/Admin` route and legacy approval routes are covered by
the other smoke/authorization tests and behave as documented in section 4. The QA exit criteria in
`docs/QA/Test-Plan.md` describe the Day 10 handoff target (0 failed tests); the discrepancy above is the current
remaining gap.

### 12.4 Manual checks

- Responsive review at 375/768/1280 px in light and dark themes, plus `AllowDarkMode=false` forced-light.
- Print preview of `/Prescriptions/Print/{id}`.
- Browser flows that need real Identity accounts: registration (patient and doctor with manual/auto approval),
  booking with each payment method, demo checkout, cancel/reschedule, video waiting room with two browsers,
  notifications/toasts and admin settings effects.

---

## 13. CI/CD and deployment

- **CI** (`.github/workflows/ci.yml`) runs on pushes and pull requests to `develop` and `main` on `ubuntu-latest` with
  a read-only token, .NET `8.0.x`, and the steps `dotnet restore`, `dotnet build --no-restore -c Release`,
  `dotnet test --no-build -c Release`. Per-ref concurrency cancels superseded runs. The workflow uses no secrets.
- **CD** (`.github/workflows/deploy.yml`) runs on pushes to `main`: publishes `src/MediCare.Web/MediCare.Web.csproj` in
  Release and deploys with `azure/webapps-deploy@v3` using `vars.AZURE_APP_NAME` and the
  `secrets.AZURE_PUBLISH_PROFILE` secret, then polls `https://<app>.azurewebsites.net/health` up to five times.
- **Production configuration checklist:** set `ConnectionStrings:Default` to Azure SQL (secret), set
  `Storage:UploadsRoot` (for images) and `Storage:UploadsPath` (for medical documents) to persistent writable paths,
  set `ASPNETCORE_ENVIRONMENT=Production`, disable demo seeding (the default `SeedDemoData=true` must be overridden),
  and provide notification provider secrets if SMS/email should actually be sent. The deploy workflow and Azure
  resources are configured outside the repository; see [CI-CD.md](CI-CD.md) for the repository workflow rules.
- **Health check:** `GET /health` returns `Healthy` when the host is up (standard ASP.NET Core health checks; no
  database probe is configured).

---

## 14. Troubleshooting and known limitations

### 14.1 Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Cannot connect to `(localdb)\MSSQLLocalDB` | LocalDB is Windows-only. Use the Docker SQL Server option and set `ConnectionStrings:Default` with User Secrets |
| `The Cairo time zone was not found` | Install time-zone data (`tzdata` on Linux); the clock falls back to the Windows id and then UTC |
| Sign-in page returns 404 | `Features:UseFakeAccount=true` outside the Development environment. Use real services, or run with `ASPNETCORE_ENVIRONMENT=Development` |
| Fake demo account signs in but the site still treats you as anonymous | Current limitation: `DevRoleMiddleware` is disabled and `_DevRoleSwitcher` is empty (see 3.3). Use real Identity accounts |
| Doctor sign-in says pending / refused | Approve the doctor at `/Admin/Doctors`, or turn off **Approve new doctors manually** to auto-approve future sign-ups |
| Old demo rows or layout persist | Seeding only runs on an empty database; drop it and rerun. Static assets are versioned with `asp-append-version` |
| Old uploaded image/medical document not found after redeploy | Local disk storage is not persistent on App Service; set `Storage:UploadsRoot` and `Storage:UploadsPath` to a persistent location |
| HTTPS certificate warning during local development | Run `dotnet dev-certs https --trust` |
| `NotReady` exception mentioning a feature | Not thrown by current registrations (every feature has a real implementation); in a custom build it means a `UseFakeXxx=false` flag has no real implementation. Set the flag `true` to use the Fake |

### 14.2 Known limitations and deliberate gaps

1. **Payments are simulated.** No live gateway; Card/Wallet use a demo checkout and no card/wallet details are stored.
2. **Video calls are peer-to-peer WebRTC** with a public STUN server only (no TURN relay, so restrictive networks may
   fail to connect). Waiting-room state is in a single-server in-memory singleton and resets on restart.
3. **Fake browser authentication is not wired** (see 3.3). Fake account pages are Development-only; integration tests
   use `TestAuthHandler`.
4. **`IMedicalRecordService.GetDocumentAsync(documentId)` lacks caller-ownership parameters.** The patient UI is safe
   because `MyCareController.DownloadDocument` checks ownership against the patient's own records before calling it;
   any new caller must do the same (tracked as `BUG-003`).
5. **Medical records UI is read-only** (for both doctors and patients): the service can create a record for a completed
   appointment, but no screen calls it. Doctors can upload documents and issue prescriptions; seeded records provide
   history.
6. **No standalone notifications page**; the inbox is the header bell popover and preferences live on Patient Profile
   (notifications for doctors/admins still appear in the bell, but there is no UI to edit their channel preferences).
7. **Uploads are local disk files** (`LocalImageStorage` / `LocalFileStorage`), not blob storage, despite the target
   Azure architecture diagrams. Configure persistent paths in production.
8. **Reminder worker is in-process**; `ReminderSentAtUtc` prevents repeat sends per appointment, but multiple app
   instances would each run their own worker pass.
9. **No live SMS/email** unless Twilio/SendGrid secrets are configured; otherwise messages are logged only.
10. **Legacy admin routes are gone:** `/Dashboard/Admin`, `/Dashboard/ApproveDoctor/{id}` and
    `/Dashboard/RejectDoctor/{id}` return 404 by design. `/Dashboard/Patient` still redirects to `/`.
11. **One pre-existing failing smoke test** (`Removed_patient_dashboard_returns_404_and_dashboard_root_redirects_to_my_care`)
    reflects the `/Dashboard/Patient` redirect vs 404 mismatch described in 12.3.
12. **Prescription notes limit differs by layer:** the form view model caps notes at 1000 characters and the database
    column is `nvarchar(2000)`; `PrescriptionService` does not enforce the notes length itself, so non-UI callers
    should stay within the column limit.

---

## 15. Documentation map

| Document | What it covers |
|---|---|
| [README.md](../README.md) | Project summary, quick start, documentation index |
| [Setup.md](Setup.md) | Step-by-step setup, demo accounts, tests, troubleshooting |
| [UserManual.md](UserManual.md) | Feature-by-feature user workflows (patient, doctor, admin) |
| [FAKE-DEMO-GUIDE.md](../FAKE-DEMO-GUIDE.md) | In-memory Fake mode, demo credentials, signup/admin walkthroughs and current caveats |
| [Architecture/README.md](Architecture/README.md) | Layering, component/deployment diagrams, patterns, cross-cutting concerns |
| [Architecture/ClassDiagram.md](Architecture/ClassDiagram.md) | Entity, repository and service class diagrams |
| [Database/README.md](Database/README.md) | Migrations, seeding, EF commands, SQL Server testing, ERD differences |
| [Database/Schema.md](Database/Schema.md) | Logical and physical schema, enums, constraints |
| [Database/ERD.md](Database/ERD.md) | Entity relationship diagram |
| [Diagrams/DFD.md](Diagrams/DFD.md) | Data flow diagrams |
| [API/README.md](API/README.md) | Endpoint reference tables |
| [API/admin-reports.md](API/admin-reports.md) | Admin report JSON contracts |
| [UI-KIT.md](UI-KIT.md), [UI-UX-Guidelines.md](UI-UX-Guidelines.md), [Responsive-Review-Checklist.md](Responsive-Review-Checklist.md) | UI components, design rules, responsive checks |
| [QA/Test-Plan.md](QA/Test-Plan.md), [QA/Test-Cases.md](QA/Test-Cases.md), [QA/Bug-Reports.md](QA/Bug-Reports.md), [QA/Requirements-Traceability.md](QA/Requirements-Traceability.md) | Test strategy, cases, defects/gaps, traceability |
| [CI-CD.md](CI-CD.md) | GitHub Actions workflows, branch rules, secrets hygiene |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | Branching, ownership, migration and review rules |
