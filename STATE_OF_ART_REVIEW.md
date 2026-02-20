# State-of-the-Art Review: rooom-com/sceneform-android-sdk

**Review date:** 2026-02-20

## Kurzfassung / TL;DR

**Nein, dieses SDK ist nicht mehr State of the Art.** Der letzte Commit war am 31. August 2021 — vor fast 4,5 Jahren. Alle wesentlichen Abhängigkeiten sind erheblich veraltet, und das zugrundeliegende Google Sceneform SDK wurde bereits Ende 2021 offiziell archiviert.

---

## 1. Versionsstand dieser Codebase

| Komponente | Diese Codebase | Aktuell (Feb 2026) | Delta |
|---|---|---|---|
| **SDK-Version** | 1.19.6 | — | Letzter Release: Aug 2021 |
| **ARCore** | 1.26.0 | 1.x (Jetpack XR 1.0.0-alpha10) | ~4 Jahre veraltet |
| **Filament** | 1.12.0 | 1.50+ | Stark veraltet |
| **Kotlin** | 1.5.21 | 2.x | 2 Hauptversionen hinter |
| **Gradle** | 7.0.2 | 8.x | 1 Hauptversion hinter |
| **Android Gradle Plugin** | 7.0.1 | 8.x | 1 Hauptversion hinter |
| **Compile SDK / Target SDK** | 31 | 35/36 | 4–5 API-Level hinter |
| **Letzter Commit** | 31.08.2021 | — | ~4,5 Jahre |

---

## 2. Status des zugrundeliegenden Google Sceneform SDKs

- **August 2020:** Google kündigt an, Sceneform nicht mehr weiterzuentwickeln
- **Dezember 2021:** Offizielles Google-Repository wird archiviert (read-only)
- **Status 2026:** Google empfiehlt explizit, Sceneform **nicht** für neue Projekte zu verwenden

Das vorliegende Repository ist ein Community-Fork von [gorisse.thomas](https://github.com/ThomasGorisse), der seit August 2021 ebenfalls keine Updates mehr erhalten hat.

---

## 3. Konkrete technische Risiken

### Kompatibilitätsprobleme
- **Target SDK 31** vs. aktuellem Android API 35/36: Apps könnten bei zukünftigen Play-Store-Anforderungen abgelehnt werden
- **ARCore 1.26.0** ist nicht mit modernen ARCore-Features kompatibel (Geospatial API, Scene Semantics, verbesserte Depth API, Persistent Cloud Anchors)
- **32-bit-Only-Apps**: Google Play Services for AR hat den Support für 32-bit-only Apps auf 64-bit-Geräten eingestellt — dieses SDK könnte betroffen sein

### Sicherheit & Wartung
- Keine Sicherheitsupdates seit 4,5 Jahren
- Keine Bugfixes für bekannte Probleme
- Kein Support für Kotlin 2.x, Compose, oder moderne Android-Patterns

### Fehlende Features (gegenüber aktuellen Alternativen)
- Kein Jetpack Compose Support
- Kein ARCore Geospatial / Scene Semantics
- Kein ARCore für Jetpack XR (XR-Headsets, Brillen)
- Kein Depth API 2.0
- Keine Persistent Cloud Anchors

---

## 4. Aktuelle Alternativen

### Option A: SceneView (Direkter Nachfolger, empfohlen)

**Repository:** [SceneView/sceneview-android](https://github.com/SceneView/sceneview-android)
**Aktuelle Version:** 2.3.3 (aktiv gepflegt, Community-getrieben)

```gradle
// 3D ohne AR
implementation("io.github.sceneview:sceneview:2.3.3")

// AR mit ARCore + Filament
implementation("io.github.sceneview:arsceneview:2.3.3")
```

**Vorteile gegenüber diesem Fork:**
- Jetpack Compose Support
- Aktuelles ARCore & Filament
- Kein `ArFragment` mehr nötig (direktes View-Modell)
- Aktiv weiterentwickelt
- Kotlin-first API

### Option B: ARCore direkt (für fortgeschrittene Anwendungen)

Direkte Nutzung der [ARCore Android SDK APIs](https://developers.google.com/ar) ohne Abstraktionsschicht. Mehr Kontrolle, aber höherer Aufwand.

### Option C: ARCore für Jetpack XR (für XR/Headset-Anwendungen)

```gradle
implementation("androidx.xr.arcore:arcore:1.0.0-alpha10")
```

Für Anwendungen auf XR-Headsets, AR-Brillen oder Multi-Device-Szenarien.

### Option D: Unity + AR Foundation

Für plattformübergreifende AR-Projekte (Android/iOS), besonders bei spieleähnlichen Anwendungen.

---

## 5. Migrationsaufwand

Eine Migration von diesem Fork zu **SceneView 2.x** ist nicht trivial:

| Aspekt | Aufwand |
|---|---|
| Dependency-Austausch | Gering |
| API-Anpassungen (ArFragment → View) | Mittel |
| Anpassung an Kotlin/Compose | Mittel–Hoch |
| Anpassung der Rendering-Pipeline | Hoch (falls custom Materials) |

Die Community-Dokumentation bei SceneView enthält [Migrations-Guides](https://github.com/SceneView/sceneview-android).

---

## 6. Fazit & Empfehlung

**Dieses Repository sollte nicht für neue Features oder neue Projekte verwendet werden.**

Konkrete Empfehlungen:
1. **Bestehende Projekte:** Wenn das SDK aktuell in Produktion ist, sollte eine Migration zu SceneView 2.x geplant werden — insbesondere wegen der Play Store Target-SDK-Anforderungen
2. **Neue Projekte:** Direkt mit [SceneView 2.3.3](https://github.com/SceneView/sceneview-android) starten
3. **XR/Multi-Device:** ARCore für Jetpack XR evaluieren

---

## Quellen

- [SceneView/sceneview-android](https://github.com/SceneView/sceneview-android) — Aktiver Nachfolger
- [SceneView/sceneform-android](https://github.com/SceneView/sceneform-android) — Maintained Fork (weniger aktiv)
- [Google ARCore What's New](https://developers.google.com/ar/whatsnew-arcore)
- [ARCore für Jetpack XR Releases](https://developer.android.com/jetpack/androidx/releases/xr-arcore)
- [Is Google Sceneform Deprecated?](https://www.codegenes.net/blog/google-sceneform-is-it-deprecated-any-replacement/)
