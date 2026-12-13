Class Diagram — کارلینک (CarLink)

۱. مقدمه

این دیاگرام ساختار کلاس‌های اصلی سیستم CarLink را نشان می‌دهد.

هدف آن مشخص کردن ویژگی‌های هر کلاس و روابط بین موجودیت‌های اصلی سامانه است.

۲. کلاس‌ها

۲.۱ User (کاربر)

ویژگی| نوع
id| int
name| string
role| enum
account_status| string

۲.۲ Vehicle (خودرو)

ویژگی| نوع
id| int
owner_id| int
brand| string
model| string
symptoms| string

۲.۳ MechanicProfile (پروفایل تعمیرکار)

ویژگی| نوع
id| int
name| string
specialty| string
location| string
rating| decimal

۲.۴ RepairShop (تعمیرگاه)

ویژگی| نوع
id| int
owner_id| int
name| string
location| string
specialties| string
activity_status| string
busyness| string
waiting_time| int

۲.۵ Appointment (نوبت تعمیر)

ویژگی| نوع
id| int
customer_id| int
vehicle_id| int
mechanic_id| int
appointment_time| datetime
status| string

۲.۶ RepairEstimate (هزینه پیشنهادی تعمیر)

ویژگی| نوع
id| int
appointment_id| int
amount| decimal
customer_decision| enum

۲.۷ AssistanceRequest (درخواست امداد)

ویژگی| نوع
id| int
customer_id| int
provider_id| int
origin| string
destination| string
vehicle_status| string
transport_cost| decimal
status| string

۲.۸ AssistanceProvider (امدادگر خودرو)

ویژگی| نوع
id| int
user_id| int
profile_info| string
activity_status| string
location| string

۲.۹ Review (نظر و امتیاز)

ویژگی| نوع
id| int
customer_id| int
target_id| int
rating| int
comment| string

۲.۱۰ Complaint (شکایت)

ویژگی| نوع
id| int
user_id| int
description| string
status| string

۳. روابط

- User 1:N Vehicle
- User 1:N Appointment (به‌عنوان مشتری)
- User 1:1 AssistanceProvider
- User 1:N AssistanceRequest (به‌عنوان مشتری)
- MechanicProfile 1:N Appointment
- Appointment 1:1 RepairEstimate
- RepairShop 1:N Appointment
- AssistanceProvider 1:N AssistanceRequest
- User 1:N Review (به‌عنوان ثبت‌کننده نظر)
- User 1:N Complaint

۴. توضیحات تکمیلی

- نقش‌های اصلی کاربران شامل مشتری، صاحب تعمیرگاه، امدادگر خودرو، مدیر سامانه و مدیر سیستم هستند.
- هر مشتری می‌تواند اطلاعات چند خودرو را در سامانه ثبت کند.
- هزینه پیشنهادی تعمیر به درخواست بررسی و نوبت مربوط است.
- مشتری می‌تواند پس از دریافت خدمات، امتیاز و نظر ثبت کند.
- مدیر سامانه مسئول بررسی و مدیریت نظرات و شکایت‌ها است.

توجه: این سند مدل اولیه کلاس‌های پروژه است و ویژگی‌ها و روابط آن در مراحل بعدی طراحی می‌توانند دقیق‌تر شوند.
