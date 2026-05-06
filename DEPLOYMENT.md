# دليل النشر - Tamamsoft ERP

دليل شامل لنشر Tamamsoft ERP على السيرفرات الإنتاجية.

---

## 📋 المتطلبات

### الخادم (Server)
- **CPU**: 2+ Cores
- **RAM**: 4GB+ (8GB موصى به)
- **Storage**: 20GB+ SSD
- **OS**: Ubuntu 20.04+ / Debian 10+

### البرامج المطلوبة
- Docker 20.10+
- Docker Compose 2.0+
- Nginx (اختياري)
- SSL Certificate (Let's Encrypt)

---

## 🚀 النشر باستخدام Docker (موصى به)

### 1. نسخ المشروع إلى السيرفر

```bash
# SSH إلى السيرفر
ssh user@your-server.com

# إنشاء مجلد للمشروع
mkdir -p /var/www/tamamsoft
cd /var/www/tamamsoft

# رفع الملفات (من جهازك المحلي)
scp -r tamamsoft/* user@your-server.com:/var/www/tamamsoft/
```

### 2. إعداد المتغيرات البيئية

```bash
# إنشاء ملف .env
cp .env.example .env

# تحرير الملف
nano .env
```

**محتوى .env للإنتاج:**
```env
# Backend
PORT=3000
NODE_ENV=production

# Database
DB_HOST=postgres
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=your-strong-password-here
DB_NAME=tamamsoft_prod

# JWT
JWT_SECRET=your-super-secret-key-change-this
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Redis
REDIS_HOST=redis
REDIS_PORT=6379

# CORS
CORS_ORIGIN=https://your-domain.com
```

### 3. تشغيل Docker Compose

```bash
# تشغيل الخدمات في الخلفية
docker-compose up -d

# عرض السجلات
docker-compose logs -f

# التحقق من حالة الخدمات
docker-compose ps
```

### 4. إعداد Nginx (اختياري)

```bash
# تثبيت Nginx
sudo apt update
sudo apt install nginx

# إنشاء ملف التكوين
sudo nano /etc/nginx/sites-available/tamamsoft
```

**محتوى ملف Nginx:**
```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:80;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
# تفعيل الموقع
sudo ln -s /etc/nginx/sites-available/tamamsoft /etc/nginx/sites-enabled/

# اختبار التكوين
sudo nginx -t

# إعادة تشغيل Nginx
sudo systemctl restart nginx
```

### 5. إعداد SSL (Let's Encrypt)

```bash
# تثبيت Certbot
sudo apt install certbot python3-certbot-nginx

# الحصول على شهادة SSL
sudo certbot --nginx -d your-domain.com

# التجديد التلقائي
sudo systemctl enable certbot.timer
```

---

## 🔧 النشر اليدوي (بدون Docker)

### 1. تثبيت Node.js

```bash
# تثبيت Node.js 18+
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### 2. تثبيت PostgreSQL

```bash
# تثبيت PostgreSQL
sudo apt install postgresql postgresql-contrib

# إنشاء قاعدة البيانات
sudo -u postgres psql
CREATE DATABASE tamamsoft;
CREATE USER tamamsoft_user WITH PASSWORD 'your-password';
GRANT ALL PRIVILEGES ON DATABASE tamamsoft TO tamamsoft_user;
\q
```

### 3. تثبيت Redis

```bash
sudo apt install redis-server
sudo systemctl start redis
sudo systemctl enable redis
```

### 4. بناء وتشغيل Backend

```bash
cd backend
npm install
npm run build

# تشغيل مع PM2
npm install -g pm2
pm2 start dist/main.js --name tamamsoft-api
pm2 startup
pm2 save
```

### 5. بناء وتشغيل Frontend

```bash
npm install
npm run build

# تشغيل مع Nginx
sudo cp -r dist/ /var/www/tamamsoft/
```

---

## 📊 المراقبة (Monitoring)

### استخدام PM2 Monitoring

```bash
# عرض حالة الخدمات
pm2 status

# عرض السجلات
pm2 logs

# مراقبة الأداء
pm2 monit
```

### استخدام Docker Compose Monitoring

```bash
# عرض السجلات
docker-compose logs -f

# إعادة تشغيل الخدمات
docker-compose restart

# تحديث الصور
docker-compose pull
docker-compose up -d
```

### إعداد Sentry (اختياري)

```bash
# تثبيت Sentry
npm install @sentry/node @sentry/tracing

# في backend/src/main.ts
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: 'your-sentry-dsn',
  tracesSampleRate: 0.1,
});
```

---

## 🔐 الأمان (Security)

### 1. جدار الحماية (Firewall)

```bash
# تثبيت UFW
sudo apt install ufw

