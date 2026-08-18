# Customization

## Changing the color scheme

Colors are defined as six constants at the top of `_buildLightTheme()` and `_buildDarkTheme()` in `lib/main.dart`. Changing them updates every AppBar, button, input, FAB, dialog, snackbar, and list tile automatically.

**Light theme**
```dart
const blue = Color(0xFF2B4D8C);    // primary — buttons, focus rings, icons
const bg = Color(0xFFF0F0F0);      // scaffold background
const surface = Color(0xFFFFFFFF); // cards, input fill
const border = Color(0xFFDDDDDD);  // borders and dividers
const textPrimary = Color(0xFF0D0D0D);
const textMuted = Color(0xFF666666);
```

**Dark theme**
```dart
const blue = Color(0xFF4A79C4);    // AllSafe blue
const bg = Color(0xFF0D1117);      // dark navy
const surface = Color(0xFF161C24); // card surfaces
const border = Color(0xFF20293A);  // dividers / borders
const textPrimary = Color(0xFFE8EEF6);
const textMuted = Color(0xFF6B7A8D);
```

Two additional colors are hardcoded outside those blocks:

| Color | Hex | Location |
|---|---|---|
| Error / delete red | `0xFFFF453A` | `main.dart` error borders, delete button in `account_detail_screen.dart` |
| Unsaved-changes dot | `0xFFFF8800` | `account_list_screen.dart` dirty indicator |
