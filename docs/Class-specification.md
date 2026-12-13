Class Specification — کارلینک (CarLink)

User

بخش| توضیح
مسئولیت| مدیریت اطلاعات کاربران و نقش‌های آن‌ها
ویژگی‌ها| id, name, role, account_status
متدها| login(), logout(), updateProfile()
روابط| User 1:N Vehicle, User 1:N Appointment, User 1:N AssistanceRequest, User 1:N Review, User 1:N Complaint, User 1:1 AssistanceProvider

Vehicle

بخش| توضیح
مسئولیت| نگهداری اطلاعات خودروهای مشتری
ویژگی‌ها| id, owner_id, brand, model, symptoms
متدها| getDetails(), updateInfo(), updateSymptoms()
روابط| User 1:N Vehicle, Vehicle 1:N Appointment

MechanicProfile

بخش| توضیح
مسئولیت| نمایش اطلاعات و تخصص تعمیرکار
ویژگی‌ها| id, name, specialty, location, rating
متدها| getDetails(), updateProfile(), getReviews()
روابط| MechanicProfile 1:N Appointment

RepairShop

بخش| توضیح
مسئولیت| مدیریت اطلاعات و وضعیت فعالیت تعمیرگاه
ویژگی‌ها| id, owner_id, name, location, specialties, activity_status, busyness, waiting_time
متدها| updateInfo(), updateActivityStatus(), updateBusyness()
روابط| User 1:N RepairShop, RepairShop 1:N Appointment

Appointment

بخش| توضیح
مسئولیت| مدیریت درخواست بازرسی و نوبت تعمیر خودرو
ویژگی‌ها| id, customer_id, vehicle_id, mechanic_id, appointment_time, status
متدها| createAppointment(), updateStatus(), cancelAppointment()
روابط| User 1:N Appointment, Vehicle 1:N Appointment, MechanicProfile 1:N Appointment, RepairShop 1:N Appointment, Appointment 1:1 RepairEstimate

RepairEstimate

بخش| توضیح
مسئولیت| ثبت هزینه پیشنهادی تعمیر و تصمیم مشتری
ویژگی‌ها| id, appointment_id, amount, customer_decision
متدها| calculateEstimate(), approveEstimate(), rejectEstimate()
روابط| Appointment 1:1 RepairEstimate

AssistanceRequest

بخش| توضیح
مسئولیت| مدیریت درخواست امداد خودرو یا یدک‌کش
ویژگی‌ها| id, customer_id, provider_id, origin, destination, vehicle_status, transport_cost, status
متدها| createRequest(), calculateCost(), updateStatus()
روابط| User 1:N AssistanceRequest, AssistanceProvider 1:N AssistanceRequest

AssistanceProvider

بخش| توضیح
مسئولیت| مدیریت اطلاعات و وضعیت فعالیت امدادگر
ویژگی‌ها| id, user_id, profile_info, activity_status, location
متدها| updateProfile(), updateActivityStatus(), acceptRequest(), rejectRequest()
روابط| User 1:1 AssistanceProvider, AssistanceProvider 1:N AssistanceRequest

Review

بخش| توضیح
مسئولیت| ثبت امتیاز و نظر مشتری درباره ارائه‌دهنده خدمات
ویژگی‌ها| id, customer_id, target_id, rating, comment
متدها| submitReview(), updateReview(), getReview()
روابط| User 1:N Review

Complaint

بخش| توضیح
مسئولیت| ثبت و پیگیری شکایت کاربران
ویژگی‌ها| id, user_id, description, status
متدها| submitComplaint(), updateStatus(), getDetails()
روابط| User 1:N Complaint

---

نکته: این سند بر اساس Class Diagram اولیه پروژه کارلینک تهیه شده است. ویژگی‌ها، متدها و روابط در مراحل بعدی طراحی، به‌ویژه هنگام تهیه Database Schema، قابل بازبینی و تکمیل هستند.
