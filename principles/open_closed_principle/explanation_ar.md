# مبدأ الفتح/الإغلاق (Open/Closed Principle)

## فهم أساسيات OCP

مبدأ الفتح/الإغلاق (OCP) هو ثاني مبدأ من مبادئ SOLID الخمسة. المبدأ يقول:

> **الكيانات البرمجية (كلاسات، موديولات، دوال، إلخ) لازم تكون مفتوحة للامتداد بس مغلقة للتعديل.**

يعني لازم تقدر تضيف وظائف جديدة من غير ما تعدل الكود الموجود. المبدأ ده مهم جداً علشان تعمل سوفت وير سهل الصيانة والتوسع ويمكن يتطور مع الوقت.

### ليه OCP مهم؟

لما الكود يخالف OCP:
- **كل تغيير ممكن يكسر الوظائف الموجودة**: تعديل الكود الموجود ممكن يعمل bugs
- **الاختبار بيفضل غالي**: لازم تختبر كل الوظائف الموجودة لما تعدل الكود
- **النشر بيبقى محفوف بالمخاطر**: التغييرات في كود الإنتاج ممكن تسبب مشاكل
- **الصراعات في الفريق تزيد**: لما مطورين كتير يعدلوا نفس الكود

لما الكود يتبع OCP:
- **آمن تضيف ميزات**: الوظائف الجديدة مش بتلمس الكود الموجود اللي شغال
- **سهل الاختبار**: الوظائف الجديدة ممكن تتختبر منفصلة
- **مخاطر أقل**: الوظائف الموجودة مش بتتلمس
- **تعاون أحسن**: المطورين يقدر يعملوا امتدادات من غير صراعات

### الفكرة الأساسية

فكر في OCP زي منفذ USB:
- **مغلق للتعديل**: مش ممكن تغير تصميم منفذ USB بسهولة
- **مفتوح للامتداد**: تقدر تحط أي جهاز USB (ماوس، لوحة مفاتيح، فلاشة، إلخ)

بالظبط نفس الحاجة في البرمجة:
- **مغلق**: السلوك الأساسي مش يتعدل
- **مفتوح**: تقدر تمتده بميزات جديدة

### مثال واقعي من Flutter

تخيل عندك تطبيق Flutter بيكمّل الخصومات. من غير OCP:

```dart
// ❌ سيء: بيخالف OCP - لازم تعدل الكود عشان تضيف أنواع خصم جديدة
class DiscountCalculator {
  double calculateDiscount(double price, String discountType) {
    if (discountType == 'regular') {
      return price * 0.1; // خصم 10%
    } else if (discountType == 'premium') {
      return price * 0.2; // خصم 20%
    } else if (discountType == 'vip') {
      return price * 0.3; // خصم 30%
    } else if (discountType == 'student') {
      return price * 0.15; // خصم 15%
    }
    // كل نوع خصم جديد محتاج تعدل الميثود دي!
    return 0;
  }
}
```

المشاكل في الطريقة دي:
- لازم تعدل `DiscountCalculator` لكل نوع خصم جديد
- خطر كسر حساب الخصومات الموجودة
- صعب تختبر كل نوع خصم منفصل
- بيخالف OCP

مع OCP، نقدر نمدّد الوظيفة من غير تعديل:

```dart
// ✅ كويس: ب يتبع OCP - ممكن تضيف أنواع خصم جديدة من غير تعديل الكود الموجود
abstract class DiscountStrategy {
  double calculateDiscount(double price);
}

class RegularDiscountStrategy implements DiscountStrategy {
  @override
  double calculateDiscount(double price) {
    return price * 0.1; // خصم 10%
  }
}

class PremiumDiscountStrategy implements DiscountStrategy {
  @override
  double calculateDiscount(double price) {
    return price * 0.2; // خصم 20%
  }
}

class VipDiscountStrategy implements DiscountStrategy {
  @override
  double calculateDiscount(double price) {
    return price * 0.3; // خصم 30%
  }
}

// نوع خصم جديد - مش محتاج تعديل!
class StudentDiscountStrategy implements DiscountStrategy {
  @override
  double calculateDiscount(double price) {
    return price * 0.15; // خصم 15%
  }
}

class DiscountCalculator {
  final DiscountStrategy _strategy;
  
  DiscountCalculator(this._strategy);
  
  double calculateDiscount(double price) {
    return _strategy.calculateDiscount(price);
  }
}

// الاستخدام
void main() {
  final regularCalculator = DiscountCalculator(RegularDiscountStrategy());
  final price = 100.0;
  print(regularCalculator.calculateDiscount(price)); // 10.0
  
  // نوع خصم جديد من غير تعديل الكود الموجود!
  final studentCalculator = DiscountCalculator(StudentDiscountStrategy());
  print(studentCalculator.calculateDiscount(price)); // 15.0
}
```

