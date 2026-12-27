# MediCare

A clinic appointment booking and telemedicine web application built as the **DEPI Graduation Project** with **ASP.NET Core MVC (.NET 8)**, **Entity Framework Core (SQL Server)**, **ASP.NET Core Identity**, **SignalR**, and **WebRTC**.

Repository: <https://github.com/mohamedmunirr/MediCare-DEPI-Graduation-Project.git>

---

## Features

### Public & Authentication
- **Doctor Discovery** (`/`): Search and filter approved doctors with specializations loaded from the database and configurable clinic banner images.
- **Public Doctor Profiles** (`/DoctorProfiles/Profile/{id}`): Displays doctor details, consultation fee, location, weekly working hours, and upcoming open slots (7-day lookahead).
- **Authentication & Registration** (`/Account/Login`, `/Account/SignUp`): Patient and doctor registration backed by ASP.NET Core Identity. When `ClinicSettings.ApproveDoctorsManually` is enabled, new doctor accounts wait on a pending screen until approved by an admin.
- **Clinic Branding & Theme**: Configurable clinic name, default slot duration, reminder window, notification toggles, banner images, and optional light/dark mode toggle.

### Patient
- **Slot-Based Booking & Rescheduling** (`/Book/{doctorId}`, `/Appointments/Reschedule/{id}`): Custom day/time slot picker backed by `GET /api/doctors/{doctorId}/slots`. Supports **In-Clinic (`InPerson`)** and **Online Video (`Online`)** consultation modes.
- **Appointments** (`/Appointments`): View details, reschedule, or cancel appointments.
- **Payments** (`/Payments/Checkout/{id}`): Supports `Card`, `Wallet`, and `Cash` (pay at clinic). Online checkout is simulated (`PaymentService.PayAsync` marks pending `Card`/`Wallet` consultation fees as paid without calling an external gateway).
- **Online Video Consultations** (`/Consultations/Room/{id}`): Browser-to-browser WebRTC call using SignalR signaling (`/hubs/video`). Patients join a waiting room for pending or confirmed online visits and are admitted by the doctor.
- **My Care Portal** (`/MyCare`): View upcoming and past appointments, medical records, prescriptions, and securely download attached medical documents (`/MyCare/Documents/{documentId}` with ownership verification and `X-Content-Type-Options: nosniff`).
- **Prescriptions** (`/Prescriptions`, `/Prescriptions/{id}`, `/Prescriptions/Print/{id}`): Prescription history and printable HTML view.
- **Profile & Notifications** (`/PatientProfile`, header bell popover): Update patient profile details and notification preferences; receive real-time SignalR notifications and read/manage inbox items from the header bell popover.

### Doctor
- **Doctor Dashboard** (`/Dashboard/Doctor`): Confirm, reject, or complete appointments and edit doctor profile/photo.
- **Schedule Management** (`/Schedule`): Configure weekly working hours, toggle working days off, set slot duration (`15`, `20`, `30`, `45`, or `60` minutes), and block/remove vacation date ranges.
- **Patients & Medical Records** (`/MyPatients`, `MedicalRecordsController`, `MedicalDocumentsController`): View patient history, create medical records for completed appointments (one record per appointment), and upload medical documents (`PDF`, `JPEG`, `PNG`, up to `10 MB`).
- **Prescriptions** (`DoctorPrescriptionsController`): Issue prescriptions linked to a medical record or standalone (for patients with an existing appointment relationship). Also available as an inline panel inside the video consultation room.
- **Video Consultation Hosting**: Confirmed online appointments can be hosted by the doctor, who admits patients from the room's waiting list and receives SignalR notifications when a patient waits.

### Admin
- **Clinic Overview & Analytics** (`/Admin/Overview`): KPI summary cards and interactive **Chart.js v4.4.7** charts (monthly appointments & paid revenue, top specializations, top doctors, patient demographics by gender/age band, and revenue by specialization) powered by `/api/admin/reports/*`.
- **Report Exports** (`/Admin/Reports/export?format=pdf|xlsx&year=YYYY`): Yearly report generation in **PDF** (QuestPDF, Community license) and **Excel** (ClosedXML).
- **Doctor Management** (`/Admin/Doctors`): Filter doctors by status and approve, reject, or suspend accounts.
- **Patient Management** (`/Admin/Patients`): View patients and toggle account access.
- **Appointment Oversight** (`/Admin/Appointments`): Browse and cancel appointments.
- **Settings & Specializations** (`/Admin/Settings`): Add/remove specializations, update clinic configuration, and upload home hero/secondary banner images (`JPG`, `JPEG`, `PNG`, `WEBP`, up to `5 MB`, file-signature validated).