# فتح المنافذ المطلوبة
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# تفعيل الجدار
sudo ufw enable
```

### 2. تحديث النظام

```bash
# تحديث حزم النظام
sudo apt update && sudo apt upgrade -y

# تحديث Docker
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt upgrade docker-ce
```

### 3. إعداد Fail2Ban

```bash
sudo apt install fail2ban
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

---

## 🔄 النسخ الاحتياطي (Backup)

### 1. Backup قاعدة البيانات

```bash
# إنشاء سكريبت للـ Backup
cat > /usr/local/bin/backup-db.sh << 'EOF'
#!/bin/bash
BACKUP_DIR="/var/backups/tamamsoft"
DATE=$(date +%Y%m%d_%H%M%S)
docker exec tamamsoft-postgres-1 pg_dump -U postgres tamamsoft > $BACKUP_DIR/tamamsoft_$DATE.sql
# حذف النسخ الأقدم من 7 أيام
find $BACKUP_DIR -name "*.sql" -mtime +7 -delete
EOF

chmod +x /usr/local/bin/backup-db.sh
```

### 2. جدولة النسخ الاحتياطي

```bash
# إضافة إلى crontab
crontab -e

# تشغيل يومي الساعة 2 صباحاً
0 2 * * * /usr/local/bin/backup-db.sh
```

### 3. Backup الملفات

```bash
# نسخ الملفات المهمة
tar -czf /var/backups/tamamsoft/files_$DATE.tar.gz \
  /var/www/tamamsoft/.env \
  /var/www/tamamsoft/uploads/
```

---

## 🐛 استكشاف الأخطاء

### مشكلة: لا يمكن الوصول إلى التطبيق

```bash
# التحقق من حالة الخدمات
docker-compose ps

# التحقق من السجلات
docker-compose logs

# إعادة تشغيل الخدمات
docker-compose restart
```

### مشكلة: خطأ في قاعدة البيانات

```bash
# الدخول إلى PostgreSQL
docker exec -it tamamsoft-postgres-1 psql -U postgres

# التحقق من قاعدة البيانات
\l
\c tamamsoft
\dt
\q
```

### مشكلة: خطأ في الـ API

```bash
# التحقق من Backend logs
docker-compose logs backend

# اختبار الاتصال
curl http://localhost:3000/api/v1/dashboard/summary
```

---

## 📈 التحسين (Optimization)

### 1. تحسين Docker

```dockerfile
# استخدام Multi-stage builds
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/main.js"]
```

### 2. تحسين Nginx

```nginx
# إضافة Caching
location ~* \.(jpg|jpeg|png|css|js)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}

# Gzip Compression
gzip on;
gzip_types text/plain text/css application/json application/javascript;
gzip_min_length 1000;
```

### 3. تحسين PostgreSQL

```sql
-- إضافة Indexes
CREATE INDEX idx_products_company ON products(company_id);
CREATE INDEX idx_invoices_company ON invoices(company_id);
CREATE INDEX idx_invoices_date ON invoices(invoice_date);

-- Vacuum و Analyze
VACUUM ANALYZE;
```

---

## 📞 الدعم الفني

للحصول على دعم فني:
- Email: support@tamamsoft.com
- Documentation: https://docs.tamamsoft.com
- Community: https://community.tamamsoft.com

---

**Tamamsoft ERP** - جاهز للإنتاج 🚀
