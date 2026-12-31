# APK oluşturma

## GitHub APK
ZIP içindeki ana klasörün içeriğini (gizli .github klasörü dahil) deponun köküne yükleyin. GitHub Actions > Build FLIGHT WORLD APK > Run workflow. Başarılı çalışmanın Artifacts bölümünden FLIGHT-WORLD-offline-debug-apk arşivini indirin; içinde FLIGHT-WORLD.apk bulunur. Build sırasında internet gerekir. Debug APK test içindir; dağıtım için ayrı güvenli release imzalama gerekir. Gizli anahtarları depoya koymayın.

Yerel derleme: Node 22, JDK 17, Android SDK 35 ve Gradle 8.9 kurun. Proje kökünde `npm install` ve `npm run build`; dist içeriğini android/app/src/main/assets içine kopyalayın. android klasöründe `gradle assembleDebug` çalıştırın. Çıktı: app/build/outputs/apk/debug/app-debug.apk.
