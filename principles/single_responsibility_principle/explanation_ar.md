# مبدأ المسؤولية الواحدة (Single Responsibility Principle)

## فهم أساسيات SRP

مبدأ المسؤولية الواحدة (SRP) هو أول مبدأ من مبادئ SOLID الخمسة في البرمجة الكائنية. المبدأ يقول:

> **كل كلاس لازم يكون عنده سبب واحد بس يتغير بسببه.**

يعني كل كلاس لازم يكون عنده شغل واحد بس. المبدأ ده مهم جداً علشان تكتب كود سهل الصيانة والاختبار والتوسع.

### ليه SRP مهم؟

لما كلاس يكون عنده أكتر من مسؤولية، بيفضل:
- **صعب الفهم**: المطور محتاج يفهم أكتر من حاجة عشان يتعامل مع الكلاس
- **صعب الاختبار**: محتاج تعمل mock لأكتر من dependency وتختبر سلوكيات مختلفة
- **صعب الصيانة**: أي تغيير في مسؤولية ممكن ياثر على التانية
- **صعب إعادة الاستخدام**: مش ممكن تستخدم الكلاس من غير ما تحضر كل المسؤوليات بتاعته

### الفكرة الأساسية

فكر في SRP زي العامل في المصنع. كل عامل عنده شغل واحد:
- اللحام يلحم
- الدهان يدهن
- المفتش يفتش

بالظبط نفس الحاجة في البرمجة:
- `UserRepository` يتعامل مع بيانات المستخدم
- `EmailService` يبعت إيميلات
- `PasswordHasher` يشفّر الباسورد

### مثال واقعي من Flutter

تخيل عندك تطبيق Flutter بيدير تسجيل الدخول. من غير SRP ممكن يكون عندك:

```dart
// ❌ سيء: أكتر من مسؤولية
class UserManager {
  // إدارة بيانات المستخدم
  Future<User?> getUser(String id) async {
    // جلب من قاعدة البيانات
  }
  
  void saveUser(User user) {
    // حفظ في قاعدة البيانات
  }
  
  // تسجيل الدخول
  Future<bool> login(String email, String password) async {
    // التحقق من البيانات
  }
  
  // إرسال الإيميل
  void sendWelcomeEmail(User user) {
    // إرسال إيميل
  }
  
  // إدارة الباسورد
  String hashPassword(String password) {
    // تشفير الباسورد
  }
}
```

الكلاس ده عنده مسؤوليات كتير:
1. حفظ البيانات (عمليات قاعدة البيانات)
2. منطق تسجيل الدخول
3. إرسال الإيميلات
4. تشفير الباسورد

مع SRP، بنفصل المسؤوليات دي:

```dart
// ✅ كويس: مسؤولية واحدة لكل كلاس
class UserRepository {
  Future<User?> getUser(String id) async {
    // بس يتعامل مع عمليات البيانات
  }
  
  Future<void> saveUser(User user) async {
    // بس يتعامل مع عمليات البيانات
  }
}

class AuthService {
  final UserRepository _userRepository;
  final PasswordHasher _passwordHasher;
  
  AuthService(this._userRepository, this._passwordHasher);
  
  Future<bool> login(String email, String password) async {
    // بس يتعامل مع منطق تسجيل الدخول
    final user = await _userRepository.getUserByEmail(email);
    if (user == null) return false;
    
    final hashedPassword = _passwordHasher.hash(password);
    return hashedPassword == user.hashedPassword;
  }
}

class EmailService {
  void sendWelcomeEmail(User user) {
    // بس يتعامل مع عمليات الإيميل
  }
}

class PasswordHasher {
  String hash(String password) {
    // بس يتعامل مع تشفير الباسورد
  }
}
```

## إيه هو انتهاك SRP؟

انتهاك SRP بيحصل لما كلاس يكون عنده أكتر من سبب واحد يتغير بسببه. دي علامات شائعة لانتهاك SRP:

### علامات انتهاك SRP

1. **استخدام "و" في وصف الكلاس**
   - "الكلاس ده بيدير تسجيل الدخول **و** بيبعت إيميلات **و** بيدير بيانات المستخدم"
   - لو محتاج تستخدم "و" عشان توصف الكلاس، غالباً بيخالف SRP