---

## Solution Structure

```text
MediCare.sln
├── src/
│   ├── MediCare.Data/        # EF Core DbContext, entities, configurations, repositories, Unit of Work, migrations, DbSeeder & DemoData
│   ├── MediCare.Services/    # Service contracts, DTOs, real implementations, FakeStore/fakes, FeatureFlags, ReminderWorker, Twilio/SendGrid adapters, PDF/Excel exporter
│   └── MediCare.Web/         # ASP.NET Core MVC web app, Razor views, controllers, SignalR hubs, WebRTC JS, Serilog, health check
└── tests/
    └── MediCare.Tests/       # xUnit unit & integration tests (EF Core SQLite + Microsoft.AspNetCore.Mvc.Testing)
```

---

## Tech Stack

- **Runtime & Framework**: .NET 8 (`net8.0`), ASP.NET Core MVC, Razor Views
- **Data & Auth**: Entity Framework Core (`8.0.*`) with SQL Server, ASP.NET Core Identity (`8.0.*`), Repository + Unit of Work pattern
- **Real-Time & Video**: ASP.NET Core SignalR (`/hubs/notifications`, `/hubs/video`), WebRTC peer-to-peer calls (`stun:stun.l.google.com:19302`)
- **Reporting & Exports**: ClosedXML (`0.104.*`) for `.xlsx`, QuestPDF (`2024.12.*`, `LicenseType.Community`) for `.pdf`
- **Logging**: Serilog (`Serilog.AspNetCore 8.*`, `Serilog.Sinks.File 6.*`) — console + daily rolling log files (`logs/medicare-.log`, 14 retained files) + `GlobalExceptionHandler`
- **Frontend Assets**:
  - Custom CSS (`site.css`, `ui-kit.css`, `proto-pages.css`, `notifications.css`, `care-extras.css`) with light/dark mode support
  - Chart.js `v4.4.7` (bundled locally at `src/MediCare.Web/wwwroot/lib/chartjs/chart.umd.js`)
  - Bootstrap `5.3.3` grid and utilities only (CDN), Google Fonts (`Fraunces` & `Inter`), SignalR JS client `8.0.0` (CDN)
- **Testing**: xUnit `2.4.2`, `Microsoft.AspNetCore.Mvc.Testing 8.0.*`, `Microsoft.EntityFrameworkCore.Sqlite 8.0.*`, `coverlet.collector 6.0.0`

---

## Getting Started

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server or SQL Server Express LocalDB (default connection string targets `(localdb)\MSSQLLocalDB`)

### Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/mohamedmunirr/MediCare-DEPI-Graduation-Project.git
   cd MediCare-DEPI-Graduation-Project
   ```

2. **(Optional) Create local development settings**
   Copy the template to `src/MediCare.Web/appsettings.Development.json` (which is git-ignored) if you want to override the connection string, seed settings, or feature flags:
   ```bash
   cp src/MediCare.Web/appsettings.Development.template.json src/MediCare.Web/appsettings.Development.json
   ```

3. **Restore and build**
   ```bash
   dotnet restore
   dotnet build
   ```

4. **Run the web app**
   ```bash
   dotnet run --project src/MediCare.Web
   ```
   By default (`src/MediCare.Web/Properties/launchSettings.json`), the app listens on:
   - `https://localhost:7100`
   - `http://localhost:5100`

   On startup, when `Database:MigrateOnStart` is `true`, pending EF Core migrations are applied automatically and `DbSeeder.SeedAsync` seeds roles (`Patient`, `Doctor`, `Admin`), specializations, default clinic settings, and (when `Database:SeedDemoData` is `true` and the database is empty) demo data.

5. **Health check**
   - `GET /health`

---

## Database, Migrations & Demo Data

The default connection string in `src/MediCare.Web/appsettings.json` is:

```json
"ConnectionStrings": {
  "Default": "Server=(localdb)\\MSSQLLocalDB;Database=MediCare;Trusted_Connection=True;TrustServerCertificate=True"
}
```

### Migrations (`src/MediCare.Data/Migrations`)
1. `20261201204735_InitialCreate`
2. `20261208182936_Day9ColumnLengths`
3. `20261213081954_AddClinicSettingsImagePaths`
4. `20261213082607_LimitClinicSettingsImagePaths`
5. `20261216234655_AddConsultationMode`
6. `20261218011640_AllowStandalonePrescriptions`

