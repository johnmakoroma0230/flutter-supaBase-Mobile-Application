# KampusKar 🚕 – Flutter + Supabase

**Safe, fair rides for campus life.** KampusKar is a Flutter mobile app backed by a **Supabase PostgreSQL** database. Students and staff at Limkokwing University, Sierra Leone, book verified kekeh, taxi and private-car drivers and see the fare before they ride. They can also join shared "board and go" departures after classes. Every trip, rating and complaint is stored in Supabase and protected by Row Level Security.

> Software Engineering final project: BSEM Group 8, Limkokwing University of Creative Technology, Sierra Leone.

---

## What the project covers

| Rubric area | Where it is |
|---|---|
| Supabase database (tables, PK/FK, relationships, constraints, data types) | `supabase/schema.sql`, `supabase/seed.sql`, ERD in `docs/erd.png` |
| Flutter–Supabase integration (CRUD) | `lib/data/repositories.dart` and every screen in `lib/screens/` |
| Search and filtering | Trip history, Departures, My reports, Coordinator Drivers and Reports tabs |
| Error and loading management | `lib/core/app_error.dart`, `lib/widgets/async_widgets.dart` |
| Authentication | Supabase Auth sign-up/login/logout, session restore, roles: `lib/state/session.dart` |
| Tests | `supabase/tests/rls_tests.sql` (69 database checks), `test/` (Flutter unit and widget tests) |

## Database design

13 tables in 3rd normal form, 9 enum types, 3 views, 1 RPC function, 13 triggers and Row Level Security on every table.

![ERD](docs/erd.png)

| Table | Purpose | Key relationships |
|---|---|---|
| `campuses` | Universities served (only Limkokwing active in the pilot) | 1 → many pickup points, destinations, profiles |
| `pickup_points` | Campus pickup and standby points | campus → many |
| `destinations` | Destinations with distance from campus (km) | campus → many |
| `fare_rates` | Base fare, rate per km and seats per vehicle type | referenced by vehicles, trips, departures |
| `complaint_categories` | Report categories | → many complaints |
| `profiles` | One row per Supabase Auth user: name, phone, ID, campus, role | `auth.users` 1 : 1 |
| `drivers` | Licence, supply model, approval status, online flag, rating | profile 1 : 1 |
| `vehicles` | Type, plate, colour and seats | driver 1 : 1 |
| `trips` | Bookings with a fare snapshot and life-cycle status | passenger → many, driver → many |
| `ratings` | Stars, tags and comment per completed trip | trip 1 : 1 |
| `departures` | Scheduled shared departures with seats and fare per seat | pickup, destination, fare rate |
| `seat_reservations` | Which passenger holds which seat | many-to-many between profiles and departures |
| `complaints` | Problem reports with urgency, status and coordinator note | reporter, optional trip, category |

**Rules the database enforces, whatever the app sends:**
- The fare is calculated on the server (`prepare_trip` trigger), so it cannot be tampered with.
- Trips follow requested → accepted → in progress → completed. Only the passenger can cancel, and only before the ride starts.
- Only approved, online drivers with the right vehicle can accept rides.
- New drivers are always pending, and only coordinators approve them or change roles.
- Departures cannot be overbooked (row lock + seat count), and a passenger can hold only one seat per departure.
- Ratings are allowed only on your own completed trips, and 1–2 stars need a comment. The driver's average rating updates automatically.
- Reports can be edited only while open; only coordinators resolve them.

## Setup