## التجريدات تمكّن OCP

التجريدات هي المفتاح لتطبيق OCP. باستخدام التجريدات (interfaces، abstract classes)، بنحدد عقود ممكن تمتدّد من غير تعديل التطبيق الأساسي.

### إيه هو التجريد؟

التجريد هو طريقة لتعريف **إيه** اللي المفروض يتعمل من غير تحديد **إزاي** يتعمل. في Dart/Flutter:

- **Abstract classes**: تحدد عقود لازم الـ subclasses تنفذها
- **Interfaces**: تحدد إيه الـ methods اللي الكلاس لازم يكون عنده
- **Mixins**: تشارك السلوك بين كلاسات كتير

### ليه التجريدات تمكّن OCP؟

التجريدات تسمحنا:
1. **نحدد عقود ثابتة**: التجريد مش بيتغير
2. **نمتدّد من خلال تطبيقات جديدة**: نعمل كلاسات جديدة بتنفذ التجريد
3. **نخلي الكود الموجود مش متلمس**: الكود اللي بيستخدم التجريد مش محتاج يتغير

### مثال: معالجة الدفع

```dart
// ❌ سيء: بدون تجريد - لازم تعدل لكل طريقة دفع
class PaymentProcessor {
  void processPayment(double amount, String paymentType) {
    if (paymentType == 'credit_card') {
      // منطق معالجة البطاقة الائتمانية
      print('Processing credit card payment of \$$amount');
    } else if (paymentType == 'paypal') {
      // منطق PayPal
      print('Processing PayPal payment of \$$amount');
    } else if (paymentType == 'crypto') {
      // منطق العملة المشفرة
      print('Processing crypto payment of \$$amount');
    }
    // لازم تعدل الكلاس ده لكل طريقة دفع جديدة!
  }
}
```

باستخدام التجريد:

```dart
// ✅ كويس: التجريد بيمكّن OCP
abstract class PaymentMethod {
  Future<void> processPayment(double amount);
}

class CreditCardPayment implements PaymentMethod {
  final String cardNumber;
  final String cvv;
  
  CreditCardPayment(this.cardNumber, this.cvv);
  
  @override
  Future<void> processPayment(double amount) async {
    // منطق البطاقة الائتمانية
    print('Processing credit card payment of \$$amount');
    // محاكاة استدعاء API
    await Future.delayed(Duration(seconds: 1));
    print('Payment successful via credit card');
  }
}

class PayPalPayment implements PaymentMethod {
  final String email;
  
  PayPalPayment(this.email);
  
  @override
  Future<void> processPayment(double amount) async {
    // منطق PayPal
    print('Processing PayPal payment of \$$amount');
    await Future.delayed(Duration(seconds: 1));
    print('Payment successful via PayPal');
  }
}

class CryptoPayment implements PaymentMethod {
  final String walletAddress;
  
  CryptoPayment(this.walletAddress);
  
  @override
  Future<void> processPayment(double amount) async {
    // منطق العملة المشفرة
    print('Processing crypto payment of \$$amount');
    await Future.delayed(Duration(seconds: 2));
    print('Payment successful via crypto');
  }
}

// معالج الدفع - مغلق للتعديل، مفتوح للامتداد
class PaymentProcessor {
  final PaymentMethod _paymentMethod;
  
  PaymentProcessor(this._paymentMethod);
  
  Future<void> process(double amount) async {
    await _paymentMethod.processPayment(amount);
  }
}

// الاستخدام - ممكن تضيف طرق دفع جديدة من غير تعديل PaymentProcessor
void main() async {
  final creditCardProcessor = PaymentProcessor(
    CreditCardPayment('1234-5678-9012-3456', '123')
  );
  await creditCardProcessor.process(100.0);
  
  // طريقة دفع جديدة - مش محتاج تعديل!
  final applePayProcessor = PaymentProcessor(
    ApplePayPayment('user@example.com')
  );
  await applePayProcessor.process(100.0);
}

// طريقة دفع جديدة - تمتدّد من غير تعديل
class ApplePayPayment implements PaymentMethod {
  final String appleId;
  
  ApplePayPayment(this.appleId);
  
  @override
  Future<void> processPayment(double amount) async {
    print('Processing Apple Pay payment of \$$amount');
    await Future.delayed(Duration(seconds: 1));
    print('Payment successful via Apple Pay');
  }
}
```

