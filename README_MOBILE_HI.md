# मोबाइल से APK बनाना (बिना कंप्यूटर)

इस प्रोजेक्ट में GitHub Actions workflow जोड़ा गया है। इससे GitHub के ऑनलाइन सर्वर पर APK बनेगा।

## चरण
1. GitHub पर अपना खाता बनाएं/लॉगिन करें: https://github.com
2. मोबाइल ब्राउज़र में New repository बनाएं। नाम `DateCounter` रखें और Public या Private चुनें।
3. इस ZIP को फोन में Extract करें। Extract किए हुए प्रोजेक्ट के सभी फोल्डर और फाइलें (खासकर `.github` फोल्डर) repository के मुख्य पेज पर Upload files से अपलोड करें।
4. Commit changes करें।
5. Repository में Actions टैब खोलें। `Build Date Counter APK` workflow चुनें और `Run workflow` दबाएं।
6. Build सफल होने पर उसी workflow run के नीचे `DateCounter-debug-apk` artifact डाउनलोड करें। ZIP को फोन में Extract करें।
7. `app-debug.apk` खोलकर इंस्टॉल करें। Android पूछे तो केवल इसी APK के लिए अपने ब्राउज़र/फाइल मैनेजर को install permission दें।

## जरूरी जानकारी
- यह debug APK है, Play Store release नहीं।
- पहली बार build में कुछ मिनट लग सकते हैं।
- `.github` hidden folder है; अपलोड करते समय यह छूटना नहीं चाहिए।
- Google Login/Drive sync अभी सक्रिय नहीं हैं; इनके लिए ऐप के अपने OAuth credentials चाहिए।
- Home-screen widget और तय समय पर background reminders अभी इस starter में पूर्ण रूप से implement नहीं हैं।
