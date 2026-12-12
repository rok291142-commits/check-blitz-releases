# Check Blitz 3

[Deutsch](#deutsch) · [English](#english)

---

## Deutsch

**Check Blitz 3** ist eine kostenlose Android-App für kleine Unternehmen in Deutschland: Rechnungen, Termine, Ausgaben und Berichte an einem Ort.

Dieses Repository dient nur zur Verteilung der App. Es enthält keinen Quellcode.

### Funktionen

- Rechnungen und Stornos, Zahlungseingänge, Mahnungen, XRechnung
- Ausgaben mit Belegfotos und Vorsteuer
- Umsatzsteuer- und EÜR-Vorschau, DATEV-Export für die Steuerberatung
- Kunden, Termine, Steuerfristen mit Erinnerungen
- Unterstützung für Kleinunternehmer nach § 19 UStG
- Sprachen: Deutsch, Englisch, Französisch, Russisch, Arabisch

### Kostenlos

Die App ist kostenlos. Sie hat keine Konten, keine Werbung, kein Tracking und keine Analyse.

### Ihre Daten bleiben auf dem Gerät

- Alle Geschäftsdaten liegen in einer verschlüsselten Datenbank (SQLCipher) auf Ihrem Telefon. Check Blitz 3 hat keinen Server, der diese Daten speichert.
- Der Zugang ist durch eine PIN geschützt, optional auch durch Fingerabdruck. Die Schlüssel liegen im Android Keystore.
- Es gibt keine automatische Cloud-Synchronisierung. Eine verschlüsselte Sicherung speichern Sie selbst, mit einem eigenen Wiederherstellungsschlüssel.
- Daten verlassen das Telefon nur, wenn Sie es auslösen: beim Export einer Datei, beim Teilen eines Textes oder bei der freiwilligen Prüfung eines eigenen Gemini-Schlüssels. Bei dieser Prüfung erhält Google nur den Schlüssel, keine Kunden, Rechnungen oder Texte.

> Die App ersetzt keine Steuerberatung und übermittelt nichts an das Finanzamt. Berichte sind Arbeitshilfen. Prüfen Sie die Ergebnisse vor der Abgabe.

### Installation

Voraussetzung: Android 11 oder neuer.

1. Öffnen Sie [Releases](../../releases/latest) und laden Sie die Datei `check-blitz-3-v1.0.0.apk` herunter.
2. Optional, aber empfohlen: Prüfen Sie die SHA-256-Prüfsumme. Sie muss mit der Summe in der Release-Beschreibung übereinstimmen.
   - Windows: `certutil -hashfile check-blitz-3-v1.0.0.apk SHA256`
   - macOS / Linux: `shasum -a 256 check-blitz-3-v1.0.0.apk`
3. Öffnen Sie die APK auf dem Telefon. Erlauben Sie bei Nachfrage die Installation aus dieser Quelle (Browser oder Dateimanager).
4. Wenn Google Play Protect warnt, weil die App nicht aus dem Play Store stammt, wählen Sie „Trotzdem installieren“.

Updates werden auf dieselbe Weise über eine vorhandene Installation installiert. Ihre Daten bleiben dabei erhalten. Jede Version ist mit demselben Zertifikat signiert.

SHA-256 des Signaturzertifikats:
`67:1c:7b:1d:88:97:3f:1d:d9:d2:ce:1a:7b:98:fd:25:b0:21:49:5b:4c:ed:2b:f3:94:50:b8:68:db:76:de:ea`

---

## English

**Check Blitz 3** is a free Android app for small businesses in Germany: invoices, appointments, expenses and reports in one place.

This repository only distributes the app. It contains no source code.

### Features

- Invoices and cancellations, incoming payments, payment reminders, XRechnung
- Expenses with receipt photos and input VAT
- VAT and EÜR previews, DATEV export for your tax adviser
- Customers, appointments, tax deadlines with reminders
- Support for small businesses under § 19 UStG (Kleinunternehmer)
- Languages: German, English, French, Russian, Arabic

### Free

The app is free. It has no accounts, no ads, no tracking and no analytics.

### Your data stays on the device

- All business data is held in an encrypted database (SQLCipher) on your phone. Check Blitz 3 has no server that stores this data.
- Access is protected by a PIN, optionally also by fingerprint. The keys are kept in the Android Keystore.
- There is no automatic cloud sync. You save an encrypted backup yourself, with its own recovery key.
- Data leaves the phone only when you trigger it: when you export a file, share a text, or choose to check your own Gemini key. For that check, Google receives only the key, not customers, invoices or texts.

> The app does not replace a tax adviser and sends nothing to the tax office. Reports are working aids. Check the results before filing.

### Installation

Requirement: Android 11 or newer.

1. Open [Releases](../../releases/latest) and download `check-blitz-3-v1.0.0.apk`.
2. Optional but recommended: check the SHA-256 checksum. It must match the one in the release description.
   - Windows: `certutil -hashfile check-blitz-3-v1.0.0.apk SHA256`
   - macOS / Linux: `shasum -a 256 check-blitz-3-v1.0.0.apk`
3. Open the APK on your phone. When asked, allow installs from this source (your browser or file manager).
4. If Google Play Protect warns that the app is not from the Play Store, choose "Install anyway".

Updates install the same way over an existing installation. Your data is kept. Every version is signed with the same certificate.

SHA-256 of the signing certificate:
`67:1c:7b:1d:88:97:3f:1d:d9:d2:ce:1a:7b:98:fd:25:b0:21:49:5b:4c:ed:2b:f3:94:50:b8:68:db:76:de:ea`