### مثال Flutter Widget مع التجريدات

```dart
// ❌ سيء: لازم تعدل الـ widget لكل نوع إشعار
class NotificationWidget extends StatelessWidget {
  final String type;
  final String message;
  
  NotificationWidget(this.type, this.message);
  
  @override
  Widget build(BuildContext context) {
    if (type == 'success') {
      return Container(
        color: Colors.green,
        child: Text(message),
      );
    } else if (type == 'error') {
      return Container(
        color: Colors.red,
        child: Text(message),
      );
    } else if (type == 'warning') {
      return Container(
        color: Colors.orange,
        child: Text(message),
      );
    }
    // لازم تعدل لكل نوع إشعار جديد!
    return Container();
  }
}
```

باستخدام التجريد:

```dart
// ✅ كويس: التجريد بيمكّن OCP
abstract class NotificationStyle {
  Color get backgroundColor;
  Color get textColor;
  IconData get icon;
}

class SuccessNotificationStyle implements NotificationStyle {
  @override
  Color get backgroundColor => Colors.green;
  
  @override
  Color get textColor => Colors.white;
  
  @override
  IconData get icon => Icons.check_circle;
}

class ErrorNotificationStyle implements NotificationStyle {
  @override
  Color get backgroundColor => Colors.red;
  
  @override
  Color get textColor => Colors.white;
  
  @override
  IconData get icon => Icons.error;
}

class WarningNotificationStyle implements NotificationStyle {
  @override
  Color get backgroundColor => Colors.orange;
  
  @override
  Color get textColor => Colors.white;
  
  @override
  IconData get icon => Icons.warning;
}

// الـ widget - مغلق للتعديل، مفتوح للامتداد
class NotificationWidget extends StatelessWidget {
  final String message;
  final NotificationStyle style;
  
  NotificationWidget({
    required this.message,
    required this.style,
  });
  
  @override
  Widget build(BuildContext context) {
    return Container(
      color: style.backgroundColor,
      child: Row(
        children: [
          Icon(style.icon, color: style.textColor),
          SizedBox(width: 8),
          Text(
            message,
            style: TextStyle(color: style.textColor),
          ),
        ],
      ),
    );
  }
}

// الاستخدام - ممكن تضيف أنواع إشعار جديدة من غير تعديل الـ widget
void main() {
  runApp(MaterialApp(
    home: Scaffold(
      body: Column(
        children: [
          NotificationWidget(
            message: 'Success!',
            style: SuccessNotificationStyle(),
          ),
          // نوع إشعار جديد - مش محتاج تعديل!
          NotificationWidget(
            message: 'Info message',
            style: InfoNotificationStyle(),
          ),
        ],
      ),
    ),
  ));
}

// نمط إشعار جديد - تمتدّد من غير تعديل
class InfoNotificationStyle implements NotificationStyle {
  @override
  Color get backgroundColor => Colors.blue;
  
  @override
  Color get textColor => Colors.white;
  
  @override
  IconData get icon => Icons.info;
}
```

## OCP من خلال الوراثة (Inheritance)

الوراثة هي طريقة واحدة لتطبيق OCP. بعمل كلاس أساسي وتمديده، نقدر نضيف وظائف جديدة من غير تعديل الكلاس الأساسي.

### إزاي الوراثة تمكّن OCP