To apply migrations manually instead of on startup, set `Database:MigrateOnStart` to `false` and run:
```bash
dotnet ef database update --project src/MediCare.Data --startup-project src/MediCare.Web
```

### Seeded Demo Accounts (Development Only)

> **Warning:** `src/MediCare.Web/appsettings.json` sets `"Database:SeedDemoData": true` by default. Disable it (`false`) outside local development. All demo accounts share the same hardcoded development password defined in `DbSeeder.DemoPassword`: **`Demo@12345`**.

Seeded dataset (`src/MediCare.Data/Seed/DemoData.cs`) includes:
- **4 Specializations**: Cardiology, Dermatology, Pediatrics, Orthopedics
- **9 Doctors**: 6 Approved, 1 Pending, 1 Rejected, 1 Suspended (Sunday–Thursday, 09:00–17:00 UTC)
- **14 Patients**: 13 active, 1 suspended
- **8 Appointments**: 5 future visits (including online video consultations) and 3 past visits, with matching payment records

Sample accounts:

| Role | Name | Email | Status |
| :--- | :--- | :--- | :--- |
| Admin | Clinic Admin | `admin@medicare.local` | Active |
| Doctor | Dr. Salma Hassan | `salma.hassan@medicare.local` | Approved |
| Doctor | Dr. Nour El-Din | `nour.el-din@medicare.local` | Approved |
| Doctor | Dr. Hana Mostafa | `hana.mostafa@medicare.local` | Approved |
| Doctor | Dr. Youssef Adel | `youssef.adel@medicare.local` | Approved |
| Doctor | Dr. Omar Nabil | `omar.nabil@medicare.local` | Approved |
| Doctor | Dr. Mariam Fathy | `mariam.fathy@medicare.local` | Approved |
| Doctor | Dr. Karim Zaki | `karim.zaki@medicare.local` | Pending |
| Doctor | Dr. Mostafa Reda | `mostafa.reda@medicare.local` | Rejected |
| Doctor | Dr. Tamer Wahba | `tamer.wahba@medicare.local` | Suspended |
| Patient | Ahmed Mansour | `ahmed@example.com` | Active |
| Patient | Lisa Holloway | `lisa@example.com` | Active |
| Patient | Andre Merritt | `andre@example.com` | Suspended |

*(Additional seeded patients 3–5 and 7–14 follow the same `<firstname>@example.com` pattern from `DemoData.cs`.)*

---

## Configuration Reference

| Key | Default | Purpose |
| :--- | :--- | :--- |
| `ConnectionStrings:Default` | `(localdb)\MSSQLLocalDB;Database=MediCare;...` | SQL Server connection string |
| `Database:MigrateOnStart` | `true` | Applies EF Core migrations and seeds data on startup |
| `Database:SeedDemoData` | `true` | Seeds demo users, doctors, patients, and appointments if empty |
| `Clinic:TimeZone` | `Africa/Cairo` | Time zone used by `IClinicClock` for display, slots, reports, and exports |
| `Storage:UploadsRoot` | `<ContentRoot>/App_Data/uploads` | Root folder for doctor/home image uploads (served at `/uploads`) |
| `Storage:UploadsPath` | `<AppContext.BaseDirectory>/uploads` | Root folder for uploaded medical record documents |
| `Errors:FriendlyInDevelopment` | `false` | When `true`, renders the `/Error` page even in Development |
| `Reminders:Enabled` | `true` | Enables or disables the `ReminderWorker` background service |
| `Reminders:IntervalMinutes` | `10` | Polling interval for `ReminderWorker` (clamped `1–1440`) |
| `Reminders:InitialDelaySeconds` | `30` | Delay before the first reminder pass (clamped `0–3600`) |
| `Notifications:Twilio:AccountSid` / `AuthToken` / `FromNumber` | unset | Enables `TwilioSmsSender`; falls back to `LogSmsSender` when absent |
| `Notifications:SendGrid:ApiKey` / `FromEmail` | unset | Enables `SendGridEmailSender`; falls back to `LogEmailSender` when absent |
| `Features:UseFake*` | `false` in `appsettings.json` | 15 per-feature switches between real EF Core services and in-memory `FakeStore` implementations (`FeatureFlags.UseFake` defaults to `true` only if a key is omitted) |

The 15 `Features:UseFake*` keys are: `DoctorDiscovery`, `Availability`, `Appointment`, `Payment`, `DoctorProfile`, `WorkingHours`, `MedicalRecord`, `Prescription`, `Account`, `Patient`, `Notification`, `Specialization`, `ClinicSettings`, `Admin`, and `Report`.

