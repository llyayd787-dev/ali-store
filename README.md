# ali-store

## طريقة إضافة عنصر
1. ارفع الغلاف إلى `covers/` والملف إلى `files/` (أكبر من 25MB: ارفعه في Releases وانسخ رابطه).
2. أضفه إلى `catalog.json`:

```json
{ "items": [
  { "type": "image", "name": "غروب", "cover": "covers/sunset.jpg", "file": "files/sunset.jpg" },
  { "type": "app", "name": "تطبيقي", "cover": "covers/app.png", "file": "https://github.com/llyayd787-dev/ali-store/releases/download/v1/app.apk" }
] }
```

الأنواع: `image` خلفية، `video` خلفية متحركة، `app` تطبيق APK، `font` خط TTF/OTF، `file` ملف آخر.
