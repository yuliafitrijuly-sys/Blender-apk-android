# blender apk mobile

Flutter Android client + FastAPI bridge starter. Black/pink UI, six UI locales, local Remember Account, LIVE gate, MCP endpoint reachability check, GLB preview/download screen.

## Project tree

```text
blender-apk-mobile/
  lib/main.dart
  pubspec.yaml
  assets/icon/              # add app_icon.png here
  backend/
    main.py
    requirements.txt
    Dockerfile
    .env.example
  README.md
```

## Requirements

- Flutter stable (3.24+ recommended), Android SDK, JDK supported by your Flutter version.
- Python 3.11+ for local bridge.
- Android device and computer on the same Wi-Fi for physical-device testing.

## Run backend

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Check `http://127.0.0.1:8000/health`. Demo login: `demo` / `demo123`.
For Android emulator, `10.0.2.2` points to the host machine. For a physical phone, build with your computer's LAN IP:
`flutter run --dart-define=API_BASE_URL=http://192.168.1.10:8000`

## Build APK / AAB

```bash
flutter pub get
# Add the supplied image as assets/icon/app_icon.png (see icon instructions below).
dart run flutter_launcher_icons
flutter analyze
flutter build apk --release --dart-define=API_BASE_URL=https://YOUR_API_HOST
flutter build appbundle --release --dart-define=API_BASE_URL=https://YOUR_API_HOST
```

APK: `build/app/outputs/flutter-apk/app-release.apk`
AAB: `build/app/outputs/bundle/release/app-release.aab`

For Play Store/production, configure Android signing in `android/key.properties` and `android/app/build.gradle` using Flutter's official Android deployment instructions. Do not commit keystore passwords.

## Launcher icon from 1000159114.jpg

The referenced `1000159114.jpg` was not present among the files attached to this request. Create `assets/icon/app_icon.png` from that original image:
1. Crop the anime character to a centered square; keep the face/twintails visible.
2. Add a clean neon-pink (#FF2E93) outer frame/glow without covering the character.
3. Export a 1024x1024 PNG with transparent or near-black background.
4. Save as `assets/icon/app_icon.png`, then run `dart run flutter_launcher_icons`.

The icon generator config is already in `pubspec.yaml`.

## MCP + LIVE behavior

The UI blocks connection attempts unless LIVE is ON. The backend currently performs an HTTP reachability probe only. This is deliberately not represented as a complete MCP protocol handshake. To support a real MCP server, implement Streamable HTTP `initialize`, negotiated protocol headers, session ID handling, tool discovery/calls, auth, timeouts, and server-side allowlisting in `backend/main.py`. Keep MCP credentials on the server where possible; never ship private API keys in the APK.

## Real 3D generation integration

The included `/models/generate` endpoint is a worker integration seam, not an AI generator. A production worker should:
1. Accept the prompt and create a queued job.
2. Call a licensed text-to-3D / image-to-3D service or local Blender automation worker.
3. Validate output geometry, materials, texture paths, file size, and malware/content safety.
4. Export GLB for preview and optionally FBX/OBJ plus textures for Roblox Studio.
5. Store the artifact and return a signed download URL and job status.
6. Add polling or WebSocket progress events; do not block a mobile request for a long render.

Drop a valid `demo_model.glb` into `backend/models/` to test preview/download without a generator. The demo login and in-memory logic are for local testing only. Production needs database-backed accounts, Argon2/bcrypt password hashing, expiring sessions, HTTPS, rate limiting, audit logs, and secure secret management. `flutter_secure_storage` stores Remember Account credentials in Android Keystore-backed storage; consider storing refresh tokens instead of passwords for production.

## Roblox Studio import notes

- GLB is useful for preview; Roblox import workflows commonly use FBX/OBJ for mesh workflows depending on the importer and asset type.
- Import via Asset Manager / 3D Importer, then inspect scale, pivot, normals, material assignments, and collision.
- Keep polygon count and texture dimensions appropriate for the target platform. Split large assets into sensible meshes. Confirm current Roblox importer limits and platform policies before publishing.
- OBJ material references and textures must travel together (MTL + image files). FBX export should embed or package textures correctly.

## End-to-end test checklist

- [ ] Start backend and verify `/health`.
- [ ] Login with `demo` / `demo123`; wrong password shows an error.
- [ ] Remember Account enabled: close/reopen app and verify session restoration; disabled: login screen returns.
- [ ] Change language to each of Indonesian, English, Korean, Japanese, Spanish, Chinese; verify all translated labels.
- [ ] LIVE OFF blocks connector attempt and generation.
- [ ] LIVE ON + invalid URL shows a connection error.
- [ ] LIVE ON + reachable MCP endpoint reports endpoint reachable (not full MCP-ready).
- [ ] Open workspace; generation without connection is blocked.
- [ ] Add valid `backend/models/demo_model.glb`; verify preview and download.
- [ ] Verify file appears in app external files/documents.
- [ ] Test on small Android screen, rotation, keyboard overlap, and slow network.
- [ ] Before release: replace demo auth, implement real MCP handshake and 3D worker, use HTTPS, sign release, and test on physical devices.

## Known starter limitations

- Register UI is not exposed; backend registration intentionally returns 501 until persistent secure account storage is implemented.
- Current connector is reachability-only, not a full MCP session.
- Generation endpoint serves a prebuilt GLB test artifact; it does not generate geometry from the prompt.
- Model download implementation currently handles GLB. Add a job/artifact manifest and separate download endpoints for FBX/OBJ and texture bundles.
