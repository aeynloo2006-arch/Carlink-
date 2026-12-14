<div dir="rtl">


سند طرح دیتابیس — کارلینک (CarLink)

| 
نام پروژه| کارلینک (CarLink)
|---|---|
نسخهٔ سند| ۱.۰
تاریخ| ۱۴۰۵
تهیه‌کننده| تیم طراحی کارلینک
وضعیت| پیش‌نویس

---

۱. مقدمه

۱.۱ هدف سند

این سند ساختار پیشنهادی پایگاه داده پروژه کارلینک را تعریف می‌کند.

شامل جداول، ستون‌ها، روابط، ایندکس‌ها و تصمیم‌های طراحی پایگاه داده است.

۱.۲ دامنه

- در دامنه: طراحی جداول، روابط، کلیدهای اصلی و خارجی، ایندکس‌ها و نرمال‌سازی.
- خارج از دامنه: پیاده‌سازی واقعی دیتابیس، Queryهای پیشرفته و بهینه‌سازی نهایی.

---

۲. نمای کلی

۲.۱ DBMS انتخاب‌شده

PostgreSQL

دلیل انتخاب پیشنهادی:

- پایگاه داده رابطه‌ای قدرتمند
- پشتیبانی از روابط پیچیده بین جداول
- پشتیبانی از انواع داده متنوع
- رایگان و متن‌باز
- مناسب برای توسعه وب‌سایت و اپلیکیشن موبایل

۲.۲ ERD — نمای کلی

              ┌──────────────┐
              │    users     │
              └──────┬───────┘
                     │
       ┌─────────────┼──────────────┐
       │             │              │
       ▼             ▼              ▼
  ┌─────────┐  ┌──────────────┐ ┌──────────────┐
  │ vehicles│  │mechanic_     │ │assistance_   │
  │         │  │profiles      │ │providers     │
  └────┬────┘  └──────┬───────┘ └──────┬───────┘
       │              │                │
       ▼              ▼                │
  ┌──────────────┐    │                │
  │ appointments │◄───┘                │
  └──────┬───────┘                     │
         │                             │
         ▼                             ▼
  ┌──────────────┐              ┌─────────────────┐
  │repair_       │              │assistance_      │
  │estimates     │              │requests         │
  └──────────────┘              └─────────────────┘

  ┌──────────────┐
  │ repair_shops │
  └──────┬───────┘
         │
         ▼
    appointments

  ┌──────────────┐       ┌──────────────┐
  │    users     │──────►│   reviews    │
  └──────────────┘       └──────────────┘

  ┌──────────────┐       ┌──────────────┐
  │    users     │──────►│  complaints  │
  └──────────────┘       └──────────────┘

---

۳. جداول

۳.۱ جدول "users" (کاربران)

ستون| نوع| توضیح
|---|---|---|
id| SERIAL PRIMARY KEY| شناسه کاربر
name| VARCHAR(100)| نام کاربر
phone| VARCHAR(20) UNIQUE| شماره تلفن
email| VARCHAR(255) UNIQUE| ایمیل
password_hash| VARCHAR(255)| هش گذرواژه
role| VARCHAR(30)| نقش کاربر
account_status| VARCHAR(20)| وضعیت حساب
created_at| TIMESTAMP| تاریخ ایجاد حساب

۳.۲ جدول "vehicles" (خودروها)

ستون| نوع| توضیح
|---|---|---|
id| SERIAL PRIMARY KEY| شناسه خودرو
owner_id| INTEGER FK| شناسه مالک خودرو
brand| VARCHAR(100)| برند خودرو
model| VARCHAR(100)| مدل خودرو
symptoms| TEXT| علائم و مشکلات خودرو

۳.۳ جدول "mechanic_profiles" (پروفایل تعمیرکاران)

ستون| نوع| توضیح
|---|---|---|
id| SERIAL PRIMARY KEY| شناسه پروفایل
user_id| INTEGER FK UNIQUE| شناسه حساب تعمیرکار
name| VARCHAR(100)| نام تعمیرکار
specialty| VARCHAR(255)| تخصص تعمیرکار
location| TEXT| موقعیت مکانی
rating| DECIMAL(3,2)| میانگین امتیاز

۳.۴ جدول "repair_shops" (تعمیرگاه‌ها)

ستون| نوع| توضیح
|---|---|---|
id| SERIAL PRIMARY KEY| شناسه تعمیرگاه
owner_id| INTEGER FK| شناسه صاحب تعمیرگاه
name| VARCHAR(150)| نام تعمیرگاه
location| TEXT| موقعیت تعمیرگاه
specialties| TEXT| تخصص‌های تعمیرگاه
activity_status| VARCHAR(20)| وضعیت فعالیت
busyness| VARCHAR(30)| میزان شلوغی
waiting_time| INTEGER| زمان تقریبی انتظار

