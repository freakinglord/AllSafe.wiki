# AllSafe

Flutter password manager that hides AES-256-GCM encrypted account data inside PNG images using LSB steganography.

## Architecture

- **State**: `lib/state/safe_state.dart` — single `SafeState extends ChangeNotifier`, provided via `provider`. Statuses: `locked → unlocking → unlocked`.
- **Screens**: `HomeScreen → UnlockScreen → AccountListScreen`
  - `HomeScreen`: entry point; two actions: open existing safe / create new safe
  - `UnlockScreen`: password entry for both modes (`UnlockMode.open` / `UnlockMode.create`)
  - `AccountListScreen`: CRUD accounts when unlocked; triggers save
- **Services** (pure static classes, no instantiation):
  - `SteganographyService` (`lib/services/steganography_service.dart`) — LSB embed/extract in PNG. 9-byte header: `STEG` magic (4 bytes) + version (1 byte) + payload length (4 bytes big-endian). 1 bit per R/G/B channel = 3 bits/pixel. Throws `SteganographyException` on bad input or missing safe.
  - `CryptoService` (`lib/services/crypto_service.dart`) — AES-256-GCM. Throws `WrongPasswordException` on bad password.
- **Models**: `lib/models/account.dart` — `Account` with `id`, `name`, `username`, `password`, `url`, `notes`; `copyWith`, `fromJson`/`toJson`, `Account.create()` for new instances.

## Key flows

**Open safe**: `HomeScreen._pick(open)` → file picker (PNG) → `UnlockScreen` → `SafeState.openSafe()` (extract → decrypt → parse JSON accounts)

**Create safe**: `HomeScreen._pick(create)` → file picker (PNG) → `UnlockScreen` → `SafeState.createSafe()` (stores bytes + password in memory, no embed yet; `isDirty = true`) → `AccountListScreen` → save triggers `SafeState.saveToPath(path)` (encrypt → embed → write file)

**Save**: `SafeState.saveToPath(path)` — serialises accounts to JSON, encrypts, embeds into stored cover image bytes, writes to disk.

## Platform notes

- iOS: `platform :ios, '12.0'` in `ios/Podfile`; uses `path_provider` for Documents dir write-back (file picker returns a temp path on iOS, not a writable path)
- File picker: `file_picker` package, PNG only (`allowedExtensions: ['png']`)

## Tests

Pure Dart unit tests only — no Flutter widget tests. Test files:
- `test/crypto_test.dart`
- `test/stego_test.dart`
- `test/safe_state_test.dart`
- `test/account_test.dart`
