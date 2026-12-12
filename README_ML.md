# MATRIX AI CLICKER 2.0 — Android 14

Android Studio-യിൽ തുറന്ന് APK build ചെയ്യാനുള്ള project.

## ഉൾപ്പെടുത്തിയിരിക്കുന്നവ
- Auto Tap: 사용자 지정 interval-ൽ tap ചെയ്യുന്നു.
- Multi-point tapping: x,y coordinate-കളുടെ ലിസ്റ്റ് നൽകാം; ഉദാ. `540,960; 300,700`.
- Pause / Resume / Stop.
- Floating controls: Accessibility Service-ന്റെ overlay window ഉപയോഗിക്കുന്നു.
- Voice Start/Stop: Malayalam (`ml-IN`) അല്ലെങ്കിൽ English (`en-IN`) speech recognition.
- Button finder: നൽകിയ label-നോട് പൊരുത്തപ്പെടുന്ന clickable Accessibility node കണ്ടെത്തി click ചെയ്യാൻ ശ്രമിക്കുന്നു.
- PRO tap hold duration: 20–1000 ms വരെ ക്രമീകരിക്കാം.
- PRO cycle limit: നിശ്ചിത cycle കഴിഞ്ഞാൽ സ്വയം നിർത്താം; 0 = unlimited.
- PRO profiles: tap points, interval, hold duration, cycle limit എന്നിവ പേരിട്ട് save/load ചെയ്യാം.
- Emergency Stop: ഒറ്റ ബട്ടണിൽ tapping ഉടൻ നിർത്താം.
- Gemini AI Tap Assistant: നിങ്ങളുടെ സ്വന്തം Gemini API key ഉപയോഗിച്ച്, Android Accessibility-ൽ ലഭ്യമായ clickable button labels-ൽ നിന്ന് ആവശ്യത്തിന് ഏറ്റവും യോജിച്ച label തിരഞ്ഞെടുക്കുന്നു.
- Tap Sequence Recorder: MATRIX Auto Tap സൃഷ്ടിക്കുന്ന tap coordinates record ചെയ്ത് save/replay ചെയ്യാം (പരമാവധി 500 taps).

## പ്രധാന പരിമിതികൾ
- Gemini AI സ്ക്രീൻ ചിത്രങ്ങൾ കാണുന്നില്ല. Accessibility tree-ൽ ലഭ്യമായ clickable text/content-description labels മാത്രം Gemini-ലേക്ക് അയക്കുന്നു; അതിനാൽ labels ഇല്ലാത്ത icon-only buttons കണ്ടെത്താനാവില്ല.
- Gemini AI ഉപയോഗിക്കാൻ Google AI Studio-യിൽ നിന്ന് സ്വന്തമായി Gemini API key സൃഷ്ടിച്ച് ആപ്പിൽ നൽകണം. Key ഫോണിലെ private app preferences-ൽ സൂക്ഷിക്കുന്നു. API usage നിങ്ങളുടെ Google അക്കൗണ്ടിന്റെ നിബന്ധനകൾക്കും പരിധികൾക്കും വിധേയമാണ്.
- Tap Recorder MATRIX Auto Tap-ന്റെ സ്വന്തം gesture-കൾ മാത്രം രേഖപ്പെടുത്തുന്നു; ഉപയോക്താവിന്റെ എല്ലാ manual screen touches-ഉം background-ൽ റെക്കോർഡ് ചെയ്യുന്നില്ല. Recording-ൽ sensitive screen coordinates ഉൾപ്പെടാം; വിശ്വസിക്കുന്ന ആപ്പുകളിൽ മാത്രം replay ചെയ്യുക.
- Coordinates നിങ്ങളുടെ display resolution-നുസരിച്ച് നൽകണം. ആദ്യ point ഉദാഹരണത്തിന് മാത്രമാണ്.
- Speech recognition ലഭ്യത Android-ലെ speech service, ഭാഷാ പാക്കുകൾ, network എന്നിവയെ ആശ്രയിക്കും.
- Floating panel കാണാൻ Accessibility Service enable ചെയ്തിരിക്കണം.
- Auto-tap സ്വയം പ്രവർത്തിക്കുന്നത് ഉപയോക്താവ് Start അമർത്തിയതിന് ശേഷം മാത്രമാണ്. ആവശ്യമില്ലാത്തപ്പോൾ Stop അമർത്തുക.
- ചില ആപ്പുകൾ Accessibility click/tap അനുവദിക്കാതിരിക്കാം.

