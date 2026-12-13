# مجتمعي (نسخة أونلاين)

شبكة اجتماعية مصغّرة، المنشورات فيها مشتركة بين الجميع ولحظية، باستخدام Firebase Firestore.

## الإعداد

1. افتح https://console.firebase.google.com وأنشئ مشروعًا جديدًا.
2. من **Build > Firestore Database** اضغط Create database.
3. من **Project settings > Your apps** أضف تطبيق ويب، وانسخ كائن `firebaseConfig`.
4. الصقه في `index.html` مكان القيم `YOUR_...`.
5. من تبويب **Rules** في Firestore الصق القواعد التالية ثم Publish:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /posts/{id} {
      allow read: if true;
      allow create: if request.resource.data.text is string
                    && request.resource.data.text.size() > 0
                    && request.resource.data.text.size() <= 500
                    && request.resource.data.author is string
                    && request.resource.data.author.size() <= 20;
      allow update: if request.resource.data.diff(resource.data).affectedKeys()
                         .hasOnly(['likes', 'comments']);
      allow delete: if true;
    }
  }
}
```

## التشغيل
افتح `index.html` في المتصفح، أو انشره على GitHub Pages (Settings > Pages > فرع `main`).

## تنبيه أمني
المشروع بدون تسجيل دخول، لذلك زر الحذف يظهر لصاحب المنشور فقط في الواجهة، لكن القواعد تسمح بالحذف لأي شخص يتعامل مع قاعدة البيانات مباشرة. للحماية الحقيقية أضف Firebase Authentication.
