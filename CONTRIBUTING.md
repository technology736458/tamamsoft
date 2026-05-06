# كيفية المساهمة في Tamamsoft ERP

نشكرك على اهتمامك بالمساهمة في تطوير Tamamsoft ERP!

## 📋 كيفية المساهمة

### 1. Fork المشروع
```bash
# اضغط على زر Fork في صفحة GitHub
```

### 2. Clone المشروع
```bash
git clone https://github.com/your-username/tamamsoft-erp.git
cd tamamsoft-erp
```

### 3. إنشاء فرع جديد
```bash
git checkout -b feature/your-feature-name
```

### 4. إجراء التغييرات
- قم بتعديل الكود
- أضف اختبارات إذا لزم الأمر
- قم بتشغيل linting

### 5. اختبار التغييرات
```bash
# اختبار Frontend
npm run dev

# اختبار Backend
cd backend
npm run dev

# تشغيل الاختبارات
npm run test
```

### 6. Commit التغييرات
```bash
git add .
git commit -m "feat: add new feature"
```

### 7. Push إلى الفرع
```bash
git push origin feature/your-feature-name
```

### 8. إنشاء Pull Request
- اذهب إلى صفحة GitHub الأصلية
- اضغط على "Compare & pull request"
- املأ معلومات الـ PR

---

## 📝 دليل كتابة Commit Messages

### أنواع الـ Commits
- `feat`: ميزة جديدة
- `fix`: إصلاح خطأ
- `docs`: تحديث التوثيق
- `style`: تنسيق الكود (لا يؤثر على التشغيل)
- `refactor`: إعادة هيكلة الكود
- `test`: إضافة أو تعديل الاختبارات
- `chore`: تحديثات البنية التحتية

### أمثلة
```bash
feat: add customer management module
fix: resolve invoice calculation bug
docs: update README with new features
refactor: improve API response structure
```

---

## 🎨 معايير الكود

### Frontend (React + TypeScript)
```typescript
// ✅ استخدام TypeScript
interface User {
  id: string;
  name: string;
}

// ✅ استخدام Functional Components
const MyComponent = () => {
  return <div>Hello</div>;
};

// ✅ استخدام Hooks
const [state, setState] = useState<string>('');
```

### Backend (NestJS)
```typescript
// ✅ استخدام Dependency Injection
@Injectable()
export class MyService {
  constructor(@InjectRepository(User) private repo: Repository<User>) {}
}

// ✅ استخدام DTOs للتحقق من البيانات
class CreateUserDto {
  @IsString()
  name: string;
}
```

---

## 🧪 الاختبارات

### تشغيل الاختبارات
```bash
# Frontend tests
npm run test

# Backend tests
cd backend
npm run test

# Test coverage
npm run test:coverage
```

### كتابة الاختبارات
```typescript
// Example test
describe('AuthService', () => {
  it('should login successfully', async () => {
    const result = await authService.login('test@test.com', 'password');
    expect(result.success).toBe(true);
  });
});
```

---

## 📦 البنية المطلوبة

```
tamamsoft/
├── src/
│   ├── components/     # مكونات React قابلة لإعادة الاستخدام
│   ├── pages/          # صفحات التطبيق
│   ├── hooks/          # Custom Hooks
│   ├── lib/            # مكتبات و APIs
│   ├── types/          # TypeScript types
│   ├── utils/          # دوال مساعدة
│   └── assets/         # صور و ملفات ثابتة
├── backend/
│   ├── src/
│   │   ├── modules/    # NestJS modules
│   │   ├── common/     # Guards, Decorators, Filters
│   │   └── config/     # Configuration files
│   └── test/           # Backend tests
└── docs/               # التوثيق
```

---

## 🔍 Code Review

### قبل إرسال PR
- [ ] الكود يعمل بشكل صحيح
- [ ] تم إضافة اختبارات (إذا لزم)
- [ ] الكود يتبع معايير المشروع
- [ ] تم تحديث التوثيق
- [ ] لا توجد console.logs غير ضرورية
- [ ] الكود قابل للقراءة والفهم

### نصائح للمراجعة
1. راجع الكود بعناية
2. اطلب توضيحات إذا لزم
3. كن لطيفاً في الملاحظات
4. ركز على تحسين الكود وليس النقد

---

## 📞 الدعم

### للأسئلة
- افتح Issue في GitHub
- شارك في المناقشات

### للإبلاغ عن أخطاء
```markdown
### وصف الخطأ
[وصف مختصر]

### خطوات إعادة الإنتاج
1. اذهب إلى '...'
2. اضغط على '....'
3. انزل إلى '....'
4. رؤية الخطأ

### النتيجة المتوقعة
[ماذا توقعت أن يحدث]

### النتيجة الفعلية
[ماذا حدث فعلياً]

### البيئة
- نظام التشغيل: [مثال: Windows 10]
- المتصفح: [مثال: Chrome 90]
- النسخة: [مثال: 1.0.0]
```

---

## 📜 الترخيص

بالمساهمة في هذا المشروع، أنت توافق على:
- ترخيص مساهماتك بموجب MIT License
- أن الكود قد يستخدم في مشاريع تجارية

---

شكراً لمساهمتك في Tamamsoft ERP! 🚀
