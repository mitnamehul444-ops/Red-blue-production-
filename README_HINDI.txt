RED BLUE PREDICTOR — Android APK Project

इस प्रोजेक्ट से मुफ्त Debug APK बनाया जा सकता है। APK अभी इस ZIP में शामिल नहीं है; उसे GitHub Actions से build करना होगा।

मोबाइल से APK बनाने के चरण:
1. ZIP को फोन में Extract करें।
2. github.com पर लॉगिन/मुफ्त अकाउंट बनाएँ।
3. New repository बनाएँ। नाम RED-BLUE-PREDICTOR रखें। Public चुनें।
4. Extract किए गए प्रोजेक्ट के अंदर की सभी फाइलें और folders repository के main branch में upload करें। ध्यान दें: .github/workflows/build-apk.yml भी upload होना चाहिए।
5. Repository में Actions टैब खोलें। "Build RED BLUE PREDICTOR APK" workflow चुनें और Run workflow दबाएँ।
6. Build पूरा होने पर workflow run खोलें। नीचे Artifacts में RED-BLUE-PREDICTOR-APK डाउनलोड करें।
7. ZIP artifact को फोन में Extract करें। app-debug.apk पर टैप करके install करें। Android पूछे तो browser/files app के लिए "Install unknown apps" की अनुमति दें।
8. APK WhatsApp पर Document के रूप में भेजें। पाने वाले को भी install permission देनी पड़ सकती है।

जरूरी:
- यह APK debug-signed है; निजी तौर पर शेयर/टेस्ट करने के लिए है, Play Store release के लिए नहीं।
- यह offline चलता है और रिजल्ट इसी डिवाइस के browser storage में रखता है।
- डेटा दूसरे फोन पर अपने आप sync नहीं होता।
- किसी भी random game का अगला परिणाम निश्चित रूप से बताना संभव नहीं। अनुमान केवल पिछले डेटा का सांख्यिकीय विश्लेषण है।