1. **الكلاس الأساسي مغلق**: الكلاس الأساسي بيعرّف السلوك الأساسي ومش محتاج يتغير
2. **الـ subclasses تمتدّد**: الـ subclasses الجديدة تقدر تمتدّد الوظيفة من غير تعديل الأساس
3. **تعدد الأشكال (Polymorphism)**: الكود اللي بيستخدم الكلاس الأساسي يقدر يتعامل مع أي subclass

### مثال: رسم الأشكال

```dart
// ❌ سيء: لازم تعدل لكل شكل جديد
class ShapeDrawer {
  void draw(String shapeType) {
    if (shapeType == 'circle') {
      print('Drawing a circle');
    } else if (shapeType == 'rectangle') {
      print('Drawing a rectangle');
    } else if (shapeType == 'triangle') {
      print('Drawing a triangle');
    }
    // لازم تعدل لكل شكل جديد!
  }
  
  double calculateArea(String shapeType, Map<String, double> params) {
    if (shapeType == 'circle') {
      return 3.14159 * params['radius']! * params['radius']!;
    } else if (shapeType == 'rectangle') {
      return params['width']! * params['height']!;
    }
    // لازم تعدل لكل شكل جديد!
    return 0;
  }
}
```

باستخدام الوراثة:

```dart
// ✅ كويس: الوراثة تمكّن OCP
abstract class Shape {
  void draw();
  double calculateArea();
}

class Circle extends Shape {
  final double radius;
  
  Circle(this.radius);
  
  @override
  void draw() {
    print('Drawing a circle with radius $radius');
  }
  
  @override
  double calculateArea() {
    return 3.14159 * radius * radius;
  }
}

class Rectangle extends Shape {
  final double width;
  final double height;
  
  Rectangle(this.width, this.height);
  
  @override
  void draw() {
    print('Drawing a rectangle ${width}x$height');
  }
  
  @override
  double calculateArea() {
    return width * height;
  }
}

class Triangle extends Shape {
  final double base;
  final double height;
  
  Triangle(this.base, this.height);
  
  @override
  void draw() {
    print('Drawing a triangle with base $base and height $height');
  }
  
  @override
  double calculateArea() {
    return 0.5 * base * height;
  }
}

// رسم الأشكال - مغلق للتعديل، مفتوح للامتداد
class ShapeDrawer {
  void drawShape(Shape shape) {
    shape.draw();
  }
  
  double getArea(Shape shape) {
    return shape.calculateArea();
  }
}

// الاستخدام
void main() {
  final drawer = ShapeDrawer();
  
  final circle = Circle(5.0);
  drawer.drawShape(circle);
  print('Area: ${drawer.getArea(circle)}');
  
  // شكل جديد - مش محتاج تعديل!
  final pentagon = Pentagon(5.0);
  drawer.drawShape(pentagon);
  print('Area: ${drawer.getArea(pentagon)}');
}

// شكل جديد - تمتدّد من غير تعديل
class Pentagon extends Shape {
  final double sideLength;
  
  Pentagon(this.sideLength);
  
  @override
  void draw() {
    print('Drawing a pentagon with side length $sideLength');
  }
  
  @override
  double calculateArea() {
    // حساب مبسّط
    return 1.72048 * sideLength * sideLength;
  }
}
```

### مثال Flutter: مصدّري البيانات

```dart
// ❌ سيء: لازم تعدل لكل صيغة تصدير
class DataExporter {
  void export(List<Map<String, dynamic>> data, String format) {
    if (format == 'json') {
      print(jsonEncode(data));
    } else if (format == 'csv') {
      // منطق تصدير CSV
      final csv = data.map((row) => row.values.join(',')).join('\n');
      print(csv);
    } else if (format == 'xml') {
      // منطق تصدير XML
      print('<data>...</data>');
    }
    // لازم تعدل لكل صيغة جديدة!
  }
}
```

باستخدام الوراثة:

```dart
// ✅ كويس: الوراثة تمكّن OCP
abstract class DataExporter {
  void export(List<Map<String, dynamic>> data);
}

class JsonExporter extends DataExporter {
  @override
  void export(List<Map<String, dynamic>> data) {
    print(jsonEncode(data));
  }
}

class CsvExporter extends DataExporter {
  @override
  void export(List<Map<String, dynamic>> data) {
    final headers = data.first.keys.join(',');
    final rows = data.map((row) => row.values.join(',')).join('\n');
    print('$headers\n$rows');
  }
}

class XmlExporter extends DataExporter {
  @override
  void export(List<Map<String, dynamic>> data) {
    final xml = StringBuffer('<data>');
    for (final row in data) {
      xml.write('<row>');
      row.forEach((key, value) {
        xml.write('<$key>$value</$key>');
      });
      xml.write('</row>');
    }
    xml.write('</data>');
    print(xml.toString());
  }
}

// مدير التصدير - مغلق للتعديل، مفتوح للامتداد
class ExportManager {
  final DataExporter _exporter;
  
  ExportManager(this._exporter);
  
  void exportData(List<Map<String, dynamic>> data) {
    _exporter.export(data);
  }
}

// الاستخدام
void main() {
  final data = [
    {'name': 'John', 'age': 30},
    {'name': 'Jane', 'age': 25},
  ];
  
  final jsonManager = ExportManager(JsonExporter());
  jsonManager.exportData(data);
  
  // صيغة تصدير جديدة - مش محتاج تعديل!
  final pdfManager = ExportManager(PdfExporter());
  pdfManager.exportData(data);
}

// مصدّر جديد - تمتدّد من غير تعديل
class PdfExporter extends DataExporter {
  @override
  void export(List<Map<String, dynamic>> data) {
    // منطق تصدير PDF
    print('Exporting to PDF format...');
    // تفاصيل التطبيق
  }
}
```

## OCP من خلال التركيب (Composition)

التركيب غالباً أفضل من الوراثة لتطبيق OCP. التركيب بيعطي مرونة أكتر وبيتجنب قيود التسلسلات الوراثية.

### التركيب مقابل الوراثة

- **الوراثة**: علاقة "هو" (Circle هو Shape)
- **التركيب**: علاقة "عنده" (Calculator عنده Strategy)

### ليه التركيب غالباً أحسن

1. **المرونة**: ممكن تغير السلوك في وقت التشغيل
2. **تجنب التسلسلات العميقة**: مش محتاج تسلسلات وراثية معقدة
3. **سلوكيات متعددة**: ممكن تركب استراتيجيات كتير
4. **سهولة الاختبار**: ممكن تعمل mock للسلوكيات المركبة بسهولة

### مثال: نظام الإشعارات

```dart
// ❌ سيء: لازم تعدل لكل قناة إشعار
class NotificationService {
  void send(String message, String channel) {
    if (channel == 'email') {
      // منطق إرسال الإيميل
      print('Sending email: $message');
    } else if (channel == 'sms') {
      // منطق SMS
      print('Sending SMS: $message');
    } else if (channel == 'push') {
      // منطق الإشعارات الفورية
      print('Sending push notification: $message');
    }
    // لازم تعدل لكل قناة جديدة!
  }
}
```

باستخدام التركيب:

```dart
// ✅ كويس: التركيب بيمكّن OCP
abstract class NotificationChannel {
  Future<void> send(String message);
}

class EmailChannel implements NotificationChannel {
  final String recipient;
  
  EmailChannel(this.recipient);
  
  @override
  Future<void> send(String message) async {
    // منطق إرسال الإيميل
    print('Sending email to $recipient: $message');
    await Future.delayed(Duration(seconds: 1));
    print('Email sent successfully');
  }
}

class SmsChannel implements NotificationChannel {
  final String phoneNumber;
  
  SmsChannel(this.phoneNumber);
  
  @override
  Future<void> send(String message) async {
    // منطق SMS
    print('Sending SMS to $phoneNumber: $message');
    await Future.delayed(Duration(seconds: 1));
    print('SMS sent successfully');
  }
}

class PushChannel implements NotificationChannel {
  final String deviceToken;
  
  PushChannel(this.deviceToken);
  
  @override
  Future<void> send(String message) async {
    // منطق الإشعارات الفورية
    print('Sending push notification to $deviceToken: $message');
    await Future.delayed(Duration(seconds: 1));
    print('Push notification sent successfully');
  }
}

// خدمة الإشعارات - مغلقة للتعديل، مفتوحة للامتداد
class NotificationService {
  final List<NotificationChannel> _channels;
  
  NotificationService(this._channels);
  
  Future<void> send(String message) async {
    for (final channel in _channels) {
      await channel.send(message);
    }
  }
  
  // ممكن تضيف قنوات ديناميكياً
  void addChannel(NotificationChannel channel) {
    _channels.add(channel);
  }
}

// الاستخدام
void main() async {
  final service = NotificationService([
    EmailChannel('user@example.com'),
    SmsChannel('+1234567890'),
  ]);
  
  await service.send('Hello, world!');
  
  // قناة جديدة - مش محتاج تعديل!
  service.addChannel(SlackChannel('#general'));
  await service.send('New message');
}

// قناة جديدة - تمتدّد من غير تعديل
class SlackChannel implements NotificationChannel {
  final String channel;
  
  SlackChannel(this.channel);
  
  @override
  Future<void> send(String message) async {
    print('Sending Slack message to $channel: $message');
    await Future.delayed(Duration(seconds: 1));
    print('Slack message sent successfully');
  }
}
```