۳.۵ جدول "appointments" (نوبت‌ها)

ستون| نوع| توضیح
|---|---|---|
id| SERIAL PRIMARY KEY| شناسه نوبت
customer_id| INTEGER FK| شناسه مشتری
vehicle_id| INTEGER FK| شناسه خودرو
mechanic_id| INTEGER FK| شناسه تعمیرکار
repair_shop_id| INTEGER FK| شناسه تعمیرگاه
appointment_time| TIMESTAMP| زمان نوبت
status| VARCHAR(30)| وضعیت نوبت

۳.۶ جدول "repair_estimates" (هزینه پیشنهادی تعمیر)

ستون| نوع| توضیح
|---|---|---|
id| SERIAL PRIMARY KEY| شناسه برآورد هزینه
appointment_id| INTEGER FK UNIQUE| شناسه نوبت
amount| DECIMAL(12,0)| مبلغ پیشنهادی تعمیر
customer_decision| VARCHAR(20)| تصمیم مشتری

۳.۷ جدول "assistance_providers" (امدادگران)

ستون| نوع| توضیح
|---|---|---|
id| SERIAL PRIMARY KEY| شناسه امدادگر
user_id| INTEGER FK UNIQUE| شناسه حساب کاربری
profile_info| TEXT| اطلاعات پروفایل
activity_status| VARCHAR(20)| وضعیت فعالیت
location| TEXT| موقعیت مکانی

۳.۸ جدول "assistance_requests" (درخواست‌های امداد)

ستون| نوع| توضیح
|---|---|---|
id| SERIAL PRIMARY KEY| شناسه درخواست
customer_id| INTEGER FK| شناسه مشتری
provider_id| INTEGER FK| شناسه امدادگر
origin| TEXT| مبدأ درخواست
destination| TEXT| مقصد درخواست
vehicle_status| TEXT| وضعیت خودرو
transport_cost| DECIMAL(12,0)| هزینه حمل‌ونقل
status| VARCHAR(30)| وضعیت درخواست

۳.۹ جدول "reviews" (نظرات و امتیازها)

ستون| نوع| توضیح
|---|---|---|
id| SERIAL PRIMARY KEY| شناسه نظر
customer_id| INTEGER FK| شناسه مشتری ثبت‌کننده
mechanic_id| INTEGER FK NULL| شناسه تعمیرکار
provider_id| INTEGER FK NULL| شناسه امدادگر
rating| INTEGER| امتیاز
comment| TEXT| متن نظر

نکته: در هر نظر فقط یکی از دو ستون mechanic_id یا provider_id مقدار دارد.

۳.۱۰ جدول "complaints" (شکایت‌ها)

ستون| نوع| توضیح
|---|---|---|
id| SERIAL PRIMARY KEY| شناسه شکایت
user_id| INTEGER FK| شناسه کاربر ثبت‌کننده
description| TEXT| توضیحات شکایت
status| VARCHAR(30)| وضعیت رسیدگی
created_at| TIMESTAMP| تاریخ ثبت شکایت

---

۴. روابط

۴.۱ روابط یک‌به‌چند (1:N)

رابطه| توضیح
|---|---|
users → vehicles| هر کاربر می‌تواند چند خودرو داشته باشد
users → appointments| هر مشتری می‌تواند چند نوبت داشته باشد
users → assistance_requests| هر مشتری می‌تواند چند درخواست امداد ثبت کند
users → repair_shops| هر صاحب تعمیرگاه می‌تواند چند تعمیرگاه مدیریت کند
repair_shops → appointments| هر تعمیرگاه می‌تواند چند نوبت داشته باشد
mechanic_profiles → appointments| هر تعمیرکار می‌تواند چند نوبت داشته باشد
assistance_providers → assistance_requests| هر امدادگر می‌تواند چند درخواست دریافت کند
users → reviews| هر کاربر می‌تواند چند نظر ثبت کند
users → complaints| هر کاربر می‌تواند چند شکایت ثبت کند

۴.۲ روابط یک‌به‌یک (1:1)

رابطه| توضیح
|---|---|
users ↔ assistance_providers| هر حساب امدادگر یک پروفایل امدادگری دارد
appointments ↔ repair_estimates| هر نوبت می‌تواند یک برآورد هزینه داشته باشد

۴.۳ کلیدهای خارجی (Foreign Keys)

