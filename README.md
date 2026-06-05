# Schermo acceso (`it.alevale.nonmichiudete`)

App Android minimale in Kotlin: tiene lo schermo acceso mentre è in primo piano.

- **Nessun permesso** nel manifest
- **Nessun SDK** di analytics, ads o login
- **Nessun consenso** GDPR in-app (non raccoglie dati)
- Flag `FLAG_KEEP_SCREEN_ON` (API standard, senza permessi)

## Build

1. Apri la cartella in **Android Studio** (Ladybug o più recente).
2. Attendi la sync Gradle.
3. **Build → Generate Signed Bundle / APK** → **Android App Bundle (.aab)** per Play Store.

Da terminale (con JDK 17 e Android SDK configurati):

```bat
gradlew.bat bundleRelease
```

Output: `app\build\outputs\bundle\release\app-release.aab`

## Play Console

1. App **nonmichiudete** già in bozza → carica l’AAB in **Test interno** o **Produzione**.
2. Compila scheda store (titolo, descrizione breve, screenshot, icona 512×512).
3. **Policy**: dichiarare che l’app non raccoglie dati (Data safety → nessun dato raccolto).
4. Privacy policy: pagina statica che spiega “nessun dato raccoltato, tutto on-device” (anche GitHub Pages).
5. Verifica **email/telefono** account sviluppatore e **verifica sviluppatori Android**.

## Package

`it.alevale.nonmichiudete` — deve coincidere con la bozza su Play Console.