2. **عدد كبير من الـ methods**
   - الكلاسات اللي عندها 10+ methods غالباً بتمزج مسؤوليات

3. **اعتمادات متعددة**
   - كلاس معتمد على خدمات كتير مختلفة غالباً بيعمل أكتر من اللازم

4. **صعب الاختبار**
   - لو محتاج تعمل mock لخدمات كتير عشان تختبر، غالباً SRP اتنتهاك

5. **تغييرات متكررة**
   - لو أجزاء مختلفة من الكلاس بتتغير لأسباب مش متصلة، دي علامة

### مثال: انتهاك في Flutter Widget

```dart
// ❌ سيء: بيخالف SRP
class UserProfileWidget extends StatefulWidget {
  @override
  _UserProfileWidgetState createState() => _UserProfileWidgetState();
}

class _UserProfileWidgetState extends State<UserProfileWidget> {
  User? _user;
  bool _isLoading = false;
  String? _error;
  
  @override
  void initState() {
    super.initState();
    _loadUser();
  }
  
  // المسؤولية 1: جلب البيانات
  Future<void> _loadUser() async {
    setState(() => _isLoading = true);
    try {
      final response = await http.get(Uri.parse('https://api.example.com/user'));
      _user = User.fromJson(jsonDecode(response.body));
    } catch (e) {
      _error = e.toString();
    } finally {
      setState(() => _isLoading = false);
    }
  }
  
  // المسؤولية 2: التحقق من البيانات
  bool _validateUser(User user) {
    return user.email.isNotEmpty && user.name.length > 2;
  }
  
  // المسؤولية 3: تنسيق البيانات
  String _formatUserData(User user) {
    return '${user.name} (${user.email})';
  }
  
  // المسؤولية 4: حفظ البيانات محلياً
  Future<void> _saveUserLocally(User user) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('user', jsonEncode(user.toJson()));
  }
  
  @override
  Widget build(BuildContext context) {
    // المسؤولية 5: عرض الواجهة
    if (_isLoading) return CircularProgressIndicator();
    if (_error != null) return Text('Error: $_error');
    if (_user == null) return Text('No user');
    
    return Column(
      children: [
        Text(_formatUserData(_user!)),
        ElevatedButton(
          onPressed: () => _saveUserLocally(_user!),
          child: Text('Save'),
        ),
      ],
    );
  }
}
```

الـ widget ده عنده 5 مسؤوليات! خلينا نصلحه:

```dart
// ✅ كويس: مسؤوليات منفصلة

// المسؤولية 1: جلب البيانات
class UserRepository {
  Future<User> fetchUser() async {
    final response = await http.get(Uri.parse('https://api.example.com/user'));
    return User.fromJson(jsonDecode(response.body));
  }
}

// المسؤولية 2: التحقق من البيانات
class UserValidator {
  bool validate(User user) {
    return user.email.isNotEmpty && user.name.length > 2;
  }
}

// المسؤولية 3: تنسيق البيانات
class UserFormatter {
  String format(User user) {
    return '${user.name} (${user.email})';
  }
}

// المسؤولية 4: حفظ البيانات محلياً
class UserLocalStorage {
  Future<void> save(User user) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('user', jsonEncode(user.toJson()));
  }
}

// المسؤولية 5: عرض الواجهة (بس الواجهة)
class UserProfileWidget extends StatefulWidget {
  @override
  _UserProfileWidgetState createState() => _UserProfileWidgetState();
}

class _UserProfileWidgetState extends State<UserProfileWidget> {
  final _repository = UserRepository();
  final _validator = UserValidator();
  final _formatter = UserFormatter();
  final _storage = UserLocalStorage();
  
  User? _user;
  bool _isLoading = false;
  String? _error;
  
  @override
  void initState() {
    super.initState();
    _loadUser();
  }
  
  Future<void> _loadUser() async {
    setState(() => _isLoading = true);
    try {
      final user = await _repository.fetchUser();
      if (_validator.validate(user)) {
        _user = user;
      } else {
        _error = 'Invalid user data';
      }
    } catch (e) {
      _error = e.toString();
    } finally {
      setState(() => _isLoading = false);
    }
  }
  
  @override
  Widget build(BuildContext context) {
    if (_isLoading) return CircularProgressIndicator();
    if (_error != null) return Text('Error: $_error');
    if (_user == null) return Text('No user');
    
    return Column(
      children: [
        Text(_formatter.format(_user!)),
        ElevatedButton(
          onPressed: () => _storage.save(_user!),
          child: Text('Save'),
        ),
      ],
    );
  }
}
```

