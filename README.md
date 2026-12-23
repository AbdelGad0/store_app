# Store App 🛒

تطبيق متجر إلكتروني لبيع المنتجات مع واجهة عربية متكاملة.

## المميزات
- تصميم متجر إلكتروني احترافي
- دعم اللغة العربية (RTL)
- شاشة رئيسية مع شاشة تفاصيل المنتج
- استخدام Google Fonts للتنسيق

## المتطلبات
- Flutter SDK 3.7.2 أو أحدث
- Dart SDK 3.7.2 أو أحدث

## تشغيل التطبيق
```bash
flutter pub get
flutter run
```

## الهيكل
```
lib/
├── main.dart              # نقطة الدخول مع MaterialApp
├── constants.dart         # الألوان والثوابت
├── models/
│   └── product.dart       # نموذج المنتج
├── screens/
│   ├── Home_screen.dart   # الشاشة الرئيسية
│   └── details_screen.dart # تفاصيل المنتج
├── widgets/
│   ├── details/           # أدوات شاشة التفاصيل
│   └── home/              # أدوات الشاشة الرئيسية
assets/
└── images/                # صور المنتجات
```

## الألوان
- **Primary**: #219ebc (أزرق سماوي)
- **Secondary**: #fcca46 (أصفر فضي)
- **Background**: #F1EFF1 (أبيض فاتح)

## الترخيص
MIT License