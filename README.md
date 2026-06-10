# 🎯 المرجع الذهبي الشامل لـ Flutter & Dart
### من التأسيس إلى الـ Production

> مرجع منظم يغطي أهم المفاهيم والأسئلة المتقدمة في Flutter و Dart — مع أسئلة تريكية وإجاباتها من منظور Senior Developer.

---

## 📑 الفهرس

| القسم | الموضوع |
|-------|---------|
| [القسم الأول](#-القسم-الأول-dart--concurrency) | Dart & Concurrency — الإيفنت لوب والثريدز |
| [القسم الثاني](#-القسم-الثاني-memory-management--collections) | Memory Management & Collections |
| [القسم الثالث](#-القسم-الثالث-streams--state-management) | Streams & State Management |
| [القسم الرابع](#-القسم-الرابع-widgets--performance) | Widgets & Performance |
| [القسم الخامس](#-القسم-الخامس-encryption) | Encryption — التشفير |
| [القسم السادس](#-القسم-السادس-design-patterns--architecture) | Design Patterns & Architecture |
| [القسم السابع](#-القسم-السابع-native-integration) | Native Integration |
| [القسم الثامن](#-القسم-الثامن-oop--network) | OOP & Network |
| [القسم التاسع](#-القسم-التاسع-real-production-problems--system-design) | Real Production Problems & System Design |
| [القسم العاشر](#-القسم-العاشر-دراسة-حالة--system-design-case-study) | دراسة حالة — System Design |

---

## 🔬 دراسات الحالة — Case Studies

> تحليل معمق لمشاكل حقيقية من بيئات الـ Production — مع رحلة التطوير الكاملة من الكود الساذج إلى الحل الجاهز للإنتاج.
> كل Case Study متوفرة بالعربي والإنجليزي.

| الكود | العنوان | التصنيف | الصعوبة |
|-------|---------|---------|---------|
| [CS-001](./case-studies/ar/CS-001-concurrent-token-refresh-race-condition.md) | Concurrent Token Refresh Race Condition | Security / Auth / Networking | متوسط–متقدم |

---

## 📁 القسم الأول: Dart & Concurrency
### الإيفنت لوب والثريدز

---

### 1. ما هو الـ Event Loop في Dart؟

الـ Event Loop هو المحرك الخفي لـ Dart. بما إن Dart شغالة بـ **Single Thread** (يعني ماسورة واحدة بتعدي فيها الأوامر)، فنحن بحاجة لطريقة لتشغيل العمليات الـ Asynchronous مثل الـ API Calls من غير ما نعمل Freeze للـ UI.

وظيفته ببساطة إنه يبص على **طابورين (Queues)** في حلقة لا نهائية (Infinite Loop):
- **Microtask Queue**
- **Event Queue**

أول ما الـ **Call Stack** (المكان اللي بيتنفذ فيه الكود الحالي) يفضى، الإيفنت لوب يبدأ يسحب من الطوابير دي وينفذ بالترتيب.

---

### 2. ما الفرق بين الـ Event Queue والـ Microtask Queue؟

| | Microtask Queue | Event Queue |
|--|----------------|-------------|
| **الأولوية** | أعلى | عادية |
| **المحتوى** | كود "مستعجل جداً" | External events (ضغطات الشاشة، Timers، Futures، API Calls) |

> **قاعدة ذهبية:** الـ Event Loop مش هيبص على الـ Event Queue إلا لو الـ Microtask Queue **فاضي تماماً**.

---

### 🔥 3. Event Loop Trap — سؤال تريكي

**❓ السؤال:** إيه اللي هيتطبع هنا؟ وليه؟

```dart
print('A');
Future(() => print('B'));
Future.microtask(() => print('C'));
print('D');
```

> 💡 **التريك:** مين ليه الأولوية؟ الـ Microtask ولا الـ Event؟

<details>
<summary>📝 الإجابة</summary>

**الترتيب:** `A → D → C → B`

- `print('A')` و `print('D')` → كود Synchronous عادي، بيتنفذوا فوراً على الـ Call Stack.
- `Future.microtask` → بيروح يقف في الـ **Microtask Queue**.
- `Future` العادي → بيروح يقف في الـ **Event Queue**.

</details>

---

### 4. ما هو الـ Multithreading؟ وإزاي دارت بتتعامل مع الـ Concurrency؟

الـ Multithreading هو إن السيستم يشغل كذا Thread في نفس الوقت ويتشاركوا في نفس الـ Memory. المشكلة إن مشاركة الميموري بتعمل أخطاء صعبة زي الـ **Race conditions** والـ **Deadlocks**.

**دارت مبنية على فكرة الـ Isolates:**

| | Thread العادي | Isolate |
|--|--------------|---------|
| **الذاكرة** | مشتركة مع الـ Threads الأخرى | منفصلة تماماً (معزول) |
| **التواصل** | مباشر | عن طريق إرسال رسائل بالـ Ports |
| **الأمان** | عرضة لـ Race Conditions | آمن بطبيعته |

---

### 🔥 5. Isolates Trick — سؤال تريكي

**❓ السؤال:** هل تقدر تبعت object معقد (زي class فيه functions) بين Isolates؟

> 💡 **التريك:** الـ Serialization.

<details>
<summary>📝 الإجابة</summary>

في التحديثات الجديدة لـ Dart بقيت تقدر تبعت Objects معقدة لمعظم الـ Types، **بشرط** ألا تحتوي على:
- Native resources (زي الـ File handles)
- Closures (الفانكشنز)

لأن الـ Isolates مبيشاركوش نفس الميموري، دارت بتاخد "نسخة" من الـ Object. الـ Function مرتبطة بالـ Context بتاع الـ Isolate الأصلي، فمش هتنفع تتبعت. لذلك بنلجأ دايماً للـ **Serialization**.

</details>

---

### 🔥 6. Async + Context Bug — سؤال تريكي

**❓ السؤال:** الكود ده فيه bug… فين المشكلة؟

```dart
onPressed: () async {
  await Future.delayed(Duration(seconds: 2));
  Navigator.of(context).push(...); // ❌ ممكن يـ crash
}
```

> 💡 **التريك:** الـ Widget lifecycle واستخدام الـ Context بعد الـ await.

<details>
<summary>📝 الإجابة</summary>

الـ `await` بيوقف التنفيذ ثانيتين. في الوقت ده ممكن اليوزر يكون قفل الشاشة. لما الكود يرجع يشتغل، الشاشة مبقتش موجودة في الـ Tree (اسمها `context.mounted == false`).

**✅ الحل:** دايماً حط الـ Check ده قبل ما تستخدم الكونتكس بعد أي `await`:

```dart
if (!context.mounted) return;
```

</details>

---

### 🔥 7. UI Freeze — سؤال تريكي

**❓ السؤال:** إيه الفرق بين `async/await` و `isolate` وامتى تستخدم كل واحد؟

> 💡 **التريك:** I/O bound vs CPU bound.

<details>
<summary>📝 الإجابة</summary>

| | async/await | Isolate |
|--|-------------|---------|
| **الطبيعة** | مش بيعمل Multithreading | بيفتح Thread جديد برة الـ Main Isolate |
| **الاستخدام** | عمليات الانتظار (I/O bound) — API، Database | عمليات تطحن الـ CPU (CPU bound) — Image processing، JSON parsing ضخم |

</details>

---

### 🔥 8. Race Condition — سؤال تريكي

**❓ السؤال:** هل ممكن يحصل race condition في Flutter رغم إنه single-threaded؟

> 💡 **التريك:** Async calls.

<details>
<summary>📝 الإجابة</summary>

**آه ممكن وبقوة!** الـ Race condition مش مقتصر على الـ Multi-threading.

**مثال:** لو يوزر داس على زرار بيجيب داتا من الـ API مرتين ورا بعض بسرعة. الطلب الثاني طلع ورا الأولاني. لو الطلب الثاني رجع أسرع من الأولاني، الشاشة هتعرض داتا الطلب الثاني وبعدين تتبدل فجأة بداتا الطلب الأولاني لما يوصل — الداتا باظت!

**💡 حل سينيور:** استخدام الـ `droppable()` أو الـ `restartable()` في الـ **Bloc concurrency** عشان نلغي الطلب القديم أو نتجاهله.

</details>

---

## 📁 القسم الثاني: Memory Management & Collections
### الذاكرة

---

### 9. ما الفرق بين الـ Stack والـ Heap في الميموري؟

| | Stack | Heap |
|--|-------|------|
| **السرعة** | سريعة جداً | أبطأ |
| **الحجم** | صغير | كبير وديناميكي |
| **المحتوى** | Method calls، Local variables، References | Objects الفعلية |
| **النظام** | LIFO (Last In First Out) | Dynamic allocation |

---

### 10. أين يتم تخزين الـ Lists في ذاكرة Dart؟

- الـ **List نفسها** (الـ Object الفعلي) → تتخزن في الـ **Heap Memory**
- الـ **Variable** اللي ماسك الـ List جوة الـ function → مجرد Reference متخزن في الـ **Stack**

---

### 11. ما الفرق بين الـ Array والـ ArrayList؟

| | Array | ArrayList |
|--|-------|-----------|
| **الحجم** | ثابت | ديناميكي |
| **السرعة** | أسرع في الـ Memory | أبطأ قليلاً |

**في Dart:** عندنا الـ `List` بتلعب الدورين:
```dart
// Fixed-length (كأنها Array)
final fixed = List.filled(5, 0);

// Dynamic (كأنها ArrayList)
final dynamic = <int>[];
```

---

### 🔥 12. Const Deep Question — سؤال تريكي

**❓ السؤال:**

```dart
const a = [];
const b = [];
print(identical(a, b));
```

> 💡 **التريك:** Compile-time canonicalization.

<details>
<summary>📝 الإجابة</summary>

**هيطبع `true`.**

في Dart، لما بتستخدم الـ `const` مع الـ Collections، اللغة بتعمل حاجة اسمها **Canonicalization**. يعني دارت بتعمل Instance واحد بس من الـ Array الفاضي ده في الـ Compile-time، وأي متغير `const` بنفس القيمة بيشاور على نفس الـ Object في الميموري لتوفير المساحة.

</details>

---

### 🔥 13. Memory Leak — سؤال تريكي

**❓ السؤال:** إزاي يحصل Memory Leak في Flutter رغم إن فيه Garbage Collector؟

> 💡 **التريك:** Controllers, streams, and listeners.

<details>
<summary>📝 الإجابة</summary>

الـ GC بيمسح الـ Objects اللي ملهاش أي Reference بيشاور عليها. الـ Leak بيحصل لما الـ Object يفضل محجوز في الميموري لأن فيه حاجة تانية لسه شداه.

**الأسباب الشائعة وحلها:**
- نسيان `dispose()` للـ `TextEditingController`
- نسيان `dispose()` للـ `AnimationController`
- نسيان قفل الـ `Stream Subscription` في الـ `dispose()`

```dart
@override
void dispose() {
  _controller.dispose();
  _subscription.cancel();
  super.dispose();
}
```

</details>

---

## 📁 القسم الثالث: Streams & State Management

---

### 14. ما هي أنواع الـ Streams في دارت وما الفرق بينها؟

| | Single-Subscription Stream | Broadcast Stream |
|--|--------------------------|-----------------|
| **المستمعين** | Listener واحد بس | Multiple Listeners |
| **الاستخدام** | File reading، HTTP requests | UI events، WebSockets |

---

### 🔥 15. Streams Trick — سؤال تريكي

**❓ السؤال:** إيه اللي يحصل لو عملت `listen` مرتين على single-subscription stream؟

> 💡 **التريك:** Runtime error.

<details>
<summary>📝 الإجابة</summary>

هيحصل **Runtime Error** فوراً:
```
StateError (Bad state: Stream has already been listened to.)
```

**✅ الحل:** حوله لـ Broadcast stream:
```dart
final broadcastStream = myStream.asBroadcastStream();
```

</details>

---

### 🔥 16. Future vs Stream Trick — سؤال تريكي

**❓ السؤال:** هل ممكن تحول Future لـ Stream؟ وليه تعمل كده أصلاً؟

> 💡 **التريك:** الـ Streams Flow.

<details>
<summary>📝 الإجابة</summary>

**آه ينفع:**
```dart
final stream = future.asStream();
```

بنعمل كده لما يكون السيستم كله مبني على Streams (زي BLoC أو RxDart) وبيعمل Combine لكذا Stream مع بعض.

</details>

---

### 🔥 17. Equality Problem (Bloc) — سؤال تريكي

**❓ السؤال:** ليه Bloc ممكن ميعملش rebuild رغم إن الداتا اتغيرت؟

> 💡 **التريك:** Reference vs Value.

<details>
<summary>📝 الإجابة</summary>

في Dart، المقارنة الافتراضية بين Objects بتقارن **مكانهم في الذاكرة**. لو عدلت قيمة جوة الـ Object وبعت نفس الـ Object، البلوك هيعتبر إن مفيش تغيير.

**✅ الحل:**
- استخدام باكدج **Equatable** لمقارنة القيم وليس الذاكرة
- استخدام `copyWith` لإنشاء Instance جديد في الميموري

</details>

---

### 🔥 18. State Mutation Bug — سؤال تريكي

**❓ السؤال:** ليه الكود ده ممكن يبوظ؟

```dart
state.items.add(newItem);
emit(state);
```

> 💡 **التريك:** Immutability.

<details>
<summary>📝 الإجابة</summary>

هذا الكود يكسر مبدأ الـ **Immutability**. عملت `add` جوة الـ List الحالية، الـ Bloc هيقارن الـ State الجديدة بالقديمة (والاتنين فيهم نفس الـ Reference) فمش هيلقط إن فيه تغيير.

**✅ الحل الصح:**
```dart
emit(state.copyWith(items: [...state.items, newItem]));
```

</details>

---

### 🔥 19. setState vs Bloc — سؤال تريكي

**❓ السؤال:** هل ممكن تستخدم `setState` جوه Bloc-based app؟ ولو آه… امتى؟

> 💡 **التريك:** Local UI state.

<details>
<summary>📝 الإجابة</summary>

**آه طبعاً ينفع، وده الصح** في حالات الـ **Local UI State** — لما تكون الـ State تخص الويدجت دي بس ومفيش أي ويدجت تانية محتاجاها.

**أمثلة مناسبة:**
- Checkbox أو Toggle لـ Password visibility
- Tab selection محلي
- Animation state

</details>

---

### 🔥 20. امتى ما تستخدمش Bloc؟

لو الـ app صغير جداً، حتى لا تقع في فخ الـ **Over-engineering**.

---

### 🔥 21. ليه Riverpod أحسن أحيانًا؟

- لا يحتاج لـ `context`
- **Testable** بشكل أسهل
- **Compile-time safe** أكثر من Provider

---

## 📁 القسم الرابع: Widgets & Performance
### الأداء والويدجتس

---

### 22. ما الفرق بين الـ Stateless والـ Stateful Widgets؟

| | Stateless | Stateful |
|--|-----------|----------|
| **الـ Rebuild** | مبتبنيش نفسها تاني لما داتا تتغير | ليها `State` object تعمل `setState` |
| **الاستخدام** | UI ثابت | UI يتغير بناءً على داتا |

---

### 23. ما هو الـ BuildContext؟

الـ `BuildContext` هو **عنوان الويدجت في الـ Widget Tree**. بنستخدمه عشان نعرف الويدجت دي مكانها فين، فنجيب الـ Theme، أو نعمل Navigation، أو نوصل لـ InheritedWidget.

---

### 24. ما هو الـ Navigator؟

هو ويدجت `StatefulWidget` بيدير الـ Screens بنظام الـ **Stack (Push & Pop)**.

---

### 25. ما الفرق بين الـ SizedBox والـ Container؟

| | SizedBox | Container |
|--|----------|-----------|
| **الثقل** | خفيف جداً | أثقل بكثير |
| **الـ const** | ينفع (مبيعملش Rebuild) | — |
| **الخواص** | أبعاد فقط | Decoration، Padding، Margin، Alignment |

---

### 26. ما هو الـ InheritedWidget؟

النوع الثالث للويدجتس في Flutter، معمول عشان يباصي داتا من فوق لتحت في الـ Tree بسهولة. مبني عليه:
- `Theme`
- `MediaQuery`
- باكدج `Provider`

---

### 🔥 27. BuildContext Deep — سؤال تريكي

**❓ السؤال:** ليه مينفعش تستخدم `context` في `initState` أحيانًا؟

> 💡 **التريك:** الـ Widget tree لسه متبنتش بالكامل.

<details>
<summary>📝 الإجابة</summary>

في الـ `initState` الويدجت بتكون لسه "بتتولد"، والـ Element بتاعها مكنش لسه ارتبط بالـ Widget Tree بشكل كامل.

**✅ الحل:**
```dart
@override
void initState() {
  super.initState();
  WidgetsBinding.instance.addPostFrameCallback((_) {
    // استخدم الـ context هنا بأمان
  });
}
```

</details>

---

### 🔥 28. Rebuild Trap — سؤال تريكي

**❓ السؤال:** ليه widget بتعمل rebuild كتير جداً رغم إنك مستخدم Bloc؟

> 💡 **التريك:** Widget tree, build method, and state granularity.

<details>
<summary>📝 الإجابة</summary>

الأسباب الشائعة:
1. حاطط الـ `BlocBuilder` فوق خالص في الشاشة (فوق الـ Scaffold مثلاً)
2. عدم استخدام `buildWhen` للتحكم الدقيق
3. عدم تقسيم الشاشة لـ Small Widgets مفصولة

</details>

---

### 🔥 29. فخ الـ ListView والـ Performance

**❓ السؤال:** ليه `ListView` ممكن يسبب Performance Issues؟

<details>
<summary>📝 الإجابة</summary>

لو استخدمت `ListView(children: [...])` هيبني كل العناصر مرة واحدة في الميموري.

**✅ الصح:**
```dart
ListView.builder(
  itemExtent: 80, // مهم لو الأحجام ثابتة
  itemCount: items.length,
  itemBuilder: (context, index) => ItemWidget(items[index]),
)
```

</details>

---

### 🔥 30. الفرق بين setState و markNeedsBuild

| | setState | markNeedsBuild |
|--|----------|----------------|
| **المستوى** | High-level API | Low-level Internal API |
| **الاستخدام** | بنستخدمها يدوياً | Framework فقط — ممنوع استخدامها مباشرة |

---

### 🔥 31. Widget Key Trap — سؤال تريكي

**❓ السؤال:** إيه الفرق بين `ValueKey` و `UniqueKey` وامتى كل واحد؟

> 💡 **التريك:** Widget state preservation.

<details>
<summary>📝 الإجابة</summary>

| | ValueKey | UniqueKey |
|--|----------|-----------|
| **الاستخدام** | ربط الـ State بقيمة معينة فريدة (زي الـ ID) | جبر Flutter تمسح الويدجت وتكريت واحدة جديدة |
| **مثال** | `ValueKey(product.id)` | `UniqueKey()` |

</details>

---

### 🔥 32. const inside build method — سؤال تريكي

**❓ السؤال:** هل فيه فايدة لو حطينا `const` جوة الـ `build` method؟

> 💡 **التريك:** Garbage Collector relief.

<details>
<summary>📝 الإجابة</summary>

**طبعاً.** Flutter مش هتكريت Object جديد في الميموري في كل مرة الشاشة بتعمل Rebuild. ده بيقلل الشغل على الـ Garbage Collector وبيريح الـ CPU.

```dart
// ❌ Object جديد في كل rebuild
return Padding(padding: EdgeInsets.all(16), child: widget);

// ✅ Object واحد بس
return const Padding(padding: EdgeInsets.all(16), child: widget);
```

</details>

---

### 🔥 33. مشكلة FutureBuilder الشهيرة

**المشكلة:** بيتنفذ ويجيب الـ API كل ما الشاشة تعمل Rebuild.

**✅ الحل:** عرّف الـ Future في الـ `initState`:

```dart
late Future _future;

@override
void initState() {
  super.initState();
  _future = fetchData();
}

@override
Widget build(BuildContext context) {
  return FutureBuilder(
    future: _future, // مش بنكريت Future جديد هنا
    builder: (context, snapshot) { ... },
  );
}
```

---

## 📁 القسم الخامس: Encryption
### التشفير

---

### 34. ما الفرق بين الـ Symmetric والـ Asymmetric encryption؟

| | Symmetric (التماثلي) | Asymmetric (اللاتماثلي) |
|--|---------------------|------------------------|
| **المفتاح** | نفس المفتاح للتشفير وفك التشفير | مفتاحين: Public + Private |
| **المثال** | AES | RSA |
| **السرعة** | سريع جداً | أبطأ بكثير |
| **الاستخدام** | تشفير كميات داتا كبيرة | تبادل البيانات بأمان |

> **💡 Senior Tip:** في الشغل الحقيقي بنعمل **Hybrid**؛ بنستخدم الـ Asymmetric عشان نبعت الـ Symmetric key بأمان، وبعدين نكمل الـ Session بالـ Symmetric السريع.

---

## 📁 القسم السادس: Design Patterns & Architecture
### هندسة البرمجيات

---

### 35. ما هو الـ Builder pattern وإمتى بنستخدمه؟

الـ Builder pattern بيفصل طريقة **بناء الـ Object المعقد** عن الـ Representation بتاعه. بنستخدمه لما يكون عندنا Object محتاج Parameters كتير جداً ومش كلها إجباري.

في Flutter، الـ `ListView.builder` بيستخدم هذا المفهوم.

---

### 36. ما هو الـ Adapter pattern والمشكلة التي يحلها؟

الـ Adapter (المحول) بيحل مشكلة **عدم توافق الـ Interfaces**. لو عندك Plugin قديم بيرجع داتا بشكل معين، وأنت عامل سيستم جديد بيستقبل شكل تاني، بتعمل Class في النص (Adapter) ياخد القديم ويحوله للجديد.

---

### 37. ما الفرق بين MVVM و MVP؟

| | MVP | MVVM |
|--|-----|------|
| **الارتباط** | Presenter والـ View عارفين بعض مباشرة | Loosely coupled |
| **التحديث** | Presenter يعدل الـ View مباشرة عبر Interface | View يسمع الـ ViewModel عبر Streams |
| **في Flutter** | أقل شيوعاً | الأنسب لاعتماده على الـ Reactivity |

---

### 38. أهم مبادئ SOLID مع أمثلة من Flutter

| المبدأ | الوصف | مثال Flutter |
|--------|-------|-------------|
| **S** — Single Responsibility | الكلاس يعمل حاجة واحدة بس | فصل الـ Validation عن الـ Local DB عن الـ Repo |
| **O** — Open/Closed | مفتوح للتوسع، مغلق للتعديل | Interfaces لتمرير طرق دفع مختلفة |
| **D** — Dependency Inversion | الاعتماد على Abstractions وليس Concretions | حقن الـ Repo في الـ Constructor |

---

### 🔥 39. Dependency Injection Trap — سؤال تريكي

**❓ السؤال:** ليه استخدام Singleton بشكل غلط ممكن يكسر testability؟

> 💡 **التريك:** Global state.

<details>
<summary>📝 الإجابة</summary>

لو جيت تعمل Unit Test لكلاس معتمد على Singleton (مثلاً بيكلم الداتابيز مباشرة جوه الـ Constructor)، مش هتعرف تفصلهم عن بعض لتجربة الكود، ومش هتعرف تحط MockData مكان الداتابيز الحقيقية.

**✅ الحل:** استخدام **Dependency Injection** — مرر الـ dependencies عبر الـ Constructor.

</details>

---

### 🔥 40. Architecture Trap — سؤال تريكي

**❓ السؤال:** إيه المشكلة لو خليت الـ Repository يرجع Widget مباشرة؟

> 💡 **التريك:** Separation of concerns.

<details>
<summary>📝 الإجابة</summary>

**جريمة كسر الـ Separation of Concerns.** الـ Repo موجود في الـ Data Layer والـ Widget جزء من الـ UI Layer. لو حبيت تستخدم الـ Repo ده لتطبيق Web أو Desktop، مش هتعرف لأنه مربوط بـ UI الـ Mobile.

</details>

---

### 🔥 41. BuildContext Leak in Repository — سؤال تريكي

**❓ السؤال:** لو ليدر في التيم كاتب function جوه الـ Repository بتاخد BuildContext كـ Parameter عشان يظهر SnackBar لو الـ API فشل. إيه رأيك؟

> 💡 **التريك:** Clean Architecture and Separation of Concerns.

<details>
<summary>📝 الإجابة</summary>

**الكود ده كارثي لسببين:**
1. الـ Repository مكانه في الـ Data Layer والـ Context جزء من الـ UI Layer
2. مستحيل يتعمل له Unit Test

**✅ الحل الصح:**
```dart
// الـ Repo يرجع Either
Either<Failure, Success> result = await repo.fetchData();

// الـ Bloc/UI هو اللي يقرر يظهر الـ SnackBar
result.fold(
  (failure) => showSnackBar(failure.message),
  (success) => emit(SuccessState(success)),
);
```

</details>

---

### 🔥 42. Navigation Architecture — سؤال تريكي

**❓ السؤال:** لو عندك deep link فتح شاشة جوه flow معقد… ازاي تتعامل مع navigation stack؟

> 💡 **التريك:** Navigator 2.0 (GoRouter).

<details>
<summary>📝 الإجابة</summary>

بنتعامل مع ده باستخدام **GoRouter** لأنه بيسمح بعمل **Declarative Navigation**؛ يعني بنباصي الـ Full Stack (الشاشات اللي المفروض تكون تحت بعضها) للـ Router وهو يبني الـ Stack كامل دفعة واحدة.

</details>

---

### 🔥 43. InheritedWidget vs Provider — سؤال تريكي

**❓ السؤال:** لو الـ InheritedWidget موجودة أصلاً، ليه الـ Community اخترع باكدجز زي Provider أو Riverpod؟

> 💡 **التريك:** Boilerplate code and reactivity.

<details>
<summary>📝 الإجابة</summary>

الـ `InheritedWidget`:
- كتابة الكود بتاعها صعبة وفيها Boilerplate code
- مش بتقدم حل متكامل لإدارة الـ State بشكل Reactive

الـ `Provider` مجرد **Wrapper** مبني فوق الـ `InheritedWidget` لتسهيل الاستخدام.

</details>

---

## 📁 القسم السابع: Native Integration
### الربط مع النيتف

---

### 44. إزاي بنبعت داتا من الـ native code لتطبيق Flutter؟

بنستخدم **Platform Channels**:

| | MethodChannel | EventChannel |
|--|--------------|-------------|
| **النوع** | One-time communication | Streams مستمرة |
| **الاستخدام** | تبعت طلب يرجعلك رد | داتا مستمرة من النيتف (زي قراءة الـ Sensors) |

---

## 📁 القسم الثامن: OOP & Network
### مفاهيم متقدمة

---

### 45. ما الفرق بين الـ Abstraction والـ Polymorphism؟

| | Abstraction (التجريد) | Polymorphism (تعدد الأوجه) |
|--|----------------------|--------------------------|
| **الهدف** | إخفاء التفاصيل المعقدة | Object ياخد أكثر من شكل |
| **الأداة** | Abstract Classes | Interfaces / Inheritance |
| **مثال** | Abstract class `PaymentMethod` | `FawryPayment` و `VodafoneCash` يـimplements نفس الـ Interface |

---

### 🔥 46. Abstract Class vs Interface Trap — سؤال تريكي

**❓ السؤال:** في دارت مفيش كلمة `interface`. إزاي بنعمل Interface؟ وإيه الفرق الجوهري بين `extends` و `implements`؟

> 💡 **التريك:** الـ Code reuse مقابل الـ Contract.

<details>
<summary>📝 الإجابة</summary>

بنعمل Interface بإننا نكريت `abstract class`.

| | extends (الوراثة) | implements (الالتزام بالعقد) |
|--|------------------|---------------------------|
| **الهدف** | Reuse الكود والـ Variables | الالتزام بتنفيذ كل الفانكشنز |
| **القيود** | من كلاس واحد بس | ممكن من كذا كلاس |
| **الـ Override** | اختياري | إجباري لكل شيء |

</details>

---

### 🔥 47. Dio vs Http Package — سؤال تريكي

**❓ السؤال:** ليه أغلب المشاريع الكبيرة بتستخدم Dio بدل الـ Http العادية؟

> 💡 **التريك:** Advanced networking features.

<details>
<summary>📝 الإجابة</summary>

الـ `Dio` بتديك عضلات في المشاريع الكبيرة:
- **Interceptors** — لإضافة Headers تلقائياً أو التعامل مع الـ 401
- **FormData** — لرفع الملفات بسهولة
- **Lock/Unlock requests** — لإيقاف الطلبات مؤقتاً (مثلاً أثناء Refresh Token)
- **Cancel Token** — لإلغاء الطلبات

</details>

---

### 🔥 48. Real Senior Question — سؤال تريكي

**❓ السؤال:** لو التطبيق بقى slow جداً بعد ما كبر… ازاي تعمل debugging بشكل systematic؟

> 💡 **التريك:** Profiling and tracing.

<details>
<summary>📝 الإجابة</summary>

**السينيور مش بيخمن، بيستخدم الـ DevTools** ويمشي بـ System:

1. **CPU Profiler** — لمعرفة الفانكشنز اللي بتعمل Frame drops
2. **Memory Profiler** — لفحص الـ Memory footprint والتأكد من عدم وجود Leaks
3. **Flutter Performance Overlay** — لتحديد المشكلة من الـ GPU أو الـ CPU
4. **Widget Rebuild Tracker** — لتتبع الويدجتس اللي بتبني بلا لزوم

</details>

---

## 📁 القسم التاسع: Real Production Problems & System Design
### سيناريوهات حية

---

### 🔥 49. عندك API بتتضرب مرتين — ليه؟

**الأسباب:**
- Widget rebuild غير مبرر
- Bloc/Cubit emit متكرر
- استدعاء في `initState` وفي `didChangeDependencies` في نفس الوقت

**✅ الحل:**
```dart
if (!context.mounted) return;
// + استخدام Cache أو Debounce
```

---

### 🔥 50. Pagination Implementation في Production

```dart
// ❌ الطريقة التقليدية — fragile
if (index == items.length - 1) fetchMore();

// ✅ طريقة الـ Production
if (!isLoading && hasMore) {
  fetchMore();
}
```

مع إضافة Loading flags ومنع الطلبات المتكررة والتأكد من عدم استدعاء المزيد لو تم الوصول للصفحة الأخيرة.

---

### 🔥 51. مشكلة duplicate Firebase notifications في iOS 18+

**السبب:** تداخل الـ system notification مع الـ local notification.

**✅ الحل:** `disable foreground notification` ومعالجته برمجياً (handle manually).

---

### 🔥 52. ليه app بيهنج مع صور كتير؟

**السبب:** صور بحجم كبير أو عدم وجود Caching.

**✅ الحل:**
```yaml
# pubspec.yaml
dependencies:
  cached_network_image: ^latest
```
مع عمل `resize` للصور على السيرفر لتقليص حجمها في الذاكرة.

---

### 🔥 53. ازاي تصمم Flutter App كبير؟

الاعتماد على هيكلية مبنية على الـ **Features** وليس الـ Layers:

```
lib/
 ├── core/
 │    ├── network/
 │    ├── utils/
 │    └── constants/
 ├── features/
 │    ├── auth/
 │    │    ├── data/
 │    │    ├── domain/
 │    │    └── presentation/
 │    └── home/
 │         ├── data/
 │         ├── domain/
 │         └── presentation/
 └── shared/
      └── widgets/
```

---

### 🔥 54. Offline-first app

**✅ الحل:** الاعتماد على Local DB ودورة البيانات:

```
UI ← Local DB ← Sync Service ← API
```

أدوات: **Hive** (سريع وخفيف) أو **SQLite** (علاقاتي ومعقد).

---

### 🔥 55. Handling Errors في Production

```dart
// ❌ غلط — يبتلع الـ Error
try {
  await fetchData();
} catch (e) {}

// ✅ صح
try {
  await fetchData();
} catch (e, stackTrace) {
  logger.error(e, stackTrace);       // Logging
  emit(ErrorState(userFriendlyMsg)); // User-friendly message
  // + Retry mechanism للمستخدم
}
```

---

### 🔥 56. Caching Strategy

```
1. Memory Cache   ← أسرع، بتتمسح لو الـ App اتقفل
2. Disk Cache     ← أبطأ، بتفضل حتى بعد إعادة التشغيل
```

- **API responses** → تروح للكاش أولاً قبل الـ Network
- **Images** → `cached_network_image` تلقائياً

---

### 🔥 57. Security في Flutter

| الجانب | الأداة / الحل |
|--------|-------------|
| **Tokens** | `flutter_secure_storage` (مش SharedPreferences) |
| **Network** | Certificate Pinning |
| **Code** | Obfuscation (`flutter build --obfuscate`) |

---

### 🔥 58. Navigation في apps كبيرة

الاعتماد على **GoRouter** (Navigator 2.0) لدعمه الممتاز لـ:
- Deep linking
- Web routing
- Declarative navigation stack

---

## 📁 القسم العاشر: دراسة حالة — System Design Case Study
### تصميم تطبيق ضخم (مثل Talabat أو Uber)

---

### تقسيم الـ Features

```
features/
 ├── auth/
 ├── restaurant_list/
 ├── cart/
 └── live_tracking/
```

---

### Live Tracking — تتبع السائق لحظياً

```dart
// Stream من Firebase Realtime Database أو WebSockets
stream.listen((location) {
  mapController.animateCamera(
    CameraUpdate.newLatLng(LatLng(location.lat, location.lng)),
  );
});
```

---

### إدارة الحالة مع Race Conditions

```dart
// Bloc concurrency لحل مشكلة الطلبات السريعة المتكررة
on<SearchEvent>(
  _onSearch,
  transformer: restartable(), // يلغي الطلب القديم
);
```

---

### الأداء مع الصور

- إلزام السيرفر بإرجاع صور مضغوطة ومعاد تحجيمها
- استخدام `cached_network_image` مع `memCacheHeight` و `memCacheWidth`

---

## 📌 ملاحظة

هذا المرجع يُحدَّث بشكل مستمر. إذا وجدت معلومة خاطئة أو تريد إضافة سؤال، فتح Issue أو Pull Request يسعدنا! 🙌

---

*Made with Atef Elsaeed for the Arabic Flutter Community*