## Build ചെയ്യാൻ
1. Android Studio + JDK 17 ഇൻസ്റ്റാൾ ചെയ്യുക.
2. ഈ folder Android Studio-യിൽ തുറക്കുക.
3. Gradle Sync പൂർത്തിയാക്കുക (Android Gradle Plugin 8.7.3, SDK Platform 35).
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK: `app/build/outputs/apk/debug/app-debug.apk`

ഈ workspace-ൽ Android SDK ലഭ്യമല്ലാത്തതിനാൽ ഇവിടെ APK compile ചെയ്യാൻ കഴിഞ്ഞിട്ടില്ല. `.github/workflows/android-apk.yml` ചേർത്തിട്ടുണ്ട്: ZIP GitHub repository-യിൽ upload ചെയ്ത് `Actions → Build MATRIX AI CLICKER APK → Run workflow` തിരഞ്ഞെടുക്കുക. Build വിജയിച്ചാൽ `MATRIX-AI-CLICKER-APK` artifact-ൽ APK ലഭിക്കും.

ശ്രദ്ധിക്കുക: Gemini AI Tap Assistant-നും Tap Sequence Recorder-നും source code ചേർത്തിട്ടുണ്ട്. Gemini AI key ആവശ്യം. OCR/camera-based visual detection, all-manual-touch recording, scheduled background runs എന്നിവ ഉൾപ്പെടുത്തിയിട്ടില്ല.


## Instagram Following Cleaner (manual review)
- ഉപയോക്താവ് സ്വന്തം Following list/export-ൽ നിന്നുള്ള usernames ഓരോ വരിയിലും paste ചെയ്യാം.
- MATRIX duplicate ഒഴിവാക്കി 1–500 random usernames തിരഞ്ഞെടുക്കും; default 100.
- ഓരോ selected account-വും Instagram profile-ൽ തുറക്കാം.
- Unfollow തീരുമാനം ഉപയോക്താവ് Instagram-ൽ നേരിട്ട് പരിശോധിച്ച് സ്ഥിരീകരിക്കണം.
- Instagram scraping, login credential collection, automated/bulk unfollow എന്നിവ ഉൾപ്പെടുത്തിയിട്ടില്ല.

## Beginner / Pro experience
- First launch defaults to Beginner mode and shows a quick guide covering Accessibility, coordinates, interval, hold duration, cycle limits, profiles, button finder, scrolling, voice, and Instagram review.
- Users can switch to Pro mode to hide the beginner guide; the selected mode is saved on the device.
- The guide is general help text; it does not yet add a separate contextual help button beside every individual control.

## Feature status / limitations
- 20+ coordinate entries are accepted by the multi-point coordinate parser; there is no fixed 20-point cap in this UI.
- Scrolling currently provides a single accessibility "Scroll Next" action. Full-screen versus bounded-region custom scrolling and scroll speed/distance controls are not implemented.
- Button finding is text/label based and user-configurable. It is not visual/OCR auto-detection, and icon-only controls may not be found.
- The red-background/white MATRIX vector launcher icon is included.
- RECORD_AUDIO is declared for voice recognition. A dedicated in-app runtime permission onboarding flow and Android notification permission/notification controls are not implemented.
- Instagram Cleaner selects random unique usernames from a list the user pastes, defaults to 100, and opens profiles for manual review. It does not fetch the Following list itself or automatically unfollow.
