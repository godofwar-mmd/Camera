# دوربین من

1. یک مخزن (repository) خالی در GitHub بساز.
2. همه محتویات این پوشه، از جمله پوشه مخفی `.github`، را در ریشه مخزن push کن:

       git init && git add -A && git commit -m "camera app"
       git branch -M main
       git remote add origin <آدرس مخزن>
       git push -u origin main

3. در GitHub به تب **Actions** برو، اجرای **Build APK** را باز کن.
4. وقتی سبز شد، از بخش **Artifacts** فایل **MyCamera-apk** را دانلود و از zip خارج کن.
5. فایل `app-debug.apk` را روی گوشی نصب کن (اندروید ۱۰ یا بالاتر).

هر build با کلید امضای جدید ساخته می‌شود؛ پیش از نصب نسخه جدید، نسخه قبلی را حذف کن.

## منبع جدول‌های رنگ
https://github.com/nathandarma/umbra-film-looks (بر پایه RawTherapee Film Simulation Collection)، مجوز CC BY-SA 4.0. هنگام build دانلود می‌شوند.
