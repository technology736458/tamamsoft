# Tamamsoft ERP - نظام إدارة أعمال متكامل

نظام ERP سحابي متكامل لإدارة المحاسبة، المبيعات، المخزون، ونقاط البيع.

## 🚀 المميزات

### لوحة التحكم
- إحصائيات المبيعات والأرباح
- تنبيهات المخزون المنخفض
- تتبع الفواتير النشطة

### إدارة المنتجات
- CRUD كامل للمنتجات
- البحث بالباركود
- تتبع المخزون
- إدارة التصنيفات

### الفواتير
- إنشاء فواتير مبيعات
- تتبع حالات الفواتير (مسودة، مصدر، مدفوع)
- طباعة الفواتير

### المحاسبة
- شجرة حسابات كاملة
- قيود محاسبية مزدوجة
- كشف الحسابات
- الميزانية العمومية

### نقطة البيع (POS)
- واجهة بيع سريعة
- سلة مشتريات تفاعلية
- دعم الباركود

### التقارير
- تقرير المبيعات الشهري
- تحليل العملاء
- أفضل المنتجات مبيعاً

## 🛠️ التقنيات المستخدمة

### Frontend
- React 18
- TypeScript
- Tailwind CSS
- Vite

### Backend
- NestJS
- TypeScript
- JWT Authentication

### Database
- PostgreSQL 15

### Cache & Queue
- Redis

### DevOps
- Docker
- Docker Compose
- Nginx

## 📦 التثبيت والتشغيل

### المتطلبات
- Node.js 18+
- Docker & Docker Compose
- PostgreSQL (اختياري للتشغيل المحلي)

### التشغيل باستخدام Docker

```bash
# تشغيل جميع الخدمات
docker-compose up -d

# عرض السجلات
docker-compose logs -f

# إيقاف الخدمات
docker-compose down
```

### التشغيل المحلي

#### Frontend
```bash
npm install
npm run dev
```

#### Backend
```bash
cd backend
npm install
npm run dev
```

## 🔐 بيانات الدخول الافتراضية

```
Email: admin@tamamsoft.com
Password: admin123
```

## 📁 بنية المشروع

```
tamamsoft/
├── src/                 # Frontend React
├── backend/             # Backend NestJS
│   ├── src/
│   │   ├── modules/     # Modules (auth, products, invoices, etc.)
│   │   ├── config/
│   │   └── main.ts
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml
├── Dockerfile
├── nginx.conf
└── README.md
```

## 🌐 API Endpoints

### Authentication
- `POST /api/auth/login` - تسجيل الدخول

### Products
- `GET /api/products` - جلب جميع المنتجات
- `GET /api/products/:id` - جلب منتج
- `POST /api/products` - إنشاء منتج
- `PUT /api/products/:id` - تحديث منتج
- `DELETE /api/products/:id` - حذف منتج

### Invoices
- `GET /api/invoices` - جلب جميع الفواتير
- `GET /api/invoices/:id` - جلب فاتورة
- `POST /api/invoices` - إنشاء فاتورة
- `PUT /api/invoices/:id/status` - تحديث حالة الفاتورة

### Accounting
- `GET /api/accounting/accounts` - جلب الحسابات
- `GET /api/accounting/journal-entries` - جلب القيود
- `GET /api/accounting/trial-balance` - الميزانية العمومية
- `POST /api/accounting/journal-entry` - إنشاء قيد

### Dashboard
- `GET /api/dashboard/summary` - ملخص لوحة التحكم
- `GET /api/dashboard/sales-trend` - اتجاه المبيعات
- `GET /api/dashboard/low-stock` - منتجات مخزون منخفض

## 📊 المخطط البياني للنظام

```
┌─────────────┐
│   Browser   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│    Nginx    │
└──────┬──────┘
       │
       ├───────────────┐
       │               │
       ▼               ▼
┌──────────┐    ┌──────────┐
│ Frontend │    │ Backend  │
│  React   │    │  NestJS  │
└──────────┘    └────┬─────┘
                     │
                     ├───────────────┐
                     │               │
                     ▼               ▼
              ┌──────────┐    ┌──────────┐
              │PostgreSQL│    │  Redis   │
              └──────────┘    └──────────┘
```

## 🎨 لوحة الألوان

- Primary: `#1E3A8A` (أزرق داكن)
- Secondary: `#0EA5E9` (أزرق فاتح)
- Background: `#F8FAFC` (رمادي فاتح)
- Success: `#22C55E` (أخضر)
- Danger: `#EF4444` (أحمر)

## 📝 الترخيص

هذا المشروع مرخص بموجب MIT License.

## 🤝 المساهمة

المساهمات مرحب بها! يرجى تقديم Pull Request.

## 📞 الدعم

للأسئلة والاستفسارات، يرجى التواصل عبر:
- Email: support@tamamsoft.com
- Website: https://tamamsoft.com

---

**Tamamsoft ERP** - إدارة أعمالك بالكامل في نظام واحد 🚀