- "vehicles.owner_id" → "users.id"
- "mechanic_profiles.user_id" → "users.id"
- "repair_shops.owner_id" → "users.id"
- "appointments" → "users", "vehicles", "mechanic_profiles", "repair_shops"
- "repair_estimates.appointment_id" → "appointments.id"
- "assistance_providers.user_id" → "users.id"
- "assistance_requests" → "users", "assistance_providers"
- "reviews" → "users", "mechanic_profiles", "assistance_providers"
- "complaints.user_id" → "users.id"

---

۵. ایندکس‌ها

۵.۱ کلیدهای اصلی (Primary Keys)

- همه جداول دارای ستون "id" به‌عنوان کلید اصلی هستند.

۵.۲ کلیدهای خارجی (Foreign Keys)

- تمام ستون‌های ارتباطی به شناسه جدول مربوطه متصل هستند.

۵.۳ ایندکس‌های اضافی

جدول| ستون| دلیل
|---|---|---|
users| phone| جست‌وجوی حساب کاربری
mechanic_profiles| specialty| جست‌وجوی تعمیرکار بر اساس تخصص
mechanic_profiles| location| جست‌وجوی مکانی
repair_shops| activity_status| فیلتر وضعیت فعالیت تعمیرگاه
appointments| customer_id| مشاهده نوبت‌های مشتری
appointments| status| فیلتر وضعیت نوبت
assistance_requests| status| پیگیری درخواست‌های امداد
reviews| rating| بررسی و تحلیل امتیازها

---

۶. نرمال‌سازی

۶.۱ فرم اول نرمال (1NF)

- هر ستون یک مقدار مشخص و اتمی دارد.
- اطلاعات چندمقداری در یک ستون ذخیره نمی‌شوند؛ در صورت نیاز به ساختار دقیق‌تر، جدول جداگانه در نظر گرفته می‌شود.

۶.۲ فرم دوم نرمال (2NF)

- تمام ستون‌های غیرکلیدی به کلید اصلی جدول وابسته هستند.
- وابستگی جزئی در جداول وجود ندارد.

۶.۳ فرم سوم نرمال (3NF)

- ستون‌های غیرکلیدی به ستون‌های غیرکلیدی دیگر وابستگی ندارند.
- اطلاعات کاربران و نقش‌های تخصصی آن‌ها در جداول مرتبط نگهداری می‌شوند.

نتیجه: ساختار پیشنهادی با هدف رعایت اصول نرمال‌سازی تا سطح 3NF طراحی شده است.

---

۷. امنیت داده

۷.۱ رمزنگاری

- گذرواژه‌ها به‌صورت هش‌شده ذخیره می‌شوند.
- استفاده از الگوریتم امن مانند bcrypt برای هش گذرواژه پیشنهاد می‌شود.
- ارتباط با پایگاه داده از طریق اتصال امن انجام می‌شود.

۷.۲ پشتیبان‌گیری (Backup)

- تهیه نسخه پشتیبان منظم پیشنهاد می‌شود.
- نسخه‌های پشتیبان در فضای ذخیره‌سازی امن نگهداری می‌شوند.
- امکان بازیابی اطلاعات در نظر گرفته می‌شود.

۷.۳ کنترل دسترسی

- کاربران بر اساس نقش خود به امکانات سامانه دسترسی دارند.
- دسترسی مستقیم و غیرضروری به اطلاعات حساس محدود می‌شود.
- عملیات مدیریتی و حساس ثبت و بررسی می‌شوند.

---

۸. نمونه Queryها

۸.۱ جست‌وجوی تعمیرکار بر اساس تخصص

SELECT id, name, specialty, location, rating
FROM mechanic_profiles
WHERE specialty ILIKE '%موتور%';

۸.۲ مشاهده نوبت‌های یک مشتری

SELECT id, vehicle_id, mechanic_id, appointment_time, status
FROM appointments
WHERE customer_id = 5
ORDER BY appointment_time DESC;

۸.۳ مشاهده درخواست‌های امداد یک مشتری

SELECT id, origin, destination, transport_cost, status
FROM assistance_requests
WHERE customer_id = 5
ORDER BY id DESC;

---

۹. تاریخچه تغییرات

نسخه| تاریخ| تغییرات| تهیه‌کننده
|---|---|---|---|
۱.۰| ۱۴۰۵| تهیه نسخه اولیه سند طرح دیتابیس| تیم طراحی کارلینک

---

نکته: این سند یک طرح اولیه برای پایگاه داده کارلینک است. انتخاب نهایی DBMS، بررسی دقیق روابط و اجرای ساختار جداول در مراحل بعدی پروژه انجام خواهد شد.
</div>