### 1. Create the Supabase project
1. Sign in at [supabase.com](https://supabase.com) → **New project** (free tier is fine). Name it `kampuskar` and save the database password.
2. Open **SQL Editor → New query**, paste the whole of `supabase/schema.sql` and click **Run**.
3. New query again, paste `supabase/seed.sql` and click **Run**. This loads the campus, pickup points, destinations, fares, categories and 14 days of departures.
4. **For classroom demos:** go to **Authentication → Sign In / Providers → Email** and turn off **Confirm email**, so new accounts can log in straight away. If you leave it on, the app tells users to confirm their email first.
5. **Realtime** is enabled for `trips` by the schema. Check it under **Database → Publications → supabase_realtime**.

### 2. Connect the app
Copy the **Project URL** and **anon public key** from **Project Settings → API**. Then either paste them into `lib/config/supabase_config.dart`, or run:

```bash
flutter run --dart-define=SUPABASE_URL=https://xxxx.supabase.co --dart-define=SUPABASE_ANON_KEY=eyJhbGci...
```


### 3. Run the app (Flutter 3.35+)

```bash
flutter create --org com.kampuskar --project-name kampuskar .   # generates android/ios folders
flutter pub get
flutter run
```

### 4. Create the demo accounts
1. In the app, **Create account** three times:
   - a passenger, e.g. `zainab@kampuskar.test`
   - a driver: choose **Drive**, then submit the driver application
   - a coordinator, e.g. `admin@kampuskar.test`
2. In Supabase SQL Editor run `update public.profiles set role = 'admin' where email = 'admin@kampuskar.test';`
3. Log in as the coordinator → **Drivers** tab → **Approve** the driver.
4. Log in as the driver → go **online**.
5. Log in as the passenger (a second phone or emulator is easiest) and book a taxi. The driver sees the request and accepts it, and the passenger's tracking screen updates live.

## Screens (22)

| # | Screen | CRUD / features |
|---|---|---|
| 1 | Splash / auth gate | Restores the Supabase session, loads profile, routes by role |
| 2 | Onboarding | 3 pages |
| 3 | Login | `signInWithPassword` with friendly errors |
| 4 | Create account | `signUp` + profile metadata, email-confirmation handling |
| 5 | Reset password | `resetPasswordForEmail` |
| 6 | Main shell | Bottom navigation; reopening a tab reloads it |
| 7 | Home | Active trip + today's departures (READ) |
| 8 | Book a ride | Pickup points, destinations, fare rates (READ), live estimate |
| 9 | Confirm ride | **CREATE** trip |
| 10 | Trip tracking | READ + Realtime stream, **UPDATE** cancel |
| 11 | Rate trip | **CREATE** rating |
| 12 | Trip history | **Search** + status/vehicle **filters** + sort, swipe to **DELETE** cancelled trips |
| 13 | Trip details | READ, rate, report, book again, DELETE |
| 14 | Departures | Day / class-period **filters**, **search**, reserve (**CREATE**) and release (**DELETE**) seats |
| 15 | Report a problem | **CREATE** and **UPDATE** complaint |
| 16 | My reports | **Search**, status **filter**, edit, **DELETE** |
| 17 | Profile | READ profile, log out |
| 18 | Edit profile | **UPDATE** profile |
| 19 | Driver application | **CREATE** / **UPDATE** driver + vehicle |
| 20 | Driver dashboard | Online switch, accept / start / complete trips (**UPDATE**), earnings |
| 21 | Coordinator dashboard | KPIs via **RPC**; Drivers (**search**, **filter**, approve/suspend), Reports (**search**, **filter**, resolve), Departures (list, delete) |
| 22 | Departure form | Coordinator **CREATE** / **UPDATE** departure |

## Error and loading handling
- `AsyncLoader` shows a spinner on first load, a thin progress bar while refreshing, an empty state, or an error with **Try again**. Pull down to refresh.
- `friendlyError()` turns Supabase errors into plain messages: wrong password, email not confirmed, duplicate phone or plate (`23505`), named check constraints (`23514`), permission denied by RLS (`42501`), record not found (`PGRST116`), plus offline and timeout errors.
- Every request has a 20-second timeout. Buttons show a spinner and are disabled while saving, so taps cannot double-submit.
- Forms validate input before anything is sent, using the same rules as the database checks.

## Testing

```bash
# Database: constraints, triggers and RLS on a local PostgreSQL 15+ server
cd supabase/tests
psql -d kampuskar_test -f auth_stub.sql -f ../schema.sql -f ../seed.sql -f rls_tests.sql

# Flutter
flutter analyze
flutter test
```

All 69 database checks pass, covering booking, fares, the trip life cycle, ratings, seats, complaints, search queries and permissions.

## Project structure

```
lib/
├── main.dart                 # Supabase.initialize, session, router
├── config/supabase_config.dart
├── core/app_error.dart       # Supabase/network error → friendly message
├── data/repositories.dart    # All Supabase queries (auth, CRUD, search, RPC, realtime)
├── models/                   # Enums matching PostgreSQL enums + row models
├── services/fare_calculator.dart
├── state/                    # SessionController + AppScope
├── routes/app_router.dart    # Named routes and typed arguments
├── theme/ utils/ widgets/    # Theme, validators, formatters, reusable widgets
└── screens/                  # 22 screens by feature
supabase/
├── schema.sql  seed.sql
└── tests/ (auth_stub.sql, rls_tests.sql)
docs/erd.png, docs/erd.svg
```

## Team: BSEM Group 8
John M.A Koroma   905006289
Princess Saio Turay 905006326
Zainab M. Jalloh
Mohamed Alpha Dumbuya 905004250
Amadu Borboh Bah 905005866
