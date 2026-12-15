# PARA

**PARA** is a cross-platform commuter navigation app for Metro Manila. The Flutter app helps commuters plan trips using jeepneys, buses, and trains, compare routes and estimated fares, and share their live location. Staff can review reports, route suggestions, and fares through the admin portal.

## Project files

| Component | Location |
| --- | --- |
| Flutter commuter app | This repository. Start with [`lib/main.dart`](lib/main.dart) and [`pubspec.yaml`](pubspec.yaml). |
| Admin portal | [para-admin](https://github.com/ramen-nagi/para-admin) |
| GTFS editor and bundle service | [para-gtfs-editor](https://github.com/ramen-nagi/para-gtfs-editor) |
| Thesis manuscript | [CS_THESIS_PARA_MANUSCRIPT.pdf](CS_THESIS_PARA/CS_THESIS_PARA_MANUSCRIPT.pdf) |
| Backend setup and demo walkthrough | [Reviewer guide](docs/REVIEWER_GUIDE.md) |

## Run the Flutter app

1. Install Flutter with Dart 3.10.7 or a compatible later Dart 3.x version. Set up an Android emulator or connect an Android phone with USB debugging enabled.
2. Clone this repository and open the project root.
3. Copy [`.env.example`](.env.example) to a file named `.env` in the project root. On PowerShell, run `Copy-Item .env.example .env`. On macOS or Linux, run `cp .env.example .env`.
4. Set `SUPABASE_URL` and `SUPABASE_ANON_KEY` to the project URL and client publishable key or legacy anon key. Set `MAPBOX_ACCESS_TOKEN` and `MAPS_PLATFORM_KEY` to the public Mapbox token and client Google Maps Platform key. Set `LOCATION_SHARE_BASE_URL` to the deployed tracking-site URL if testing live location sharing. Clear its placeholder if sharing is outside the demo.
5. Run the following with your device connected.

```sh
flutter doctor
flutter pub get
flutter devices
flutter run
```

Use only client-side keys in Flutter. Keep the configured `.env` and Supabase secret or service-role keys private. For a complete demo, use a Supabase project with the PARA schema, fare data, and a published GTFS bundle.

## Run the companion tools

- **Admin portal.** Clone [para-admin](https://github.com/ramen-nagi/para-admin), copy its `.env.example` to `.env.local`, and configure the Supabase project and GTFS editor URL. Run `npm ci` and `npm run dev`. Use a staff account assigned to the appropriate role. See [staff setup and permissions](https://github.com/ramen-nagi/para-admin/blob/main/docs/staff-access.md).
- **GTFS editor.** Clone [para-gtfs-editor](https://github.com/ramen-nagi/para-gtfs-editor), copy its `.env.example` to `.env.local`, and configure the Supabase project and bundle API URL. Run `npm ci` and `npm run dev`. The editor's FastAPI bundle service has [separate setup instructions](https://github.com/ramen-nagi/para-gtfs-editor/blob/main/backend/README.md).