### مثال Flutter: نظام السمات

```dart
// ❌ سيء: لازم تعدل لكل سمة
class ThemeManager {
  ThemeData getTheme(String themeName) {
    if (themeName == 'light') {
      return ThemeData(
        brightness: Brightness.light,
        primaryColor: Colors.blue,
      );
    } else if (themeName == 'dark') {
      return ThemeData(
        brightness: Brightness.dark,
        primaryColor: Colors.blue,
      );
    } else if (themeName == 'high_contrast') {
      return ThemeData(
        brightness: Brightness.dark,
        primaryColor: Colors.yellow,
      );
    }
    // لازم تعدل لكل سمة جديدة!
    return ThemeData();
  }
}
```

باستخدام التركيب:

```dart
// ✅ كويس: التركيب بيمكّن OCP
abstract class ThemeStrategy {
  ThemeData getTheme();
}

class LightThemeStrategy implements ThemeStrategy {
  @override
  ThemeData getTheme() {
    return ThemeData(
      brightness: Brightness.light,
      primaryColor: Colors.blue,
      scaffoldBackgroundColor: Colors.white,
    );
  }
}

class DarkThemeStrategy implements ThemeStrategy {
  @override
  ThemeData getTheme() {
    return ThemeData(
      brightness: Brightness.dark,
      primaryColor: Colors.blue,
      scaffoldBackgroundColor: Colors.black,
    );
  }
}

class HighContrastThemeStrategy implements ThemeStrategy {
  @override
  ThemeData getTheme() {
    return ThemeData(
      brightness: Brightness.dark,
      primaryColor: Colors.yellow,
      scaffoldBackgroundColor: Colors.black,
      textTheme: TextTheme(
        bodyText1: TextStyle(color: Colors.white, fontSize: 16),
      ),
    );
  }
}

// مدير السمات - مغلق للتعديل، مفتوح للامتداد
class ThemeManager {
  ThemeStrategy _strategy;
  
  ThemeManager(this._strategy);
  
  ThemeData getTheme() {
    return _strategy.getTheme();
  }
  
  void setStrategy(ThemeStrategy strategy) {
    _strategy = strategy;
  }
}

// الاستخدام في تطبيق Flutter
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final themeManager = ThemeManager(LightThemeStrategy());
    
    return MaterialApp(
      theme: themeManager.getTheme(),
      home: HomeScreen(),
    );
  }
}

// سمة جديدة - تمتدّد من غير تعديل
class CustomThemeStrategy implements ThemeStrategy {
  final Color primaryColor;
  final Color backgroundColor;
  
  CustomThemeStrategy({
    required this.primaryColor,
    required this.backgroundColor,
  });
  
  @override
  ThemeData getTheme() {
    return ThemeData(
      brightness: Brightness.light,
      primaryColor: primaryColor,
      scaffoldBackgroundColor: backgroundColor,
    );
  }
}
```

### مثال متقدم: نظام التصفية

