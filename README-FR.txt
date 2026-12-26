KIOSQUE RR21 — PROJET ANDROID

Ce projet crée une vraie application Android installable qui affiche le Kiosque RR21
dans une WebView intégrée. Ce n'est pas un raccourci de navigateur. Le contenu reste
hébergé sur https://kiosque-rr21.vercel.app/ : une connexion Internet est nécessaire.

PRÉREQUIS
- Windows 10/11
- Android Studio (version stable)
- JDK 17 (Android Studio fournit généralement son propre JDK)
- SDK Android Platform 35 et Build Tools installés via SDK Manager

OUVRIR ET COMPILER
1. Décompresser KiosqueRR21-Android.zip dans un dossier simple, par exemple C:\KiosqueRR21.
2. Ouvrir Android Studio.
3. Choisir Open, puis sélectionner le dossier KiosqueRR21-Android.
4. Accepter « Trust Project » si demandé et attendre la synchronisation Gradle.
5. Dans Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Pour installer sur tes appareils, récupérer l'APK debug indiqué par Android Studio
   (app/build/outputs/apk/debug/app-debug.apk). Il peut être partagé pour des tests.

POUR CRÉER UN APK RELEASE SIGNÉ
1. Build > Generate Signed Bundle / APK.
2. Choisir APK, puis Next.
3. Créer un nouveau keystore (Create new...) et conserver le fichier et les mots de passe
   en lieu sûr. Ne les partage jamais.
4. Choisir release puis Finish.
5. Le fichier se trouve normalement dans app/build/outputs/apk/release/.

INSTALLATION SUR LES APPAREILS
Transférer l'APK par câble USB ou un moyen de partage fiable, puis ouvrir le fichier
sur l'appareil Android et suivre les indications d'installation. N'installe que ton
propre APK et garde le keystore privé.

NOTES
- Les liens externes hors du domaine Vercel autorisé ne sont pas chargés dans la WebView.
  Si ton site utilise des connexions OAuth, paiements ou liens externes, il faudra adapter
  cette règle de navigation.
- La caméra, le micro, les téléchargements et le sélecteur de fichiers ne sont pas activés
  dans cette première version. Si ton Kiosque en a besoin, il faudra les intégrer
  explicitement avec les permissions Android appropriées.
- L'APK ne contient pas une copie hors ligne du site : les données et pages sont servies
  par Vercel/Firebase selon la configuration existante.
