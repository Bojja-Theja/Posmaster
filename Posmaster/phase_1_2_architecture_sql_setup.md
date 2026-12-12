# POS MASTER — Phase 1 & Phase 2 Architecture & Setup

## Completed in Phase 1 & 2
1. **Design System & Component Kit**: Cobalt Blue (`#0037B0` / `#1D4ED8`), clean white surfaces, subtle Emerald Green (`#006C4A` / `#68DBA9`) sync & confirmation accents, Light + Dark modes, and tabular INR (`₹`) typography (`Wix Madefor Display`, `Instrument Sans`, `Spline Sans Mono`).
2. **PostgreSQL Schema & RLS (`supabase/migrations/001_initial_schema.sql`)**:
   - All 17 tables with UUID primary keys, foreign keys, `NUMERIC(14,2)` monetary columns, and UTC `TIMESTAMPTZ`.
   - Append-only protection triggers on `inventory_movements` and `activity_logs`.
   - Row Level Security (`RLS`) scoped to the authenticated Owner's business on every table.
   - `revoke_device_session(p_device_id)` RPC for remote logout of lost devices.
3. **Flutter Modular Architecture (`lib/`)**:
   - `pubspec.yaml` configured with Riverpod, GoRouter, Supabase Flutter, Drift SQLite, and `flutter_dotenv`.
   - `lib/core/theme/app_theme.dart` implementing Material 3 Light & Dark themes.
   - `lib/core/router/app_router.dart` implementing GoRouter auth & 5-tab shell routes (`Home`, `Billing`, `Products`, `Reports`, `Settings`).
4. **Authentication & Setup UI Screens**:
   - Owner Login, Owner Registration, Forgot Password, and Business Profile Setup.

## Supabase Setup Instructions
1. Create a free Supabase project at `supabase.com`.
2. Open **SQL Editor** and run `supabase/migrations/001_initial_schema.sql`.
3. Copy `.env.example` to `.env` and set `SUPABASE_URL` and `SUPABASE_ANON_KEY`.
4. Enable **Email/Password** provider in Supabase Auth Settings and **Realtime** on `sales`, `products`, `inventory`, `expenses`, and `devices`.

## Next Phase (Phase 3 & 4)
- **Phase 3 & 4**: Dashboard (Home), Product & Category Management, and Drift SQLite local database + outbox sync engine.
