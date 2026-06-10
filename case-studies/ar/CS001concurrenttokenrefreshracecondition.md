# CS-001 — الـ Concurrent Token Refresh Race Condition

**التصنيف:** Security / Auth / Networking
**الصعوبة:** متوسط–متقدم
**التقنية:** Flutter · Dart · Dio · JWT
**التاريخ:** 2026-06-10
**المستوى المستهدف:** Mid → Senior

📌 English Version: [Read in English](../en/CS-001-concurrent-token-refresh-race-condition.md)

---

## الفهرس

1. [المشكلة بالبسيط](#1-المشكلة-بالبسيط)
2. [ليه بتحصل؟ — JWT والـ 401](#2-ليه-بتحصل)
3. [Timeline المشكلة](#3-timeline-المشكلة)
4. [التنفيذ المبسط — الكود الساذج](#4-التنفيذ-المبسط)
5. [المشاكل الحقيقية في الكود الساذج](#5-المشاكل-الحقيقية)
6. [التحسين الأول — Completer Queue](#6-التحسين-الأول)
7. [مراجعة السينيور — ملاحظات عملية](#7-مراجعة-السينيور)
8. [الحل الجاهز للـ Production](#8-الحل-الجاهز-للـ-production)
9. [الـ AuthEventBus — Logout عالمي نظيف](#9-الـ-autheventbus)
10. [أخطاء شائعة](#10-أخطاء-شائعة)
11. [أسئلة المقابلة](#11-أسئلة-المقابلة)
12. [المقارنة النهائية](#12-المقارنة-النهائية)
13. [Takeaways](#13-takeaways)

---

## 1. المشكلة بالبسيط

تخيل إن المستخدم فتح التطبيق، والشاشة الرئيسية في نفس الوقت بتطلب **5 APIs مرة واحدة** — المطاعم، الأخبار، العروض، الأطباء، المنتجات.

الـ Access Token منتهي. كل الـ 5 رجعوا `401 Unauthorized`.

**الكود العادي هيعمل إيه؟**
هيبعت **5 طلبات Refresh Token في نفس الوقت** — كل واحد بيجيب token جديد — بعضهم هيفشل لأن الـ token اللي جاب منه التاني اتبطل — المستخدم يتعمله logout وهو مش عارف ليه.

> **المشكلة مش في انتهاء الـ Token. المشكلة في الـ Concurrency.**

---

## 2. ليه بتحصل؟

### الـ JWT ببساطة

لما المستخدم يعمل Login، السيرفر بيديه نوعين من الـ Tokens:

```
Login ──→ Access Token  (قصير الأجل: 15 دقيقة)
      └──→ Refresh Token (طويل الأجل: 30 يوم)
```

- الـ **Access Token** بيتبعت مع كل request.
- لما بينتهي، السيرفر بيرد بـ `401`.
- التطبيق بيستخدم الـ **Refresh Token** يجيب Access Token جديد، من غير ما المستخدم يحس بحاجة.

### ليه السيرفر بيبطل الـ Refresh Token بعد أول استخدام؟

ده security feature اسمه **Refresh Token Rotation**. كل ما استخدمت الـ Refresh Token، السيرفر:
1. يديك Refresh Token جديد.
2. **يبطل** الـ Refresh Token القديم فوراً.

ده بيمنع إن لو حد سرق الـ Refresh Token القديم يقدر يستخدمه.

المشكلة: لو بعتت 3 refresh requests في نفس الوقت، كل واحد بيبطل اللي قبله — وبالتالي التانية والتالتة هتفشلوا.

### ملخص

> **السبب الجذري:** مفيش تنسيق بين الـ requests — كل واحد بيتصرف على إنه الوحيد في الدنيا.

---

## 3. Timeline المشكلة

```
الوقت (ms)  Request 1    Request 2    Request 3    السيرفر
─────────────────────────────────────────────────────────
t=0         ──── API ──→
t=0                      ──── API ──→
t=0                                   ──── API ──→
t=100       ←── 401 ───
t=100                    ←── 401 ───
t=100                                 ←── 401 ───
t=101       ── refresh →                             يقبل، يعمل token (v2)
t=101                    ── refresh →                يقبل، يبطل v2، يعمل (v3)
t=101                                 ── refresh →   يقبل، يبطل v3، يعمل (v4)
t=200       ←── token(v2)
t=200                    ←── token(v3)               ❌ v2 اتبطل!
t=200                                 ←── token(v4)  ❌ v3 اتبطل!
t=201       retry بـ v2 ──→
            ←── 401 تاني!                            ❌ v2 بطل!
            💥 infinite loop أو logout مفاجئ
```

---

## 4. التنفيذ المبسط

ده الكود اللي ممكن أي حد يكتبه أول مرة، وهو منطقي تماماً في ظاهره:

```dart
// التنفيذ المبسط — منطقي في ظاهره
dio.interceptors.add(InterceptorsWrapper(
  onError: (error, handler) async {
    if (error.response?.statusCode == 401) {
      final refreshToken = await storage.read(key: 'refresh_token');
      if (refreshToken != null) {
        try {
          final refreshDio = Dio();
          final response = await refreshDio.post('/auth/refresh',
              data: {'refreshToken': refreshToken});
          final newToken = response.data['data']['token'];
          await storage.write(key: 'auth_token', value: newToken);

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

للوهلة الأولى يبدو تمام. بس فيه 4 مشاكل خطيرة.

---

## 5. المشاكل الحقيقية

### المشكلة 1: كل 401 بيعمل Refresh مستقل

مفيش تنسيق. 5 requests = 5 refresh calls في نفس الوقت. وكما شفنا في الـ Timeline، ده بيودي لـ token chaos.

### المشكلة 2: تعديل مباشر على الـ RequestOptions

```dart
// ❌ غلط — بتعدل على object مش بتاعك
error.requestOptions.headers['Authorization'] = 'Bearer $newToken';
```

الـ `requestOptions` ده object مشترك. لو عدّلت عليه، ممكن يأثر على requests تانية بتشاور على نفس الـ object.

### المشكلة 3: ممكن Infinite Loop

لو الـ API رجع `401` تاني بعد الـ refresh، هيدخل في loop: `401 → refresh → retry → 401 → refresh → ∞`

### المشكلة 4: `extends Interceptor` مش `QueuedInterceptor`

الـ `Interceptor` العادي مبيعملش queue. لو جم عليه concurrent calls، كلهم هيدخلوا في نفس الوقت.

### ملخص

| المشكلة | التأثير |
|---------|---------|
| مفيش coordination | N refresh requests = token chaos |
| Mutation على RequestOptions | side effects غير متوقعة |
| مفيش retry guard | infinite loop ممكن |
| Interceptor عادي | race condition مستمرة |

---

## 6. التحسين الأول

بعد ما اتشافت المشاكل، الحل الأول كان إضافة **Completer Queue**:

```dart
// التحسين الأول — أحسن، بس لسه ناقص
class AuthInterceptor extends Interceptor { // ← لسه Interceptor عادي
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
        _completer!.complete();   // أخبر المنتظرين: خلصنا
      } else {
        await _completer!.future; // انتظر لحد ما الأول يخلص
      }

      final newToken = await storage.read(key: 'auth_token');
      err.requestOptions.headers['Authorization'] = 'Bearer $newToken'; // ← لسه mutation
      final response = await dio.fetch(err.requestOptions);
      return handler.resolve(response);

    } catch (e) {
      // ❌ المشكلة: مش بيعمل completeError
      _isRefreshing = false;
      _completer = null;
      await _forceLogout();
      return handler.next(err);
    }
  }
}
```

**التحسينات:**
- ✅ Completer queue — refresh request واحد بس يتبعت
- ✅ تجنب loop على `/auth/refresh`

**اللي لسه ناقص:**
- ❌ `extends Interceptor` مش `QueuedInterceptor`
- ❌ `completeError` ناقصة في الـ catch — الـ requests المنتظرة هتفضل معلقة للأبد لو الـ refresh فشل
- ❌ مفيش retry guard
- ❌ Mutation على الـ RequestOptions لسه موجودة

---

## 7. مراجعة السينيور

بعد مراجعة التحسين الأول، اتعملت 5 ملاحظات جوهرية:

---

### الملاحظة 1: `completeError` ناقصة — الأخطر

```dart
// ❌ الـ requests المنتظرة تفضل معلقة للأبد لو الـ refresh فشل
catch (e) {
  _isRefreshing = false;
  _completer = null;
}

// ✅ الصح
catch (e) {
  _completer?.completeError(e); // أخبر المنتظرين: فيه مشكلة
  rethrow;
} finally {
  _isRefreshing = false;
  _completer = null;
}
```

بدون `completeError`، الـ requests اللي واقفة عند `await _completer!.future` هتفضل معلقة للأبد. المستخدم هيشوف loading مش هيروح أبداً.

---

### الملاحظة 2: استخدم `QueuedInterceptor`

```dart
class AuthInterceptor extends QueuedInterceptor // بدل Interceptor
```

الـ `QueuedInterceptor` بيخلي Dio يعمل queue تلقائي للـ `onError` calls — بيقلل الـ race conditions من الجذر، مش بس يحاول يتعامل معاها بعد ما تحصل.

---

### الملاحظة 3: Retry Guard ضد الـ Infinite Loop

```dart
// لو الـ API رجع 401 تاني بعد الـ refresh، استسلم
if (err.requestOptions.extra['retry'] == true) {
  await _forceLogout();
  return handler.next(err);
}

// وفي الـ retry، ضيف العلامة
extra: {...err.requestOptions.extra, 'retry': true}
```

بيمنع: `401 → refresh → retry → 401 → refresh → ∞`

---

### الملاحظة 4: `copyWith` بدل Mutation

```dart
// ✅ اعمل نسخة جديدة بدل ما تعدّل الأصل
final retryOptions = err.requestOptions.copyWith(
  headers: {
    ...err.requestOptions.headers,
    'Authorization': 'Bearer $newToken',
  },
  extra: {...err.requestOptions.extra, 'retry': true},
);
```

الـ `copyWith` بيعمل object جديد تماماً في الميموري. ده بيمنع الـ side effects على الـ requests التانية.

---

### الملاحظة 5: EventBus أفضل من `getIt<AuthCubit>()` مباشرة

لو استدعيت `getIt<AuthCubit>().logout()` من جوه الـ Network Layer، بتكسر مبدأ **فصل الـ Layers**. الـ Network Layer مفروض مش تعرف حاجة عن الـ UI.

الـ EventBus بيخلي Network تقول "حصلت مشكلة" من غير ما تعرف مين هيتعامل معاها.

---

### كيف السينيور بيفكر في المشكلة دي؟

بدل ما يسأل: "إزاي أعمل refresh للـ token؟"

السينيور بيسأل:
- ماذا لو فشلت 5 requests في نفس الوقت؟
- ماذا لو فشل الـ refresh نفسه؟
- ماذا لو المستخدم Guest ومعهوش token؟
- ماذا لو السيرفر رجع 500 مش 401؟
- ماذا لو الـ retry نفسه رجع 401 تاني؟

ده الفرق الجوهري في طريقة التفكير.

---

## 8. الحل الجاهز للـ Production

بعد تطبيق كل الملاحظات، الحل النهائي مبني على **5 طبقات دفاع**:

| الطبقة | الأداة | الوظيفة |
|--------|--------|---------|
| 1 | `QueuedInterceptor` | queue تلقائي للـ error handlers |
| 2 | `Completer` | refresh واحد بس، الباقي ينتظر |
| 3 | `completeError` | يُخبر المنتظرين لو الـ refresh فشل |
| 4 | Retry Guard | يمنع الـ infinite loop |
| 5 | `copyWith` | لا تعديل على الـ objects الأصلية |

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
    // تجاهل أي error مش 401
    if (err.response?.statusCode != 401) return handler.next(err);

    // تجاهل لو الـ request نفسه كان Refresh — منع الـ loop
    if (err.requestOptions.path.contains('/auth/refresh')) {
      return handler.next(err);
    }

    // الطبقة 4: Retry Guard — لو جربنا refresh قبل كده وفشل، استسلم
    if (err.requestOptions.extra['retry'] == true) {
      await _forceLogout();
      return handler.next(err);
    }

    try {
      if (!_isRefreshing) {
        // الطبقات 1 + 2: أنا أول من وصل، ابدأ الـ refresh
        _isRefreshing = true;
        _completer = Completer<void>();
        await _doRefresh();
        _completer!.complete(); // أخبر المنتظرين: خلصنا
      } else {
        // الطبقة 2: في refresh شغال، انتظر
        await _completer!.future;
      }

      // بعد الـ refresh — الطبقة 5: copyWith بدل mutation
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
      // الطبقة 3: أخبر المنتظرين إن فيه فشل — مش تسيبهم معلقين
      _completer?.completeError(e);
      await _forceLogout();
      return handler.next(err);
    } finally {
      // cleanup دايماً بيحصل سواء نجح أو فشل
      _isRefreshing = false;
      _completer = null;
    }
  }

  Future<void> _doRefresh() async {
    final refreshToken = await _storage.read(key: 'refresh_token');
    if (refreshToken == null) throw Exception('No refresh token');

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

## 9. الـ AuthEventBus

### المشكلة

الـ Network Layer مش عندها `BuildContext` — إزاي تقول للـ UI "اعمل logout"؟

### الحل الغلط

```dart
// ❌ الـ Network Layer بقت عارفة بـ UI — كسر لفصل الـ Layers
getIt<AuthCubit>().logout();
```

### الحل الصح

```dart
// ✅ EventBus — الـ Network تصرخ، ومن يهمه الأمر يسمع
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

### المقارنة

| | EventBus | getIt مباشر |
|--|---------|------------|
| فصل الـ Layers | ✅ Network مش عارفة بـ UI | ❌ Network تعتمد على Cubit |
| Testing | ✅ سهل عمل Mock | ❌ محتاج getIt في كل test |
| مرونة | ✅ أي حاجة تسمع على الـ Stream | ❌ مقيد بـ AuthCubit بس |
| Debugging | ✅ واضح — كل listener معروف | ✅ مباشر أكثر |

> **Trade-off:** الـ EventBus أنظف في الـ Architecture، لكن الـ debugging أحياناً بيكون أصعب لأن الـ listener مش واضح في نفس المكان. كل approach وله وقته حسب حجم الـ app.

---

## 10. أخطاء شائعة

### 1. استخدام نفس Dio instance للـ Refresh

```dart
// ❌ هيدخل في loop — الـ interceptor هيعترض الـ refresh request نفسه
final response = await dio.post('/auth/refresh', ...);

// ✅ Dio منفصل بدون interceptors
final refreshDio = Dio(BaseOptions(baseUrl: baseUrl));
```

### 2. نسيان `completeError`

```dart
// ❌ الـ requests المنتظرة تفضل معلقة للأبد
catch (e) {
  _isRefreshing = false;
}

// ✅ أخبرهم إن فيه فشل
catch (e) {
  _completer?.completeError(e);
}
```

### 3. مفيش `finally` للـ Cleanup

```dart
// ❌ لو حصل exception، _isRefreshing هيفضل true للأبد
try {
  // ...
  _isRefreshing = false;
  _completer = null;
} catch (e) {
  _isRefreshing = false; // ممكن ينساه
  _completer = null;
}

// ✅ finally دايماً بيتنفذ
} finally {
  _isRefreshing = false;
  _completer = null;
}
```

### 4. بناء الـ Interceptor بـ `extends Interceptor` العادي

```dart
// ❌ مش بيعمل queue — concurrent calls بتدخل كلها
class AuthInterceptor extends Interceptor { ... }

// ✅ بيعمل queue تلقائي
class AuthInterceptor extends QueuedInterceptor { ... }
```

### 5. حفظ الـ Token في SharedPreferences

```dart
// ❌ SharedPreferences مش مشفرة
SharedPreferences.setString('token', token);

// ✅ Secure Storage مشفرة في الـ Keychain / Keystore
await storage.write(key: 'auth_token', value: token);
```

---

## 11. أسئلة المقابلة

> الأسئلة دي شايفاها كتير في مقابلات Mid → Senior Flutter

**س: ليه بنستخدم Refresh Tokens أصلاً؟ ما نخليش الـ Access Token بيعيش طويل؟**

لو سُرق الـ Access Token، المهاجم يقدر يستخدمه للمدة كلها. الـ Access Token القصير بيحد الضرر. الـ Refresh Token موجود في مكان أكثر أماناً (Secure Storage).

---

**س: ليه استخدمت `Completer` مش `Mutex` أو `synchronized` package؟**

`Completer` أداة Dart أصلية — مش محتاج تضيف dependency. بس لو الـ app كبير ومحتاج thread-safety أقوى، `synchronized` package خيار أفضل.

---

**س: ليه `QueuedInterceptor` مش بيحل المشكلة لوحده؟**

الـ `QueuedInterceptor` بيعمل queue للـ Interceptor calls، لكن مبيمنعش إن كل call تبدأ refresh خاص بيها. محتاج الـ `Completer` عشان تقول "refresh واحد بس، الباقي ينتظر".

---

**س: إيه الـ Trade-off في استخدام `QueuedInterceptor`؟**

الـ requests بتبقى sequential في الـ error handling — ممكن يبطّئ الـ recovery. لو الـ app عنده requests كتير جداً والـ Latency مهمة، ممكن تفكر في حلول أكثر تعقيداً. في معظم الحالات العملية، الفرق مش محسوس.

---

**س: إزاي تتعامل مع Guest Users؟**

```dart
@override
Future<void> onRequest(RequestOptions options, ...) async {
  final token = await _storage.read(key: 'auth_token');
  if (token != null) {
    options.headers['Authorization'] = 'Bearer $token';
  }
  // لو مفيش token، ابعت الـ request من غير Authorization header
  handler.next(options);
}
```

---

## 12. المقارنة النهائية

| المعيار | التنفيذ المبسط | التحسين الأول | الحل الجاهز للـ Production |
|---------|--------------|-------------|--------------------------|
| Concurrent 401s | ❌ N refreshes | ✅ 1 refresh | ✅ 1 refresh |
| Requests معلقة عند فشل الـ refresh | ❌ للأبد | ❌ للأبد | ✅ `completeError` |
| Infinite retry loop | ❌ ممكن | ❌ ممكن | ✅ retry guard |
| Object mutation | ❌ | ❌ | ✅ `copyWith` |
| Race conditions | ❌ عالية | ⚠️ مخفضة | ✅ `QueuedInterceptor` |
| Layer separation | ❌ | ✅ EventBus | ✅ EventBus |
| Cleanup عند exception | ❌ | ⚠️ جزئي | ✅ `finally` |

---

## 13. Takeaways

1. **`QueuedInterceptor`** — استخدمه دايماً مع auth. بيعمل queue تلقائي للـ error handlers.
2. **`Completer<void>`** — أداة Dart للـ "انتظر حتى تنتهي عملية واحدة ثم استمر".
3. **`completeError(e)` في الـ catch** — الأكثر نسياناً والأكثر خطورة. بدونه، requests المنتظرة بتفضل معلقة للأبد.
4. **Retry Guard** — `extra['retry'] = true` يمنع الـ infinite loop.
5. **`copyWith` بدل mutation** — لا تعدّل object لم تُنشئه. اعمل نسخة جديدة.
6. **Bare Dio للـ refresh** — مهم جداً لتجنب الـ interceptor loop على نفسه.
7. **AuthEventBus** — الطريقة الصح لفصل Network Layer عن UI.
8. **`finally` للـ cleanup** — `_isRefreshing = false` لازم يتنفذ حتى لو حصل exception.
9. **Code Review هو أهم أداة تعلم** — التحسين الأول كانت شغالة 80%، المراجعة خلتها 100%.

---

> **تذكر:**
>
> المشكلة مش في انتهاء الـ Token.
>
> المشكلة في الـ Concurrency.

---

## مصادر

- [Dio — QueuedInterceptor](https://pub.dev/packages/dio)
- [Dart — Completer class](https://api.dart.dev/stable/dart-async/Completer-class.html)
- [JWT Best Practices — RFC 8725](https://datatracker.ietf.org/doc/html/rfc8725)
- [Flutter Secure Storage](https://pub.dev/packages/flutter_secure_storage)
