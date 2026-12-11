DORADO – Android App Project

ഈ ZIP-ൽ നിങ്ങളുടെ അപ്‌ലോഡ് ചെയ്ത DORADO HTML website Android Studio project ആയി ഉൾപ്പെടുത്തിയിട്ടുണ്ട്. Website-ന്റെ നിലവിലുള്ള HTML, design, embedded images/logo എന്നിവ മാറ്റിയിട്ടില്ല. Launcher icon-ലും അതേ embedded DORADO logo ആണ് ഉപയോഗിച്ചിരിക്കുന്നത്.

APK ഉണ്ടാക്കാനുള്ള വഴി (കമ്പ്യൂട്ടറിൽ Android Studio വേണം):
1. ZIP extract ചെയ്യുക.
2. Android Studio തുറന്ന് Open തിരഞ്ഞെടുക്കുക.
3. Extract ചെയ്ത DORADO_Android_App_Project folder തിരഞ്ഞെടുക്കുക.
4. Gradle sync പൂർത്തിയാകാൻ കാത്തിരിക്കുക; ആവശ്യപ്പെട്ടാൽ Android SDK Platform 35 install ചെയ്യുക.
5. Build > Build Bundle(s) / APK(s) > Build APK(s) അമർത്തുക.
6. APK സാധാരണ app/build/outputs/apk/debug/app-debug.apk-ൽ ലഭിക്കും.

പ്രധാന കുറിപ്പുകൾ:
- ഇത് Android Studio-യിൽ തുറന്ന് APK നിർമ്മിക്കാനുള്ള source project ആണ്; APK ഫയൽ അല്ല.
- ഈ HTML-ൽ Firebase/database connection ഇല്ല. നിലവിലെ browser localStorage ഉപയോഗിക്കുന്നതിനാൽ data ഈ app install ചെയ്ത device-ൽ മാത്രമേ നിലനിൽക്കൂ; മറ്റുള്ള ഉപഭോക്താക്കൾക്കും admin-നും shared live orders/products ലഭിക്കാൻ backend/database പ്രത്യേകം connect ചെയ്യണം.
- UPI/WhatsApp/external links ഫോണിലെ അനുയോജ്യമായ app/browser-ലേക്ക് തുറക്കും. Product photo upload-ന് Android file picker support ചേർത്തിട്ടുണ്ട്.
- QR code generate ചെയ്യാൻ page-ൽ ആവശ്യമായിടത്ത് internet-ൽ നിന്ന് qrcode-generator library load ചെയ്യുന്നു.
- ZIP-ൽ ഉൾപ്പെടുത്തിയ website source: app/src/main/assets/index.html
- Original embedded logo: app/src/main/assets/dorado-logo.png

Build setup: Android Gradle Plugin 8.7.3, Kotlin 2.0.21, compile SDK 35, minimum Android 6.0 (API 23). Android Studio / SDK / internet connection ആവശ്യമാണ്.
