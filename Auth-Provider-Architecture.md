## Component Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│                     RootLayout (_layout.tsx)                │
│                                                             │
│  ┌────────────────────────────────────────────────────────┐ │
│  │              AuthProvider (auth-provider.tsx)          │ │
│  │  • QueryClientProvider (React Query)                   │ │
│  │  • AuthStateProvider (Auth Context)                    │ │
│  │  • Navigation Protection                               │ │
│  │                                                        │ │
│  │  ┌──────────────────────────────────────────────────┐  │ │
│  │  │           DeveloperModeProvider                  │  │ │
│  │  │                                                  │  │ │
│  │  │  ┌────────────────────────────────────────────┐  │  │ │
│  │  │  │         ThemeProvider                      │  │  │ │
│  │  │  │                                            │  │  │ │
│  │  │  │  ┌──────────────────────────────────────┐  │  │  │ │
│  │  │  │  │     Expo Router Stack                │  │  │  │ │
│  │  │  │  │                                      │  │  │  │ │
│  │  │  │  │  • (tabs) - Protected Routes         │  │  │  │ │
│  │  │  │  │    - index.tsx (Home)                │  │  │  │ │
│  │  │  │  │    - dashboard.tsx                   │  │  │  │ │
│  │  │  │  │    - more.tsx                        │  │  │  │ │
│  │  │  │  │                                      │  │  │  │ │
│  │  │  │  │  • auth - Public Routes              │  │  │  │ │
│  │  │  │  │    - welcome.tsx                     │  │  │  │ │
│  │  │  │  │    - sign-in.tsx                     │  │  │  │ │
│  │  │  │  │    - sign-up.tsx                     │  │  │  │ │
│  │  │  │  │    - verify-email.tsx                │  │  │  │ │
│  │  │  │  └──────────────────────────────────────┘  │  │  │ │
│  │  │  └────────────────────────────────────────────┘  │  │ │
│  │  └──────────────────────────────────────────────────┘  │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## Data Flow

```
┌─────────────────┐
│  better-auth    │  Manages sessions & tokens
│   (Server)      │  Stored in SecureStore
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  authClient     │  Better-auth React client
│ (auth-client.ts)│  • signIn.email()
└────────┬────────┘  • signUp.email()
         │           • signOut()
         │           • useSession()
         ▼
┌─────────────────┐
│  AuthProvider   │  Wraps app with context
│ (auth-provider) │  • QueryClient setup
└────────┬────────┘  • Navigation protection
         │
         ▼
┌─────────────────┐
│   useAuth()     │  Hook for components
│ (useAuth.tsx)   │  • isAuthenticated
└─────────────────┘  • isLoading
                     • user
```

## Authentication Flow

### Sign In Flow

```
┌──────────────┐
│   User       │
│  enters      │
│  credentials │
└──────┬───────┘
       │
       ▼
┌──────────────────────────┐
│  authClient.signIn.email │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│  better-auth server      │
│  validates credentials   │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│  Session created         │
│  Token stored in         │
│  SecureStore             │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│  AuthProvider detects    │
│  session via useSession  │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│  Navigate to /(tabs)     │
└──────────────────────────┘
```

### Sign Out Flow

```
┌──────────────┐
│   User       │
│  clicks      │
│  sign out    │
└──────┬───────┘
       │
       ▼
┌──────────────────────────┐
│  authClient.signOut()    │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│  better-auth server      │
│  invalidates session     │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│  Token removed from      │
│  SecureStore             │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│  AuthProvider detects    │
│  no session              │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│  Auto redirect to        │
│  /auth/welcome           │
└──────────────────────────┘
```

## Navigation Protection

### Protected Route Access (Unauthenticated)

```
User tries to access /(tabs)/*
         │
         ▼
AuthProvider checks isAuthenticated
         │
         ▼
    isAuthenticated = false
         │
         ▼
Redirect to /auth/welcome
```

### Auth Route Access (Authenticated)

```
User tries to access /auth/*
         │
         ▼
AuthProvider checks isAuthenticated
         │
         ▼
    isAuthenticated = true
         │
         ▼
Redirect to /(tabs)
```

## State Management

```
┌─────────────────────────────────────────────────┐
│          React Query (via AuthProvider)         │
│  • Manages server state                         │
│  • Caches session data                          │
│  • Auto-refetches on window focus               │
│  • Retry logic for failed requests              │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│         Auth Context (via AuthProvider)         │
│  • isAuthenticated                              │
│  • isLoading                                    │
│  • user                                         │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│              useAuth() Hook                     │
│  Provides auth state to components              │
└─────────────────────────────────────────────────┘
```

## Security Features

```
┌─────────────────────────────────────────────────┐
│                 Security Layer                  │
├─────────────────────────────────────────────────┤
│  [X] Tokens stored in SecureStore (encrypted)   │
│  [X] Automatic token refresh                    │
│  [X] Session expiration handling                │
│  [X] HTTPS communication only                   │
│  [X] CSRF protection                            │
│  [X] Email verification required                │
└─────────────────────────────────────────────────┘
```

## Error Handling

```
┌─────────────────────────────────────────────────┐
│               Error Boundaries                  │
├─────────────────────────────────────────────────┤
│  • Network errors → Retry with backoff          │
│  • 401 Unauthorized → Redirect to sign in       │
│  • 403 Forbidden → Show error message           │
│  • 404 Not Found → No retry                     │
│  • 500 Server Error → No retry                  │
│  • Email not verified → Redirect to verify      │
└─────────────────────────────────────────────────┘
```

## React Query Configuration

```
┌─────────────────────────────────────────────────┐
│             QueryClient Settings                │
├─────────────────────────────────────────────────┤
│  • staleTime: 5 minutes                         │
│  • gcTime (cacheTime): 30 minutes               │
│  • retry: Smart retry (skip 4xx, 5xx codes)     │
│  • refetchOnWindowFocus: true                   │
│  • refetchOnReconnect: true                     │
└─────────────────────────────────────────────────┘
```

## File Structure

```
mobile/
├── app/
│   ├── _layout.tsx                    ← Wraps with AuthProvider
│   ├── (tabs)/
│   │   ├── index.tsx                 ← Uses useAuth()
│   │   ├── dashboard.tsx             ← Protected
│   │   └── more.tsx                  ← Uses useAuth() + signOut
│   └── auth/
│       ├── sign-in.tsx               ← Uses authClient
│       ├── sign-up.tsx               ← Uses authClient
│       └── verify-email.tsx          ← Uses authClient
├── providers/
│   ├── auth-provider.tsx             ← Main provider
│   └── index.tsx                     ← Exports
├── hooks/
│   └── useAuth.tsx                   ← Auth hook
├── types/
│   └── auth.d.ts                     ← Type definitions
└── lib/
    └── auth-client.ts                ← Better-auth client
```
