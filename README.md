# HTML إلى APK عبر GitHub Actions
ضع ملفات HTML/CSS/JS داخل `site/` مع `site/index.html`، ثم شغّل Workflow `Build APK` من تبويب Actions. يحتاج المستودع إلى GitHub Secrets التالية: `RELEASE_KEYSTORE_BASE64`, `RELEASE_KEYSTORE_PASSWORD`, `RELEASE_KEY_ALIAS`, `RELEASE_KEY_PASSWORD`. لا تضع أي مفتاح أو كلمة مرور في المستودع العام. يتم حذف Artifact بعد يوم واحد.