To store optional Twilio or SendGrid credentials outside source control, use User Secrets (`MediCare.Web.csproj` defines a `UserSecretsId`):

```bash
dotnet user-secrets --project src/MediCare.Web set "Notifications:SendGrid:ApiKey" "<your-key>"
dotnet user-secrets --project src/MediCare.Web set "Notifications:SendGrid:FromEmail" "<sender@example.com>"
dotnet user-secrets --project src/MediCare.Web set "Notifications:Twilio:AccountSid" "<your-sid>"
dotnet user-secrets --project src/MediCare.Web set "Notifications:Twilio:AuthToken" "<your-token>"
dotnet user-secrets --project src/MediCare.Web set "Notifications:Twilio:FromNumber" "+1..."
```

---

## API Endpoints & Real-Time Hubs

### SignalR Hubs (Authenticated)
- `/hubs/notifications` — Pushes live notifications to users by their `NameIdentifier` claim.
- `/hubs/video` — Relays WebRTC SDP offers/answers and ICE candidates per appointment room, plus waiting-room admission events.

### JSON & Export Endpoints
| Method & Path | Authorization | Description |
| :--- | :--- | :--- |
| `GET /api/doctors/{doctorId}/slots?start=...&end=...` | `Patient` | Returns available and booked time slots (clinic local start/end + exact UTC in `extendedProps`) |
| `GET /api/admin/reports/summary` | `Admin` | Clinic KPI summary |
| `GET /api/admin/reports/monthly?year=2026` | `Admin` | Monthly appointment counts and paid revenue (`2000–2100`) |
| `GET /api/admin/reports/top-doctors?take=5` | `Admin` | Top doctors by appointments (`take` clamped `1–20`) |
| `GET /api/admin/reports/top-specializations?take=5` | `Admin` | Top specializations by appointments (`take` clamped `1–20`) |
| `GET /api/admin/reports/demographics` | `Admin` | Patient distribution by gender and age band |
| `GET /api/admin/reports/revenue?year=2026` | `Admin` | Paid/pending revenue and paid breakdown by specialization |
| `GET /Admin/Reports/export?format=pdf\|xlsx&year=2026` | `Admin` | Downloads yearly report as PDF or Excel |
| `GET /health` | Public | ASP.NET Core health check endpoint |

### Development Route
- `GET /dev/ui-kit` — UI kit component reference page (returns `404` outside the `Development` environment). Note: `DevRoleMiddleware` is currently commented out in `Program.cs`.

---

## Security & Implementation Notes

- **Password & Lockout Policy** (`Program.cs`): Minimum length 8 with uppercase, lowercase, digit, and non-alphanumeric characters required; unique email required; email confirmation disabled (`RequireConfirmedEmail = false`); lockout after 5 failed attempts for 10 minutes; security stamp validation every 1 minute.
- **Cookies**: `HttpOnly`, `SameSite=Lax`, sliding expiration, redirecting to `/Account/Login` and `/Home/AccessDenied`.
- **Simulated Payments**: No live payment provider is integrated in this release. `PaymentService.PayAsync` simulates checkout for `Pending` `Card`/`Wallet` consultation fees belonging to the signed-in patient.
- **Video Calls**: Uses peer-to-peer WebRTC with a single public STUN server (`stun:stun.l.google.com:19302`) and no TURN server configured; audio and video do not pass through the application server.
- **SMS & Email Fallbacks**: When Twilio or SendGrid credentials are missing, notifications still work in-app and via SignalR while SMS/email channels log locally via `LogSmsSender` and `LogEmailSender`.
- **Background Reminders**: `ReminderWorker` checks confirmed appointments within `ClinicSettings.ReminderHours` (default `24` hours, clamped `1–168`) and publishes reminders while respecting each patient's notification preferences.
- **Upload Validation**:
  - Banner/doctor images (`LocalImageStorage`): `.jpg`, `.jpeg`, `.png`, `.webp`, max `5 MB`, content-type and binary file-signature checked.
  - Medical documents (`MedicalRecordService` + `LocalFileStorage`): `application/pdf`, `image/jpeg`, `image/png`, max `10 MB`.

---

## Testing

Run the test suite (`tests/MediCare.Tests`, 39 `*Tests.cs` files covering Accounts, Admin, Booking, Discovery, Doctors, Seed, Time, and Integration tests):

```bash
dotnet test
```

Tests run with xUnit using EF Core SQLite and `Microsoft.AspNetCore.Mvc.Testing` (`MediCareWebFactory`).