## إعادة هيكلة الكلاس الضخم (Monolithic Class Refactoring)

الكلاس الضخم (Monolithic Class) هو كلاس كبير بيعمل أكتر من اللازم. إعادة الهيكلة بتتضمن:
1. تحديد المسؤوليات المميزة
2. استخراج كل مسؤولية في كلاس منفصل
3. استخدام dependency injection للربط بينهم

### مثال خطوة بخطوة لإعادة الهيكلة

خلينا نعيد هيكلة كلاس `ShoppingCart` الضخم:

#### الخطوة 1: تحديد الكلاس الضخم

```dart
// ❌ سيء: كلاس ضخم
class ShoppingCart {
  final List<CartItem> _items = [];
  double _total = 0;
  
  // المسؤولية 1: إدارة العناصر
  void addItem(Product product, int quantity) {
    _items.add(CartItem(product, quantity));
    _calculateTotal();
  }
  
  void removeItem(String productId) {
    _items.removeWhere((item) => item.product.id == productId);
    _calculateTotal();
  }
  
  // المسؤولية 2: حساب السعر
  void _calculateTotal() {
    _total = _items.fold(0, (sum, item) => sum + item.total);
  }
  
  // المسؤولية 3: تطبيق الخصم
  void applyDiscount(String code) {
    if (code == 'SAVE10') {
      _total *= 0.9;
    } else if (code == 'SAVE20') {
      _total *= 0.8;
    }
  }
  
  // المسؤولية 4: حساب الضريبة
  double calculateTax(double taxRate) {
    return _total * taxRate;
  }
  
  // المسؤولية 5: حفظ البيانات
  Future<void> saveToDatabase() async {
    final db = await Database.open();
    await db.insert('cart', {
      'items': jsonEncode(_items.map((i) => i.toJson()).toList()),
      'total': _total,
    });
  }
  
  // المسؤولية 6: تحويل البيانات
  Map<String, dynamic> toJson() {
    return {
      'items': _items.map((i) => i.toJson()).toList(),
      'total': _total,
    };
  }
  
  // المسؤولية 7: التحقق
  bool validate() {
    return _items.isNotEmpty && _total > 0;
  }
  
  List<CartItem> get items => _items;
  double get total => _total;
}
```

#### الخطوة 2: استخراج كل مسؤولية

