QUBION — Android-проєкт

Назва застосунку: QUBION
Ідентифікатор: com.qubion.app
Іконка: QUBION neon cube
Контент працює локально з assets/index.html, без потреби в інтернеті.

ВАЖЛИВО:
Це вихідний Android-проєкт, а не готовий підписаний APK.
Щоб зібрати APK, відкрийте цю папку в Android Studio, дочекайтеся синхронізації Gradle,
потім виберіть Build → Build Bundle(s) / APK(s) → Build APK(s).
Готовий debug APK Android Studio покладе в app/build/outputs/apk/debug/app-debug.apk.
Для публічного розповсюдження потрібен окремий release build і підписання ключем.


АВТОМАТИЧНА ЗБІРКА ЧЕРЕЗ GITHUB (можна з телефона):
1. Створи репозиторій на github.com (назва QUBION). Якщо робиш Public, пам'ятай: код буде видимий усім. Private теж можна, але діють ліміти безкоштовних хвилин Actions.
2. Завантаж в репозиторій УСІ файли й папки з цього ZIP, не сам ZIP.
3. Відкрий вкладку Actions і дозволь запуск workflows, якщо GitHub попросить.
4. Вкладка Actions → Build QUBION APK → Run workflow.
5. Дочекайся зеленої галочки, відкрий запуск і внизу Artifacts завантаж QUBION-APK.
6. Розпакуй завантажений артефакт ZIP — усередині буде app-debug.apk.
