MADRASA MANAGEMENT - SOURCE PACKAGE

क्या तैयार है:
- Android native wrapper project (WebView में local HTML; Chrome में नहीं खुलता)
- Offline management app: विद्यार्थी, फीस, बाकी फीस, दान, खर्च, रिपोर्ट
- Hindi / Gujarati / Urdu language selector
- Local device storage, JSON backup/restore, CSV export
- Windows desktop Electron source
- GitHub Actions workflow जो Android APK build करता है

APK बनाने का आसान तरीका:
1. इस ZIP को GitHub repository में upload करें और सभी files commit करें।
2. GitHub repository खोलें > Actions > Build Android APK > Run workflow.
3. Workflow पूरा होने पर Artifacts में Madrasa-Management-APK डाउनलोड करें।
4. ZIP extract करें और app-debug.apk को Android फोन में install करें।

Windows desktop:
1. PC पर Node.js LTS install करें।
2. desktop folder में terminal खोलें।
3. npm install
4. npm start (चलाने के लिए)
5. npm run build:win (Windows portable app बनाने के लिए)

महत्वपूर्ण:
- अभी यह शुरुआती offline संस्करण है। हर device में उसका अपना data रहता है; मोबाइल और laptop के बीच automatic sync नहीं है। Backup/Restore से data ले जा सकते हैं।
- वास्तविक उपयोग से पहले test data से जाँचें और नियमित backup रखें।