```dart
// ✅ كويس: مسؤوليات منفصلة

// المسؤولية 1: إدارة العناصر
class CartItemManager {
  final List<CartItem> _items = [];
  
  void addItem(Product product, int quantity) {
    _items.add(CartItem(product, quantity));
  }
  
  void removeItem(String productId) {
    _items.removeWhere((item) => item.product.id == productId);
  }
  
  List<CartItem> get items => List.unmodifiable(_items);
  bool get isEmpty => _items.isEmpty;
}

// المسؤولية 2: حساب السعر
class PriceCalculator {
  double calculateTotal(List<CartItem> items) {
    return items.fold(0, (sum, item) => sum + item.total);
  }
}

// المسؤولية 3: تطبيق الخصم
class DiscountApplier {
  final Map<String, double> _discounts = {
    'SAVE10': 0.9,
    'SAVE20': 0.8,
    'SAVE30': 0.7,
  };
  
  double applyDiscount(double total, String code) {
    final discount = _discounts[code] ?? 1.0;
    return total * discount;
  }
}

// المسؤولية 4: حساب الضريبة
class TaxCalculator {
  double calculate(double subtotal, double taxRate) {
    return subtotal * taxRate;
  }
}

// المسؤولية 5: حفظ البيانات
class CartRepository {
  Future<void> save(List<CartItem> items, double total) async {
    final db = await Database.open();
    await db.insert('cart', {
      'items': jsonEncode(items.map((i) => i.toJson()).toList()),
      'total': total,
    });
  }
  
  Future<CartData> load() async {
    final db = await Database.open();
    final data = await db.query('cart');
    // تحليل وإرجاع البيانات
  }
}

// المسؤولية 6: تحويل البيانات
class CartSerializer {
  Map<String, dynamic> toJson(List<CartItem> items, double total) {
    return {
      'items': items.map((i) => i.toJson()).toList(),
      'total': total,
    };
  }
  
  CartData fromJson(Map<String, dynamic> json) {
    // تحليل وإرجاع البيانات
  }
}

// المسؤولية 7: التحقق
class CartValidator {
  bool validate(List<CartItem> items, double total) {
    return items.isNotEmpty && total > 0;
  }
}

// ShoppingCart بعد إعادة الهيكلة - دلوقتي بس بيدير التنسيق
class ShoppingCart {
  final CartItemManager _itemManager;
  final PriceCalculator _priceCalculator;
  final DiscountApplier _discountApplier;
  final TaxCalculator _taxCalculator;
  final CartRepository _repository;
  final CartSerializer _serializer;
  final CartValidator _validator;
  
  double _total = 0;
  
  ShoppingCart({
    CartItemManager? itemManager,
    PriceCalculator? priceCalculator,
    DiscountApplier? discountApplier,
    TaxCalculator? taxCalculator,
    CartRepository? repository,
    CartSerializer? serializer,
    CartValidator? validator,
  })  : _itemManager = itemManager ?? CartItemManager(),
        _priceCalculator = priceCalculator ?? PriceCalculator(),
        _discountApplier = discountApplier ?? DiscountApplier(),
        _taxCalculator = taxCalculator ?? TaxCalculator(),
        _repository = repository ?? CartRepository(),
        _serializer = serializer ?? CartSerializer(),
        _validator = validator ?? CartValidator();
  
  void addItem(Product product, int quantity) {
    _itemManager.addItem(product, quantity);
    _recalculateTotal();
  }
  
  void removeItem(String productId) {
    _itemManager.removeItem(productId);
    _recalculateTotal();
  }
  
  void applyDiscount(String code) {
    _total = _discountApplier.applyDiscount(_total, code);
  }
  
  double calculateTax(double taxRate) {
    return _taxCalculator.calculate(_total, taxRate);
  }
  
  void _recalculateTotal() {
    _total = _priceCalculator.calculateTotal(_itemManager.items);
  }
  
  Future<void> saveToDatabase() async {
    await _repository.save(_itemManager.items, _total);
  }
  
  Map<String, dynamic> toJson() {
    return _serializer.toJson(_itemManager.items, _total);
  }
  
  bool validate() {
    return _validator.validate(_itemManager.items, _total);
  }
  
  List<CartItem> get items => _itemManager.items;
  double get total => _total;
}
```

### فوائد إعادة الهيكلة

1. **سهولة الاختبار**: كل كلاس ممكن يتختبر منفصل
2. **سهولة الصيانة**: التغييرات في مسؤولية واحدة مش بتاثر على التانية
3. **إعادة الاستخدام**: كل كلاس ممكن يتستخدم في سياقات مختلفة
4. **سهولة القراءة**: الكلاسات الصغيرة والمركزة أسهل في الفهم
5. **المرونة**: سهل تبديل التطبيقات (مثلاً استراتيجيات خصم مختلفة)

### أفضل الممارسات

1. **ابدأ صغير**: اعمل إعادة هيكلة تدريجية، مسؤولية واحدة في المرة
2. **استخدم dependency injection**: بيعمل الكلاسات أسهل في الاختبار والمرونة
3. **خلي المنطق المتصل مع بعض**: متفرقش أكتر من اللازم (مثلاً getter/setter)
4. **وثّق المسؤوليات**: استخدم أسماء واضحة للكلاسات والـ methods
5. **اختبر بعد إعادة الهيكلة**: تأكد إن السلوك لسه نفس الحاجة

## الخلاصة

مبدأ المسؤولية الواحدة بيتكلم عن إنشاء كلاسات مركزة وسهلة الصيانة. لما نضمن إن كل كلاس عنده سبب واحد بس يتغير بسببه، بنخلي الكود:
- أسهل في الفهم
- أسهل في الاختبار
- أسهل في الصيانة
- أكثر قابلية لإعادة الاستخدام

تذكر: **كلاس واحد، شغل واحد.**

