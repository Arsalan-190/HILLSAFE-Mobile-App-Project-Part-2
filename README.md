# HillSafe – Android App (Assignments 2 and 3)

**Course:** Mobile Application Development · **Program:** BS(AI)-5C · SZABIST-ISB
**Student:** Arsalan Ahmad (24108114) · **Instructor:** Mr. Muhammad Azhar

HillSafe is the app from my project proposal: an offline-first, community-driven hazard reporting app for hilly areas, built in **Java + XML**.

- **Assignment 2** – common screens (Splash, Login, Register, Forgot/Reset Password, Dashboard, Profile). Authentication and password recovery are **simulated locally**.
- **Assignment 3** – the same app extended with a data source, adapters, menus, tabs and a navigation drawer (see [Assignment 3](#assignment-3--whats-new) below). All Assignment 2 screens still work.


---

## Assignment 3 – what's new

The Dashboard module **My Reports** (and **Nearby Alerts**, **Report Hazard**) now open real screens that store and show hazard reports.

### New features

| Requirement | Where it is implemented |
|---|---|
| **Data source – SQLite** | `HazardDbHelper.java` (`SQLiteOpenHelper`, database `hillsafe.db`, table `reports`). 10 sample reports are inserted on first run. Supports insert, update, delete, search (`LIKE`) and sorting. |
| **Custom adapter** | `ReportAdapter.java` – a `RecyclerView.Adapter` that turns `HazardReport` objects into report cards (`item_report.xml`). |
| **Default adapter** | `ArrayAdapter` fills the *Hazard type* drop-down in `AddEditReportActivity`. |
| **Options menu** | Toolbar of `ReportsActivity` (`menu_reports.xml`): **Search** (SearchView), **Sort by** sub-menu (newest, oldest, highest severity, title), **Add report**, **Reset sample data**. |
| **Context menu** | Long-press a report card → **Edit / Delete** (`menu_report_context.xml`, `ReportAdapter.onCreateContextMenu`). |
| **Popup menu** | Three-dot button on a report card → **Mark as resolved / Reopen, Share, View details** (`menu_report_popup.xml`, `PopupMenu`). |
| **Tab navigation** | `TabLayout` + `ViewPager2` with three tabs: **All**, **Active**, **Resolved** (`ReportPagerAdapter` → `ReportListFragment`). A `ReportsViewModel` shares the search/sort state between the tabs. |
| **Navigation drawer** | `DrawerLayout` + `NavigationView` (`menu_drawer.xml`, `nav_header.xml`) on the Dashboard and the Reports screen, shared by `DrawerHelper.java`. |
| **Click / menu handling** | Card click → details dialog; menu items → edit, delete (with confirm dialog), resolve, share (`Intent.ACTION_SEND`), sort, search, reset; drawer items → explicit Intents; Back closes an open drawer first. |
| **Consistent UI** | Same Material 3 theme, green header, card style and colours (light, dark and Urdu resources were extended: `values/arrays.xml`, new strings in English and Urdu, severity colours in `values-night`). |

### Data source

A local **SQLite** database (internal data, no network needed). Table `reports`:

`_id` · `title` · `description` · `type` (landslide, flood, road blocked, fallen tree, other) · `severity` (low/medium/high) · `location` · `status` (active/resolved) · `created_at` · `reporter`

New reports are added with the **+** button (or Dashboard → Report Hazard / drawer → Report a Hazard). Edit, delete and resolve change the database and every tab refreshes automatically. *Reset sample data* in the options menu restores the 10 original reports.

### Navigation flow

```mermaid
flowchart LR
    L[Login] -->|valid credentials| D[Dashboard]
    D -->|menu button| DR((Navigation drawer))
    DR --> D
    DR --> R[My Reports]
    DR --> AL[Nearby Alerts = Reports, Active tab]
    DR --> AD[Add / edit report]
    DR --> P[Profile]
    DR -->|Log out| L
    D -->|My Reports card| R
    D -->|Nearby Alerts card| AL
    D -->|Report Hazard card| AD
    R -->|tabs: All / Active / Resolved| R
    R -->|+ button, options menu, context menu Edit| AD
    AD -->|Save| R
```

### Screenshots (Assignment 3)

| Dashboard | Drawer | Reports – All | Reports – Active |
|---|---|---|---|
| ![](docs/screenshots/a3_01_dashboard.png) | ![](docs/screenshots/a3_02_drawer.png) | ![](docs/screenshots/a3_03_reports_all.png) | ![](docs/screenshots/a3_04_reports_active.png) |

| Options menu | Sort sub-menu | Context menu | Popup menu |
|---|---|---|---|
| ![](docs/screenshots/a3_06_options_menu.png) | ![](docs/screenshots/a3_07_sort_menu.png) | ![](docs/screenshots/a3_09_context_menu.png) | ![](docs/screenshots/a3_10_popup_menu.png) |

| Search | Add report | Details dialog | Dark mode |
|---|---|---|---|
| ![](docs/screenshots/a3_08_search.png) | ![](docs/screenshots/a3_11_add_report.png) | ![](docs/screenshots/a3_13_details_dialog.png) | ![](docs/screenshots/a3_15_dark_reports.png) |

> The images in `docs/screenshots` are design previews rendered from the project's resource files. Replace them with emulator screenshots if you prefer.

---

## Assignment 2 – common screens

## Screens and features

| # | Screen (Activity) | Layout used | What it does |
|---|---|---|---|
| 1 | Splash (`SplashActivity`) | ConstraintLayout | Logo + name, opens Login after 2.5 s or on **Get Started** |
| 2 | Login (`LoginActivity`) | LinearLayout | Email/username + password, **Login**, **Register**, **Forgot password?** |
| 3 | Register (`RegisterActivity`) | LinearLayout | Name, email, password, confirm password with validation |
| 4 | Forgot Password (`ForgotPasswordActivity`) | ConstraintLayout | Accepts an email and starts a simulated recovery (spinner + dialog) |
| 5 | Reset Password (`ResetPasswordActivity`) | ConstraintLayout | New password + confirm password with validation |
| 6 | Dashboard (`DashboardActivity`) | LinearLayout + **GridLayout** | Six module cards (icon + text) in a 2-column grid |
| 7 | Profile (`ProfileActivity`) | ConstraintLayout | User name/email/username/role, dark-mode switch, **Logout** |

## Navigation flow (explicit Intents)

```mermaid
flowchart LR
    A[Splash] --> B[Login]
    B -->|Register| C[Register]
    C -->|account created| B
    B -->|Forgot password?| D[Forgot Password]
    D -->|recovery code sent| E[Reset Password]
    E -->|password updated| B
    B -->|valid credentials| F[Dashboard]
    F -->|profile icon| G[Profile]
    G -->|Logout| B
```

## How the requirements are met

- **Default + alternative resources:** `values/strings.xml` (English), `values-ur/strings.xml` (Urdu), `values/colors.xml` (light) and `values-night/colors.xml` (night mode).
- **Layouts:** LinearLayout (Login, Register), GridLayout (Dashboard), ConstraintLayout (Splash, Forgot, Reset, Profile).
- **Input controls:** `TextInputEditText` with `textEmailAddress`, `textPersonName` and `textPassword` (show/hide eye icon).
- **Buttons + validation:** empty-field, email-format, name, password-strength and password-match checks (`FormUtils.java`); errors clear as the user types.
- **Explicit Intents:** `new Intent(this, XxxActivity.class)` for every transition, with extras (name, email) passed Login → Dashboard → Profile.
- **Consistent UI:** one theme (`Theme.HillSafe`, Material 3 DayNight), shared styles, green header band and the same button/field style on every screen.

## Demo account

| Email / username | Password |
|---|---|
| `arsalan@hillsafe.pk` or `arsalan` | `Hill@123` |

New accounts created on the Register screen are stored on the device (SharedPreferences, passwords hashed with SHA-256) and can be used to log in. Password recovery works for any registered email.
To reset the demo data, clear the app's storage.

## Run the project

1. Open the `HillSafe` folder in **Android Studio** (File → Open).
2. Let Gradle sync (accept the SDK / plugin update prompts if shown).
3. Run on an emulator or phone (Android 8.0 / API 26 or higher).

Libraries (Gradle): AppCompat, Material Components, ConstraintLayout, RecyclerView, ViewPager2. No internet or API key is needed.

## Screenshots

Output screens are in [`docs/screenshots`](docs/screenshots):

| Splash | Login | Register | Forgot password |
|---|---|---|---|
| ![](docs/screenshots/01_splash.png) | ![](docs/screenshots/02_login.png) | ![](docs/screenshots/03_register.png) | ![](docs/screenshots/04_forgot_password.png) |

| Reset password | Dashboard | Profile | Dark mode |
|---|---|---|---|
| ![](docs/screenshots/06_reset_password.png) | ![](docs/screenshots/07_dashboard.png) | ![](docs/screenshots/08_profile.png) | ![](docs/screenshots/15_dark_dashboard.png) |

## Project structure

```
app/src/main
├── java/com/arsalan/hillsafe   Activities, UserStore (local auth), FormUtils (validation)
│                               A3: HazardDbHelper, HazardReport, ReportAdapter, ReportsActivity,
│                                   ReportListFragment, ReportPagerAdapter, ReportsViewModel,
│                                   AddEditReportActivity, DrawerHelper
├── res/layout                  screen layouts (A3: activity_reports, fragment_report_list,
│                               item_report, activity_add_edit_report, nav_header)
├── res/menu                    A3: menu_reports, menu_report_context, menu_report_popup, menu_drawer
├── res/values                  strings, colors, dimens, themes, styles, arrays
├── res/values-night            night-mode colors
├── res/values-ur               Urdu strings
└── res/drawable                logo, icons, backgrounds
```