```dart
// ✅ كويس: التركيب مع فلاتر متعددة
abstract class Filter<T> {
  bool apply(T item);
}

class PriceFilter implements Filter<Product> {
  final double minPrice;
  final double maxPrice;
  
  PriceFilter({required this.minPrice, required this.maxPrice});
  
  @override
  bool apply(Product item) {
    return item.price >= minPrice && item.price <= maxPrice;
  }
}

class CategoryFilter implements Filter<Product> {
  final String category;
  
  CategoryFilter(this.category);
  
  @override
  bool apply(Product item) {
    return item.category == category;
  }
}

class RatingFilter implements Filter<Product> {
  final double minRating;
  
  RatingFilter(this.minRating);
  
  @override
  bool apply(Product item) {
    return item.rating >= minRating;
  }
}

// فلتر المنتجات - مغلق للتعديل، مفتوح للامتداد
class ProductFilter {
  final List<Filter<Product>> _filters;
  
  ProductFilter(this._filters);
  
  List<Product> filter(List<Product> products) {
    return products.where((product) {
      return _filters.every((filter) => filter.apply(product));
    }).toList();
  }
  
  void addFilter(Filter<Product> filter) {
    _filters.add(filter);
  }
}

// الاستخدام
void main() {
  final products = [
    Product(name: 'Laptop', price: 1000, category: 'Electronics', rating: 4.5),
    Product(name: 'Book', price: 20, category: 'Books', rating: 4.8),
    Product(name: 'Phone', price: 800, category: 'Electronics', rating: 4.2),
  ];
  
  final filter = ProductFilter([
    PriceFilter(minPrice: 100, maxPrice: 900),
    CategoryFilter('Electronics'),
    RatingFilter(4.0),
  ]);
  
  final filtered = filter.filter(products);
  print(filtered); // بس المنتجات اللي بتطابق كل الفلاتر
  
  // فلتر جديد - مش محتاج تعديل!
  filter.addFilter(AvailabilityFilter(true));
}

// فلتر جديد - تمتدّد من غير تعديل
class AvailabilityFilter implements Filter<Product> {
  final bool inStock;
  
  AvailabilityFilter(this.inStock);
  
  @override
  bool apply(Product item) {
    return item.inStock == inStock;
  }
}

class Product {
  final String name;
  final double price;
  final String category;
  final double rating;
  final bool inStock;
  
  Product({
    required this.name,
    required this.price,
    required this.category,
    required this.rating,
    this.inStock = true,
  });
}
```

## أفضل الممارسات

### 1. حدد نقاط الامتداد باكراً

دور على الأماكن اللي الوظائف الجديدة غالباً هتضاف فيها:
- طرق الدفع
- صيغ التصدير
- قنوات الإشعارات
- قواعد التحقق
- سمات الواجهة

### 2. استخدم التجريدات بحكمة

- متفرطش في التجريد: اعمل تجريدات بس لما الامتداد محتمل
- خلي التجريدات بسيطة: ركّز على السلوك الأساسي
- وثّق العقد: خلي واضح إيه اللي التطبيقات لازم تعمله

### 3. فضّل التركيب على الوراثة

- استخدم التركيب للسلوك اللي ممكن يتغير
- استخدم الوراثة للعلاقات اللي فعلاً "هو"
- التركيب بيعطي مرونة أكتر

### 4. صمّم للامتداد

- خلي الكلاسات الأساسية ثابتة: مش محتاجين يتغيروا كتير
- استخدم dependency injection: بيعمل الكود مرن أكتر وقابل للاختبار
- خلي نقاط الامتداد واضحة: خلي واضح إزاي تمتدّد

### 5. اختبر الامتدادات منفصلة

- كل امتداد لازم يكون قابل للاختبار منفصل
- استخدم dependency injection للاختبار
- اعمل mock للاعتمادات عشان تختبر السلوك

## الخلاصة

مبدأ الفتح/الإغلاق بيمكّنك:
- **تمتدّد الوظائف** من غير تعديل الكود الموجود
- **تقلل المخاطر** بترك الكود اللي شغال مش متلمس
- **تحسّن التعاون** بسماح التطوير المتوازي
- **تعمل سوفت وير** سهل الصيانة بيتطور بسلاسة

النقاط الأساسية:
- **التجريدات** هي أساس OCP
- **الوراثة** ممكن تطبّق OCP للعلاقات "هو"
- **التركيب** غالباً مفضّل للمرونة
- **صمّم للامتداد** من الأول

تذكر: **مفتوح للامتداد، مغلق للتعديل.**

