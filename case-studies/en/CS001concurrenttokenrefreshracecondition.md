# CS-001 — Concurrent Token Refresh Race Condition

**Category:** Security / Auth / Networking
**Difficulty:** Intermediate–Advanced
**Stack:** Flutter · Dart · Dio · JWT
**Date:** 2026-06-10
**Target Level:** Mid → Senior

📌 النسخة العربية: [اقرأ بالعربي](../ar/CS-001-concurrent-token-refresh-race-condition.md)

---

## Table of Contents

1. [The Problem](#1-the-problem)
2. [Why It Happens — JWT Fundamentals](#2-why-it-happens)
3. [Race Condition Timeline](#3-race-condition-timeline)
4. [Naive Implementation](#4-naive-implementation)
5. [What Goes Wrong](#5-what-goes-wrong)
6. [First Improvement — Completer Queue](#6-first-improvement)
7. [Senior Code Review](#7-senior-code-review)
8. [Production-Ready Solution](#8-production-ready-solution)
9. [AuthEventBus — Clean Layer Separation](#9-autheventbus)
10. [Common Mistakes](#10-common-mistakes)
11. [Interview Discussion](#11-interview-discussion)
12. [Comparison Table](#12-comparison-table)
13. [Key Takeaways](#13-key-takeaways)

---

## 1. The Problem

Assume the home screen issues five API requests simultaneously on load: restaurants, news, offers, doctors, and products. The access token has just expired. All five requests return `401 Unauthorized` at roughly the same time.

An uncoordinated interceptor will issue five concurrent refresh requests. Depending on the server's token rotation policy, each refresh invalidates the previous token. The result: a chain of failed retries, potentially ending in an unexpected logout.

> **The root cause is not token expiration. It is the lack of coordination under concurrency.**

---

## 2. Why It Happens

### JWT Auth Flow

When a user authenticates, the server issues two tokens:

```
POST /auth/login
  → Access Token   (short-lived: ~15 minutes)
  → Refresh Token  (long-lived: ~30 days)
```

The access token is attached to every request. When it expires, the server responds with `401`. The client exchanges the refresh token for a new access token, transparently to the user.

### Refresh Token Rotation

Most production servers implement **Refresh Token Rotation**: each time the refresh token is used, the server:
1. Issues a new refresh token.
2. **Immediately invalidates** the previous one.

This is a security measure against token theft. The side effect is that concurrent refresh requests cause the second and third to fail, because the first one already rotated the token.

### Root Cause Summary

| Factor | Description |
|--------|-------------|
| Token expiration | Expected behavior — not the bug |
| Concurrent 401s | Multiple requests fail simultaneously |
| No coordination | Each interceptor acts independently |
| Token rotation | Second refresh invalidates the first |
| Result | Random logouts, hard to reproduce |

---

## 3. Race Condition Timeline

```
Time (ms)   Request 1     Request 2     Request 3     Server
──────────────────────────────────────────────────────────────
t=0         ── API ──→
t=0                       ── API ──→
t=0                                     ── API ──→
t=100       ←── 401 ──
t=100                     ←── 401 ──
t=100                                   ←── 401 ──
t=101       ── refresh →                              accepts → issues token (v2)
t=101                     ── refresh →                accepts → invalidates v2, issues (v3)
t=101                                   ── refresh →  accepts → invalidates v3, issues (v4)
t=200       ←── token(v2)
t=200                     ←── token(v3)               ❌ v2 already invalidated
t=200                                   ←── token(v4) ❌ v3 already invalidated
t=201       retry with v2 ──→
            ←── 401 again                             ❌ v2 is invalid
            💥 infinite loop or spurious logout
```

---

## 4. Naive Implementation

The following implementation is intuitive on first pass. Each 401 triggers a refresh and a retry.

```dart
// Naive — reasonable in appearance
dio.interceptors.add(InterceptorsWrapper(
  onError: (error, handler) async {
    if (error.response?.statusCode == 401) {
      final refreshToken = await storage.read(key: 'refresh_token');
      if (refreshToken != null) {
        try {
          final refreshDio = Dio();
          final response = await refreshDio.post(
            '/auth/refresh',
            data: {'refreshToken': refreshToken},
          );
          final newToken = response.data['data']['token'];
          await storage.write(key: 'auth_token', value: newToken);

          // Mutates the original request object directly
          error.requestOptions.headers['Authorization'] = 'Bearer $newToken';
          final retryResponse = await dio.fetch(error.requestOptions);
          return handler.resolve(retryResponse);
        } catch (e) {
          await storage.delete(key: 'auth_token');
          await storage.delete(key: 'refresh_token');
          authEventBus.signalUnauthorized();
        }
      }
    }
    return handler.next(error);
  },
));
```

---

## 5. What Goes Wrong

### Issue 1: No Coordination — N Concurrent Refreshes

Every 401 independently triggers a refresh. With five simultaneous failures, the server receives five refresh requests. Given token rotation, all but the first will fail.

### Issue 2: Direct Mutation of `RequestOptions`

```dart
// Mutating a shared object — potential side effects on other requests
error.requestOptions.headers['Authorization'] = 'Bearer $newToken';
```

`RequestOptions` is a shared object. Mutating it directly can affect other in-flight requests referencing the same instance.

### Issue 3: No Retry Guard — Potential Infinite Loop

If the server returns `401` again after the refresh (e.g., the new token is already invalid), the interceptor will attempt another refresh, potentially cycling indefinitely:

```
401 → refresh → retry → 401 → refresh → ∞
```

### Issue 4: `Interceptor` Instead of `QueuedInterceptor`

The standard `Interceptor` does not queue concurrent `onError` invocations. Multiple calls enter simultaneously, defeating any locking logic.

---

## 6. First Improvement

The first improvement introduces a `Completer` to ensure only one refresh runs at a time:

```dart
// First Improvement — better, but incomplete
class AuthInterceptor extends Interceptor { // still not QueuedInterceptor
  bool _isRefreshing = false;
  Completer<void>? _completer;

  @override
  Future<void> onError(DioException err, ErrorInterceptorHandler handler) async {
    if (err.response?.statusCode != 401) return handler.next(err);
    if (err.requestOptions.path.contains('/auth/refresh')) return handler.next(err);

    try {
      if (!_isRefreshing) {
        _isRefreshing = true;
        _completer = Completer<void>();
        await _doRefresh();
        _completer!.complete();
      } else {
        await _completer!.future; // wait for the in-progress refresh
      }

      final newToken = await storage.read(key: 'auth_token');
      err.requestOptions.headers['Authorization'] = 'Bearer $newToken'; // still mutating
      final response = await dio.fetch(err.requestOptions);
      return handler.resolve(response);

    } catch (e) {
      // Missing: completeError — waiting requests hang indefinitely
      _isRefreshing = false;
      _completer = null;
      await _forceLogout();
      return handler.next(err);
    }
  }
}
```

**What improved:**
- ✅ Single refresh request regardless of concurrent 401s
- ✅ Refresh path excluded from interception

**What remains:**
- ❌ Still `extends Interceptor`, not `QueuedInterceptor`
- ❌ Missing `completeError` — waiting requests hang on failure
- ❌ No retry guard against infinite loops
- ❌ Still mutating `RequestOptions` directly

---

## 7. Senior Code Review

Five observations from reviewing the first improvement:

---

### Observation 1: Missing `completeError` — Most Critical

```dart
// Without completeError, waiting requests hang indefinitely on refresh failure
catch (e) {
  _isRefreshing = false;
  _completer = null;
  // All requests awaiting _completer!.future are now stuck
}

// Correct approach
catch (e) {
  _completer?.completeError(e); // propagate failure to all waiters
  rethrow;
} finally {
  _isRefreshing = false;
  _completer = null;
}
```

Without `completeError`, any request awaiting `_completer!.future` will never resolve if the refresh fails. The user sees a spinner that never disappears.

---

### Observation 2: Use `QueuedInterceptor`

```dart
class AuthInterceptor extends QueuedInterceptor // replaces Interceptor
```

`QueuedInterceptor` instructs Dio to serialize `onError` invocations. This reduces race conditions structurally rather than reactively.

---

### Observation 3: Retry Guard Against Infinite Loops

```dart
// If a retried request returns 401 again, abort
if (err.requestOptions.extra['retry'] == true) {
  await _forceLogout();
  return handler.next(err);
}

// Mark the retry
extra: {...err.requestOptions.extra, 'retry': true}
```

Prevents: `401 → refresh → retry → 401 → refresh → ∞`

---

### Observation 4: `copyWith` Instead of Mutation

```dart
final retryOptions = err.requestOptions.copyWith(
  headers: {
    ...err.requestOptions.headers,
    'Authorization': 'Bearer $newToken',
  },
  extra: {...err.requestOptions.extra, 'retry': true},
);
```

`copyWith` creates a new object in memory, avoiding unintended side effects on the original request.

---

### Observation 5: EventBus Over Direct `getIt` Access

Calling `getIt<AuthCubit>().logout()` from the network layer creates an architectural dependency: the data layer becomes aware of a specific UI component. This violates layer separation and complicates testing.

An `AuthEventBus` signals unauthorized state without the network layer knowing who handles it.

---

### How Senior Engineers Frame This Problem

Rather than asking "how do I refresh the token?", experienced engineers ask:

- What if five requests fail simultaneously?
- What if the refresh itself fails?
- What if the user is a guest with no token?
- What if the server returns 500 instead of 401?
- What if the retry returns 401 again?

Designing for these questions produces a resilient solution. Designing for the happy path produces the naive implementation.

---

## 8. Production-Ready Solution

The final solution applies five defensive layers:

| Layer | Mechanism | Purpose |
|-------|-----------|---------|
| 1 | `QueuedInterceptor` | Serialize error handler invocations |
| 2 | `Completer` | Single refresh, all others wait |
| 3 | `completeError` | Notify waiters on refresh failure |
| 4 | Retry Guard | Prevent infinite loops |
| 5 | `copyWith` | Immutable request modification |

```dart
import 'dart:async';
import 'package:dio/dio.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class AuthInterceptor extends QueuedInterceptor {
  AuthInterceptor({
    required Dio dio,
    required FlutterSecureStorage storage,
    required AuthEventBus authEventBus,
  })  : _dio = dio,
        _storage = storage,
        _authEventBus = authEventBus;

  final Dio _dio;
  final FlutterSecureStorage _storage;
  final AuthEventBus _authEventBus;

  bool _isRefreshing = false;
  Completer<void>? _completer;

  @override
  Future<void> onRequest(
    RequestOptions options,
    RequestInterceptorHandler handler,
  ) async {
    final token = await _storage.read(key: 'auth_token');
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }
    handler.next(options);
  }

  @override
  Future<void> onError(
    DioException err,
    ErrorInterceptorHandler handler,
  ) async {
    if (err.response?.statusCode != 401) return handler.next(err);

    // Prevent intercepting the refresh request itself
    if (err.requestOptions.path.contains('/auth/refresh')) {
      return handler.next(err);
    }

    // Layer 4: Retry guard — if we already refreshed and still got 401, abort
    if (err.requestOptions.extra['retry'] == true) {
      await _forceLogout();
      return handler.next(err);
    }

    try {
      if (!_isRefreshing) {
        // Layers 1 + 2: first to arrive — perform the refresh
        _isRefreshing = true;
        _completer = Completer<void>();
        await _doRefresh();
        _completer!.complete();
      } else {
        // Layer 2: refresh in progress — wait
        await _completer!.future;
      }

      // Layer 5: immutable retry options
      final newToken = await _storage.read(key: 'auth_token');
      final retryOptions = err.requestOptions.copyWith(
        headers: {
          ...err.requestOptions.headers,
          if (newToken != null) 'Authorization': 'Bearer $newToken',
        },
        extra: {...err.requestOptions.extra, 'retry': true},
      );

      final response = await _dio.fetch<dynamic>(retryOptions);
      return handler.resolve(response);

    } catch (e) {
      // Layer 3: propagate failure — do not leave waiters hanging
      _completer?.completeError(e);
      await _forceLogout();
      return handler.next(err);
    } finally {
      // Always runs — even on exception
      _isRefreshing = false;
      _completer = null;
    }
  }

  Future<void> _doRefresh() async {
    final refreshToken = await _storage.read(key: 'refresh_token');
    if (refreshToken == null) throw Exception('No refresh token');

    // Bare Dio instance — no interceptors, prevents recursive interception
    final refreshDio = Dio(BaseOptions(baseUrl: 'https://api.yourapp.com'));
    final response = await refreshDio.post<dynamic>(
      '/api/auth/refresh',
      data: {'refreshToken': refreshToken},
    );

    final data = (response.data as Map<String, dynamic>)['data'];
    final newToken = (data as Map<String, dynamic>)['token'] as String?;
    if (newToken == null) throw Exception('Token missing in refresh response');

    await _storage.write(key: 'auth_token', value: newToken);
  }

  Future<void> _forceLogout() async {
    await _storage.delete(key: 'auth_token');
    await _storage.delete(key: 'refresh_token');
    _authEventBus.signalUnauthorized();
  }
}
```

---

## 9. AuthEventBus

### The Problem

The network layer has no `BuildContext`. It cannot directly navigate to the login screen or trigger a UI state change.

### The Wrong Approach

```dart
// Couples the network layer to a specific UI component
getIt<AuthCubit>().logout();
```

### The Right Approach

```dart
@lazySingleton
class AuthEventBus {
  final _controller = StreamController<void>.broadcast();
  Stream<void> get onUnauthorized => _controller.stream;
  void signalUnauthorized() => _controller.add(null);
}

class AuthCubit extends Cubit<AuthState> {
  AuthCubit(this._authEventBus) : super(AuthInitial()) {
    _sub = _authEventBus.onUnauthorized.listen((_) {
      emit(AuthUnauthenticated());
    });
  }

  StreamSubscription<void>? _sub;

  @override
  Future<void> close() {
    _sub?.cancel();
    return super.close();
  }
}
```

### Trade-offs

| | EventBus | Direct `getIt` |
|--|---------|----------------|
| Layer separation | ✅ Network unaware of UI | ❌ Network depends on Cubit |
| Testability | ✅ Easily mocked | ❌ Requires getIt setup in tests |
| Flexibility | ✅ Any component can listen | ❌ Tied to AuthCubit |
| Debuggability | ⚠️ Listener not co-located | ✅ Explicit call chain |

Neither approach is universally correct. EventBus scales better in layered architectures. Direct access is simpler in smaller apps.

---

## 10. Common Mistakes

### Using the Same Dio Instance for Refresh

```dart
// The interceptor will intercept its own refresh request → loop
final response = await dio.post('/auth/refresh', ...);

// Correct: bare Dio instance without interceptors
final refreshDio = Dio(BaseOptions(baseUrl: baseUrl));
```

### Forgetting `completeError`

```dart
// Waiting requests hang forever on refresh failure
catch (e) {
  _isRefreshing = false;
}

// Correct: signal failure to all waiters
catch (e) {
  _completer?.completeError(e);
}
```

### Missing `finally` for Cleanup

```dart
// If an exception occurs before reset, _isRefreshing stays true forever
try {
  // ...
  _isRefreshing = false; // only runs on success
} catch (e) {
  _isRefreshing = false; // might be forgotten
}

// Correct: finally always executes
} finally {
  _isRefreshing = false;
  _completer = null;
}
```

### Standard `Interceptor` Instead of `QueuedInterceptor`

```dart
// Concurrent onError calls enter simultaneously — locking logic is unreliable
class AuthInterceptor extends Interceptor { ... }

// Dio serializes onError invocations automatically
class AuthInterceptor extends QueuedInterceptor { ... }
```

### Storing Tokens in `SharedPreferences`

```dart
// SharedPreferences is unencrypted — readable on rooted devices
SharedPreferences.setString('token', token);

// Secure Storage uses Keychain (iOS) / Keystore (Android)
await storage.write(key: 'auth_token', value: token);
```

---

## 11. Interview Discussion

**Q: Why use refresh tokens at all? Why not issue long-lived access tokens?**

A stolen long-lived access token grants persistent access until it expires or is manually revoked. Short-lived access tokens bound the exposure window. The refresh token lives in secure storage and is only transmitted to the auth endpoint.

---

**Q: Why `Completer` instead of a `Mutex` or the `synchronized` package?**

`Completer` is a Dart primitive — no external dependency. For more complex scenarios or if the app requires strict mutual exclusion across multiple async operations, the `synchronized` package provides a cleaner abstraction. The choice depends on the complexity of the locking requirements.

---

**Q: Does `QueuedInterceptor` alone solve the problem?**

No. `QueuedInterceptor` serializes interceptor invocations, but each invocation would still independently attempt a refresh without the `Completer`. Both mechanisms are needed: `QueuedInterceptor` reduces concurrency at the Dio level; `Completer` enforces a single refresh at the application level.

---

**Q: What is the trade-off of `QueuedInterceptor`?**

Error handling becomes sequential. In high-throughput scenarios, recovery from a burst of 401s takes longer than it would with a parallel strategy. In practice, the additional latency is negligible for most applications.

---

**Q: How do you handle guest users?**

```dart
@override
Future<void> onRequest(RequestOptions options, ...) async {
  final token = await _storage.read(key: 'auth_token');
  if (token != null) {
    options.headers['Authorization'] = 'Bearer $token';
  }
  // Guest requests proceed without an Authorization header
  handler.next(options);
}
```

---

**Q: What are further improvements beyond this solution?**

- Abstract token management behind a `TokenManager` interface for easier testing and substitution.
- Add exponential backoff for the refresh request itself.
- Handle network errors distinctly from auth errors (no point refreshing on a 503).
- Consider proactive token refresh (refresh before expiry) to avoid the 401 entirely.

---

## 12. Comparison Table

| Criterion | Naive | First Improvement | Production Ready |
|-----------|-------|-------------------|-----------------|
| Concurrent 401s | ❌ N refreshes | ✅ 1 refresh | ✅ 1 refresh |
| Waiters on refresh failure | ❌ Hang forever | ❌ Hang forever | ✅ `completeError` |
| Infinite retry loop | ❌ Possible | ❌ Possible | ✅ Retry guard |
| Object mutation | ❌ | ❌ | ✅ `copyWith` |
| Race conditions | ❌ High | ⚠️ Reduced | ✅ `QueuedInterceptor` |
| Layer separation | ❌ | ✅ EventBus | ✅ EventBus |
| Cleanup on exception | ❌ | ⚠️ Partial | ✅ `finally` |

---

## 13. Key Takeaways

1. **`QueuedInterceptor`** — Always extend it for auth interceptors. Dio serializes `onError` calls automatically.
2. **`Completer<void>`** — Dart's primitive for "wait until one operation finishes, then proceed." Exactly the right tool here.
3. **`completeError(e)` in catch** — The most commonly forgotten detail. Without it, waiting requests hang indefinitely.
4. **Retry guard** — `extra['retry'] = true` breaks the cycle: `401 → refresh → retry → 401 → ∞`.
5. **`copyWith` over mutation** — Never mutate objects you did not create. Produce a new instance.
6. **Bare Dio for refresh** — Prevents the interceptor from intercepting itself.
7. **AuthEventBus** — Decouples the network layer from UI state management.
8. **`finally` for cleanup** — State reset must execute regardless of success or failure.
9. **Code review compounds quality** — The first improvement solved 80% of the problem. Review pushed it to 100%.
10. **Designing for failure** — Production-ready code handles what goes wrong, not just what goes right.

---

> **Remember:**
>
> Token expiration is not the problem.
>
> Concurrency is the problem.

---

## References

- [Dio — QueuedInterceptor](https://pub.dev/packages/dio)
- [Dart — Completer class](https://api.dart.dev/stable/dart-async/Completer-class.html)
- [JWT Best Practices — RFC 8725](https://datatracker.ietf.org/doc/html/rfc8725)
- [Flutter Secure Storage](https://pub.dev/packages/flutter_secure_storage)
