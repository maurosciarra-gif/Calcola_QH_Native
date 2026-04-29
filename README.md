# Produzione PRO - App Android

App Android nativa (WebView) per il calcolo quintali/ora.

## Struttura
- L'app carica `index.html` dagli assets locali → funziona **offline**
- Nessuna dipendenza esterna
- minSdk 21 (Android 5.0+)

## Come compilare l'APK

### Opzione 1: Android Studio (consigliato)
1. Installa [Android Studio](https://developer.android.com/studio)
2. Apri la cartella `ProduzionePRO` come progetto
3. Attendi la sincronizzazione Gradle
4. Menu → **Build → Build Bundle(s) / APK(s) → Build APK(s)**
5. L'APK si trova in: `app/build/outputs/apk/debug/app-debug.apk`

### Opzione 2: Linea di comando
```bash
cd ProduzionePRO
./gradlew assembleDebug
# APK in: app/build/outputs/apk/debug/app-debug.apk
```

### Opzione 3: Online (senza installare niente)
Usa [Buildozer online](https://appetize.io) o carica su
[GitHub Actions](https://github.com/features/actions) per compilare automaticamente.

## Installare sul telefono
1. Attiva **Sorgenti sconosciute** nelle impostazioni Android
2. Copia l'APK sul telefono
3. Apri il file e installa

## Package ID
`com.produzione.pro`

## Versione
1.0
