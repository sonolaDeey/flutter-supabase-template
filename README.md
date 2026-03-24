# Flutter + Supabase Template

A production-ready Flutter starter with Supabase auth and database pre-wired.

## What's included

- **Flutter 3.x** (Dart 3, Material 3)
- **Supabase Auth** — email/password sign-up, sign-in, sign-out
- **`AuthService`** — clean wrapper around all auth operations
- **GoRouter navigation** — route guards redirect unauthenticated users to login
- **flutter_dotenv** — `.env`-based config (no hardcoded keys)
- **CI workflow** (GitHub Actions) — analyze and test

## Getting started

### 1. Clone the template

```bash
gh repo clone sonolaDeey/flutter-supabase-template my_app
cd my_app
flutter pub get
```

### 2. Create a Supabase project

Go to [supabase.com](https://supabase.com) → New project.

### 3. Configure environment variables

```bash
cp .env.example .env
```

Fill in your values from the Supabase dashboard (Settings → API):

```env
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_ANON_KEY=your_anon_key
```

### 4. Run

```bash
flutter run
```

## Project structure

```
lib/
├── config/
│   └── supabase_config.dart   # Reads from .env
├── screens/
│   ├── login_screen.dart
│   ├── signup_screen.dart
│   └── home_screen.dart       # Protected (requires auth)
├── services/
│   └── auth_service.dart      # signIn / signUp / signOut / resetPassword
└── main.dart                  # App entry, Supabase init, GoRouter setup
```

## Querying your database

```dart
final data = await Supabase.instance.client
    .from('your_table')
    .select();
```

## Calling the auth service

```dart
final authService = AuthService();

// Sign in
await authService.signIn(email: email, password: password);

// Sign out
await authService.signOut();

// Get current user
final user = authService.currentUser;

// Listen to auth state changes
authService.authStateChanges.listen((state) { ... });
```

## Deploying

- **Android**: `flutter build apk --release`
- **iOS**: `flutter build ipa`
- **Web**: `flutter build web`
