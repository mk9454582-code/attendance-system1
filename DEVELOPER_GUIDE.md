# دليل المطور - Developer Guide

دليل شامل للمطورين الذين يرغبون في المساهمة في تطوير نظام إدارة المدرسة أو فهم بنيته التقنية.

## 🏗️ معمارية التطبيق

### نمط المعمارية المستخدم

يتبع التطبيق نمط **Provider Pattern** مع **Clean Architecture** لضمان:
- فصل الاهتمامات (Separation of Concerns)
- سهولة الاختبار والصيانة
- قابلية التوسع والتطوير

### طبقات التطبيق

```
┌─────────────────────────────────────┐
│           Presentation Layer        │
│         (Screens & Widgets)         │
├─────────────────────────────────────┤
│           Business Logic            │
│            (Providers)              │
├─────────────────────────────────────┤
│             Data Layer              │
│        (Models & Services)          │
└─────────────────────────────────────┘
```

## 📁 هيكل الملفات التفصيلي

### مجلد Models
```dart
models/
├── student_model.dart      // نموذج بيانات الطالب
├── teacher_model.dart      // نموذج بيانات المعلم
├── attendance_model.dart   // نموذج بيانات الحضور
└── user_model.dart         // نموذج بيانات المستخدم
```

**خصائص النماذج:**
- تحويل من وإلى JSON
- التحقق من صحة البيانات
- دوال المقارنة والنسخ

### مجلد Providers
```dart
providers/
├── auth_provider.dart        // إدارة المصادقة
├── theme_provider.dart       // إدارة السمات
├── students_provider.dart    // إدارة بيانات الطلاب
├── teachers_provider.dart    // إدارة بيانات المعلمين
└── attendance_provider.dart  // إدارة بيانات الحضور
```

**مسؤوليات المزودين:**
- إدارة الحالة (State Management)
- التفاعل مع الخدمات
- إشعار الواجهات بالتغييرات

### مجلد Screens
```dart
screens/
├── login_screen.dart           // شاشة تسجيل الدخول
├── dashboard_screen.dart       // الشاشة الرئيسية
├── students_screen.dart        // شاشة إدارة الطلاب
├── teachers_screen.dart        // شاشة إدارة المعلمين
├── attendance_screen.dart      // شاشة إدارة الحضور
├── settings_screen.dart        // شاشة الإعدادات
├── add_edit_student_screen.dart // شاشة إضافة/تعديل طالب
└── add_edit_teacher_screen.dart // شاشة إضافة/تعديل معلم
```

### مجلد Services
```dart
services/
├── firebase_service.dart       // خدمات Firebase
└── local_storage_service.dart  // خدمات التخزين المحلي
```

## 🔧 إدارة الحالة (State Management)

### استخدام Provider

```dart
// في main.dart
MultiProvider(
  providers: [
    ChangeNotifierProvider(create: (_) => AuthProvider()),
    ChangeNotifierProvider(create: (_) => ThemeProvider()),
    ChangeNotifierProvider(create: (_) => StudentsProvider()),
    // باقي المزودين...
  ],
  child: MyApp(),
)
```

### استهلاك البيانات في الواجهات

```dart
// قراءة البيانات
Consumer<StudentsProvider>(
  builder: (context, provider, child) {
    return ListView.builder(
      itemCount: provider.students.length,
      itemBuilder: (context, index) {
        return StudentCard(student: provider.students[index]);
      },
    );
  },
)

// الوصول المباشر للبيانات
final studentsProvider = Provider.of<StudentsProvider>(context, listen: false);
```

## 🗄️ إدارة البيانات

### التخزين المحلي

```dart
// حفظ البيانات
await LocalStorageService.saveStudents(students);

// تحميل البيانات
final students = await LocalStorageService.loadStudents();

// مسح البيانات
await LocalStorageService.clearAllData();
```

### Firebase Integration

```dart
// إضافة مستند
await FirebaseService.addDocument('students', studentData);

// تحديث مستند
await FirebaseService.updateDocument('students', studentId, updatedData);

// حذف مستند
await FirebaseService.deleteDocument('students', studentId);

// الاستماع للتغييرات
FirebaseService.streamDocuments('students').listen((snapshot) {
  // معالجة التغييرات
});
```

## 🎨 إدارة السمات (Theming)

### تخصيص السمات

```dart
class ThemeProvider extends ChangeNotifier {
  ThemeMode _themeMode = ThemeMode.light;
  Color _primaryColor = Colors.blue;

  // تغيير الوضع
  void toggleTheme() {
    _themeMode = _themeMode == ThemeMode.light 
        ? ThemeMode.dark 
        : ThemeMode.light;
    notifyListeners();
  }

  // تغيير اللون الأساسي
  void setPrimaryColor(Color color) {
    _primaryColor = color;
    notifyListeners();
  }
}
```

### استخدام السمات في الواجهات

```dart
// الحصول على السمة الحالية
final theme = Theme.of(context);
final primaryColor = theme.primaryColor;

// استخدام ألوان السمة
Container(
  color: theme.colorScheme.primary,
  child: Text(
    'نص',
    style: theme.textTheme.headlineMedium,
  ),
)
```

## 🔐 نظام المصادقة

### تسجيل الدخول

```dart
class AuthProvider extends ChangeNotifier {
  User? _user;
  bool _isLoading = false;

  Future<void> signIn(String email, String password) async {
    _isLoading = true;
    notifyListeners();

    try {
      final credential = await FirebaseService.signInWithEmailAndPassword(
        email, 
        password
      );
      _user = credential?.user;
    } catch (e) {
      // معالجة الأخطاء
    }

    _isLoading = false;
    notifyListeners();
  }
}
```

