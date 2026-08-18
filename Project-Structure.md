# Project Structure

```
lib/
├── main.dart                      # App entry point, light + dark themes
├── models/
│   └── account.dart               # Account and Safe data models
├── services/
│   ├── crypto_service.dart        # AES-256-GCM + PBKDF2
│   ├── steganography_service.dart # LSB embed / extract
│   └── safe_service.dart          # Orchestration (load / save safe)
├── state/
│   └── safe_state.dart            # ChangeNotifier state management
├── widgets/
│   └── password_field.dart        # Reusable show/hide password field
└── screens/
    ├── home_screen.dart            # Open or create safe
    ├── unlock_screen.dart          # Password entry + key derivation
    ├── account_list_screen.dart    # Searchable account list
    ├── account_detail_screen.dart  # View, copy, reveal, edit, delete
    └── add_edit_account_screen.dart
```
