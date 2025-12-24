# مصدر بيانات القرآن الكريم

## المستودع المختار
- **الاسم**: semarketir/quranjson
- **الرابط**: https://github.com/semarketir/quranjson
- **المحتوى**: 6236 آية، 114 سورة، 30 جزء

## روابط البيانات الخام (Raw URLs)

### قائمة السور
https://raw.githubusercontent.com/semarketir/quranjson/master/source/surah.json

### نص السور بالعربية
- النمط: https://raw.githubusercontent.com/semarketir/quranjson/master/source/surah/surah_NUMBER.json
- مثال السورة 1: https://raw.githubusercontent.com/semarketir/quranjson/master/source/surah/surah_1.json
- مثال السورة 2: https://raw.githubusercontent.com/semarketir/quranjson/master/source/surah/surah_2.json

### قائمة الأجزاء
https://raw.githubusercontent.com/semarketir/quranjson/master/source/juz.json

### التجويد
- النمط: https://raw.githubusercontent.com/semarketir/quranjson/master/source/tajweed/surah_NUMBER.json

### الملفات الصوتية
- النمط: https://raw.githubusercontent.com/semarketir/quranjson/master/source/audio/SURAHNUMBER/VERSENUMBER.mp3
- فهرس الصوت: https://raw.githubusercontent.com/semarketir/quranjson/master/source/audio/SURAHNUMBER/index.json

### الترجمات
- النمط: https://raw.githubusercontent.com/semarketir/quranjson/master/source/translation/LANGUAGE/LANGUAGE_translation_SURAHNUMBER.json

## خطة التنفيذ
1. تحميل ملف surah.json للحصول على قائمة السور
2. تحميل كل ملف surah_NUMBER.json للحصول على نص الآيات
3. تخزين البيانات في قاعدة البيانات المحلية
4. ربط الملفات الصوتية بالآيات