## 📱 تطوير الواجهات

### مبادئ التصميم

1. **الاتساق**: استخدام نفس العناصر والألوان
2. **البساطة**: واجهات واضحة وسهلة الفهم
3. **الاستجابة**: دعم جميع أحجام الشاشات
4. **إمكانية الوصول**: دعم قارئات الشاشة

### مثال على شاشة متجاوبة

```dart
class ResponsiveScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('العنوان')),
      body: LayoutBuilder(
        builder: (context, constraints) {
          if (constraints.maxWidth > 600) {
            // تخطيط للشاشات الكبيرة
            return Row(
              children: [
                Expanded(flex: 1, child: SidePanel()),
                Expanded(flex: 2, child: MainContent()),
              ],
            );
          } else {
            // تخطيط للشاشات الصغيرة
            return Column(
              children: [
                Expanded(child: MainContent()),
              ],
            );
          }
        },
      ),
    );
  }
}
```

## 🧪 الاختبار

### اختبار الوحدة (Unit Tests)

```dart
// test/models/student_model_test.dart
void main() {
  group('StudentModel', () {
    test('should create student from JSON', () {
      final json = {
        'id': '1',
        'name': 'أحمد محمد',
        'email': 'ahmed@example.com',
      };

      final student = StudentModel.fromMap(json);

      expect(student.id, '1');
      expect(student.name, 'أحمد محمد');
      expect(student.email, 'ahmed@example.com');
    });
  });
}
```

### اختبار الواجهات (Widget Tests)

```dart
// test/screens/login_screen_test.dart
void main() {
  testWidgets('should show login form', (WidgetTester tester) async {
    await tester.pumpWidget(
      MaterialApp(
        home: LoginScreen(),
      ),
    );

    expect(find.byType(TextField), findsNWidgets(2));
    expect(find.byType(ElevatedButton), findsOneWidget);
    expect(find.text('تسجيل الدخول'), findsOneWidget);
  });
}
```

## 🚀 نشر التطبيق

### بناء التطبيق للويب

```bash
# بناء للإنتاج
flutter build web --release

# بناء مع تحسينات إضافية
flutter build web --release --web-renderer html
```

### بناء التطبيق للأندرويد

```bash
# بناء APK
flutter build apk --release

# بناء App Bundle
flutter build appbundle --release
```

### بناء التطبيق لـ iOS

```bash
# بناء للجهاز
flutter build ios --release

# بناء للمحاكي
flutter build ios --debug
```

## 📊 مراقبة الأداء

### تحليل الأداء

```dart
// استخدام Performance Overlay
MaterialApp(
  showPerformanceOverlay: true, // في وضع التطوير فقط
  home: MyHomePage(),
)
```

### تحسين الأداء

1. **استخدام const constructors**:
   ```dart
   const Text('نص ثابت')
   ```

2. **تجنب إعادة البناء غير الضرورية**:
   ```dart
   Consumer<Provider>(
     builder: (context, provider, child) {
       return ExpensiveWidget(
         data: provider.data,
         child: child, // هذا الجزء لن يُعاد بناؤه
       );
     },
     child: const StaticWidget(),
   )
   ```

3. **استخدام ListView.builder للقوائم الطويلة**:
   ```dart
   ListView.builder(
     itemCount: items.length,
     itemBuilder: (context, index) => ItemWidget(items[index]),
   )
   ```

## 🔧 أدوات التطوير المفيدة

### VS Code Extensions
- Flutter
- Dart
- Flutter Widget Snippets
- Awesome Flutter Snippets

### أدوات سطر الأوامر
```bash
# تحليل الكود
flutter analyze

# تنسيق الكود
dart format .

# تشغيل الاختبارات
flutter test

# فحص التبعيات
flutter pub deps
```

## 📝 إرشادات المساهمة

### قواعد الكود

1. **التسمية**:
   - استخدم camelCase للمتغيرات والدوال
   - استخدم PascalCase للفئات
   - استخدم أسماء وصفية وواضحة

2. **التعليقات**:
   ```dart
   /// وصف مفصل للدالة
   /// [parameter] وصف المعامل
   /// Returns وصف القيمة المُرجعة
   String formatName(String name) {
     // تعليق داخلي
     return name.trim().toLowerCase();
   }
   ```

3. **معالجة الأخطاء**:
   ```dart
   try {
     await riskyOperation();
   } catch (e) {
     print('خطأ: $e');
     // معالجة مناسبة للخطأ
   }
   ```

### عملية المراجعة

1. إنشاء branch جديد للميزة
2. كتابة الكود مع الاختبارات
3. تشغيل flutter analyze و flutter test
4. إنشاء Pull Request
5. مراجعة الكود من قبل الفريق
6. دمج الكود بعد الموافقة

## 🔮 خطط التطوير المستقبلية

### الميزات القادمة
- [ ] نظام الإشعارات Push Notifications
- [ ] تقارير متقدمة مع الرسوم البيانية
- [ ] دعم متعدد اللغات (i18n)
- [ ] واجهة برمجة التطبيقات REST API
- [ ] تطبيق سطح المكتب باستخدام Flutter Desktop

### التحسينات التقنية
- [ ] إضافة اختبارات التكامل
- [ ] تحسين الأداء والذاكرة
- [ ] إضافة CI/CD pipeline
- [ ] تحسين أمان البيانات
- [ ] دعم العمل دون اتصال (Offline Support)

---

**هذا الدليل يتطور باستمرار مع تطور المشروع. نرحب بمساهماتكم واقتراحاتكم!**

